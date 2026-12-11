---
title: Muse Ember 1.1 now available on AI Gateway for free - Vercel
title_original: Muse Ember 1.1 now available on AI Gateway for free - Vercel
date: '2026-12-08'
source: Vercel Blog
source_url: https://vercel.com/changelog/muse-ember-1-1-now-available-on-ai-gateway-for-free
author: ''
summary: '[翻译失败，原文如下]


  Muse Ember 1.1fromMeta, previously available in stealth asstealth/tinsel-alpha,
  is now available onAI Gateway, free to use through Tuesda...'
categories:
- 未分类
tags: []
draft: false
translated_at: '2026-12-11T17:51:46.723192'
---

[翻译失败，原文如下]

Muse Ember 1.1fromMeta, previously available in stealth asstealth/tinsel-alpha, is now available onAI Gateway, free to use through Tuesday, December 15.

It is the next release of Meta's small execution model for high-volume coding and agent workflows, built for the repeated subtasks agents run throughout a session. Muse Ember 1.1 handles repeated coding subtasks and sequentialtool calling, including CI triage, reading files, making targeted edits, running tests, and carrying tool results across multi-step automation workflows. It also handles request routing, document summarization, and information extraction. The model accepts text, image, audio, and video inputs and returns text, so agents can process mixed media in the same workflow. Compared withMuse Ember, it generates more detailed visual and 3D code outputs, including interactive prototypes.

In multi-model agent setups, you can run Muse Ember 1.1 as a subagent under a larger reasoning model such asMuse Wonderor Muse Spark. The larger model handles planning, reasoning, and reviewing the result, while Muse Ember 1.1 takes on bounded steps such as finding relevant files, running targeted tests, and summarizing source material.Reasoning effortis configurable across six levels (minimal,low,medium,high,xhigh, andmax), defaulting tomax.

Requests tometa/muse-ember-1.1are free through Tuesday, December 15, after which standard billing begins automatically. It supportsZero Data Retention(ZDR) andNo Prompt Training, including during the free period.

Call it through theAI SDK, theChat Completions,Responses, andAnthropic MessagesAPIs, or acoding agentconnected to AI Gateway.

Usemeta/muse-ember-1.1as the model name:

```
1import { streamText } from 'ai';2
3const result = streamText({4  model: 'meta/muse-ember-1.1',5  prompt: 'Summarize why countItems failed (expected 3, received 2 after filtering item.active) and suggest what to check next.',6});
```

To use it in Claude Code, Codex, Grok Build (formerly Cursor), and more, install the latest Vercel CLI and run setup:

```
npx vercel ai-gateway setup
```

Then selectmeta/muse-ember-1.1in the agent. See thecoding agents guidefor details.

Try Muse Ember 1.1 in themodel playground.

AI Gateway provides a unified API for calling models, tracking usage and cost, and configuring retries, failover, and performance optimizations for higher-than-provider uptime. It includes built-incustom reporting,Zero Data Retention support,budgets for API keys,routing rules, and more.

AI Gateway reflects provider pricing with no markup and does not charge a platform fee on inference, including onBring Your Own Key(BYOK) requests.

You can viewall language modelsavailable on AI Gateway.

---

> 本文由AI自动翻译，原文链接：[Muse Ember 1.1 now available on AI Gateway for free - Vercel](https://vercel.com/changelog/muse-ember-1-1-now-available-on-ai-gateway-for-free)
> 
> 翻译时间：2026-12-11 17:51
