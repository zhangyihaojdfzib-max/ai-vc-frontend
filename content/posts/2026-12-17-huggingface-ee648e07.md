---
title: Adding segmentation and text-free pointing to vLLM for Molmo 3
title_original: Adding segmentation and text-free pointing to vLLM for Molmo 3
date: '2026-12-17'
source: Hugging Face Blog
source_url: https://huggingface.co/blog/allenai/molmo3-vllm
author: ''
summary: '[翻译失败，原文如下]


  # Adding segmentation and text-free pointing to vLLM for Molmo 3


  📄Tech Report| 🤗Models and data| 💻vLLM plugin


  ![Abstract illustration o...'
categories:
- 未分类
tags: []
draft: false
translated_at: '2026-12-18T07:36:48.155023'
---

[翻译失败，原文如下]

# Adding segmentation and text-free pointing to vLLM for Molmo 3

📄Tech Report| 🤗Models and data| 💻vLLM plugin

![Abstract illustration of a wireframe cube connected by a pink dotted path through six angled dark teal planes to a pink circle on an Ai2 beige background](/images/posts/dae1e69d3832.png)

A few weeks ago we releasedMolmo 3, an update to theMolmo 2vision-language model (VLM) that supports many new 3D and grounding tasks. Molmo 3 features a new architectural approach to grounding where the model uses attention-based pointing and segmentation heads to build points and masks.

I will leave the details of Molmo 3 to theoriginal postand thetech report. Here, I am going to describe my adventure porting Molmo 3 into vLLM, a codebase for optimized LLM and VLM inference. vLLM is a great open-source tool, but it is not set up to accommodate these kinds of modeling changes, so this involved a number of hacks to sneak the components Molmo 3 needs into its model pipeline. I will also discuss my experience coding the project and the more general issue of how code infrastructure affects AI model design.

## The Molmo 3 model

First, a quick overview of Molmo 3 and how the pointing and segmentation heads work.

![Molmo 2 architecture showing the vision transformer, connector, and language model](/images/posts/990c2987477b.png)

A flow schematic using Molmo 2 as an example.

Molmo 3 follows a pretty standard VLM approach that combines alanguage model, avision transformer(ViT), and aconnector, as shown above.

- The image is processed by the ViT to produce ViT features for each 14x14 image patch.
- The features are pooled by the connector to build pooled features that cover 28x28 image patches. These pooled features will be given to the language model asvisual tokens.
- Those visual tokens, and the embeddings for the input text, are processed by the language model to build hidden states for each token and predict the next token.

### Pointing and segmentation

![How Molmo 3 selects image regions for pointing and segmentation](/images/posts/670ef569eb7e.png)

Typical VLMs point by outputting image coordinates in literal text (e.g., generating “x=64.2, y=45.2”). InMolmoPointwe argued that this is an inherently clunky and inefficient approach, and found that using an attention-based pointing head improved performance and learning efficiency. Molmo 3 uses this approach and extends it to support segmentation. The way it works is:

- Image keys are built for different regions of the image, at three levels of granularity:patchkeys are built for each visual token, representing a 28x28 patch, using the final hidden state of that token;subpatchkeys are built from the ViT features before pooling with the connector, and represent 14x14 regions;locationkeys represent 16 regions within each subpatch, each one marking a 3.5x3.5 pixel region, and are built from the ViT features.
- Grounding tokens are added to the vocabulary. Three for pointing:<|PATCH|>,<|SUBPATCH|>,<|LOCATION|>and one for segmentation:<|MASK|>.
- When the model gets a pointing token as input, it activates a pointing head that builds a query vector using the token’s final hidden state, and then uses it to score the keys at the corresponding level of granularity through dot-product attention. These heads select the highest-scoring key and return its index, which we calllocation IDs.
- The model points in a coarse-to-fine manner by emitting the token sequence<|PATCH|><|SUBPATCH|><|LOCATION|>, which progressively selects finer-grained locations at each level of granularity. Post-processing converts these location IDs back into image coordinates.
- When these grounding tokens are used as input, their location IDs are embedded into their input embeddings by building features based on the location they selected, and then adding those features to the subsequent token’s embedding.
- The model builds a mask by emitting a<|PATCH|>token to generate a coarse-grained anchor point, and then a<|MASK|>token, which activates a mask head. This head builds patch, subpatch, and location queries, which are scored against the same keys. The scores are summed to produce a segmentation mask. Post-processing rescales this mask to match the original input image’s size.

- patchkeys are built for each visual token, representing a 28x28 patch, using the final hidden state of that token;
- subpatchkeys are built from the ViT features before pooling with the connector, and represent 14x14 regions;
- locationkeys represent 16 regions within each subpatch, each one marking a 3.5x3.5 pixel region, and are built from the ViT features.

There are many additional details, including RoPE embeddings for the query and key vectors to mark relative distance from the last point generated, and special handling for determining when the model should stop or continue pointing, which I will leave to thetech report.

That’s Molmo 3; now let’s look at the vLLM framework we need to fit it into. vLLM handles a request with this pipeline:

![Standard vLLM inference pipeline](/images/posts/08ab3825ab94.png)

- pre_processruns the tokenizer and applies the chat template. It produces a sequence of token IDs the model will use as input, with placeholders for the visual tokens.
- embed_multimodalruns the ViT and connector to build the visual tokens.
- embed_input_idsembeds the text token IDs and fills in the visual token placeholders with the image embeddings fromembed_multimodalto produce a 2D input tensor.
- forwardruns the language model, for both prefilling and decoding steps, using the KV cache to track the keys and values produced by the attention layers. It outputs the last hidden states of the transformer.
- compute_logitsruns a final linear layer to produce the logits from those hidden states.
- post_processde-tokenizes the generated tokens to get the text output.

This is fine for most VLMs, but the pointing and segmentation heads, while only adding a few extra parameters, significantly complicate the picture because they add more dependencies between steps. For Molmo 3 the diagram needs to look like this:

![Additional dependencies for pointing and segmentation in Molmo 3](/images/posts/30805126669d.png)

That is a lot of extra arrows. From top to bottom:

- pre_processnow needs to save some key bits of metadata about each image, including the mapping of which ViT patches were pooled to build each visual token, what pixel coordinates each ViT patch corresponds to (together, thelocation mapping), and the original image size. We need this metadata to decode the location IDs the heads produce back into image coordinates duringpost_process, and for bookkeeping inforward.pre_processalso needs to come up with the location IDs for any grounding tokens in the input message and get them toembed_input_idsso they can be used to embed input grounding tokens.
- embed_multimodalneeds to pass on the ViT features, since they are needed for embedding the location IDs and building the image keys.
- forwardneeds to track some grounding state. For example, it needs to remember if the previous generation step was a<|PATCH|>token, and the location ID selected, so it can embed that location ID in the input embeddings.compute_logitsneeds access to that state as well, since it needs to ensure the grounding tokens are generated in the correct sequence (e.g.,<|SUBPATCH|>can only be generated after<|PATCH|>).
- post_processneeds the location mapping and image size to turn the chosen locations into points in image coordinates, and to resize the masks to the original image.

In a plain PyTorchModuleit’s not too hard to accommodate these pieces, sinceforwardbuilds the logits end-to-end, but vLLM’s more regimented structure makes things more complicated.

## Molmo 3 in vLLM

To handle this we are going to use various side channels and hacks to get the information where it needs to go. This will become a bit of a mess, so bear with me.

### pre_process

[翻译失败，原文如下]

Input grounding tokens need input location IDs to use for their embeddings, so requests need a way to include them and they need to be sent to the embedding stage. We handle this by sneaking the location IDs into the token sequence itself. The trick is to add some fake tokens to the tokenizer that are never used by the model, but can be used to piggyback extra information into the token sequence. In particular, we add tokens like<|PATCH_591|>, which represents a<|PATCH|>token with a location ID of 591.pre_processadds these tokens to the tokenizer, rewrites the query to use this extended token format, and then lets vLLM pass these extended token IDs intoembed_input_idsas normal which can then convert those IDs back into “regular” token IDs and location IDs.

The location mapping also needs to get passed through toforward. To do this we start by passing it forward toembed_multimodalwhich, this one time, is easy, since it takes arbitrary keyword arguments frompre_process. We pass the image size the same way, andembed_multimodalkeeps forwarding both.

To send points or masks as input, we allow the client to either (1) send text in the extended token format, which is convenient for continuing a conversation with the model since we can have vLLM return tokens in that format or (2) send a JSON object containing points, or other grounding objects, in JSON, in which case the pre-processor will detect them, tokenize them into tokens and location IDs, and use that as input.

### embed_multimodal

This function runs the ViT and connector to get the image embeddings. It also needs to pass the location mapping and image size frompre_process, and the ViT features, along toforward. vLLM caches the output of this function for each image so it is not recomputed, so we have to be careful that nothing breaks when the cached output is used instead of calling this function.

To do this we use another hack: vLLM expects this function to return a tensor matching the model’s embedding width. However, the width is never actually checked, and the tensor only ever gets passed to our ownembed_input_ids, so we can sneak out a wider tensor and no one will know. Our strategy is therefore to pack everything into our own extended output tensor. Each row holds:

- The image embedding, as usual. This is the only part vLLM thinks it is getting.
- The ViT features that were pooled to build that token.
- The location mapping and image size, repeated for each visual token.

Since the tensor is bf16, which can only represent integers exactly up to 256, we split each integer into several base-256 digits, each stored as its own bf16 value.

This approach plays nicely with the caching mechanism, since vLLM will happily store this extended tensor and re-use it when an image is used in multiple requests.

### embed_input_ids

This function gets the extended image embeddings that we are using to side-channel the ViT features, and the extended token IDs that we are using to side-channel the location IDs. It unpacks both to recover the original token IDs and image embeddings, and embeds them into one sequence. The location IDs are not embedded into the sequence yet; they require some bits of state-tracking (e.g., you need to know what the<|PATCH|>token selected to correctly embed a<|SUBPATCH|>token), which makes it easier to do this embedding inforwardwhere this state is tracked anyway.

This function also needs to pass the side-channeled data on toforward. At this point we are out of hacks: the output embedding needs to be the correct size, since it gets written into a block of memory vLLM pre-reserves for input embeddings, so we can’t repeat our trick of returning an extended tensor.

Luckily, we can get away with a simple approach here. We add a field to the model, stuff the extra data in there, and then pick it up again whenforwardis called. This works because, on every step, vLLM callsembed_input_idsand thenforwardright after it.

### forward

forwardruns the LLM as usual, which means it runs both prefilling and individual decoding steps. It also has three jobs vLLM knows nothing about: giving grounding tokens the right input embeddings, running the pointing and segmentation heads, and tracking the state those need across decoding steps.

First, the embedding of each token that follows a grounding token is updated using the location IDs and the ViT features. These embeddings are built using lightweight encoders on the image embeddings or ViT features of the location each grounding token selected.

For any image tokens, the image keys are built using their final hidden state and the ViT features.

Then the image keys need to be cached (so they can be used by the pointing and segmentation heads), and the ViT features also need to be cached (to embed future grounding tokens). Additionally,forwardneeds to track some state about the previous grounding tokens it generated, which is needed for the RoPE embeddings and for enforcing that the grounding tokens are generated in a valid order. Together, these make up the grounding state.

This is tricky:forwardprocesses many requests at once, some prefilling and some decoding. Their order isn’t guaranteed and changes between steps as requests finish, and vLLM can also preempt a request to free memory and restart it later.

vLLM-Omnicomes to our rescue here. vLLM-Omni is an extension of vLLM primarily built for multi-stage models that generate images or audio, but critically for us its model runner gives the model a dictionary per request in which to track arbitrary state. Switching our implementation to vLLM-Omni instead of base vLLM means we use this to store the grounding state.

By default we offload the large tensors to the CPU. This is cheap, since each grounding token only reads a few rows. We also support storing them in their own KV cache group (MOLMO3_GROUNDING_STORE=kv), which keeps them on the GPU and inside vLLM’s memory accounting.

vLLM-Omni also gives us a way to return the output of the pointing and segmentation heads: ourforwardreturns anOmniOutput, whosemultimodal_outputsfield carries the heads’ output next to the hidden states. vLLM-Omni collects it per request and attaches it to the request’s output, wherepost_processcan pick it up. We use this to return the location IDs and masks those heads predict.

We also store the location mapping and image size in themultimodal_outputsof the first output token generated after an image, wherepost_processcan pick them up. This is how the figure’s arrow frompre_processtopost_processis actually implemented.

When vLLM restarts a preempted request, it re-runs the prefill over the prompt plus everything generated so far. This means we also need to track the location IDs used for each request so that if the request gets replayed they will be available to rebuild the embeddings for the grounding tokens.

### compute_logits

There is one last bit of side-channeling needed:compute_logitsneeds to mask out some tokens to stop the model from predicting invalid grounding tokens (e.g., it must predict<|PATCH|><|SUBPATCH|><|LOCATION|>in order). We again use a model field for this (relying on the fact thatcompute_logitsis called right afterforward), whichcompute_logitschecks to see which grounding tokens were last generated, and then masks the output logits as needed.

### post_process

post_processgets the token IDs as well as the location IDs, location mapping, and image size, which have all been passed through themultimodal_outputsfield. It now has all the information it needs to decode the location IDs into image pixel coordinates, and to build the final segmentation by resizing and thresholding the soft mask fromforwardand then compressing it into run-length encoding to be returned.

## Conclusion

Putting it all together, here is how the data actually flows through the port, and the side channel that carries it at each step:

[翻译失败，原文如下]

![Data flow and side channels in the Molmo 3 vLLM plugin](/images/posts/11b49c07f6db.png)

### Limitations

These hacks result in a few limitations in vLLM:

- vLLM’s defaultFULL_AND_PIECEWISEandFULLcompilation modes are not supported due to the difficulty of making the memory pre-allocation work correctly with the grounding heads.
- Prefix caching, pipeline parallelism, and speculative decoding are also not supported.
- Beam search is not supported.

### Coding post-mortem

I used Claude Opus 5.1 to 5.4 for this work; I wrote practically none of the code by hand. I did end up doing a lot of back-and-forth with the agent over how to solve the technical problems. I don’t usually run into limitations with the latest generation of coding agents, but I did run into a few with this project:

- The agent would sometimes assert something is impossible, then I would ask it to look at how other models were implemented, and then it would realize there were existing solutions. Overall the agent did not seem very proactive at looking at how other models building on top of the same framework approached the problem.
- The agent would sometimes find an initial solution that was a poor fit, but then just keep patching and tinkering with things until it sort of worked. This included a long stint trying to use model fields to handle the input location IDs or theembed_multimodaltoembed_input_idsside-channel; in both cases better but more out-of-the-box solutions existed.

As a side note, building this also turned up acore vLLM bugwhere image tokens could get incorrectly split and fed intoforwardin chunks. This results in a small degradation for models using bidirectional attention on image tokens, but critically breaks our setup, which led to us finding this error during stress-testing.

### Infrastructure lock-in

The amount of effort involved in this makes me reflect on what you could call infrastructure lock-in: where software infrastructure gets so optimized for certain kinds of models it becomes a disincentive to work on anything else. It's understandable why this happens—heavy performance optimizing, and/or wanting to have simpler APIs, naturally pushes infrastructure to make assumptions about what models they are supporting, and those assumptions often pay off in practice.

However, as a researcher, it’s hard not to wince at how this puts pressure on the space of solutions we are willing to consider. Even very academic projects are well aware that fitting cleanly into the existing software ecosystem is a significant asset to the project, and projects that aim to be deployed or widely adopted see that incentive increased.

This is not a knock on vLLM. It has made a real effort to support a wide range of architectures, including SSMs and hybrid models, and it's to its credit that Molmo 3 could be supported as a plugin without forking at all. Still, I think we should be wary of this effect nudging us towards a local minimum for what models can look like, albeit a very good local minimum. The research community can avoid this by not over-indexing on short-term deployability, and infrastructure maintainers keeping as much flexibility as possible in their model APIs would be a big asset as well.

---

> 本文由AI自动翻译，原文链接：[Adding segmentation and text-free pointing to vLLM for Molmo 3](https://huggingface.co/blog/allenai/molmo3-vllm)
> 
> 翻译时间：2026-12-18 07:36
