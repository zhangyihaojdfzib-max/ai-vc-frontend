---
title: Vercel Flags now shows SDK key usage
title_original: Vercel Flags now shows SDK key usage
date: '2026-12-16'
source: Vercel Blog
source_url: https://vercel.com/changelog/vercel-flags-now-shows-sdk-key-usage
author: ''
summary: '[翻译失败，原文如下]


  Vercel Flagsnow shows recent flag evaluations for each SDK key in the dashboard
  and Vercel CLI. Check a key’s usage before revoking it to...'
categories:
- 未分类
tags: []
draft: false
translated_at: '2026-12-18T07:57:14.190330'
---

[翻译失败，原文如下]

Vercel Flagsnow shows recent flag evaluations for each SDK key in the dashboard and Vercel CLI. Check a key’s usage before revoking it to avoid disrupting applications that still rely on it.

With Vercel CLI69.2.0or later, run this from a linked project directory, replacing<hash-key>with the fullhashKeyfromvercel flags sdk-keys list --json:

```
vercel flags sdk-keys inspect <hash-key> --since 30d
```

Inspect an SDK key and its flag evaluations over the last 30 days.

vercel flags sdk-keys revokealso checks for evaluations in the last three days and warns if it finds usage.

![Flag evaluations for a production SDK key over the last three days.](/images/posts/f384929e671a.jpg)

![Flag evaluations for a production SDK key over the last three days.](/images/posts/17842f6a7d7f.jpg)

Evaluation reporting requires@vercel/flags-core1.6.0or later, including when used through the Flags SDK adapter. Older clients don’t report evaluations, so an empty result does not guarantee a key is unused.

Open your project’sSDK keys page, or learn more in theSDK keys documentation.

---

> 本文由AI自动翻译，原文链接：[Vercel Flags now shows SDK key usage](https://vercel.com/changelog/vercel-flags-now-shows-sdk-key-usage)
> 
> 翻译时间：2026-12-18 07:57
