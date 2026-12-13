---
title: Vercel Sandbox now supports Arm®
title_original: Vercel Sandbox now supports Arm®
date: '2026-12-04'
source: Vercel Blog
source_url: https://vercel.com/changelog/vercel-sandbox-now-supports-arm
author: ''
summary: '[翻译失败，原文如下]


  Vercel Sandboxnow supportsarm64in public beta in theiad1region. You can uselinux/arm64container
  images without cross-building foramd64, o...'
categories:
- 未分类
tags: []
draft: false
translated_at: '2026-12-13T15:19:04.986508'
---

[翻译失败，原文如下]

Vercel Sandboxnow supportsarm64in public beta in theiad1region. You can uselinux/arm64container images without cross-building foramd64, or run Arm-based binaries directly.

Passarchitecture: "arm64"when creating a sandbox. The default staysamd64for compatibility.

```
1import { Sandbox } from "@vercel/sandbox";2
3const sandbox = await Sandbox.create({ architecture: "arm64" });4console.log(sandbox.architecture); 
```

Create an arm64 sandbox.

Theuniversal,node,python, andubuntuVercel Managed Imagesnow includearm64builds. To use your own image, build it forlinux/arm64and push it toVercel Container Registry.

```
1vercel vcr build docker . my-app:latest --platform linux/arm64 --push
```

Build and push an arm64 image to Vercel Container Registry.

Update yourSandbox SDKorCLIto the latest version.

```
1pnpm add @vercel/sandbox@5.2.0
```

Upgrade the JavaScript SDK.

Read thearchitecture documentationto create your firstarm64sandbox.

## Contributors

Andy Waller,Luke Phillips-Sheard,Elisabeth Rülke,Wilson Wang,Pranav Kanchi

---

> 本文由AI自动翻译，原文链接：[Vercel Sandbox now supports Arm®](https://vercel.com/changelog/vercel-sandbox-now-supports-arm)
> 
> 翻译时间：2026-12-13 15:19
