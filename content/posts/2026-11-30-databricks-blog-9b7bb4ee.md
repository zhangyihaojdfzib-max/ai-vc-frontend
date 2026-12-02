---
title: 'Retention, context, trust: turning observability data into business impact'
title_original: 'Retention, context, trust: turning observability data into business
  impact'
date: '2026-11-30'
source: Databricks Blog
source_url: https://www.databricks.com/blog/retention-context-trust-turning-observability-data-business-impact
author: ''
summary: '[翻译失败，原文如下]


  - What it is:A blueprint for pairing your observability platform with Databricks,
  streaming observability data to Zerobus Ingest for long...'
categories:
- 未分类
tags: []
draft: false
translated_at: '2026-12-02T23:41:24.855156'
---

[翻译失败，原文如下]

- What it is:A blueprint for pairing your observability platform with Databricks, streaming observability data to Zerobus Ingest for long-term retention.
- The challenge:Observability data and business data live apart; teams delete history after 7–30 days and can't tie incidents to customers or revenue.
- Results:Years of history at lakehouse cost, incidents tied to revenue and customers, data health tracked with system health and Genie One for the business.

It's 2:00 AM and your checkout service is giving errors. Your observability tool flags the incident in seconds. That's its job, and it does it well. But it can't tell you whether this has happened before, which customers were impacted or how much revenue is at risk. That historical information was deleted to save on storage, and the business data lives on another platform. Observability data and business data live in different places, to serve different needs. That one fact creates three gaps, and each one comes with a question most teams can't answer.

## Three questions, three gaps

### 1. The retention gap: Do you keep enough history to spot the trend?

Keeping every log in premium, indexed storage is expensive, so most teams keep 7 to 30 days and delete the rest. When a slow-burning issue surfaces or a model starts to drift, the history needed to diagnose it is gone.

### 2. The context gap: When an incident hits, can you say which orders, revenue and customers it touched?

"Latency spiked" is an operational fact. "Latency spiked for our top 50 customers during checkout, and here is the revenue at risk" is a business decision. Getting from one to the other usually means exports, copies and manual work to correlate the data.

### 3. The trust gap: When a pipeline breaks or a table goes stale, are your teams able to find and address it before it reaches the business?

Pipelines can stay green while a table quietly goes stale or a schema change corrupts a column. Often the business finds out first, from a wrong number in a dashboard or an AI answer that doesn't add up.

All three gaps cut across every layer of observability: systems, data, AI and LLMs, and now agents.

![Matrix of retention, context and trust gaps across agent, AI and LLM, data and system observability layers, showing how Databricks closes each gap.](/images/posts/05875bbd297c.png)

## Why now: AI is multiplying telemetry

- Telemetry is outgrowing its storage model.One agent request can expand into dozens of tool calls, model calls and data reads, each leaving a trace. Keeping it all in hot storage is too expensive, so retention shrinks as volume explodes.— According to theGrafana Labs Observability Survey, 65% of respondents identify cost as their primary tool selection criterion, while nearly 90% expect observability spend to climb or remain constant.
- AI is moving from pilot to production.Customers need enterprise-grade monitoring to ship AI workloads. Gartner reports that enterprise spending on AI models and platforms is expected toreach $64 billionin 2026, up 63.4%, yetonly 22%of organizations have successfully scaled AI across business units, with51% of CIOsexpecting AI to increase the total cost of ownership (TCO) of technology.
- Agents are both the observer and the observed.AI SRE (Site Reliability Engineering) agents now investigate incidents on their own, and every agent an enterprise deploys must be observed too. Fed observability context through protocols like MCP (Model Context Protocol), both need history, business context and trusted data for decision-making.

## How to keep long-term observability data without premium log storage

Enterprises are multi-platform by default. SRE, platform, security and data and AI teams often each pick their own observability tool, across business units and clouds, and many of those tools already monitor Databricks. None of them need to be replaced. They need to be complemented:

