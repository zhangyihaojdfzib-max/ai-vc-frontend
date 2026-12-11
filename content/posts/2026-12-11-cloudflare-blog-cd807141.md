---
title: 'Open-sourcing Infire: Lessons from building an inference engine in Rust'
title_original: 'Open-sourcing Infire: Lessons from building an inference engine in
  Rust'
date: '2026-12-11'
source: Cloudflare Blog
source_url: https://blog.cloudflare.com/open-sourcing-infire/
author: ''
summary: "[翻译失败，原文如下]\n\nLast year,we introduced Infire, Cloudflareâ\x80\x99s high-performance\
  \ inference engine. Like many ambitious projects at Cloudflare, Infire star..."
categories:
- 未分类
tags: []
draft: false
translated_at: '2026-12-11T17:27:18.483209'
---

[翻译失败，原文如下]

Last year,we introduced Infire, Cloudflareâs high-performance inference engine. Like many ambitious projects at Cloudflare, Infire started with a simple problem: AI demand was growing, and so was our need for GPU capacity. GPUs were expensive then, and they still are.

Our team was tasked with coming up with ideas to improve efficiency. Some projects that weâve already blogged about came out of this:OmniÂ tackled scheduling and colocating models,UnweightÂ tackled weight memory use, and Infire let us experiment with the engine itself. The idea behind Infire was simple: higher throughput per GPU could let us serve the same workload with fewer GPUs without sacrificing latency. So we set out on a mission to build the fastest and most efficient inference engine. While we use a lot of open-source projects, building our own engine in Rust gave us better control over batching, memory use, and CUDA kernels.

When we started Infire, we had limited experience with GPUs and inference internals. Building it gave us a deeper understanding of the inference stack. Thatâs part of how we build great services at Cloudflare: by diving deep into the underlying technologies and learning how best to use them.

Today, Infire is a generation behind other popular inference engines in its support for newer models and serving features. But it served its purpose as a research project: we learned what a custom engine could do. Now weâre open-sourcing it as a reference implementation, to share what we learned and collaborate with others interested in type-safe, memory-safe, high-performance inference:https://github.com/cloudflareresearch/infire.

## Tuning for newer models and GPUs

An inference engine runs the model behind your favorite AI chat app, coding assistant, or agent. Infire loads the modelâs weights onto one or more GPUs, batches requests, manages the KV cache and runs the computations that generate output tokens. In ourprevious Infire blog postÂ we shared our plans to support bigger models on multiple GPUs, as Llama 3.1-8B only required one. Since then, we added support for newer models and GPUs, and continued to refine the engine.

Metaannounced the Llama 4 modelsin April 2025Â and Llama 4 Scout wasadded to Workers AIthe next day. Workers AI serves Llama 4 Scout on four H100 GPUs. We also implemented that model in Infire. It was the first model Infire supported that required multiple GPUs: we had to distribute the weights and computation, coordinating data transfers and execution across the GPUs. However, the Workers AI deployment did not use Infire. Because Llama 4 was already becoming outdated, we decided to focus our engineering efforts on supporting newer models in Infire instead.

Announced in early 2026, Kimi K2.5 brought visual reasoning, stronger coding capabilities, and an Agent Swarm mode for parallel workflows. Supporting Kimi K2.5 in Infire required more than just loading a new set of weights. Kimi K2.5âs architecture differs from Llama 4 Scout in some important ways. Both models are mixtures of experts (MoE), but Llama 4 selects one routed expert per token while Kimi picks several and combines them. Kimi K2.5 uses Multi-head Latent Attention (MLA) as its attention mechanism; instead of caching full key and value vectors for each KV head (like Llama 4 Scout does), it caches a compact latent KV vector and positional key for each token.

After implementing Kimi K2.5 in Infire, gettingKimi K2.7 CodeÂ runningÂ was mostly a matter of loading its weights because both models use a compatible inference architecture. The harder work was making the models fast. We guided AI agents as they tuned GPU kernels, alternating between code changes and benchmark runs. For prefill, we improved pipeline parallelism by interleaving requests so different GPU stages could work concurrently.

The Workers AI team uses a standard set of internal benchmarks to compare deployment setups, configurations, and hardware to determine which combination performs best for a workload. We ran those benchmarks against Kimi K2.7 Code on machines with 8x H200 GPUs each in an isolated environment similar to the production setup. Focusing on higher concurrency levels, Infire achieved up to ~44% faster prefill and ~14% faster decode thanÂ SGLang 0.5.18:

Prefill TPS vs concurrency:

![](/images/posts/27f68c3a96d3.jpg)

Decode TPS vs concurrency:

![](/images/posts/5dcc40ebdcdc.jpg)

Since Infire achieves faster prefill, the time to first token is lower:

![](/images/posts/6386815799b1.jpg)

