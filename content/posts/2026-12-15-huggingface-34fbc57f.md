---
title: 'Phonon gets smaller: open-sourcing three Text-to-Speech models from 12 MB
  to 22 MB'
title_original: 'Phonon gets smaller: open-sourcing three Text-to-Speech models from
  12 MB to 22 MB'
date: '2026-12-15'
source: Hugging Face Blog
source_url: https://huggingface.co/blog/phonon-small
author: ''
summary: '[翻译失败，原文如下]


  # Phonon gets smaller: open-sourcing three Text-to-Speech models from 12 MB to 22
  MB


  On October 20, we released Gradium Phonon, open-sou...'
categories:
- 未分类
tags: []
draft: false
translated_at: '2026-12-15T21:04:36.566005'
---

[翻译失败，原文如下]

# Phonon gets smaller: open-sourcing three Text-to-Speech models from 12 MB to 22 MB

On October 20, we released Gradium Phonon, open-source text-to-speech that runs with no server and no network. Many of you told us31M parametersis still too much for microcontrollers, wearables, toys, cars, browsers and older phones. Today we open-source three much smaller English models, down to an 11.5 MB download, more than 5x smaller.

- Phonon 4.5Mwith 9 built-in voices, embedded in the weights.
- Phonon 6.8Mwith any custom cloned and generated voices.
- Phonon 13Mwith any custom cloned and generated voices.

You can design custom voices from a text description or clone one from a short recording inGradium Studio, then download it for Phonon.No other model this small lets you choose your own voice with that much flexibility(as far as we know).

Smaller, and better: on ourhard sentences(numbers, dates, currencies, names), Phonon 13M makes fewer errors than the October Phonon 31M (1.83% vs 2.08% word error rate), and it sounds more natural too: in our blind listening test, listeners preferred it over the 31M model in 89 of 152 head-to-head comparisons (Elo 1563 vs 1512).

A much smaller codec.Each model generates speech with its main network, then a codec decoder turns that output into the audio you hear. The model names count only the main network. The codec shrank too: from 10.3M parameters in the October release to 2.7M today, almost 4x smaller, and all three models use a decoder of that size (Phonon 6.8M and 13M sharethis one). This is a big part of why the downloads are so small: the full Phonon 4.5M is 7.2M parameters, codec included.

All models are open-weight and available on theHugging Face Hub.

## How the small models compare

Naturalness

Method: blind pairwise listening tests, December 2026, where every model meets every other: the three new models, Phonon 31M (released),Kokoro(82M) andMagpie(357M). 2,851 votes in total, 60 to 160 per pair, 20 English sentences; Phonon models in 9 voices, Kokoro and Magpie in their own voices matched by gender. Elo: Bradley-Terry fit, 1500 = average.

Accuracy

LLM-judged word error rate, lower is better. Hard sentences: numbers, dates, currencies, abbreviations and names, published on Hugging Face asgradium/tts-hard-sentences-202610.Seed-TTS: the English test set. Each model reads in its default voice. Measured December 2026.

## Audio samples

The 9 built-in voices of Phonon 4.5M 9 voices: one sample per voice, each its clearest win in the blind listening test.

## Performance on selected devices

RTF here is how many times faster than real time the model generates audio: higher is better, and 175x means one second of compute produces 175 seconds of speech. TTFA (time to first audio) is how long until the first sound can play.

Each cell: speed x real time / TTFA.

Small does not mean lower quality. On the Hugging FaceOpen TTS Leaderboard, the new models still rank among the top 10 models in particular with voice cloning, while being optimised for size: they are a fraction of the size of the models around them.

## How the small models work

Phonon builds on earlier research at Kyutai onContinuous Audio Language Models, which led to the development ofPocket TTSand demonstrated real-time, high-quality speech synthesis on consumer CPUs, including latest developments that push miniaturization even further [Orsini, 2026]. The three new models continue this line of work: at Gradium, we are extending this research towards accurate, controllable on-device speech synthesis for real-world applications, at a size small enough for microcontrollers and browsers.

Like the larger Phonon models, the small ones use a causal transformer backbone that reads raw text through a SentencePiece tokenizer, generates a latent vector for each 80 ms frame, and turns it into audio with a flow-matching head and a smaller variant of theMimidecoder. Two changes make them this small: fewer and narrower backbone layers, distilled from a larger Phonon teacher, and a new codec decoder of 2.7M parameters instead of 10.3M. In Phonon 4.5M 9 voices, the 9 voices are embedded in the weights.

## How to get started

### Download the model

All three models are on Hugging Face under the CC BY-NC 4.0 license: free for research and non-commercial use. Each model containsconfig.json,model.safetensors,model.q8.ggufandtokenizer.json; Phonon 6.8M and 13M also include their built-in voice (default-voice.safetensors).

### Generate speech

You only needuv. One line downloads the model and writes a WAV:

```bash
uvx ptts --lang en --model hf://gradium/phonon-13m-en "This is Phonon, Gradium's on-device text-to-speech model." -o out.wav

```

Openout.wavto hear the result, or runafplay out.wavon macOS. For the other models, usehf://gradium/phonon-6.8m-enorhf://gradium/phonon-4.5m-en-9voices.

For Python, browser, Swift, Android or C integration, follow the README:github.com/gradium-ai/xn-ptts.

### Using a coding agent?

Paste this prompt into your agent:

```txt
Set up Phonon from https://github.com/gradium-ai/xn-ptts (latest release).
Use gradium/phonon-4.5m-en-9voices (9 built-in voices), gradium/phonon-6.8m-en or gradium/phonon-13m-en (custom voices).
First run:
uvx ptts --lang en --model hf://gradium/phonon-13m-en "This is Phonon, Gradium's on-device text-to-speech model." -o out.wav
Verify the audio file and tell me how to play it.
Then follow the README to integrate Phonon into my stack and report the model size, real-time factor and time to first audio on my device.

```

## Let's build your version

Want a version tuned for your product?The open weights are a starting point. We also build small models with companies for their own products: your voices built in, designed from a description or cloned with the speaker's consent; quality tuned on your own texts and vocabulary; the languages you ship in; and a size and speed matched to your hardware, from a microcontroller to a car's cockpit computer.

This is how we work with FORVIA, our design partner for Phonon in the car. Together we fine-tune Phonon and build custom models for automotive use cases, from cockpit assistants and navigation prompts to brand signature voices. The voice runs fully inside the vehicle, so it works the same in a tunnel, in an underground car park or on a rural road with no coverage, and in-cabin conversations stay in the car.

If you have a device and a use case in mind,tell us about it.

---

> 本文由AI自动翻译，原文链接：[Phonon gets smaller: open-sourcing three Text-to-Speech models from 12 MB to 22 MB](https://huggingface.co/blog/phonon-small)
> 
> 翻译时间：2026-12-15 21:04
