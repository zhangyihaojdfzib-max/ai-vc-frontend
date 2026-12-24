---
title: Claude Opus 5.6 and Claude Sonnet 5.6 now available on AI Gateway - Vercel
title_original: Claude Opus 5.6 and Claude Sonnet 5.6 now available on AI Gateway
  - Vercel
date: '2026-12-21'
source: Vercel Blog
source_url: https://vercel.com/changelog/claude-opus-5-6-and-claude-sonnet-5-6-now-available-on-ai-gateway
author: ''
summary: '[翻译失败，原文如下]


  Claude Opus 5.6andClaude Sonnet 5.6fromAnthropicare now available onAI Gatewayat
  the same per-token pricing as Opus 5.5 and Sonnet 5.5, w...'
categories:
- 未分类
tags: []
draft: false
translated_at: '2026-12-24T08:31:59.533482'
---

[翻译失败，原文如下]

Claude Opus 5.6andClaude Sonnet 5.6fromAnthropicare now available onAI Gatewayat the same per-token pricing as Opus 5.5 and Sonnet 5.5, withbatch processingsupport (-batch) included at launch.

- Claude Opus 5.6:Improves onOpus 5.5on complex engineering, document-heavy research, and multi-step analysis. It reads sources more deeply, verifies its work with fewer false claims, and brings major gains in vision and spatial reasoning for front-end web work, visualizations, dense charts, 3D modeling, and computer use.
- Claude Sonnet 5.6:Improves onSonnet 5.5across coding, agentic tasks, and high-volume everyday work (such as document audits, spreadsheets, and pixel-level UI fixes) with clearer responses at half the per-token cost of Opus 5.6.

Claude Opus 5.6:Improves onOpus 5.5on complex engineering, document-heavy research, and multi-step analysis. It reads sources more deeply, verifies its work with fewer false claims, and brings major gains in vision and spatial reasoning for front-end web work, visualizations, dense charts, 3D modeling, and computer use.

Claude Sonnet 5.6:Improves onSonnet 5.5across coding, agentic tasks, and high-volume everyday work (such as document audits, spreadsheets, and pixel-level UI fixes) with clearer responses at half the per-token cost of Opus 5.6.

Both models support effort fromlowtomax(uselowon Sonnet 5.6 for cost-sensitive workloads), and thinking is always on. Sonnet 5.6 defaults tomediumeffort instead ofhigh, and while Anthropic's API rejects requests that disable thinking, AI Gateway automatically runs them atloweffort instead. Thinking summaries no longer stream: each one arrives in full when that block of thinking finishes. In rare cases astructured outputresponse cannot be completed to match your schema, so check the finish reason and resend the request instead of parsing the output.

Anthropic ships both models with safeguards covering cybersecurity, biology, and cryptanalysis research, plus an LLM pretraining research classifier on Opus 5.6. To keep requests served, add amodelsarray toproviderOptions.gateway, and AI Gateway tries eachmodel fallbackin order when the cybersecurity classifier declines a request.

Opus 5.6 requires data retention and does not currently support Zero Data Retention on AI Gateway. Sonnet 5.6 supports ZDR.

Call them through theAI SDK, theChat Completions,Responses, andAnthropic MessagesAPIs, or acoding agentconnected to AI Gateway. Useanthropic/claude-opus-5.6oranthropic/claude-sonnet-5.6as the model name:

```
1import { streamText } from 'ai';2
3const result = streamText({4  model: 'anthropic/claude-opus-5.6',5  reasoning: 'medium',6  prompt: 'Find the root cause of the failing checkout tests and fix it.',7  providerOptions: {8    gateway: {9      models: ['anthropic/claude-opus-5.5'],10    },11  },12});
```

This request falls back to Opus 5.5 if the cybersecurity classifier declines it.

For coding agents, runnpx vercel ai-gateway setupand select either model in your agent's model settings.

AI Gateway provides a unified API for calling models, tracking usage and cost, and configuring retries, failover, and performance optimizations for higher-than-provider uptime. It includes built-incustom reporting,Zero Data Retention support,budgets for API keys,routing rules, and more.

AI Gateway reflects provider pricing with no markup and does not charge a platform fee on inference, including onBring Your Own Key(BYOK) requests.

TryClaude Opus 5.6andClaude Sonnet 5.6in the model playground, or viewall language modelsavailable on AI Gateway.

---

> 本文由AI自动翻译，原文链接：[Claude Opus 5.6 and Claude Sonnet 5.6 now available on AI Gateway - Vercel](https://vercel.com/changelog/claude-opus-5-6-and-claude-sonnet-5-6-now-available-on-ai-gateway)
> 
> 翻译时间：2026-12-24 08:31
