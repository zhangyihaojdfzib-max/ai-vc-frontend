---
title: DeepSeek V4.1 Flash 1214 now available on AI Gateway - Vercel
title_original: DeepSeek V4.1 Flash 1214 now available on AI Gateway - Vercel
date: '2026-12-14'
source: Vercel Blog
source_url: https://vercel.com/changelog/deepseek-v4-1-flash-1214-now-available-on-ai-gateway
author: ''
summary: '[翻译失败，原文如下]


  DeepSeek V4.1 Flash 1214is now available on AI Gateway. The December 14 update of
  DeepSeek V4.1 Flash brings stronger agentic capabilitie...'
categories:
- 未分类
tags: []
draft: false
translated_at: '2026-12-14T16:41:26.411198'
---

[翻译失败，原文如下]

DeepSeek V4.1 Flash 1214is now available on AI Gateway. The December 14 update of DeepSeek V4.1 Flash brings stronger agentic capabilities and faster task completion on long-horizon tasks, where a model works through many steps and tool calls before it finishes.

Zero Data Retention will be available on this update as more providers add the model.

The model now makes parallel tool calls, so an agent spends fewer rounds waiting on tool results. Output length stays about the same as the previous version, while tasks finish sooner end to end.

Computer use is also improved. With an agent harness, the right permissions, and clear instructions, the model can read the screen, operate the computer in the background, and complete multi-step tasks.The modelcan build a complete project with less prompting, including recreating dynamic scenes from videos in 3D. It is also stronger at kernel development and framework design.

Usedeepseek/deepseek-v4.1-flash-1214as the model name:

```
1import { streamText } from 'ai';2
3const result = streamText({4  model: 'deepseek/deepseek-v4.1-flash-1214',5  prompt: 'Write a script that resizes every image in a folder.',6});7
8for await (const text of result.textStream) {9  process.stdout.write(text);10}
```

To use it in Claude Code, Codex, Cursor, and more, install the latest Vercel CLI and run setup:

```
npx vercel ai-gateway setup
```

Then selectdeepseek/deepseek-v4.1-flash-1214in the agent. See thecoding agents guidefor details.

Try DeepSeek V4.1 Flash 1214 in themodel playground.

AI Gateway provides a unified API for calling models, tracking usage and cost, and configuring retries, failover, and performance optimizations for higher-than-provider uptime. It includes built-incustom reporting,Zero Data Retention support,budgets for API keys,routing rules, and more.

AI Gateway reflects provider pricing with no markup and does not charge a platform fee on inference, including onBring Your Own Key(BYOK) requests.

You can viewall language modelsavailable on AI Gateway.

---

> 本文由AI自动翻译，原文链接：[DeepSeek V4.1 Flash 1214 now available on AI Gateway - Vercel](https://vercel.com/changelog/deepseek-v4-1-flash-1214-now-available-on-ai-gateway)
> 
> 翻译时间：2026-12-14 16:41
