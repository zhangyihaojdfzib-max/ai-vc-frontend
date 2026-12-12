---
title: An A for Effort
title_original: An A for Effort
date: '2026-12-11'
source: Tomasz Tunguz
source_url: https://tomtunguz.com/state-of-the-art-on-your-laptop/
author: ''
summary: '[翻译失败，原文如下]


  In short :A model on a laptop is now as smart as the free version of ChatGPT. Turning
  effort up costs roughly the same everywhere, but it...'
categories:
- 未分类
tags: []
draft: false
translated_at: '2026-12-12T16:19:20.735710'
---

[翻译失败，原文如下]

In short :A model on a laptop is now as smart as the free version of ChatGPT. Turning effort up costs roughly the same everywhere, but it buys about twice as much from Google's & Anthropic's models as from OpenAI's, & almost nothing on a laptop.

You can run a model on your laptop today that is as smart as the free version of ChatGPT. Once local capability catches up to the cloud, another parameter starts to matter far more : effort.

Just like a person, you can ask an AI model to think harder about a problem. Yet the data across 17 models reveals a counterintuitive rule : model size beats thinking effort, both in the cloud & on your laptop.

![Intelligence Index by thinking level for Gemini 4 Hydrogen, GPT-6 Luna & Qwen4 35B A3B: the laptop model scores within 3 points of Luna at every level, while Hydrogen gains 27 points from low to xhigh](/images/posts/8c0aaa38ff8a.jpg)

At their base settings, Google’s Hydrogen, OpenAI’s Luna, & Qwen 4 35b sit at roughly the same level of intelligence, even though the first two live in the cloud & the third runs on a laptop.1,2,3Turn up the effort, however, & their paths split apart. Hydrogen doubles its score & Luna nearly triples from its lowest setting, while Qwen stays flat.4

The gap comes down to model architecture. Because the laptop model activates only about 3b of its 35b parameters on each token, it sits below the roughly 7b threshold where longer reasoning starts to pay off.5Looking across the broader market shows why extra effort is such an uneven lever.

Turning effort from its lowest setting to its highest multiplies the cost per task anywhere from 1.4x on Qwen to nearly 20x on Claude Sonnet 5.5, with each step up adding roughly 1.7x to the bill.6

![Cost per task at each model's highest effort setting as a multiple of its lowest for 17 models: from 1.4 times for Qwen4 35B A3B to 19.6 times for Claude Sonnet 5.5, with a median of 6 times](/images/posts/bef6e87efc23.jpg)

Even when you pay that multiple, vendors convert extra thinking into intelligence at very different rates. On the tracker’s scale, each step up adds about 5 points for Google’s models & 2.5 for Anthropic’s, compared with just 1.3 for OpenAI’s.6

![Points gained above each model's lowest setting by vendor, smoothed with local regression and shown with an approximate 95% range: Google & Anthropic models reach about 12 points at 8 times the thinking tokens, OpenAI about 5](/images/posts/bf8960d4f434.jpg)

Even where effort works, it demands a steep rise in token volume. Doubling intelligence took 11 times as many tokens for Gemini 4 Hydrogen & about 14 times for Claude Sonnet 5.5, while GPT-6 Luna burned through roughly 25 times as many to nearly triple its score.6

That is why running a bigger model at low or medium effort beats pushing a smaller model to its maximum. At medium effort, Gemini 4 Neon ($1.90) outscores Hydrogen at xhigh ($3.16) while using a third of the tokens, just as Claude Fable 5.2 at medium ($3.80) beats both Sonnet & Opus at max ($10).6The same rule holds on a laptop, where tokens are free & your real budget is time & memory : load the largest model that fits in RAM at low effort instead of asking a smaller one to grind.

High effort is sold as if it were a fixed amount of thought. It is not. Just like students, there are those who grind & those who know. Both can earn the A, though one pays far more for the grade.

1. Artificial Analysis Intelligence Index v5.0.2, Gemini 4 Hydrogen, captured 2026-12-11 :https://artificialanalysis.ai/models/gemini-4-hydrogen↩︎
2. Artificial Analysis Intelligence Index v5.0.2, GPT-6 Luna, captured 2026-12-11 :https://artificialanalysis.ai/models/gpt-6-luna↩︎
3. Artificial Analysis Intelligence Index v5.0.2, Qwen4 35B A3B, captured 2026-12-11 :https://artificialanalysis.ai/models/qwen4-35b-a3b↩︎
4. Artificial Analysis publishes no medium level for Qwen4 35B A3B.↩︎
5. Scale or Reason? A Compute-Equivalent Analysis of Reasoning Distillation, EMNLP 2026 :https://arxiv.org/html/2509.22193v3↩︎
6. BenchLeader table of Artificial Analysis Intelligence Index runs by effort setting, 2026-12-11 :https://www.benchleader.com/effort; averages across 16 models, two of them Google’s ; cost per benchmark task at hosted prices↩︎↩︎↩︎↩︎

Artificial Analysis Intelligence Index v5.0.2, Gemini 4 Hydrogen, captured 2026-12-11 :https://artificialanalysis.ai/models/gemini-4-hydrogen↩︎

Artificial Analysis Intelligence Index v5.0.2, GPT-6 Luna, captured 2026-12-11 :https://artificialanalysis.ai/models/gpt-6-luna↩︎

Artificial Analysis Intelligence Index v5.0.2, Qwen4 35B A3B, captured 2026-12-11 :https://artificialanalysis.ai/models/qwen4-35b-a3b↩︎

Artificial Analysis publishes no medium level for Qwen4 35B A3B.↩︎

Scale or Reason? A Compute-Equivalent Analysis of Reasoning Distillation, EMNLP 2026 :https://arxiv.org/html/2509.22193v3↩︎

BenchLeader table of Artificial Analysis Intelligence Index runs by effort setting, 2026-12-11 :https://www.benchleader.com/effort; averages across 16 models, two of them Google’s ; cost per benchmark task at hosted prices↩︎↩︎↩︎↩︎

---

> 本文由AI自动翻译，原文链接：[An A for Effort](https://tomtunguz.com/state-of-the-art-on-your-laptop/)
> 
> 翻译时间：2026-12-12 16:19
