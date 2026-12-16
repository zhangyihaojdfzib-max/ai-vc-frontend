---
title: Inkling 2 Mini now available on AI Gateway - Vercel
title_original: Inkling 2 Mini now available on AI Gateway - Vercel
date: '2026-11-24'
source: Vercel Blog
source_url: https://vercel.com/changelog/inkling-2-mini-now-available-on-ai-gateway
author: ''
summary: '[翻译失败，原文如下]


  Inkling 2 Mini from Thinking Machinesis now available on AI Gateway. The small multimodal
  reasoning model is built for agentic coding, to...'
categories:
- 未分类
tags: []
draft: false
translated_at: '2026-12-16T13:21:37.017037'
---

[翻译失败，原文如下]

Inkling 2 Mini from Thinking Machinesis now available on AI Gateway. The small multimodal reasoning model is built for agentic coding, tool use, and knowledge work, with text and image inputs and text output.

Inkling 2 Mini has 26.4 billion total parameters and 3.4 billion active per token. The model runs its middle layers more than once for every token, which lets it reason further before writing anything down and often reach an answer with fewer reasoning tokens. Like Inkling 2 Small, it is strongest on long-running agentic tasks.

The model has a 1M-token context window, and reasoning effort can be set fromnonethroughmax.

Usethinkingmachines/inkling-2-minias the model name:

```
1import { streamText } from 'ai';2
3const result = streamText({4  model: 'thinkingmachines/inkling-2-mini',5  prompt: 'Write a Python script that renames photos by the date they were taken.',6});7
8for await (const text of result.textStream) {9  process.stdout.write(text);10}
```

To use it in Claude Code, Codex, Cursor, Grok Build, and more, install the latest Vercel CLI and run setup:

```
npx vercel@latest ai-gateway setup
```

Then selectthinkingmachines/inkling-2-miniin the agent. See thecoding agents guidefor details.

Try Inkling 2 Mini in themodel playground.

AI Gateway provides a unified API for calling models, tracking usage and cost, and configuring retries, failover, and performance optimizations for higher-than-provider uptime. It includes built-incustom reporting,Zero Data Retention support,budgets for API keys,routing rules, and more.

AI Gateway adds no markup or platform fee to provider token prices. If you turn off Fallback to Vercel Keys (on by default), AI Gateway charges $0.20 per 1,000Bring Your Own Key(BYOK) requests.

You can viewall language modelsavailable on AI Gateway.

---

> 本文由AI自动翻译，原文链接：[Inkling 2 Mini now available on AI Gateway - Vercel](https://vercel.com/changelog/inkling-2-mini-now-available-on-ai-gateway)
> 
> 翻译时间：2026-12-16 13:21
