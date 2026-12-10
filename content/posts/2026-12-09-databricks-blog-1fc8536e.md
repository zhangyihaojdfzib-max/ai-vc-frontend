---
title: 'Rows and columns, one lake: choosing between Lakebase Postgres and Lakehouse'
title_original: 'Rows and columns, one lake: choosing between Lakebase Postgres and
  Lakehouse'
date: '2026-12-09'
source: Databricks Blog
source_url: https://www.databricks.com/blog/rows-and-columns-one-lake-choosing-between-lakebase-postgres-and-lakehouse
author: ''
summary: '[翻译失败，原文如下]


  - Every business has applications that transact and teams that analyze. Databricks
  gives you an engine for each, on one governed copy of ...'
categories:
- 未分类
tags: []
draft: false
translated_at: '2026-12-10T16:13:52.692107'
---

[翻译失败，原文如下]

- Every business has applications that transact and teams that analyze. Databricks gives you an engine for each, on one governed copy of data.
- Writes and low-latency point lookups? Lakebase Postgres. Scans, joins and aggregations across large volumes of data? Lakehouse, with modes for both batch and real-time analytics.
- Our vision for Lake Transactional/Analytical Processing (LTAP) architecture puts both engines on the same data. You get analytics on transactional data without CDC pipelines or duplicate copies.

Picture a typical e-commerce company. The product catalog and order system run on a managed relational database. A separate real-time engine powers the ops dashboard that shows order volume, cart abandonment, and delivery SLAs. And a cloud data warehouse handles the weekly revenue reports, marketing attribution models, and inventory forecasting.

![Teams use three systems today for operations, analytics, and real-time, which leads to significant challenges](/images/posts/a8969925a4fe.png)

That's three systems, three copies of the same data, and three security models. A CDC pipeline replicates orders from the operational database into the warehouse every few minutes. A second pipeline feeds the fraud detection system. When that second pipeline fails at 2 a.m. (and it will), the fraud models keep scoring against stale data, fraudulent orders slip through, the finance team's numbers don't match the product team's, and an engineer spends the morning debugging a schema drift nobody noticed.

The problem here isn't the number of engines; they're genuinely needed for different workloads. The problem is that each engine has its own copy of the data, its own governance model, and a brittle pipeline stitching them together.

It doesn't have to be this way. But before we get to the solution, it helps to understand why these systems ended up separate in the first place.

## A quick primer: OLTP vs. OLAP

These two acronyms describe fundamentally different workload shapes.

OLTP (Online Transaction Processing)runs the business: insert an order, decrement inventory, look up a shipping address. Fast, one row at a time, optimized by row-based storage that keeps all columns of a record together on disk.

OLAP (Online Analytical Processing)analyzes it: total revenue by region last quarter, scanning millions of rows across a few columns, optimized by columnar storage that skips what it doesn't need.

These workloads need fundamentally different storage layouts, and that's fine. A database optimized for fast single-row writes is terrible at scanning millions of rows for a report, and vice versa.

The problem is in how we copy data between these two systems: to analyze operational data, you have to copy it. CDC pipelines, sync jobs, streaming layers — each copy brings its own governance model, its own staleness window, its own failure modes. The result: data inconsistencies, governance gaps, and a growing tax on every new workload.

## Unifying operations and analytics

Databricks solves this, not by collapsing everything into one engine, but by eliminating the copies.

We built two purpose-built engines:Lakebase Postgres, a fully managed, serverless Postgres database for transactions, andLakehouse, the leading data lakehouse for batch and real-time analytics.

### Lakebase: the transactional engine

Because Lakebase is fully managed Postgres, it handles transactional reads and writes at single-digit-millisecond latency. Use it when your application writes and reads individual rows:

- App backends and systems of record: inserting orders, updating inventory, looking up customer records by ID
- AI agent state: storing conversation history, retrieving context, writing resolution summaries
- Feature serving: writing precomputed features and looking them up by key at inference time
- Session and config management: user preferences, API keys, tenant configuration

