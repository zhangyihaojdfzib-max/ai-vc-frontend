---
title: Workflow SDK adds durable rate limits - Vercel
title_original: Workflow SDK adds durable rate limits - Vercel
date: '2026-12-08'
source: Vercel Blog
source_url: https://vercel.com/changelog/workflow-sdk-adds-durable-rate-limits
author: ''
summary: '[翻译失败，原文如下]


  TheWorkflow SDKnow hasexperimental_rateLimit(), which lets you control how often
  your workflows call an API, a model provider, or anythin...'
categories:
- 未分类
tags: []
draft: false
translated_at: '2026-12-08T13:01:15.601792'
---

[翻译失败，原文如下]

TheWorkflow SDKnow hasexperimental_rateLimit(), which lets you control how often your workflows call an API, a model provider, or anything else you put behind a key. Every run in a project and environment shares the key's limit, so a thousand runs started at once stay under it instead of all firing together.

The most common use case is keeping your calls to an API under that API's own rate limit. Callexperimental_rateLimit()in a workflow before the step that makes the call. A call whose slot is free resolves at once.

```
1import { experimental_rateLimit } from "workflow";2
3export async function summarize(docs: string[]) {4  "use workflow";5  for (const doc of docs) {6    await experimental_rateLimit({ key: "openai", limit: 60, period: "1m" });7    await callModel(doc);8  }9}
```

Rate limiting model calls to 60 per minute across every run

Withlimit: 60andperiod: "1m", calls on a key go ahead at most one per second, across every run that uses the key.

A call that must wait suspends the run until its slot, the same waysleep()does, so a long wait uses no compute. Calls in parallel each take their own slot.

```
1import { experimental_rateLimit } from "workflow";2
3export async function notifyAll(recipients: string[]) {4  "use workflow";5  await Promise.all(recipients.map(async (to) => {6    await experimental_rateLimit({ key: "email", limit: 10, period: "1s" });7    await sendEmail(to);8  }));9}
```

Rate limiting parallel email sends to 10 per second

Withlimit: 10andperiod: "1s", the first call resolves at once and the rest follow 100 ms apart.

experimental_rateLimit()is available inworkflow5.8.0 and later. A key can guard anything your runs share, so the same primitive paces sends, crawls, and any other work you want to hold to a rate.

See therate limits documentationformaxWait, bursts, and key naming.

## Contributors

Peter Wielander,Karthik Kalyanaraman,Nate Rajlich

---

> 本文由AI自动翻译，原文链接：[Workflow SDK adds durable rate limits - Vercel](https://vercel.com/changelog/workflow-sdk-adds-durable-rate-limits)
> 
> 翻译时间：2026-12-08 13:01
