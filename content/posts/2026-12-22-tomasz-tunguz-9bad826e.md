---
title: What Comes After Quadrillion?
title_original: What Comes After Quadrillion?
date: '2026-12-22'
source: Tomasz Tunguz
source_url: https://tomtunguz.com/state-of-ai-2026-office-hours-recap/
author: ''
summary: '[翻译失败，原文如下]


  In short :Once machines could run for hours or days on their own, AI usage broke
  every familiar scale. OpenRouter analyzed 3.1 quadrillio...'
categories:
- 未分类
tags: []
draft: false
translated_at: '2026-12-23T08:08:11.440468'
---

[翻译失败，原文如下]

In short :Once machines could run for hours or days on their own, AI usage broke every familiar scale. OpenRouter analyzed 3.1 quadrillion tokens over the past 12 months & now processes 251 trillion tokens a week. Agents account for roughly 80% of recent traffic.

![OpenRouter State of AI 2026 FIG II.1 : 25x the tokens, 9x the spend (3.1Q tokens, 209B requests)](/images/posts/27ca2a5569a4.jpg)

“We’re doing 250 trillion tokens a week. We’ll do a quadrillion tokens a week very soon.”

That single shift explains why token volume jumped 25x while dollar spend grew only 9x. Humans type one question at a time ; agents run dozens of turns in a row. Each extra turn pushes more context into the prompt cache, which costs 20x less than standard input tokens & 30x to 50x less than output tokens. Agentic keys now read 93% of input tokens from cache, compared with 28% for human keys.

![OpenRouter State of AI 2026 FIG III.5 : Agentic keys now read over 90% of input tokens from cache (93% agentic vs 28% human)](/images/posts/57eebe271986.jpg)

“About a third of the decline in the price of tokens is just caching getting much, much better, & agents using tokens that fall into the prompt cache as often as possible.”

Caching gains alone are unlikely to be the only driver lowering token costs next year. With agentic keys already past 90% cache hit rates, caching is approaching an asymptote. OpenRouter’s waterfall shows the blended price per million tokens fell from $0.88 to $0.17 between January & November, driven by caching (-33%), shifting to open-weight models (-28%), & an input-heavy mix (-16%).

![OpenRouter State of AI 2026 FIG V.2 : Why has price per token fallen? ($0.88 to $0.17 per 1M tokens)](/images/posts/f5a535e763b0.jpg)

With agents making millions of calls, a single giant model stops making economic sense. In 2027, further cost declines come from decision architecture & specialized models. TypeSafe’s Jev is a decision model that handles only yes-or-no & multiple-choice questions, burning tiny fractions of a frontier model’s cost (cutting token spend by 30% in our internal tests). MagicPath’s Juice 1 focuses solely on design & outputs complete HTML rather than prose.

The same math reshaped open versus closed weights. Open-weight models like DeepSeek V4.1 Flash now capture 78% of token volume, & teams pair a frontier orchestrator for planning with open-weight workers for execution. Peter sees open weights reaching 90% to 95% of token volume while closed models keep much of the spend.

“Open weight takes the tokens, closed weight takes the spend.”

Competition at the frontier also compressed model lifespans. Roughly 85% of OpenRouter’s November tokens went to models three months old or younger (30% under one month & 55% one to three months old), & Opus holding the top spend spot for roughly 75 days is now a record. Meanwhile, Google’s Gemini 4 lineup (Carbon, Argon, Neon, & Helium) pulled developers back in part because Neon writes clearly & concisely. OpenRouter uses it internally as a first drafter.

Looking ahead to 2027, Peter sees volume jumping another 25x to 50x, with wide variance bars. Two new curves drive the next surge : always-on voice interfaces like OpenAI’s Skydive & agent swarms tackling open-ended work, plus rising security traffic as companies defend every execution. At the same time, buyers move from 2026’s “token maxing” to ROI maxing : governance, observability, & proving every dollar earns a return.

“It’s another 25 to 50x, with high variance bars on either side.”

If Peter gets his wish, 2027 brings more specialized labs & more models blooming rather than one centralized winner. And if usage compounds another 25x, the answer to what comes after quadrillion is quintillion : 18 zeros, & an abbreviation problem.

“We’re going to have to start learning some new words, whatever’s after quadrillion, & figure out how to abbreviate them.”

Q is taken, Qu is a tie, & Qi sounds like a phone charger.

I’m grateful to Peter Walker for sharing his insights at Office Hours!

Watch Here :https://www.youtube.com/watch?v=5TWEZ2yPHvM

---

> 本文由AI自动翻译，原文链接：[What Comes After Quadrillion?](https://tomtunguz.com/state-of-ai-2026-office-hours-recap/)
> 
> 翻译时间：2026-12-23 08:08
