---
title: Vercel CI tasks can now access AWS, Google Cloud, and Azure with OIDC
title_original: Vercel CI tasks can now access AWS, Google Cloud, and Azure with OIDC
date: '2026-12-21'
source: Vercel Blog
source_url: https://vercel.com/changelog/vercel-ci-tasks-can-now-access-aws-google-cloud-and-azure-with-oidc
author: ''
summary: '[翻译失败，原文如下]


  Vercel CItasks can now access AWS, Google Cloud, and Azure with short-livedOIDCtokens,
  so you no longer have to store cloud access keys a...'
categories:
- 未分类
tags: []
draft: false
translated_at: '2026-12-22T08:18:37.426340'
---

[翻译失败，原文如下]

Vercel CItasks can now access AWS, Google Cloud, and Azure with short-livedOIDCtokens, so you no longer have to store cloud access keys as CI secrets.

Tag a task withci:oidc:aws,ci:oidc:gcp, orci:oidc:azure. Before the task runs, Vercel CI exchanges its token for that cloud and writes credentials where the cloud's SDKs and CLIs already look: an AWS profile, Google Application Default Credentials, or an Azure federated token file.

```
12{3  "extends": ["//"],4  "tasks": {5    "upload": { "tags": ["ci", "ci:oidc:aws"] }6  }7}
```

Each token lasts one hour and identifies your team, repository, branch, and task, so your cloud's trust settings decide which runs get access. For other services that accept OIDC, such as HashiCorp Vault or a package registry, tag the taskci:oidc:tokenand exchangeVERCEL_OIDC_TOKENfor the audience you need.

Read thedocumentationto connect your cloud provider.

---

> 本文由AI自动翻译，原文链接：[Vercel CI tasks can now access AWS, Google Cloud, and Azure with OIDC](https://vercel.com/changelog/vercel-ci-tasks-can-now-access-aws-google-cloud-and-azure-with-oidc)
> 
> 翻译时间：2026-12-22 08:18