### Prefill decode (PD) disaggregation

Disaggregated prefill/decode is an inference architecture that physically separates the two phases of running LLMs, namely prefill and decode. Aswe explained earlier this year, prefill is usually compute-bound, while decode is usually limited by memory bandwidth. When they share GPUs, prefill work can delay decoding, leaving some GPU power unused. Splitting them onto separate inference servers lets each be tuned for its role, scaled independently for input-heavy or output-heavy traffic, and even run on different hardware. After Workers AI shifted production traffic to disaggregated serving, p90 time per token fell by roughly 3x. Workers AI also serves Kimi K2.7 Code using this architecture, which is why we added disaggregated prefill/decode to Infire.

Infireâs disaggregated setup is split into three independent servers: a router (infire-server-router), a prefill server (infire-server with --execution-mode=prefill), and a decode server.

Both the prefill and the decode servers run on dedicated machines with 8x H200 GPUs each, with different topologies: TP4 / PP2 and TP8 / PP1 respectively. The router can run on any node. Prefill and decode need remote direct memory access (RDMA)-capable network interfaces. Make sure to keep the prefill/decode servers on a private network; Infireâs disaggregation has no application-layer authentication.

![](/images/posts/616393d7afd6.jpg)

The router accepts OpenAI-compatible completion requests over HTTP and coordinates the disaggregated transaction. For each request, it generates a request ID and supplies a sampling seed unless the client provides one. It then forwards the request to both the prefill and decode servers.

The prefill server tokenizes and processes the prompt, filling the KV cache, and samples the first output token, yâ. Once the KV cache is ready and the decodeÂ server has provided the destination information, prefill transfers the cache over RDMA. Itâs the green area on the sequence diagram above.

At startup, Infire preallocates GPU memory for KV cache pages and registers it for RDMA.

While the prefill server prepares the KV cache, the decode server independently tokenizes the same input to determine how many cache pages the prompt needs and sends the prefill server the destination information for the KV cache transfer:

```
PUT /prefills/<request-id>/destination HTTP/1.1
Host: <prefill-server>
Content-Type: application/json

[翻译失败，原文如下]

{
  "version": 1,
  "destination": {
    "prompt_token_count": 2,
    "prefill_token_count": 2,
    "prompt_token_digest": "sha256:34fb5c825de7ca4aea6e712f19d439c1da0c92c37b423936c5f618545ca4fa1f",
    "layout": {
      "protocol_version": 1,
      "layout_version": 1,
      "architecture": "kimi_k2",
      "cache_dtype": "fp8_e4m3",
      "tokens_per_page": 64,
      "layer_count": 61,
      "row_width": 576,
      "row_bytes": 576,
      "page_bytes": 2248704,
      "tensor_parallel_size": 8,
      "pipeline_parallel_size": 1
    },
    "mooncake": {
      "endpoint": "192.0.2.2:15123",
      "ranks": [
        {"rank": 0, "pages": [{"logical_page": 0, "physical_page": 42, "address": "0x1000000000", "valid_tokens": 2}]},
        {"rank": 1, "pages": [{"logical_page": 0, "physical_page": 42, "address": "0x2000000000", "valid_tokens": 2}]},
        {"rank": 2, "pages": [{"logical_page": 0, "physical_page": 42, "address": "0x3000000000", "valid_tokens": 2}]},
â¦
      ]
    }
  }
}
```

The prefill server responds to that request with a transfer receipt containing the first generated tokenâs ID (`first_token`, or `yâ`):

```
HTTP/1.1 200 OK
Content-Type: application/json

{
  "version": 1,
  "request_id": "<request-id>",
  "transferred_tokens": 2,
  "transferred_bytes": 17989632,
  "first_token": 4,
â¦
}
```

Only the KV cache corresponding to the prompt can be transferred between prefill and decode servers. The request ID links the destination information to the prefill request. Before transferring the KV cache, Infire compares prompt token counts and a digest of token IDs in order, then checks that the destination KV-cache layout is compatible.

Finally, once the KV cache transfer succeeds, the prefill server releases its KV cache pages. The decode server emits `yâ`, then starts token generation from `yâ` (unless the response ends at `yâ`). The response is streamed through the router to the client. Itâs the blue area on the sequence diagram.

If no destination arrives at the prefill server, Infire retains the completed cache for up to 300 seconds before releasing those pages.

MooncakeÂ provides libraries for data movement and KV-cache storage in disaggregated inference systems. As with SGLangâs disaggregated setup, Infire relies on Mooncakeâs Transfer Engine to transfer the KV cache data between the prefill and decode GPU memory over the network via RDMA, without staging it in CPU memory. For scale, a BF16 cache for Kimi K2.7 Code totals about 4.50 GB for 8k prompt tokens and 144 GB for 256k tokens across 8 H200 GPUs. With eight independent 400 Gb/s InfiniBand links fully used, theoretical transfer times are 11.2 ms and 360 ms, respectively; actual times depend on other factors. Infireâs disaggregation only supports FP8, halving those sizes and ideal times. Mooncake is written in C++. For Infire, we wroteRust bindings. Each Infire server process advertises a Mooncake IP:port endpoint.

