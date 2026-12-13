---
title: Qwen4-35B-A3B now available on AI Gateway - Vercel
title_original: Qwen4-35B-A3B now available on AI Gateway - Vercel
date: '2026-12-03'
source: Vercel Blog
source_url: https://vercel.com/changelog/qwen4-35b-a3b-now-available-on-ai-gateway
author: ''
summary: '[翻译失败，原文如下]


  Qwen4-35B-A3B from Alibabais now available on AI Gateway. It is the first open-weight
  model in the Qwen4 series, released under Apache 2....'
categories:
- 未分类
tags: []
draft: false
translated_at: '2026-12-13T15:19:06.909768'
---

[翻译失败，原文如下]

Qwen4-35B-A3B from Alibabais now available on AI Gateway. It is the first open-weight model in the Qwen4 series, released under Apache 2.0: a mixture-of-experts model with 35B total parameters and about 3B active per token, built on the same architecture and training techniques as Qwen4-Max.

The model takes text, image, and video input with a 1M-token context window. Its hybrid of linear and sparse attention keeps long inputs fast to process and their cache small, which suits long documents, large codebases, and long-running agent sessions. Compared with prior Qwen open models, it is stronger on long, multi-step agent tasks and professional knowledge work, and on coding for visual output such as frontend development, 3D modeling, and games. Thinking is more concise than in earlier Qwen models, so tasks finish in fewer tokens.

Usealibaba/qwen4-35b-a3bas the model name:

```
1import { streamText } from 'ai';2
3const result = streamText({4  model: 'alibaba/qwen4-35b-a3b',5  prompt: 'Write a Python function to merge two sorted linked lists.',6});7
8for await (const text of result.textStream) {9  process.stdout.write(text);10}
```

To use it in Claude Code, Codex, Grok Build (formerly Cursor), and more, install the latest Vercel CLI and run setup:

```
npx vercel ai-gateway setup
```

Then selectalibaba/qwen4-35b-a3bin the agent. See thecoding agents guidefor details.

Try Qwen4-35B-A3B in themodel playground.

AI Gateway provides a unified API for calling models, tracking usage and cost, and configuring retries, failover, and performance optimizations for higher-than-provider uptime. It includes built-incustom reporting,Zero Data Retention support,budgets for API keys,routing rules, and more.

AI Gateway reflects provider pricing with no markup and does not charge a platform fee on inference, including onBring Your Own Key(BYOK) requests.

You can viewall language modelsavailable on AI Gateway.

---

> 本文由AI自动翻译，原文链接：[Qwen4-35B-A3B now available on AI Gateway - Vercel](https://vercel.com/changelog/qwen4-35b-a3b-now-available-on-ai-gateway)
> 
> 翻译时间：2026-12-13 15:19