- Hot data stays where it shines.The last 7 to 30 days stay in the observability platform, powering real-time alerting, dashboards and incident response.
- History moves to an open lakehouse.Long-term telemetry lands in open formats like Delta Lake and Apache Iceberg™ , governed in Unity Catalog and priced for petabytes, so teams can analyze trends, track SLOs (service level objectives) and forecast over months or years.→ Closes the retention gap.
- Telemetry meets business data.Next to orders, revenue and customer data, an incident becomes a business impact: which customers were hit, how much revenue is at risk and where to act first.→ Closes the context gap.
- Data health is watched like system health.Data observability monitors freshness, volume, schema and quality across Databricks tables, so data and AI teams catch stale or broken data before it reaches dashboards, models or AI answers.→ Closes the trust gap.

Enterprises don’t need another Application Performance Monitoring (APM) tool. They need their existing telemetry connected to the business. Databricks does not replace observability tools—we serve as the unified, open data layer beneath them. By streaming high-volume signals into open formats governed by Unity Catalog, our partners deliver detection in their familiar consoles while Databricks provides multi-year retention, cost efficiency and business joins that turn operational data into business intelligence.

Partners own the operational pane. Databricks contextualizes business impact over time.

## Closing the retention and context gaps: two integrations, two personas

- Zerobus Ingestis a fully managed, serverless service that streams data directly into Unity Catalog, with no message bus in between. Two integrations build on it:Dual shipping to Zerobus Ingest.The partner’s pipeline sends selected logs and signals to Zerobus Ingest alongside its own platform, so they land in governed Unity Catalog tables, ready to join with business data.Query federationlets engineers query telemetry stored in Databricks from the partner's own UI, with no tool switching, no re-ingestion and no premium storage bill for years of history.

- Dual shipping to Zerobus Ingest.The partner’s pipeline sends selected logs and signals to Zerobus Ingest alongside its own platform, so they land in governed Unity Catalog tables, ready to join with business data.
- Query federationlets engineers query telemetry stored in Databricks from the partner's own UI, with no tool switching, no re-ingestion and no premium storage bill for years of history.

The same signals serve two personas:

- Ops (SRE and platform teams)keep the partner tool for detection and triage, and use Databricks for long-term retention, trend analysis and forecasting.
- Business (data and analytics teams)join telemetry with orders, revenue and customers to see which customers and dollars an incident touched.

Partners delivering these integrations:

- Datadog:Observability Pipelines dual ships telemetry to Databricks through Zerobus, and Federated Logs lets SREs query that telemetry from the Datadog Log Explorer. NamedDatabricks Partner of the Year for Observabilityat Data + AI Summit 2026.Demo:datadog-databricks-blog-video.mp4
- Tsuga: Tsuga's AI-native, bring-your-own-cloud observability platform supports both dual shipping to Zerobus Ingest and query federation with Databricks. Databricks Ventures participated in Tsuga's 2026 Series A.Demo:Tsuga and Databricks.mp4

Many observability tools already monitor Databricks workloads. Zerobus Ingest dual shipping and query federation go a step further — telemetry doesn't just describe Databricks, it lands in Databricks, next to the business data that gives it meaning. We are working with more partners to bring these integrations to the tools your teams already use.

![Four-step flow: partner telemetry dual ships through Zerobus Ingest into Unity Catalog tables joined with business data, then is queried from the partner UI.](/images/posts/142bc948b739.png)

## Closing the trust gap: data observability

[翻译失败，原文如下]

Data observability partners monitor the health of the data in Databricks itself, so your data and AI team, not the business, is first to know when a pipeline breaks or a table goes stale. That keeps every dashboard, model andGenie Oneanswer built on data you can trust.

- Anomalo’sAI-powered monitoring learns how Databricks tables normally behave and flags what changed and why, without anyone writing rules. The resulting trust signals are surfaced in Unity Catalog and to Genie One via Anomalo’s MCP server, so both users and AI agents can confidently take action.
- Datadogbrings data observability into the same platform SREs already use, putting data health and system health side by side.
- Monte Carloconnects to Databricks through Unity Catalog to monitor freshness, volume, schema changes and quality across Delta tables and Databricks jobs. Its end-to-end lineage traces an issue to its source and shows which dashboards, models and AI agents it affects.

## Genie One: insights for every business user

