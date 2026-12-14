---
title: MiniMax M4 now available on AI Gateway - Vercel
title_original: MiniMax M4 now available on AI Gateway - Vercel
date: '2026-12-03'
source: Vercel Blog
source_url: https://vercel.com/changelog/minimax-m4-now-available-on-ai-gateway
author: ''
summary: '[翻译失败，原文如下]


  MiniMax M4is now available on AI Gateway. It is MiniMax''s new flagship, an open-weight
  multimodal reasoning model for coding and computer...'
categories:
- 未分类
tags: []
draft: false
translated_at: '2026-12-14T16:41:28.057234'
---

[翻译失败，原文如下]

MiniMax M4is now available on AI Gateway. It is MiniMax's new flagship, an open-weight multimodal reasoning model for coding and computer-use agents.

Compared with earlier MiniMax models, M4 is a much larger model at 3T parameters and improves long-horizon coding. M4 also brings efficiency improvements. It activates only a small share of its total parameters for each token, so inference stays efficient for a model of its size. A new image encoding turns each image into fewer visual tokens, which lowers input token counts for requests with images, and a new attention design uses less memory per token across its 1M-token context window.

Reasoning is always on. Lower effort reduces latency and reasoning tokens. The model supports tool calling, accepts text and image input, and has a 1M-token context window.

Useminimax/minimax-m4as the model name:

```
1import { streamText } from 'ai';2
3const result = streamText({4  model: 'minimax/minimax-m4',5  prompt: 'Write a TypeScript function that debounces another function.',6});7
8for await (const text of result.textStream) {9  process.stdout.write(text);10}
```

To use it in Claude Code, Codex, Grok Build (formerly Cursor), and more, install the latest Vercel CLI and run setup:

```
npx vercel ai-gateway setup
```

Then selectminimax/minimax-m4in the agent. See thecoding agents guidefor details.

Try MiniMax M4 in themodel playground.

Zero Data Retention for M4 on Gateway will become available as more providers add support for the model.

AI Gateway provides a unified API for calling models, tracking usage and cost, and configuring retries, failover, and performance optimizations for higher-than-provider uptime. It includes built-incustom reporting,Zero Data Retention support,budgets for API keys,routing rules, and more.

AI Gateway reflects provider pricing with no markup and does not charge a platform fee on inference, including onBring Your Own Key(BYOK) requests.

You can viewall language modelsavailable on AI Gateway.

---

> 本文由AI自动翻译，原文链接：[MiniMax M4 now available on AI Gateway - Vercel](https://vercel.com/changelog/minimax-m4-now-available-on-ai-gateway)
> 
> 翻译时间：2026-12-14 16:41
