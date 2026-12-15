---
title: Builds now finish 8s faster at P99 - Vercel
title_original: Builds now finish 8s faster at P99 - Vercel
date: '2026-12-14'
source: Vercel Blog
source_url: https://vercel.com/changelog/builds-now-finish-8s-faster-at-p99
author: ''
summary: '[翻译失败，原文如下]


  Builds on Vercel now finish 600ms faster on average, 900ms faster at P90, and 8s
  faster at P99.


  We optimized the filesystem layout insid...'
categories:
- 未分类
tags: []
draft: false
translated_at: '2026-12-15T21:25:47.129490'
---

[翻译失败，原文如下]

Builds on Vercel now finish 600ms faster on average, 900ms faster at P90, and 8s faster at P99.

We optimized the filesystem layout inside build containers to avoid unnecessary file copying. Projects with larger build outputs see the biggest time savings. For Vercel’s documentation site, for example, this reduced production build times by 1 minute 25 seconds.

The improvement applies automatically across all plans. If your custom build scripts hardcode/vercel/path0or/vercel/path1, replace those references with paths relative to your project root.

Learn more in thebuilds documentation.

---

> 本文由AI自动翻译，原文链接：[Builds now finish 8s faster at P99 - Vercel](https://vercel.com/changelog/builds-now-finish-8s-faster-at-p99)
> 
> 翻译时间：2026-12-15 21:25
