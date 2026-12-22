---
title: SubQ Savant 1.5 now available on AI Gateway - Vercel
title_original: SubQ Savant 1.5 now available on AI Gateway - Vercel
date: '2026-12-21'
source: Vercel Blog
source_url: https://vercel.com/changelog/subq-savant-1-5-now-available-on-ai-gateway
author: ''
summary: '[翻译失败，原文如下]


  SubQ Savant 1.5 from Subquadraticis now available onAI Gateway. It is a long-context
  reasoning model for agentic coding and large-scale r...'
categories:
- 未分类
tags: []
draft: false
translated_at: '2026-12-22T08:42:02.095526'
---

[翻译失败，原文如下]

SubQ Savant 1.5 from Subquadraticis now available onAI Gateway. It is a long-context reasoning model for agentic coding and large-scale reasoning work, with a 4M-token context window.

Savant 1.5 keeps the context window and list price of Savant 1.4, but it is better at writing code and answering questions across whole codebases, with more reliable tool calling, lower latency, and stronger long-horizon task completion.

Usesubquadratic/subq-savant-1.5as the model name:

```
1import { streamText } from 'ai';2
3const result = streamText({4  model: 'subquadratic/subq-savant-1.5',5  prompt: 'Summarize the main risks in a commercial lease.',6});7
8for await (const text of result.textStream) {9  process.stdout.write(text);10}
```

To use it in Claude Code, Codex, Cursor, and more, install the latest Vercel CLI and run setup:

```
npx vercel@latest ai-gateway setup
```

Then selectsubquadratic/subq-savant-1.5in the agent's model selector. See thecoding agents guidefor details.

You can also try SubQ Savant 1.5 in themodel playground.

AI Gateway provides a unified API for calling models, tracking usage and cost, and configuring retries, failover, and performance optimizations for higher-than-provider uptime. It includes built-incustom reporting,Zero Data Retention support,budgets for API keys,routing rules, and more.

AI Gateway reflects provider pricing with no markup and does not charge a platform fee on inference, including onBring Your Own Key(BYOK) requests.

You can viewall language modelsavailable on AI Gateway.

---

> 本文由AI自动翻译，原文链接：[SubQ Savant 1.5 now available on AI Gateway - Vercel](https://vercel.com/changelog/subq-savant-1-5-now-available-on-ai-gateway)
> 
> 翻译时间：2026-12-22 08:42
