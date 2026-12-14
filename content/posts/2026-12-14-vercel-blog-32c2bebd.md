---
title: Vercel Agent can now clean up Vercel Flags
title_original: Vercel Agent can now clean up Vercel Flags
date: '2026-12-14'
source: Vercel Blog
source_url: https://vercel.com/changelog/vercel-agent-can-now-clean-up-vercel-flags
author: ''
summary: '[翻译失败，原文如下]


  Vercel Agentcan now clean up rolled-out flags by opening a pull request that removes
  the flag from your code.


  Runvercel flags staleto li...'
categories:
- 未分类
tags: []
draft: false
translated_at: '2026-12-14T16:41:27.554925'
---

[翻译失败，原文如下]

Vercel Agentcan now clean up rolled-out flags by opening a pull request that removes the flag from your code.

Runvercel flags staleto list stale flags with a reason for each. Then runvercel flags cleanupto check whether a flag is ready to remove, and add--vercel-agentto have Vercel Agent open the pull request for you to review and merge.

```
1vercel flags stale --has-no-cleanup2vercel flags cleanup my-feature --vercel-agent --wait
```

Find stale flags, then have Vercel Agent remove one.

You can also start a cleanup from the flag page in the dashboard once a flag has served a single value in production for 3 days.

![The dashboard shows the checks a flag has to pass before you start Vercel Agent.](/images/posts/33d3629c333d.jpg)

![The dashboard shows the checks a flag has to pass before you start Vercel Agent.](/images/posts/b6493942ba5c.jpg)

Vercel Agent never merges the pull request, deploys, or changes the flag in Vercel. When it can't remove a flag safely, it reports why.

Flags Cleanup Automation is in public beta on Pro and Enterprise plans and requires a connected GitHub repository and Vercel Agent. Cleanup runs are billed asVercel Agent usage at standard rates, with no free allowance.

Read theFlag Lifecycle and Cleanup documentationto get started.

---

> 本文由AI自动翻译，原文链接：[Vercel Agent can now clean up Vercel Flags](https://vercel.com/changelog/vercel-agent-can-now-clean-up-vercel-flags)
> 
> 翻译时间：2026-12-14 16:41
