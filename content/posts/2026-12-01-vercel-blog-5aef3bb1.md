---
title: BYOK teams on AI Gateway can now use their own keys for fallback - Vercel
title_original: BYOK teams on AI Gateway can now use their own keys for fallback -
  Vercel
date: '2026-12-01'
source: Vercel Blog
source_url: https://vercel.com/changelog/byok-teams-on-ai-gateway-can-now-use-their-own-keys-for-fallback
author: ''
summary: '[翻译失败，原文如下]


  Teams that bring their own provider keys (BYOK) onAI Gatewaycan now fall back to
  their own keys instead of Vercel keys.


  By default, if a...'
categories:
- 未分类
tags: []
draft: false
translated_at: '2026-12-03T00:06:53.714843'
---

[翻译失败，原文如下]

Teams that bring their own provider keys (BYOK) onAI Gatewaycan now fall back to their own keys instead of Vercel keys.

By default, if a request on your provider keys fails, AI Gateway retries it on Vercel keys. You can now turn off fallback to Vercel keys so that failed requests retry only on your own keys.

You can now choose to use your own keys for fallback requests.

For teams with strict compliance requirements, such as HIPAA, or provider agreements that keep all usage on their own accounts, this lets them use AI Gateway as one API across every provider, without sending a single request through Vercel keys.

When youturn off fallback to Vercel keys, AI Gateway will try your keys for the model's other providers, then any fallback models you've configured (also on your own keys). If no provider can serve it, the request fails.

To turn fallback to Vercel keys off, navigate to your AI Gateway Settings in the dashboard, turn offFallback to Vercel Keysand selectDisable Fallback.

Using your own keys for fallback requests requires purchased credits and a positive balance, and AI Gateway charges$0.20 per 1,000 successful requestsserved by your keys or private models, including successful fallback requests. Gateway tools such as web search are not available with fallback off.

See theBYOK documentationto learn more.

## Contributors

Pranav Kanchi

---

> 本文由AI自动翻译，原文链接：[BYOK teams on AI Gateway can now use their own keys for fallback - Vercel](https://vercel.com/changelog/byok-teams-on-ai-gateway-can-now-use-their-own-keys-for-fallback)
> 
> 翻译时间：2026-12-03 00:06
