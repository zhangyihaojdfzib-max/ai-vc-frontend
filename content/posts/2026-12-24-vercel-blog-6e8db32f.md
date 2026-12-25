---
title: Monitor delivery health for Vercel Drains
title_original: Monitor delivery health for Vercel Drains
date: '2026-12-24'
source: Vercel Blog
source_url: https://vercel.com/changelog/monitor-delivery-health-for-vercel-drains
author: ''
summary: '[翻译失败，原文如下]


  Drains settingsnow show a live status for each drain based on its deliveries in
  the last 24 hours.


  ![The Drains list table showing OpenT...'
categories:
- 未分类
tags: []
draft: false
translated_at: '2026-12-25T08:25:32.586141'
---

[翻译失败，原文如下]

Drains settingsnow show a live status for each drain based on its deliveries in the last 24 hours.

![The Drains list table showing OpenTelemetry traces as Degraded at 98.7% delivered, and Web app logs and Blog logs as Healthy at 100% delivered](/images/posts/fa2ac9a9494c.jpg)

![The Drains list table showing OpenTelemetry traces as Degraded at 98.7% delivered, and Web app logs and Blog logs as Healthy at 100% delivered](/images/posts/f0b640c51311.jpg)

![The Drains list table showing OpenTelemetry traces as Degraded at 98.7% delivered, and Web app logs and Blog logs as Healthy at 100% delivered](/images/posts/e2b6acfd22d7.jpg)

![The Drains list table showing OpenTelemetry traces as Degraded at 98.7% delivered, and Web app logs and Blog logs as Healthy at 100% delivered](/images/posts/6f7f58890864.jpg)

In the dashboard, each drain now has its own details page, with the drain’s configuration, its recent changes, and charts showing delivery volume and failure rate for up to the last 7 days.

![The Deliveries section of a drain's page, with charts for Delivery Attempts, Failed Attempts grouped by status, Success Rate, and Delivery Duration, and a time range selector set to 24h](/images/posts/5ae03acc737f.jpg)

![The Deliveries section of a drain's page, with charts for Delivery Attempts, Failed Attempts grouped by status, Success Rate, and Delivery Duration, and a time range selector set to 24h](/images/posts/76ed0ec43221.jpg)

![The Deliveries section of a drain's page, with charts for Delivery Attempts, Failed Attempts grouped by status, Success Rate, and Delivery Duration, and a time range selector set to 24h](/images/posts/d3ef013405b1.jpg)

![The Deliveries section of a drain's page, with charts for Delivery Attempts, Failed Attempts grouped by status, Success Rate, and Delivery Duration, and a time range selector set to 24h](/images/posts/241f03f0cad4.jpg)

Drain statuses are also available via CLI withvercel drains list. You or your agent can see and analyze deliveries across all your drains by querying the same data as the dashboard charts withvercel metricsandvercel.drain_delivery:

```
12vercel metrics vercel.drain_delivery.count --all --since 24h3
45vercel metrics vercel.drain_delivery.count --all -q "NOT deliveryStatus:success" --group-by deliveryStatusCode --since 24h6
78vercel metrics vercel.drain_delivery.finished.count --all --group-by deliveryOutcome --since 24h9
1011vercel metrics vercel.drain_delivery.duration_ms --all --aggregation p95 --since 24h
```

Drain status and delivery data is available to all Pro and Enterprise teams. Observability Plus is not required.

Learn more in theDrains documentation.

---

> 本文由AI自动翻译，原文链接：[Monitor delivery health for Vercel Drains](https://vercel.com/changelog/monitor-delivery-health-for-vercel-drains)
> 
> 翻译时间：2026-12-25 08:25
