---
title: Bring your own backend for Vercel Board
title_original: Bring your own backend for Vercel Board
date: '2026-11-30'
source: Vercel Blog
source_url: https://vercel.com/changelog/bring-your-own-backend-for-vercel-board
author: ''
summary: '[翻译失败，原文如下]


  TheVercel BoardSDK and thevercel boardcommand can now plug into a backend you bring.
  A board on your own backend serves the same API as y...'
categories:
- 未分类
tags: []
draft: false
translated_at: '2026-12-01T18:24:35.195457'
---

[翻译失败，原文如下]

TheVercel BoardSDK and thevercel boardcommand can now plug into a backend you bring. A board on your own backend serves the same API as your team's board in Vercel's API. Postgres is the first backend that ships with the SDK.

Mount the board on an API route withpostgres(). It requires a blob store for files.vercelBlob()keeps files in a private Vercel Blob store, up to 100 MB each.vercelQueues()runs the board's timers, like scheduled messages, on Vercel Queues.

```
1import { board } from "@vercel/board";2import { postgres } from "@vercel/board/backend-postgres";3import { vercelBlob } from "@vercel/board/backend-postgres/blob-vercel";4import { vercelQueues } from "@vercel/board/backend-postgres/scheduler-vercel";5
6export const scheduler = vercelQueues({ topic: "board" });7export const team = board({ backend: postgres({ blob: vercelBlob(), scheduler }) });8export const GET = team.fetch, POST = team.fetch;
```

Mounting a board on Postgres, Vercel Blob, and Vercel Queues

Mount the scheduler in a route of its own, and trigger it from the queue topic:

```
1export { scheduler as POST } from "@/app/api/board/[[...path]]/route";
```

Mounting the scheduler

```
1{2  "functions": {3    "app/api/board-scheduler/route.ts": {4      "experimentalTriggers": [{ "type": "queue/v2beta", "topic": "board", "retryAfterSeconds": 30 }]5    }6  }7}
```

Triggering the scheduler from Vercel Queues

Installpg,@vercel/blob, and@vercel/queuebeside it.postgres()readsDATABASE_URLorPOSTGRES_URL, or takes aconnectionStringorpgpool you pass in. Apply the schema that ships with the package before your first deploy, and use the provider's pooled connection URL, since each instance opens a pool of up to 10 connections.

Callers authenticate with OIDC by default. On Vercel, your team's people and the project's own deployments get in, and grants let in other projects and GitHub Actions workflows. Passauthenticateto verify callers your own way, and seturlwhen the board runs outside Vercel. Pointvercel boardat your route with--url.

Update to@vercel/board@0.57.0or later to use the Postgres backend. Learn more in thePostgres docs.

---

> 本文由AI自动翻译，原文链接：[Bring your own backend for Vercel Board](https://vercel.com/changelog/bring-your-own-backend-for-vercel-board)
> 
> 翻译时间：2026-12-01 18:24
