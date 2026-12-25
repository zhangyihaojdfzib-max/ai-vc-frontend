---
title: Nitro v3 on Vercel
title_original: Nitro v3 on Vercel
date: '2026-12-24'
source: Vercel Blog
source_url: https://vercel.com/blog/nitro-v3-on-vercel
author: ''
summary: '[翻译失败，原文如下]


  ![](/images/posts/46ce36f15303.jpg)


  ![](/images/posts/454714ec0382.jpg)


  Nitro v3 isstable, and already in production at Vercel.


  Nitro ...'
categories:
- 未分类
tags: []
draft: false
translated_at: '2026-12-25T08:25:30.841172'
---

[翻译失败，原文如下]

![](/images/posts/46ce36f15303.jpg)

![](/images/posts/454714ec0382.jpg)

Nitro v3 isstable, and already in production at Vercel.

Nitro is an open source server framework for APIs, web apps, and agents. v3 is a full rewrite built on standard Web APIs, with a smaller core and faster builds than v2. You can write a standalone Nitro server or use an existing app as its entry point, then deploy to Vercel or other platforms.

We’re running Workflow Server, the backend for Vercel’sWorkflow SDK, on Nitro v3 at about 500 million requests a day.

## Running Workflow Server on Nitro

Workflow Server has 120 API routes for REST requests, streams, and WebSocket connections. We wanted a lighter server for that workload.

Our request handlers already used the standardRequestandResponseAPIs that Nitro supports, so we moved them to Nitro, keeping the existing business logic and middleware. An adapter preserved request tracing and HTTP method behavior, including automaticHEADandOPTIONSresponses.

We compared production traffic before and after the migration, including more than 1.4 billion requests on Nitro. We analyzed REST, streaming, and WebSocket traffic separately to account for changes in traffic mix after the rollout. Here are the results:

- Median latency for recording workflow run events fell by more than half, from roughly 150 ms to 70 ms.
- REST API function p99 latency fell 13%, from 3,279 ms to 2,841 ms.

Median latency for recording workflow run events fell by more than half, from roughly 150 ms to 70 ms.

REST API function p99 latency fell 13%, from 3,279 ms to 2,841 ms.

Peak memory use also fell 6% on prewarmed compute and 8% on the cold-start path.

## New Vercel integrations

At build time, Nitro’s Vercel preset generates the server bundle and deployment configuration for the features you enable.

You can now set memory, maximum duration, and regions for individual routes withvercel.functionRulesinnitro.config.ts. Here, report generation gets more time and memory, and order routes run near their database in London.

```
1import { defineConfig } from 'nitro';2
3export default defineConfig({4  vercel: {5    functionRules: {6      '/api/reports/**': { maxDuration: 800, memory: 4096 },7      '/api/orders/**': { regions: ['lhr1'] },8    },9  },10  routeRules: {11    '/catalog/**': { proxy: 'https://api.example.com/**' },12  },13});
```

Report functions get 4 GB of memory and an 800-second execution limit. The same config pins order routes to London and proxies catalog requests at the CDN.

The/catalog/**rule becomes a CDN rewrite, so those requests go straight to the external API. They don’t invoke a Function or run Nitro middleware. Rules with advanced proxy options, such as custom upstream request headers, stay in the server.

![An application request passes through a Nitro Function to a database. A catalog proxy request goes directly from the CDN to an external API.](/images/posts/69c1b78ea53d.jpg)

![An application request passes through a Nitro Function to a database. A catalog proxy request goes directly from the CDN to an external API.](/images/posts/2e9e9292be2a.jpg)

The same Nitro app can also process queue messages and run scheduled tasks:

- Vercel Queues: Define triggers in your Nitro config and process messages with thevercel:queueruntime hook in a Nitro plugin.
- Vercel Cron Jobs: Nitro’s experimental tasks feature maps yourscheduledTasksconfiguration to Cron Jobs at build time.

Vercel Queues: Define triggers in your Nitro config and process messages with thevercel:queueruntime hook in a Nitro plugin.

Vercel Cron Jobs: Nitro’s experimental tasks feature maps yourscheduledTasksconfiguration to Cron Jobs at build time.

See more in theNitro on Vercel docs.

## Get started

Create a new project withnpx nitro@latest create. Then runvercel deployfrom the project directory. Vercel detects Nitro and deploys your routes as Vercel Functions onFluid compute.

You can also deploy theNitro template. If you’re upgrading from v2, start with themigration guide.

---

> 本文由AI自动翻译，原文链接：[Nitro v3 on Vercel](https://vercel.com/blog/nitro-v3-on-vercel)
> 
> 翻译时间：2026-12-25 08:25
