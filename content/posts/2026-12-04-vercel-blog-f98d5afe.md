---
title: Vercel Connect adds Jira webhook events
title_original: Vercel Connect adds Jira webhook events
date: '2026-12-04'
source: Vercel Blog
source_url: https://vercel.com/changelog/vercel-connect-adds-jira-webhook-events
author: ''
summary: '[翻译失败，原文如下]


  Vercel Connectnow supports webhook triggers forJira. Connect registers the webhook
  with Jira Cloud, verifies each event, and forwards it ...'
categories:
- 未分类
tags: []
draft: false
translated_at: '2026-12-13T15:19:04.957572'
---

[翻译失败，原文如下]

Vercel Connectnow supports webhook triggers forJira. Connect registers the webhook with Jira Cloud, verifies each event, and forwards it to your project.

Triggers cover all 20 Jira dynamic webhook events across issues, comments, sprints, and project versions. Normally, webhooks stay active in Jira for only 30 days, but Connect uses your token to renew them automatically.

To enable triggers from the CLI, pass your Jira site ID, JQL filter, and events in a file with--trigger-input, then attach a project to receive them. Runvercel connect create jira --help --jsonto see the fields the file expects.

```
1vercel connect create jira --name acme-jira2vercel connect update jira/acme-jira --triggers --trigger-input @triggers.json3vercel connect attach jira/acme-jira --triggers --trigger-path /api/jira-events
```

Create a Jira connector and authorize it, then enable triggers and attach a project.

Read theConnect triggers documentationand the Vercel ConnectCLI referenceto get started.

## Contributors

Hedi Zandi

---

> 本文由AI自动翻译，原文链接：[Vercel Connect adds Jira webhook events](https://vercel.com/changelog/vercel-connect-adds-jira-webhook-events)
> 
> 翻译时间：2026-12-13 15:19
