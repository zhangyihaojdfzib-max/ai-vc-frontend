---
title: Timelines and audit logs for Vercel Alerts
title_original: Timelines and audit logs for Vercel Alerts
date: '2026-12-18'
source: Vercel Blog
source_url: https://vercel.com/changelog/timelines-and-audit-logs-for-vercel-alerts
author: ''
summary: '[翻译失败，原文如下]


  You can now follow an issue from start to resolution inVercel Alerts.


  Each alert has a timeline, so you can see when an issue started, h...'
categories:
- 未分类
tags: []
draft: false
translated_at: '2026-12-20T07:28:17.294487'
---

[翻译失败，原文如下]

You can now follow an issue from start to resolution inVercel Alerts.

Each alert has a timeline, so you can see when an issue started, how long it took us to detect it, and when we published the alert. If Vercel Agent investigated the issue, you can also see when it finished.

![CDN requests chart and alert timeline, with Alert Published expanded to show email and Slack destinations.](/images/posts/eafd5aa43028.jpg)

![CDN requests chart and alert timeline, with Alert Published expanded to show email and Slack destinations.](/images/posts/e196e8cfad43.jpg)

![CDN requests chart and alert timeline, with Alert Published expanded to show email and Slack destinations.](/images/posts/9f9ca9d2d932.jpg)

![CDN requests chart and alert timeline, with Alert Published expanded to show email and Slack destinations.](/images/posts/c513260e9e5c.jpg)

ExpandAlert PublishedorCritical Alert Publishedto see your monitor’s current notification destinations. On Enterprise, Audit Logs now record which destinations we targeted when we published the alert.

For example, if you’ve changed Slack channels since an incident, the timeline shows the channel you use today, while the audit log shows the one we targeted at the time. Neither confirms delivery.

Instead of filtering your team’s entire audit log, you can now export a CSV for a single alert group. The CSV includes events from the past 90 days, such as when an investigation finished or an alert was resolved.

Enterprise team members with access to the alert and audit log permissions can export the CSV using the download icon in the timeline or theVercel CLI.

```
vercel alerts inspect ag_abc123
vercel alerts audit-log export ag_abc123 \  --scope my-team --output ./audit-log.csv
```

Inspect an alert group and export its audit log with the Vercel CLI.

Learn more aboutAudit Logs.

---

> 本文由AI自动翻译，原文链接：[Timelines and audit logs for Vercel Alerts](https://vercel.com/changelog/timelines-and-audit-logs-for-vercel-alerts)
> 
> 翻译时间：2026-12-20 07:28
