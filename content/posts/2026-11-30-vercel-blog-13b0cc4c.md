---
title: Agents can now investigate and manage Vercel Firewall from the CLI
title_original: Agents can now investigate and manage Vercel Firewall from the CLI
date: '2026-11-30'
source: Vercel Blog
source_url: https://vercel.com/changelog/agents-can-now-investigate-and-manage-vercel-firewall-from-the-cli
author: ''
summary: '[翻译失败，原文如下]


  The Vercel CLI now lets agents inspect Firewall configuration and traffic, review
  alerts and bot activity, and configure managed rulesets...'
categories:
- 未分类
tags: []
draft: false
translated_at: '2026-12-01T18:24:35.603732'
---

[翻译失败，原文如下]

The Vercel CLI now lets agents inspect Firewall configuration and traffic, review alerts and bot activity, and configure managed rulesets.

### Copy link to headingInvestigate traffic

From a project directory linked withvercel link, run:

```
vercel firewall statusvercel firewall traffic listvercel firewall alerts listvercel firewall bot-management
```

Inspect Firewall configuration and recent activity.

Each command supports--jsonfor structured output.

Why did denied requests spike on my project in the last hour?

### Copy link to headingConfigure managed rulesets

vercel firewall managed-rulesetslets agents turn the OWASP Core Ruleset, Bot Protection, and AI Bots on or off, and change actions for individual rule groups.On Pro, the OWASP Core Ruleset requires aPriority project.

Turn on AI Bots for this project in log mode so I can review what it would block.

Changes are staged as drafts. Review them withvercel firewall diff;vercel firewall publishmakes them live only after you approve them.

### Copy link to headingGet started

Update to the latest Vercel CLI and install theVercel Firewall skillfor your coding agent:

```
vercel upgradenpx skills add vercel/vercel-plugin --skill vercel-firewall
```

Update the CLI and install the Vercel Firewall skill.

Learn more in theVercel Firewall CLI reference.

---

> 本文由AI自动翻译，原文链接：[Agents can now investigate and manage Vercel Firewall from the CLI](https://vercel.com/changelog/agents-can-now-investigate-and-manage-vercel-firewall-from-the-cli)
> 
> 翻译时间：2026-12-01 18:24
