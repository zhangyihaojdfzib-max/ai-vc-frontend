---
title: Gemini Helium now available on AI Gateway - Vercel
title_original: Gemini Helium now available on AI Gateway - Vercel
date: '2026-12-18'
source: Vercel Blog
source_url: https://vercel.com/changelog/gemini-helium-now-available-on-ai-gateway
author: ''
summary: '[翻译失败，原文如下]


  Gemini Heliumfrom Google (google/gemini-helium) is now available on AI Gateway.It
  succeeds Gemini Hydrogen as a faster, more token-effici...'
categories:
- 未分类
tags: []
draft: false
translated_at: '2026-12-20T07:28:18.301697'
---

[翻译失败，原文如下]

Gemini Heliumfrom Google (google/gemini-helium) is now available on AI Gateway.It succeeds Gemini Hydrogen as a faster, more token-efficient option at the same token price for coding agents, parallel subagent tasks, and high-volume automation.

- Coding and subagents:Suited for targeted edits, bug fixes, UI iteration, and parallel tool calls when a larger reasoning model is more than the task needs.
- 1M-token multimodal context:Handles text, images, video, and PDFs with tool calling, structured outputs, and Google Search grounding.
- Five thinking levels:Supportsminimal,low,medium,high(default), andxhigh, so you can trade off latency and reasoning depth per request.

Coding and subagents:Suited for targeted edits, bug fixes, UI iteration, and parallel tool calls when a larger reasoning model is more than the task needs.

1M-token multimodal context:Handles text, images, video, and PDFs with tool calling, structured outputs, and Google Search grounding.

Five thinking levels:Supportsminimal,low,medium,high(default), andxhigh, so you can trade off latency and reasoning depth per request.

Usegoogle/gemini-heliumas the model name:

```
1import { streamText } from 'ai';2
3const result = streamText({4  model: 'google/gemini-helium',5  prompt: 'Explain the difference between a mutex and a semaphore.',6});7
8for await (const text of result.textStream) {9  process.stdout.write(text);10}
```

To use it in Claude Code, Codex, Cursor, and more, install the latest Vercel CLI and run setup:

```
npx vercel@latest ai-gateway setup
```

Then selectgoogle/gemini-heliumin the agent. See thecoding agents guidefor details.

Try Gemini Helium in themodel playground.

AI Gateway provides a unified API for calling models, tracking usage and cost, and configuring retries, failover, and performance optimizations for higher-than-provider uptime. It includes built-incustom reporting,Zero Data Retention support,budgets for API keys,routing rules, and more.

AI Gateway reflects provider pricing with no markup and does not charge a platform fee on inference, including onBring Your Own Key(BYOK) requests.

You can viewall language modelsavailable on AI Gateway.

---

> 本文由AI自动翻译，原文链接：[Gemini Helium now available on AI Gateway - Vercel](https://vercel.com/changelog/gemini-helium-now-available-on-ai-gateway)
> 
> 翻译时间：2026-12-20 07:28
