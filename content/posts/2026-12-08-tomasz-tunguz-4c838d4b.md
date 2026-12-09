---
title: 'The Neapolitan AI Harness : Three Flavors for Optimum Performance'
title_original: 'The Neapolitan AI Harness : Three Flavors for Optimum Performance'
date: '2026-12-08'
source: Tomasz Tunguz
source_url: https://tomtunguz.com/the-three-models-every-ai-harness-needs/
author: ''
summary: '[翻译失败，原文如下]


  In short :Every harness needs a state-of-the-art model, a reasonably good worker
  model, & a decision model. Architects plan, workers exec...'
categories:
- 未分类
tags: []
draft: false
translated_at: '2026-12-09T14:31:16.951330'
---

[翻译失败，原文如下]

In short :Every harness needs a state-of-the-art model, a reasonably good worker model, & a decision model. Architects plan, workers execute, & classifiers route. On one M5 Max laptop, this stack shifts 70-80% of agent work off the cloud.

Every harness needs a state-of-the-art model, a reasonably good worker model, & a decision model.

Like ice cream, AI comes in many flavors, but also like ice cream, the Neapolitan three-flavored combination remains the best for most : chocolate for the state-of-the-art architect, rich, expensive, & reserved for hard judgment ; vanilla for the mid-range worker, dependable enough to carry 70-80% of the scoops ; & strawberry for the small, fast decision model, sharp & inexpensive enough to classify in milliseconds.

Satya Nadella made the same argument at Microsoft Ignite this fall :

“Essentially, the way I think of our model architecture is we have a decision engine, we have an in-house model, & we teach it to also use frontier models, & then sort of do the best mapping.”1

State-of-the-art models like Fable & Neon act as the architects, planning the strategy & solving novel problems.2Workers like Qwen4-35b, DeepSeek V4.1 Flash, GLM 5.3 Flash, a Sonnet-class model, or a Luna-class model execute the steps. And decision models like SemIf act as fast, inexpensive classifiers.3

The price gradient matches the roles. At a 200:1 input-to-output ratio, a frontier architect costs $8.16 per million tokens.4Sonnet-class workhorses run $2.04 per million tokens ; GLM 5.3 Flash $0.15 ; Luna-class budget models $0.10. A locally loaded worker model is free, because the hardware is already paid for.

![The Neapolitan AI Harness: chocolate cloud architect model plans, strawberry on-device decision model and vanilla eight parallel worker threads execute](/images/posts/650dc9127ba0.jpg)

The so-what is a margin story. Three benefits fall out of this architecture.

One : state-of-the-art intelligence, only where it’s needed. The architect touches only the 20-30% of the work that requires strategy or novel judgment : ambiguous problems, hard debugging, first-principles design. The remaining 70-80% never pays frontier prices, because the plan is already decomposed into steps a worker can execute.

Two : tremendous capability from a single model. On my M5 Max laptop, one loaded Qwen4-35b served by Ollama handles up to 8 simultaneous worker threads for free, at speeds similar to AI on the web.5This shifts 70-80% of the workload onto the laptop, with the harness verifying each result & escalating only the failures.

Three : decisions are essentially free. The SemIf decision model runs locally, no API call, no per-token bill. Across 26 production routing decisions on this machine, it averaged a 142 ms route call, with a 106 ms floor.6A classifier you can call thousands of times a day for nothing changes what the harness is allowed to check.

![Blended cost per 1M tokens at a 200:1 input-to-output ratio across model tiers: Frontier Architect $8.16, Sonnet-class $2.04, GLM 5.3 Flash $0.15, Luna-class $0.10, Local Qwen4-35B and Local SemIf free](/images/posts/dea7f711115e.jpg)

Three flavors for optimal AI taste.

1. Satya Nadella, Microsoft Ignite Media Roundtable, November 17, 2026.↩︎
2. Claude Fable 5.2 & Claude Mythos 5.2, Anthropic, November 9, 2026. Gemini 4 Neon is the matching frontier tier on the Google side.↩︎
3. AI Comes for the If Statement. A machine-native decider scores candidate answers by logit readout instead of generating text, which is why a classifier can answer a routing question in milliseconds.↩︎
4. Blended cost per 1M tokens at a 200:1 input-to-output ratio =(200 × input + 1 × output) / 201. Underlying per-1M input/output list prices : frontier architect$8 / $40($8.16), Sonnet-class$2 / $10($2.04), GLM 5.3 Flash$0.15 / $0.50($0.15), Luna-class$0.10 / $0.50($0.10).↩︎
5. Qwen4-35B-A3B served by Ollama on an Apple M5 Max, 128 GB, pinned at 8 concurrent requests (scores 24.7 on the Artificial Analysis Intelligence Index v5.0.2, level with free ChatGPT).↩︎
6. Internal production telemetry, ~/r2 routing_telemetry, December 2026. Mean of 26 local SemIf decisions : 142.1 ms, range 106-312 ms.↩︎

Satya Nadella, Microsoft Ignite Media Roundtable, November 17, 2026.↩︎

Claude Fable 5.2 & Claude Mythos 5.2, Anthropic, November 9, 2026. Gemini 4 Neon is the matching frontier tier on the Google side.↩︎

AI Comes for the If Statement. A machine-native decider scores candidate answers by logit readout instead of generating text, which is why a classifier can answer a routing question in milliseconds.↩︎

Blended cost per 1M tokens at a 200:1 input-to-output ratio =(200 × input + 1 × output) / 201. Underlying per-1M input/output list prices : frontier architect$8 / $40($8.16), Sonnet-class$2 / $10($2.04), GLM 5.3 Flash$0.15 / $0.50($0.15), Luna-class$0.10 / $0.50($0.10).↩︎

Qwen4-35B-A3B served by Ollama on an Apple M5 Max, 128 GB, pinned at 8 concurrent requests (scores 24.7 on the Artificial Analysis Intelligence Index v5.0.2, level with free ChatGPT).↩︎

Internal production telemetry, ~/r2 routing_telemetry, December 2026. Mean of 26 local SemIf decisions : 142.1 ms, range 106-312 ms.↩︎

---

> 本文由AI自动翻译，原文链接：[The Neapolitan AI Harness : Three Flavors for Optimum Performance](https://tomtunguz.com/the-three-models-every-ai-harness-needs/)
> 
> 翻译时间：2026-12-09 14:31
