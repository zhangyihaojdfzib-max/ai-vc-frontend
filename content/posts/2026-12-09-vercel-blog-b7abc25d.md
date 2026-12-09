---
title: Create custom monitors for Speed Insights and Web Analytics - Vercel
title_original: Create custom monitors for Speed Insights and Web Analytics - Vercel
date: '2026-12-09'
source: Vercel Blog
source_url: https://vercel.com/changelog/create-custom-monitors-for-speed-insights-and-web-analytics
author: ''
summary: '[翻译失败，原文如下]


  Custom monitors forSpeed InsightsandWeb Analyticsare now available to Pro and Enterprise
  teams without anObservability Plussubscription, ...'
categories:
- 未分类
tags: []
draft: false
translated_at: '2026-12-09T14:32:17.587610'
---

[翻译失败，原文如下]

Custom monitors forSpeed InsightsandWeb Analyticsare now available to Pro and Enterprise teams without anObservability Plussubscription, which these metrics previously required.

A custom monitor evaluates a metric and notifies you when it crosses a threshold or moves anomalously, such as LCP p75 rising above your target or page views dropping below their recent baseline.

![The New Monitor metric picker with Web Analytics Page Views, Web Analytics Custom Events, and Speed Insights.](/images/posts/b080b5d76651.jpg)

![The New Monitor metric picker with Web Analytics Page Views, Web Analytics Custom Events, and Speed Insights.](/images/posts/510a47444921.jpg)

![The New Monitor metric picker with Web Analytics Page Views, Web Analytics Custom Events, and Speed Insights.](/images/posts/8393310a55fb.jpg)

![The New Monitor metric picker with Web Analytics Page Views, Web Analytics Custom Events, and Speed Insights.](/images/posts/9f6c127bbd2a.jpg)

## Copy link to headingGet started

In the dashboard, navigate toSettings > Alerts, clickAdd Monitor, chooseCustom, and select a Speed Insights or Web Analytics metric for your project.

To create a monitor from the Vercel CLI, first define the monitor in a JSON file. This example alerts when LCP p75 rises above 2.5 seconds:

```
{  "type": "custom",  "name": "LCP p75 above 2.5s",  "severity": "high",  "evaluation": {    "window": "5m",    "query": {      "metrics": {        "lcp": {          "metric": "vercel.speed_insights.lcp_ms",          "aggregation": "p75"        }      },      "outputs": ["lcp"]    }  },  "trigger": {    "type": "threshold",    "output": "lcp",    "operator": "gt",    "threshold": 2500  }}
```

Then add the monitor withvercel monitors add:

```
vercel monitors add --project my-app --body ./monitor.json
```

Speed Insights monitors require the Speed Insights Plus package to be enabled on the project. Web Analytics monitors require Web Analytics to be enabled. A newly enabled product may need time to gather enough data to cover the alert window before a monitor can evaluate.

Custom monitors for other metrics still require Observability Plus. Existing custom-monitor charges continue to apply, billed at $0.0035 per GB of data scanned.

Read how tocreate a custom monitorto get started.

---

> 本文由AI自动翻译，原文链接：[Create custom monitors for Speed Insights and Web Analytics - Vercel](https://vercel.com/changelog/create-custom-monitors-for-speed-insights-and-web-analytics)
> 
> 翻译时间：2026-12-09 14:32
