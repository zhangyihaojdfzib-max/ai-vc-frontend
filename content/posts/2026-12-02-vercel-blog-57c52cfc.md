---
title: SubQ Savant 1.4 now available on AI Gateway - Vercel
title_original: SubQ Savant 1.4 now available on AI Gateway - Vercel
date: '2026-12-02'
source: Vercel Blog
source_url: https://vercel.com/changelog/subq-savant-1-4-now-available-on-ai-gateway
author: ''
summary: '[翻译失败，原文如下]


  SubQ Savant 1.4 from Subquadraticis now available on AI Gateway.


  SubQ Savant 1.4 is a long-context reasoning model with a 4M-token conte...'
categories:
- 未分类
tags: []
draft: false
translated_at: '2026-12-02T23:41:18.107173'
---

[翻译失败，原文如下]

SubQ Savant 1.4 from Subquadraticis now available on AI Gateway.

SubQ Savant 1.4 is a long-context reasoning model with a 4M-token context window,the largest on AI Gateway at launch and about twice the next largest.

That is enough to send a full codebase, a large contract set, or a long research archive in one request instead of chunking it or building a retrieval pipeline. The model accepts images and PDFs as well as text, so documents can go in as files.Prompt cachingis implicit, so repeated requests over the same material hit the cache without any configuration.

A few behaviors differ from most models.Reasoningis always on: the effort can be low, high, or max, with high as the default, and the reasoning is returned encrypted, so responses report reasoning token counts but no reasoning text.

Usesubquadratic/subq-savant-1.4as the model name:

```
1import { streamText } from 'ai';2
3const result = streamText({4  model: 'subquadratic/subq-savant-1.4',5  prompt: 'Explain the difference between indemnification and limitation of liability.',6});7
8for await (const text of result.textStream) {9  process.stdout.write(text);10}
```

To use it in Claude Code, Codex, Cursor, and more, install the latest Vercel CLI and run setup:

```
npx vercel ai-gateway setup
```

Then selectsubquadratic/subq-savant-1.4in the agent. See thecoding agents guidefor details.

Try SubQ Savant 1.4 in themodel playground.

AI Gateway provides a unified API for calling models, tracking usage and cost, and configuring retries, failover, and performance optimizations for higher-than-provider uptime. It includes built-incustom reporting,Zero Data Retention support,budgets for API keys,routing rules, and more.

AI Gateway reflects provider pricing with no markup and does not charge a platform fee on inference, including onBring Your Own Key(BYOK) requests.

You can viewall language modelsavailable on AI Gateway.

---

> 本文由AI自动翻译，原文链接：[SubQ Savant 1.4 now available on AI Gateway - Vercel](https://vercel.com/changelog/subq-savant-1-4-now-available-on-ai-gateway)
> 
> 翻译时间：2026-12-02 23:41