With history, business context and trusted data in one place, Genie One lets business users ask questions in plain English, with no SQL and no ticket to the data and AI team:

- How did checkout errors over the last 12 months affect revenue, by region and segment?
- Which of our top 100 customers had the most incidents last quarter, and did their spend change afterward?
- Are payment failures trending up this peak season compared with last year?
- Which releases were followed by error spikes and dips in conversion?

No 30-day retention window or SRE dashboard can answer these. Genie One turns observability data into trends that product, finance and customer success teams can act on.

## Example: measuring revenue at risk from a checkout incident

We followed one incident through a synthetic retail dataset (a fictional bakery chain):

![Example incident: a checkout failure flagged by the observability platform lands in Databricks, joins with orders and customers and shows $33.5K revenue at risk.](/images/posts/902fcfde734a.png)

## What to do next

- Keep hot data where it is, and move the history.Recent data stays in your observability platform. Older data goes to Databricks instead of being deleted.
- Join telemetry with the business.The most valuable answers sit where operations meet customers, revenue and product.
- Put Genie One in front of the business.Let product, finance and customer success teams explore historical telemetry in plain English.
- Watch your data, not just your systems.Add data observability so your data and AI team catches problems first.
- Start with what you have.If your observability platform already supports Zerobus Ingest or query federation, start with one high-value signal, such as checkout logs. Your Databricks account team can help. If it doesn’t, you can point an existing OpenTelemetry Collector at theZerobus Ingest OpenTelemetry Protocol (OTLP) endpoint.

## The bottom line

Observability data is business data. Keep the history, connect it to orders, revenue and customers and make sure the data underneath can be trusted, while your teams keep the observability platforms they already use. Partners run operations. Databricks shows what it means for the business.

Want to learn more or explore a partnership? Reach out to your Databricks account team or visit ourPartner Directory.

### Does Databricks replace my observability tool?

No. Tools like Datadog and Tsuga continue to handle real-time detection, dashboards and incident response for the most recent 7 to 30 days of data. Databricks sits beneath them as an open data layer for long-term retention, trend analysis and joins with business data such as orders and customers.

### How do I keep long-term observability data without paying for premium log storage?

Premium, indexed storage is expensive and most teams retain only 7 to 30 days and delete the rest. AI agents make this worse: a single request can generate dozens of tool, model and data calls, each leaving a trace. Moving older telemetry to Delta Lake or Apache Iceberg tables in Databricks keeps years of history at storage economics built for petabytes.

### How do observability platforms integrate with Databricks?

Through two integrations: Zerobus dual shipping and query federation. Zerobus dual shipping streams selected logs and signals from the partner platform into tables governed by Unity Catalog, where they can be joined with business data. Query federation lets engineers query that history from their observability tool's own interface, with no re-ingestion and no premium storage cost — Datadog's Federated Logs, for example, surfaces it in the Log Explorer. Datadog and Tsuga support both today, and multiple other observability platforms are building Zerobus dual shipping.

### Can business users explore observability data without writing SQL?

Yes. When telemetry history sits next to business data in Databricks, Genie One lets product, finance and customer success teams ask questions in plain English, with no SQL and no ticket to the data and AI team. For example, a finance lead can ask how checkout errors over the last 12 months affected revenue by region. A customer success manager can ask which top accounts had the most incidents last quarter. A 30-day retention window in an observability tool can't answer questions like these.

### What's the difference between observability and data observability?

Observability monitors the health of your systems and applications, while data observability monitors the health of the data itself. Observability tools such as Datadog track logs, metrics and traces so site reliability engineering (SRE) and platform teams can detect and fix incidents in real time. Data observability tools such as Anomalo and Monte Carlo track the freshness, volume, schema and quality of tables in Databricks, so data and AI teams catch stale or broken data before it reaches dashboards, models or AI answers. The two work best together. A pipeline can look healthy to your observability tool while the table it feeds quietly goes stale.

Partners

---

> 本文由AI自动翻译，原文链接：[Retention, context, trust: turning observability data into business impact](https://www.databricks.com/blog/retention-context-trust-turning-observability-data-business-impact)
> 
> 翻译时间：2026-12-02 23:41
