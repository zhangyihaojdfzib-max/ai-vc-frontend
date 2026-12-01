---
title: Stream a Vercel Sandbox desktop to your browser
title_original: Stream a Vercel Sandbox desktop to your browser
date: '2026-11-30'
source: Vercel Blog
source_url: https://vercel.com/changelog/stream-a-vercel-sandbox-desktop-to-your-browser
author: ''
summary: '[翻译失败，原文如下]


  You can now stream the desktop of a Vercel Sandbox to your browser withscreen-relay,
  an open-source tool from Vercel Labs. Anything displ...'
categories:
- 未分类
tags: []
draft: false
translated_at: '2026-12-01T18:24:37.029403'
---

[翻译失败，原文如下]

You can now stream the desktop of a Vercel Sandbox to your browser withscreen-relay, an open-source tool from Vercel Labs. Anything displayed on the desktop streams live, like a browser, Blender, a game, or a terminal. You can control it in your browser, or watch your agent control the same desktop with the screen-relay CLI.

To try it from your terminal, install and sign in toSandbox CLI4.12.0 or later.

```
1sandbox create --name desktop --timeout 30m -p 8080 \2  --image vercel-labs/screen-relay/sandbox-desktop:0.1.33sandbox exec desktop -- screen-relay up -d --public $(sandbox domain desktop 8080)
```

Start a Sandbox desktop and get its viewer link.

The prebuilt image includes screen-relay and a desktop, so you can start streaming in seconds. The last command prints a viewer link with an access token. Open the full link in your browser. Anyone with it can view and control the desktop, so keep it private.

Only one viewer or agent can control input at a time. To let your agent take over while you watch, selectRelease controlin the viewer.

Learn more in thescreen-relay for Vercel Sandbox documentation.

## Contributors

Amelia Charles

---

> 本文由AI自动翻译，原文链接：[Stream a Vercel Sandbox desktop to your browser](https://vercel.com/changelog/stream-a-vercel-sandbox-desktop-to-your-browser)
> 
> 翻译时间：2026-12-01 18:24
