---
title: QuiverAI Arrow 2.5 and Arrow 2.5 Telos now available on AI Gateway for free
  - Vercel
title_original: QuiverAI Arrow 2.5 and Arrow 2.5 Telos now available on AI Gateway
  for free - Vercel
date: '2026-12-15'
source: Vercel Blog
source_url: https://vercel.com/changelog/quiverai-arrow-2-5-and-arrow-2-5-telos-now-available-on-ai-gateway-for-free
author: ''
summary: '[翻译失败，原文如下]


  Arrow 2.5andArrow 2.5 Telosfrom QuiverAI are now available on AI Gateway. Arrow
  2.5 is free through Friday, December 18, 2026. Both are p...'
categories:
- 未分类
tags: []
draft: false
translated_at: '2026-12-15T21:05:03.407024'
---

[翻译失败，原文如下]

Arrow 2.5andArrow 2.5 Telosfrom QuiverAI are now available on AI Gateway. Arrow 2.5 is free through Friday, December 18, 2026. Both are preview SVG generation models that take text, images, or existing SVG code as input and return editable vector graphics.

Compared with Arrow 2, the 2.5 release adds dedicated icon generation and icon editing alongside text-to-SVG generation, SVG editing, raster-to-SVG vectorization, and SVG animation. Both models share a 131K-token context window and support tool calling, image input, prompt caching, and reasoning.

Arrow 2.5 balances output quality and turnaround time for day-to-day vector and icon work, supporting up to 65K output tokens per request. Arrow 2.5 Telos is the higher-refinement variant for detailed illustrations, tight geometry, and complex compositions, with up to 125K output tokens per request.

Model

Model ID

Focus

Arrow 2.5

quiverai/arrow-2.5

Day-to-day SVG and icon generation, editing, vectorization, and animation

Arrow 2.5 Telos

quiverai/arrow-2.5-telos

Higher-refinement SVG work and larger vector outputs

Usequiverai/arrow-2.5orquiverai/arrow-2.5-telosas the model name:

```
1import { streamText } from 'ai';2
3const result = streamText({4  model: 'quiverai/arrow-2.5',5  prompt: 'Create a minimal SVG icon of a paper airplane.',6});7
8for await (const text of result.textStream) {9  process.stdout.write(text);10}
```

To use them in Claude Code, Codex, Cursor, and more, install the latest Vercel CLI and run setup:

```
npx vercel ai-gateway setup
```

Then selectquiverai/arrow-2.5orquiverai/arrow-2.5-telosin the agent. See thecoding agents guidefor details.

Try Arrow 2.5 in themodel playground, or try Arrow 2.5 Telos in itsmodel playground.

AI Gateway provides a unified API for calling models, tracking usage and cost, and configuring retries, failover, and performance optimizations for higher-than-provider uptime. It includes built-incustom reporting,Zero Data Retention support,budgets for API keys,routing rules, and more.

AI Gateway reflects provider pricing with no markup and does not charge a platform fee on inference, including onBring Your Own Key(BYOK) requests.

You can viewall language modelsavailable on AI Gateway.

---

> 本文由AI自动翻译，原文链接：[QuiverAI Arrow 2.5 and Arrow 2.5 Telos now available on AI Gateway for free - Vercel](https://vercel.com/changelog/quiverai-arrow-2-5-and-arrow-2-5-telos-now-available-on-ai-gateway-for-free)
> 
> 翻译时间：2026-12-15 21:05