### Lakehouse: the analytics engine

Lakehouse is the serverless data lakehouse: full ANSI SQL on Delta and Iceberg, powered by Photon. For analytical workloads that need sub-second response times or thousands of concurrent users, deploy aLakehouse//RTwarehouse — a mode of Lakehouse purpose-built for real-time reads.

Use it when your workload scans and aggregates many rows:

- Enterprise BI and reporting: revenue reports joining billions of rows across years of data
- ETL and data modeling: merging millions of new events, deduplicating, rebuilding aggregates
- Customer-facing embedded dashboards: thousands of concurrent users, each seeing their own metrics in milliseconds (Lakehouse//RT)
- Operational monitoring and log search: live dashboards refreshing every second across billions of events (Lakehouse//RT)

### When should I use Lakehouse//RT vs. Lakebase?

Lakebase

Lakehouse

What it is

Fully managed, serverless Postgres built into Databricks

Serverless data lakehouse — full ANSI SQL on Delta and Iceberg

Built for

Transactional reads and writes at single-digit-millisecond latency

Analytical queries, ETL, and data modeling — from seconds-level latency to milliseconds with Lakehouse//RT

Use cases

App backends, AI agent state, feature serving, session/config management

Enterprise BI, ad hoc exploration, ETL/data modeling, ML feature engineering

Real-time dashboards, operational monitoring, log/trace search

Use when

Your application writes and reads individual rows by primary key

Your workload scans and aggregates many rows

![Lakehouse, for real time and batch analytics, and Lakebase, for transactions, work off the same governed data](/images/posts/1807ab1a1dbd.png)

Both Lakebase and Lakehouse share the same governed copy of data in Unity Catalog. What makes this possible is the architecture behind Lakebase, which decouples compute from storage and puts storage on the lake. Because of the efficiency of this approach, transactions can be transcoded as they happen, written directly into Parquet’s columnar layout, readable by open table formats like Delta and Apache Iceberg. ThisLake Transactional/Analytical Processing (LTAP)architecture removes the need for sync jobs, CDC pipelines, and multiple copies of data. For the deep dive on how this works, readFrom monolith to Lakebase to LTAP: rethinking the database from storage up.

### LTAP in action: real-time analytics on live Lakebase data

LTAP isn't just an architecture diagram. Lakehouse//RT can now run analytical queries directly on Lakebase Postgres storage. Postgres supplies the metadata for a consistent snapshot, and Lakehouse//RT does the heavy reading on its own compute. Your analytics never compete with your transactions for resources. Queries see committed data the moment it's written, with no sync interval, no CDC pipeline, and no second copy.

You can also join live transactional data with historical lakehouse data in a single query, governed by the same Unity Catalog permissions, lineage, and audit. In a TPC-H benchmark, Lakehouse//RT ran queries on Lakebase data more than 18x faster than Postgres on average. It also came in at about 60% lower TCO than an equivalent medallion pipeline. For the full results, readLTAP in action: Lakebase Postgres now supports real-time analytics on live operational data.

## Choosing from two engines, on one platform – the use case decides

![Lakehouse is for analytics dashboards, ETL, BI, and real-time analytics. Lakehouse is for apps, agent state, and feature stores.](/images/posts/9acf833dc22b.png)

The data layer is unified, so that is a good start. But fundamentally these are still two different engines – when do we use which? Start from what you're building, not from the engine.

1. Is your workload transactional? Does it power an application that writes and reads individual records?

[翻译失败，原文如下]

If yes: your app inserts orders, stores agent state, serves features by key, or manages user sessions. These are point reads and writes: one or a few rows at a time, with consistency guarantees.Go with Lakebase.

2. Is your workload analytical? Does it scan, aggregate, or transform large volumes of data?

If yes, one more question:

- Does it need sub-second response times or serve thousands of concurrent users?Think embedded customer-facing dashboards, live operational monitoring, or log search across billions of events.If so, go with Lakehouse//RT(a mode of Lakehouse, purpose-built for real-time analytical reads).
- Otherwise— enterprise BI, ad hoc exploration, ETL pipelines, ML feature engineering — standardLakehouseis the right default.

3. Most organizations use both, and that's expected.

Your app writes transactions to Lakebase while the ops team analyzes them in Lakehouse. You may even have apps that embed analytics and transactions. Because both engines sit on one governed copy of data, using both doesn't mean another pipeline, another copy, or another security model.

You don't just choose one engine — you use both, and the data stays in one place.

### A note on “serving”

"I need to serve data fast, so I should use Lakebase." Not so fast.

This is the most common misconception we see. "Serving" is doing a lot of heavy lifting, and it means two very different things depending on the workload. Go back to our e-commerce company.

Scenario A: storefront app.A shopper opens the app and sees their saved cart, shipping address, and recent orders. At checkout, the app places the order and updates inventory. Every interaction is a write or a low-latency point lookup: fetch this customer's cart, record this order, decrement this item's stock. The app needs it in milliseconds, every time, with transactional guarantees.This is Lakebase.

Scenario B: the ops dashboard.The operations team watches live order volume by region, cart abandonment trends, and delivery SLA performance by carrier. Every panel scans, joins, and aggregates large volumes of data across orders, products, and shipments. Furthermore, it refreshes constantly, and hundreds of people depend on it to be up to date in near real time.This is Lakehouse, and because it needs sub-second responses, it runs on Lakehouse//RT.

Both scenarios "serve data to an application," but they're different types of workloads. So the test isn't "do I need to serve data fast?" It's "what does the workload actually do?"

- Writes and low-latency point lookups?Lakebase
- Scans, joins and aggregations across large volumes of data?LakehouseSame analytics, but it needs sub-second response?Lakehouse//RT

- Same analytics, but it needs sub-second response?Lakehouse//RT

## The bottom line

You don't need three separate systems. You don't need to choose between transactional speed and analytical depth. And you don't need to build pipelines to keep them in sync.

- Your app needs to write an order, store agent state, or look up a record by key?Lakebase.
- Your team needs to run a revenue report, build a pipeline, or explore data?Lakehouse.That dashboard needs to refresh in milliseconds for thousands of users?Lakehouse//RT(same data, purpose-built for real-time reads).
- Like most businesses, you'll need both.Use each for what it does best.Our LTAP architecture keeps transactions and analytics in sync, so there's no copying or pipelines in between.

- That dashboard needs to refresh in milliseconds for thousands of users?Lakehouse//RT(same data, purpose-built for real-time reads).

One platform. One governed copy of data. One governance model. Two engines; pick the one that fits the job.

## Get started

Talk to an expert.If you're evaluating architecture options or planning a consolidation,contact our teamto discuss which engines fit your use cases.

Try it yourself.Sign up for afree Databricks trialto explore Lakebase and Lakehouse on your own workloads. Talk to your account team for access to Lakehouse//RT.

Take the quiz.Paste the file below into Genie or your AI assistant of choice (e.g., Claude, ChatGPT, Gemini) and find out which engine is best for your workload.

Keep learning:

- From monolith to Lakebase to LTAP: rethinking the database from storage up(deep dive on Lakebase architecture and LTAP)
- Dispelling LTAP myths(what LTAP is, and what it’s not)
- Introducing Lakehouse//RT(how the Reyden engine delivers millisecond analytics)
- Lakebase documentation(getting started, branching, and configuration)
- SQL warehouse types(comparing Lakehouse, Lakehouse//RT, and self-hosted options)

Lakehouse,LakebaseandLTAP

### Get the latest posts in your inbox

Subscribe to our blog and get the latest posts delivered to your inbox.

---

> 本文由AI自动翻译，原文链接：[Rows and columns, one lake: choosing between Lakebase Postgres and Lakehouse](https://www.databricks.com/blog/rows-and-columns-one-lake-choosing-between-lakebase-postgres-and-lakehouse)
> 
> 翻译时间：2026-12-10 16:13
