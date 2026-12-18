---
title: Audited ZDR is now live on AI Gateway - Vercel
title_original: Audited ZDR is now live on AI Gateway - Vercel
date: '2026-12-17'
source: Vercel Blog
source_url: https://vercel.com/changelog/audited-zdr-is-now-live-on-ai-gateway
author: ''
summary: '[翻译失败，原文如下]


  Audited ZDRis now live onAI Gateway. This new tier adds the option to route and
  fail over requests only to providers with published, inde...'
categories:
- 未分类
tags: []
draft: false
translated_at: '2026-12-18T07:36:58.824826'
---

[翻译失败，原文如下]

Audited ZDRis now live onAI Gateway. This new tier adds the option to route and fail over requests only to providers with published, independentzero data retention (ZDR)audits.

Enable Audited ZDR for your team inAI Gateway SettingsunderRestrictionswith two modes:

- Standard:Includes independently audited providers, plus select cloud providers and frontier model developers with ZDR offerings.
- Strict:Limits routing and failover to providers with a published independent audit.

Standard:Includes independently audited providers, plus select cloud providers and frontier model developers with ZDR offerings.

Strict:Limits routing and failover to providers with a published independent audit.

Independent security firms test providers’ zero data retention claims against their code, infrastructure, and live traffic, then publish the results. Their reports cover the samesix requirements:

- No customer data written to durable storage, with any prompt caches kept in memory only
- The same ZDR requirements for subprocessors and the underlying cloud infrastructure
- Strict ZDR routing and failover, with no fallback to non-ZDR endpoints
- No staff or tooling access to customer prompts or completions outside handling the request
- Inference-only use of customer data, with no training, fine-tuning, or evals
- Declared operational telemetry with no customer data in logs, metrics, or traces

No customer data written to durable storage, with any prompt caches kept in memory only

The same ZDR requirements for subprocessors and the underlying cloud infrastructure

Strict ZDR routing and failover, with no fallback to non-ZDR endpoints

No staff or tooling access to customer prompts or completions outside handling the request

Inference-only use of customer data, with no training, fine-tuning, or evals

Declared operational telemetry with no customer data in logs, metrics, or traces

Each report describes what the audit covered and any exceptions, so you can assess whether the provider meets your requirements.

BasetenandModalare the first providers to complete the audit, both repeating it every quarter. More providers are going through audits now and will join the tier as their reports are published. Between audits, we runcanary ZDR auditsto check for signs that prompt content was accessed outside of inference.

Read more in theAI Gateway security and compliance documentation.

---

> 本文由AI自动翻译，原文链接：[Audited ZDR is now live on AI Gateway - Vercel](https://vercel.com/changelog/audited-zdr-is-now-live-on-ai-gateway)
> 
> 翻译时间：2026-12-18 07:36
