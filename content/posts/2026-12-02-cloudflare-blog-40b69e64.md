---
title: Varlock is joining Cloudflare
title_original: Varlock is joining Cloudflare
date: '2026-12-02'
source: Cloudflare Blog
source_url: https://blog.cloudflare.com/varlock-joins-cloudflare/
author: ''
summary: "[翻译失败，原文如下]\n\nCan you keep a secret?Varlock, the open-source toolkit for\
  \ managing environment variables and secrets,Â is joining Cloudflare.Â But donâ\x80\
  ..."
categories:
- 未分类
tags: []
draft: false
translated_at: '2026-12-02T23:41:16.021054'
---

[翻译失败，原文如下]

Can you keep a secret?Varlock, the open-source toolkit for managing environment variables and secrets,Â is joining Cloudflare.Â But donât worry, Varlock will remain actively developed, open source (MIT), and vendor-neutral for everyone.

Secrets management underpins almost every application,Â yet most projects lack a single source of truth and rely on bespoke logic to load and validate configuration.Â Coding agents turned this fragile chore into an immediate security risk. Together, we are investing in an open standard for environment configuration and bringing Varlockâs first-principles approach toCloudflare Secrets StoreÂ and the rest of Cloudflare's Developer Platform.

## Why environment variables needed a schema

To figure out which environment variables an application needs, you usually piece together clues from a stale.env.exampleÂ file, a README, custom validation code, and comments scattered across the repository. Sensitive API keys sit in plaintext.envÂ files on developer laptops, move over chat messages, and end up copied into multiple dashboards. Rotating a key becomes a chore teams put off until something leaks.

Varlock replaces.env.exampleÂ with a.env.schemaÂ file that you commit to Git. It uses JSDoc-style decorator comments (such as# @required) to declare types and rules, and a new function syntax to securely load secrets from external vaults or encrypted local files:

```
# @plugin(@varlock/1password-plugin)
# ---
# @type=url
API_URL=https://api.example.com

# @required @sensitive @type=string(startsWith=sk_)
# @docs(https://docs.stripe.com/keys)
STRIPE_SECRET_KEY=op("op://prod/stripe/secret-key")
```

This new schema layer adds a ton of value: validation, type safety, secure declarative loading, and most importantly â a single source of truth. It adds many additional security guardrails, and gives your agents a safe way to interact with your environment variables without leaking values. All of this is great for humans (especially teams) and their agents.

## What this means for Varlock

Varlock isn't going anywhere. With the recent acquisitions ofAstroÂ andVoidZeroÂ (the team behind Vite, Oxc, and more), Cloudflare has a proven track record of supporting open source dev tools for the common good and staying neutral. Varlock will remain open source (MIT license) and is committed to being a flexible open toolkit, with first-party plugins for the most popular secret vaults and frameworks.

Much of the Varlock roadmap will not change. Better agentic workflows, deeper language support outside of JavaScript, better native encryption utilities, andSOPS-styleÂ team vaults without any external backend are all in the works.

But the effort that would have gone into a hosted Varlock solution (which was obviously going to be built on Cloudflare!) will now be redirected intoCloudflare Secrets StoreÂ and improving config and secret handling across Cloudflare's platform. We have big plans in store, and can't wait to get them shipped.

We also want.env.schemaÂ and the @env-spec syntax to outgrow Varlock itself. We want to push this as an open standard to be integrated into a wide range of technologies. This will require help from outside Cloudflare, so if you are interested, pleaseget in touch!

## Secrets in the age of AI

While these problems are not new, the rise of agents and AI-powered development has amplified them to the point they cannot be ignored. We are dealing with more code and more secrets than ever before. Using AI introduces whole new classes of exploits, like prompt injection, while also accelerating the pace of traditional vulnerabilities and supply chain attacks. At the same time, a new wave of builders using AI tools is encountering API keys for the first time.

This means that secrets management, identity, and access all need to be rethought entirely for this new agentic era. Credential brokering, OpenID Connect (OIDC) and bot identity, better machine flows for issuing and rotating secrets, more guardrails and stronger boundaries, and human-in-the-loop approvals are just some of the things we're working on.

We may eventually get away from most long-lived secrets altogether. But it's a long, bumpy road ahead, and our aim is to help us get there smoothly.

## What's next?

Huge thanks to everyone who has used Varlock and contributed by filing issues and opening pull requests onGitHub. Please keep them coming! If you havenât tried Varlock yet, check out theCloudflare Workers integration guide, or just point your agent atour docsÂ to get started.

We have much more coming, both for the Varlock open source project, and for theCloudflare Secrets Store, in the coming months. For the latest updates, follow@theozeroÂ (me), as well as@cloudflaredevÂ andÂ@varlockdevÂ on X, and hop into theVarlock Discord.

## Related tags

Follow on Social Media

- Cloudflare
- Theo Ephraim
- Brendan Irvine-Broque

## Subscribe to receive notifications of new posts

Weâll never share your email address.

Thanks for subscribing! You're all set to receive our newest blog posts.

---

> 本文由AI自动翻译，原文链接：[Varlock is joining Cloudflare](https://blog.cloudflare.com/varlock-joins-cloudflare/)
> 
> 翻译时间：2026-12-02 23:41
