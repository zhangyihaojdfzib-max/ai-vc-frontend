---
title: 'Shed the Load: How Discord Sheds the Right Traffic When Things Go Wrong'
title_original: 'Shed the Load: How Discord Sheds the Right Traffic When Things Go
  Wrong'
date: '2026-12-17'
source: Discord Engineering
source_url: https://discord.com/blog/how-discord-sheds-the-right-traffic-when-things-go-wrong
author: ''
summary: '[翻译失败，原文如下]


  Discord is down. You’ve been paged, it’s 2 am (bummer, it would be really nice to
  be asleep). It could be many things:


  - Continuous depl...'
categories:
- 未分类
tags: []
draft: false
translated_at: '2026-12-18T07:37:06.798867'
---

[翻译失败，原文如下]

Discord is down. You’ve been paged, it’s 2 am (bummer, it would be really nice to be asleep). It could be many things:

- Continuous deployment rolled out a bad change, and the API pods are melting
- A database operation was running, and now the databases are melting
- Some game isreallypopping off, and a particular shard is melting
- Maybe the datacenter had a power outage, and the servers are melting

Either way, it’s your job to bring Discord back up.

You look at graphs ("Yup, things seem unhappy.") as your pager continuously beeps next to you.

Availability is at 80% and dropping. You’re starting to see a thundering herd as traffic gets retried. Most client requests respect backoff headers, but sometimes features are doing something custom that causes millions of Discord clients to retry continuously. Our bot callers (of which we have many) also don't necessarily respect backoffs. Together, this puts more pressure on the system.

You’ve enabled the fix, but traffic is so unexpectedly wonky (periodic retry storms or one endpoint’s request rate climbing without end) that recovery is taking a while. Services need time to scale up and get healthy, caches need to refill, clients need to start being happy again. But we just have so much traffic that the services keep falling over.

---

> 本文由AI自动翻译，原文链接：[Shed the Load: How Discord Sheds the Right Traffic When Things Go Wrong](https://discord.com/blog/how-discord-sheds-the-right-traffic-when-things-go-wrong)
> 
> 翻译时间：2026-12-18 07:37