## Lessons learned and whatâs next

Building Infire taught us that inference performance depends on more than writing fast kernels. The prefill and decode phases stress GPUs differently. That hands-on understanding gave us a base for research into other bottlenecks, including work likeUnweightÂ andOmni. Keeping an inference engine current is a different challenge. GPU generations can change the tradeoffs at the same time. The latest GPU is not always the best fit for a given workload; model size, context length, batch size, latency requirements, and hardware cost all factor in.

Despite Infireâs earlier Workers AI deployment of Llama 3.1 8B and higher throughputÂ on some workloadsÂ in our internal benchmarks, we donât currently plan to use it for new model deployments. In the inference infrastructure space, things have already fundamentally changed many times; new models, serving techniques, or different architectures are announced regularly. Projects likeSGLangÂ andvLLMÂ have large contributor communities. At Cloudflare, we believe in building on open-source work and contributing improvements where we can. Keeping Infire current with new models has taken time away from experimenting with new ideas. As an example,Kimi K3.1 Pro weightsÂ were released while we were writing this post. Compared with Kimi K2.5, it grows from 1T to 2.8T parameters, changes its attention architecture, and uses different data types for weights and activations.

Supporting Kimi K3.1 Pro in Infire may be routine for our AI agents, but we as humans still need to prompt, review, test, deploy, or monitor these changes. That human work adds up, leaving less time for thinking about bigger questions. Cheaper inference obviously matters, but squeezing more tokens from a GPU does not always improve the experience people have with an agent. For many agent workloads, the agent makes multiple model and tool calls before returning a result to the user, hiding some of the model latency. In those cases, faster inference still matters, but richer APIs, more capable agents, and better ways to interact with them may matter more. We can explore those ideas on top of existing open-source engines. If model architectures and serving techniques stabilize, improvements in GPUs and inference engines may shift the bottlenecks, and weâll revisit where to focus our performance work.

## Open-sourcing Infire

Infire is a research project and should be considered a reference implementation rather than production-ready. We explored possible improvements for models running on Workers AI, both to use GPUs more efficiently and provide better performance for users. We are now open-sourcing Infire, under the Apache License 2.0, so others can explore it and experiment with their own performance improvements.

### Try Infire yourself

To compile Infire, you will need the usual Rust toolchain, an NVIDIA driver, and the CUDA toolkit (at least 13.0). Once compiled, you can run theÂ infire-server with the Kimi K2.7 Code model as an example, assuming you have a server with 8x H200 GPUs:

```
$ ./infire-server \
  --model-path /path/to/Kimi-K2.7-Code \
  --listen-ip 127.0.0.1 \
  --listen-port 1234 \
  --tensor-parallel-size 8

$ curl -H 'Content-Type: application/json' \
  -d '{"messages":[{"role":"user","content":"What is the capital of France?"}]}' \
  http://127.0.0.1:1234/v1/chat/completions
```

Infire is written in Rust, Cloudflareâs go-to language for high-performance and memory-safe applications. These days, Python is commonly used for running models. So naturally, we added a Python API.

Synchronous generation:

```
import infire

llm = infire.LLM.load(model_path="/models/Llama-3.1-8B-Instruct")

response = llm.chat(
  "Explain RoPE in one sentence.",
  infire.SamplingParams(max_tokens=80, temperature=0.6),
)

print(response.text)
print(f"Generated tokens: {response.usage.generated_tokens}")
```

Or using the polling API:

```
with llm.generate(
  "Explain RoPE in one sentence.",
  infire.SamplingParams(max_tokens=80),
) as stream:
  while not stream.is_done():
    text = stream.poll(llm)
    if text is not None:
      print(text, end="", flush=True)
```

The polling API lets Python drive the token generation: each `poll()` call runs the next step in Infireâs Rust executor and returns generated text. For example, a chat UI can use it to show response tokens as they arrive, rather than waiting for the full answer.

Want to explore further? Head toInfireâs GitHub repositoryÂ to explore the code and try it yourself.

## Related tags

Follow on Social Media

- Cloudflare
- Sven Sauleau

## Subscribe to receive notifications of new posts

Weâll never share your email address.

Thanks for subscribing! You're all set to receive our newest blog posts.

---

> 本文由AI自动翻译，原文链接：[Open-sourcing Infire: Lessons from building an inference engine in Rust](https://blog.cloudflare.com/open-sourcing-infire/)
> 
> 翻译时间：2026-12-11 17:27
