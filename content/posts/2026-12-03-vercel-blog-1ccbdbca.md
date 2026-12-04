---
title: Builds now initialize up to 14s faster - Vercel
title_original: Builds now initialize up to 14s faster - Vercel
date: '2026-12-03'
source: Vercel Blog
source_url: https://vercel.com/changelog/builds-now-initialize-up-to-14s-faster
author: ''
summary: '[翻译失败，原文如下]


  The slowest build cache restores dropped from seconds to milliseconds.


  The gaincarries into build initialization, the stretch between bu...'
categories:
- 未分类
tags: []
draft: false
translated_at: '2026-12-04T03:02:46.460477'
---

[翻译失败，原文如下]

The slowest build cache restores dropped from seconds to milliseconds.

The gaincarries into build initialization, the stretch between build start and the buildcommand running. Across all plansthat phase is now 2.3s faster on average, and 6.5s faster at P90.The improvement grows with build cache size, with P99 improving most at 14s faster.

Two examples from real builds, measured before and after the change:

- A small Python backend: build initialization is now ~35% fasterThebuild cache restore went from 1.3sto 3ms
- One of our largest Next.js docs sites: build initialization is now ~30% fasterThebuild cache restorewent from 8.6sto 8ms

A small Python backend: build initialization is now ~35% faster

- Thebuild cache restore went from 1.3sto 3ms

Thebuild cache restore went from 1.3sto 3ms

One of our largest Next.js docs sites: build initialization is now ~30% faster

- Thebuild cache restorewent from 8.6sto 8ms

Thebuild cache restorewent from 8.6sto 8ms

Learn more in thebuild cache documentation.

---

> 本文由AI自动翻译，原文链接：[Builds now initialize up to 14s faster - Vercel](https://vercel.com/changelog/builds-now-initialize-up-to-14s-faster)
> 
> 翻译时间：2026-12-04 03:02
