---
title: Muse Glimmer 1.5 now available on AI Gateway - Vercel
title_original: Muse Glimmer 1.5 now available on AI Gateway - Vercel
date: '2026-12-19'
source: Vercel Blog
source_url: https://vercel.com/changelog/muse-glimmer-1-5-now-available-on-ai-gateway
author: ''
summary: '[翻译失败，原文如下]


  Muse Glimmer 1.5 from Metais now available on AI Gateway. It is a 30B dense open-weight
  model that improves on Muse Glimmer 1.0 at coding...'
categories:
- 未分类
tags: []
draft: false
translated_at: '2026-12-20T07:28:16.863158'
---

[翻译失败，原文如下]

Muse Glimmer 1.5 from Metais now available on AI Gateway. It is a 30B dense open-weight model that improves on Muse Glimmer 1.0 at coding and multi-step agentic tasks, with shorter reasoning traces and fewer tool calls.

The context window grows from 131K to 1M tokens, and video is now a native input alongside text and images. It supports tool calling, structured outputs, and prompt caching, and always reasons

Usemeta/muse-glimmer-1.5as the model name:

```
1import { streamText } from 'ai';2
3const result = streamText({4  model: 'meta/muse-glimmer-1.5',5  prompt: 'Write a Python function that retries a flaky HTTP call with backoff.',6});7
8for await (const text of result.textStream) {9  process.stdout.write(text);10}
```

To use it in Claude Code, Codex, Cursor, and more, install the latest Vercel CLI and run setup:

```
npx vercel@latest ai-gateway setup
```

Then selectmeta/muse-glimmer-1.5in the agent. See thecoding agents guidefor details.

Try Muse Glimmer 1.5 in themodel playground.

AI Gateway provides a unified API for calling models, tracking usage and cost, and configuring retries, failover, and performance optimizations for higher-than-provider uptime. It includes built-incustom reporting,Zero Data Retention support,budgets for API keys,routing rules, and more.

AI Gateway reflects provider pricing with no markup and does not charge a platform fee on inference, including onBring Your Own Key(BYOK) requests.

You can viewall language modelsavailable on AI Gateway.

---

> 本文由AI自动翻译，原文链接：[Muse Glimmer 1.5 now available on AI Gateway - Vercel](https://vercel.com/changelog/muse-glimmer-1-5-now-available-on-ai-gateway)
> 
> 翻译时间：2026-12-20 07:28
