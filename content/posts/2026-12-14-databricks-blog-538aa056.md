---
title: The guide to real-time data processing tools in 2027
title_original: The guide to real-time data processing tools in 2027
date: '2026-12-14'
source: Databricks Blog
source_url: https://www.databricks.com/blog/guide-real-time-data-processing-tools-2027
author: ''
summary: '[翻译失败，原文如下]


  - Operational workloads, where an application or AI agent acts on each event, need
  results in under a second. Analytical workloads, where...'
categories:
- 未分类
tags: []
draft: false
translated_at: '2026-12-15T21:05:09.964650'
---

[翻译失败，原文如下]

- Operational workloads, where an application or AI agent acts on each event, need results in under a second. Analytical workloads, where people and models read the results, can wait seconds to minutes.
- Many teams run operational workloads on a second engine beside Apache Spark. That means two codebases, two governance models and a separate set of skills to manage.
- Evaluate tools across five areas: feature flexibility, speed, cost, simplicity and skills. Apache Spark Real-Time Mode on Databricks cuts cost and complexity while processing events up to 92% faster than Apache Flink in benchmarks.

Most data teams already run analytics on Apache Spark™. The harder question comes when an application has to act on each event as it happens: block a payment before it settles, change a recommendation while the shopper is still on the page or flag a failing component on a moving train. For that operational work, many teams add a second engine, most often Apache Flink, and end up running two stacks, each with its own code, governance and on-call rotation.

This guide covers that operational path, where a machine acts on each event and needs the result in under a second. It explains how operational workloads differ from analytical ones, how teams ended up with separate stacks and what to weigh when you choose a tool. Our recommendation for most teams in 2027 is to keep one stack so it scales as real-time workloads grow.Real-Time Modein Spark Structured Streaming and Spark Declarative Pipelines runs on the same APIs your team already uses for batch and streaming. It processes events up to 100x faster than micro-batch mode and, in benchmarks on Databricks, up to 92% faster than Apache Flink. Moving a streaming pipeline to real time is a configuration change, and the code stays the same.

#### Part 1: The basics

## What is real-time data processing?

Real-time data processing is the continuous ingestion, transformation and delivery of data as events occur, so applications and AI agents can act on each event in under a second, and dashboards and models work from fresh data. Batch processing collects data and runs on a schedule. Real-time processing handles each event as it arrives.

## What is the difference between operational and analytical real-time workloads?

Streaming workloads fall into two groups. The difference is who acts on the result.

- Analytical workloadsserve people and models. A person reads a dashboard or a model trains on fresh data, so seconds to minutes of latency is enough. Results land in lakehouse tables. Many teams already run these on Apache Spark™.
- Operational workloadsserve machines. An application or AI agent acts on each event as it arrives, such as blocking a payment or updating a recommendation, so the result is needed in under a second. Results land in a message bus such as Apache Kafka or in an operational database such as Lakebase.

![Latency scale: operational workloads, where machines act on each event, need under a second with Real-Time Mode. Analytical workloads use micro-batch, seconds to minutes.](/images/posts/228cf7d0ad60.png)

Operational workloads

Analytical workloads

Who acts on the result

An application or AI agent, on each event

A person or a model, later

Latency needed

Under a second

Seconds to minutes

Where results land

A message bus such as Apache Kafka, or an operational database such as Lakebase

Lakehouse tables

Examples

Block a payment, update a recommendation

Read a dashboard, train a model

Spark execution mode

Real-Time Mode

Micro-batch mode (the default)

If a machine acts on each event and a few seconds of delay changes the outcome, the workload is operational and belongs in Real-Time Mode. If a person or model reads the result later, the workload is analytical, and Spark's default micro-batch mode handles it with the same code.

This guide focuses on operational workloads and does not cover direct ingestion into the lakehouse, for example withZerobus Ingest, or querying data after it lands. For real-time queries on fresh data, seeA practical guide to real-time analytics in 2026.

What are the use cases for real-time data processing?

Each use case below lists the action taken on each event and a public result from a team running it in production.

Use case

Action taken in real time

Example

Fraud detection and risk scoring

Score and block a transaction before it settles

Coinbase computes 250+ machine learning features on streaming data at under 100 ms P99, an 80%+ reduction in end-to-end latency (Coinbase customer story)

Real-time context for operational AI agents

Give an AI agent fresh data so it can act on each event, such as resolving a fraud case automatically

DraftKings uses Real-Time Mode and Lakebase to give its fraud AI agent fresh transaction data so more cases resolve automatically, and built unified feature pipelines for ML training and online inference (Watch on-demand webinar)

Real-time personalization

Update recommendations while the user is still in the session

MakeMyTrip cut P50 latency from about 1.23 seconds to 44 ms and saw a 7% lift in click-through rate (MakeMyTrip blog)

IoT, telemetry and operations

Detect a failing component and respond during operation

Dutch Railways (NS) processes 100B+ telemetry data points a day from 10,000+ sensors per train (NS customer story)

Online feature serving

Push fresh features to the online store for model inference

Databricks Feature Store reaches 200 ms P99 latency from Kafka to the online store (Feature Store engineering blog)

Logistics and air traffic

Detect congestion and alert controllers

A demo processes live flight telemetry with sub-300 ms end-to-end latency (Air Traffic Control demo)

Other common patterns include payment authorization, ad bidding and campaign pacing, live odds in sports betting and security threat detection.

## What does a real-time architecture look like?

A typical operational architecture connects several systems:

1. Ingest.Events arrive on a message bus (such as Kafka, Amazon Kinesis or Azure Event Hubs), which buffers and orders events.
2. Process.A stream processing engine filters, enriches, aggregates or scores each event, often keeping state such as a running count per customer.
3. Serve.Results go to an operational database (such as Lakebase or Redis) or another message bus, where applications and agents read them. Many designs also write results to lakehouse tables for analytics.

![Reference architecture: a message bus, stream engine and operational sink run as separate systems, sharing one sub-second latency budget from source to sink.](/images/posts/45cc3c9842db.png)

Each layer is usually a separate product with its own cluster, access model, monitoring and on-call rotation. Latency adds up across all of them. For operational workloads, the sub-second target applies from source to sink, so every layer spends part of it.

## How do teams end up with separate stacks?

Analytics grew up on batch engines, and Apache Spark became the default for it. When applications needed sub-second answers, Spark's micro-batch mode was too slow. MakeMyTrip, for example, measured 1 to 2 seconds even after extensive tuning. So teams added a specialist engine for the operational path, most often Apache Flink, along with the systems around it.

That left many organizations with two stacks: Spark for analytics and a second engine for operations.

## Why are separate real-time stacks hard to run?

A second stack adds cost and complexity in four ways:

[翻译失败，原文如下]

- More systems to run.Streaming, processing, serving and analytics each need their own tools, clusters and failure handling.
- Two codebases.The same business logic gets written once for batch and again for real time. The versions drift, so a model trains on one definition of a feature and scores on another.
- Split governance.Access controls, lineage and audit defined for the lakehouse do not follow data into the real-time path.
- Scarce skills."Normally, we would need a dedicated software engineering team just to get started with real-time analytics," said Gerrit van den Brink, Product Owner of Data, Innovation and Analytics at Nederlandse Spoorwegen (NS).

These costs show up as headcount, cloud spend and slower delivery. Running real-time workloads on the stack you already use for analytics cuts them. Operational and analytical pipelines share code, governance and on-call, and the same events can feed an application and a dashboard.

#### Part 2: How to choose a real-time data processing tool

Most comparisons of stream processing engines focus on peak throughput or a single latency number. In production, the better question is whether a tool meets your latency target without adding code, infrastructure and governance work. Start with your requirements, then test tools against them.

## How should you evaluate a real-time data processing tool?

Most mature engines can process events in under a second, so the differences show up elsewhere. Use these five areas to test any proposed design.

Question for your team

Why it matters to a leader

Feature flexibility

Does it support the transformations, sources, sinks and state sizes your workloads need?

Gaps force workarounds or a second tool.

Speed

What latency does it hold at your scale, measured at P99 from source to sink?

Averages hide the slow events that customers and fraud models feel. On stateless pipelines,Real-Time Mode in Spark 4.3 matches Apache Flink at P99.

What does it cost to run around the clock, including any second platform?

Real-time compute does not idle down.

Simplicity

How much development friction, governance work and integration does it add?

One engine and one governance model beat two.

Skills

Can your current engineers run it, or does it need a specialist team?

Skills are the slowest cost to fix.

Specialist engines such as Apache Flink are strong on the first two areas. The last three are where a separate stack costs more, because every extra system adds operating work, spend and skills to hire for.

Ask your team:

- How many systems sit between an event and the application that acts on it?
- Is the same business logic written twice?
- Do access controls and lineage cover the real-time path?
- What does the real-time path cost per month, and how much of that is a second platform?
- Who is on call for it?

## What does a unified stack look like?

Real-Time Modeis an execution mode in Apache Spark™ Structured Streaming and Apache Spark™ Declarative Pipelines that processes events as they arrive. It runs on the same API as batch and ETL, so moving a workload from micro-batch to real time is a trigger change, not a rewrite. Databricks contributed it to open source Apache Spark. It is up to 100x faster than micro-batch mode, and on Databricks, in benchmarks on customer feature-computation workloads, it processed events up to 92% faster than Apache Flink. The queries are public in thelatency-benchmarks repository. Real-Time Mode has been generally available in Structured Streaming since March 2026 and in Declarative Pipelines since October 29, 2026, on classic and serverless compute.

![Bar chart of P99 latency on Databricks: Real-Time Mode beats Apache Flink on join and aggregation feature workloads and ties on stateless encoding.](/images/posts/f0e34463e8ca.png)

Feature workload (P99 end-to-end latency)

Real-Time Mode on Databricks

Apache Flink 1.18

Feature enrichment (stream-static join)

95 ms

Feature calculation (aggregation)

14 ms

45 ms

Feature encoding (stateless transformation)

Source: Databricks benchmarks at 10,000 events per second, with Flink 1.18 on AWS Managed Flink. The worst Real-Time Mode run is compared with the best Flink run. Queries are in thelatency-benchmarks repository.

Three customers show the effect in production:

- MakeMyTripevaluated Apache Flink across about 10 pipelines and chose Real-Time Mode to avoid running a second engine. P50 latency fell from about 1.23 seconds to 44 ms, and click-through rate rose 7% (readMakeMyTrip blog).
- Coinbasemoved streaming feature computation to Real-Time Mode and reached under 100 ms P99, with an estimated 51% reduction in compute costs (readCoinbase customer story).
- Nederlandse Spoorwegen (NS / Dutch Railways)reduced analytical compute costs by about 70% after consolidating real-time and analytics workloads on one platform (readNS customer story).

![Results: MakeMyTrip cut P50 latency to 44 ms, Coinbase runs under 100 ms P99 and Nederlandse Spoorwegen (Dutch Railways) cut analytical compute costs about 70%.](/images/posts/0a043ad7e351.png)

Sources:MakeMyTrip blog,Coinbase customer storyandNederlandse Spoorwegen (Dutch Railways) customer story.

#### Part 3: Best practices

## Best practices for optimizing real-time pipelines for latency, cost and reliability

These practices are specific to pipelines that run continuously at sub-second latency.

### Optimize for latency

- Provision compute for parallel execution.Real-time processing runs all steps of a pipeline simultaneously. If there isn’t enough compute capacity or task slots to handle every step concurrently, data queues up and waits in line. On classic compute, estimate what you’ll need and turn off autoscaling; serverlessSpark Declarative Pipelineshandle this for you.
- Tune checkpointing for P99 latency.Real-Time Mode periodically saves its progress and state (checkpointing) so it can recover after a failure. Withasynchronous checkpointing, itsaves progress in the backgroundwhile processing continues, which keeps P99 latency low. The checkpoint interval is then a business choice: checkpoint more often and a failure replays less; checkpoint less often for the smoothest P99.
- Limit unbounded state with watermarks and TTL.If a pipeline keeps track of past events (unbounded state) without a strict limit, its memory grows without limit and slows down every new event. Enforce a time-to-live (TTL) on custom state and use watermarks to automatically discard old data from memory once it is no longer needed. Stateful Real-Time Mode shipped inApache Spark 4.3 and Databricks Runtime 19; thegaming sessionization postshows TTL in practice.

### Optimize for cost

- Decouple tasks from source partitions.By default, Real-Time Mode assigns one task to each Kafka partition of the source topic, so a 64-partition topic holds 64 cores even when the traffic would fit on far fewer. Configure each task to read several partitions instead. The pipeline holds less compute, as long as each task can keep up with the traffic it reads.MakeMyTripused this to run its 64 partitions on fewer cores while holding 44 ms P50 latency.
- Target about 50% task utilization.A cluster at 20% utilization pays for compute that sits 80% idle, and in Real-Time Mode that bill runs all day. Size compute so the pipeline runs about half busy, which leaves headroom for spikes without paying for idle capacity around the clock. Serverless Spark Declarative Pipelines handle this sizing for you.

### Optimize for reliability

A real-time pipeline will restart. Machines fail, runtimes upgrade, someone deploys a change. Reliability is about making sure a restart does not lose data, duplicate it, or take longer than the business can wait.

[翻译失败，原文如下]

- Build for at-least-once sinks.Spark processes each event exactly once, but your sink might only support at-least-once delivery, so after a failure it can write some results twice. Check what your sink supports. Where it is at-least-once, key every record and make the write idempotent, so writing the same record twice has the same effect as writing it once. For example, upserts on a primary key inLakebaseoverwrite a repeated record, while a Kafka consumer has to handle the repeated message. Custom sinks deliver whatever guarantee you build into them. Seeprocessing guarantees.
- Treat source retention as your recovery window.The checkpoint stores how far the pipeline has read, not the data itself. If the message bus expires records before a stalled pipeline reads them, those records are gone, and no restart brings them back. Set the retention on each topic or stream so that it exceeds the time it takes to notice a problem plus the time to fix it.
- Alert on P99 latency, not batch duration.Real-Time Mode reportslatency percentilesin every progress event, measured from the moment a record lands in the message bus. When a pipeline falls behind its source, P99 rises. P50 hides the slowest events, and batch duration in Real-Time Mode measures the checkpoint interval rather than how long any event takes.

Metric names and alerting setup are inoptimize and monitor real-time mode.

## Go deeper

Share these with the engineers who will test a design against your workloads.

- Read the documentation:Real-Time Mode in Structured StreamingandReal-Time Mode in Lakeflow pipelines
- Follow a step-by-step example:Review theReal-Time Mode tutorialor thefraud detection walkthrough
- Run a reference build:thereal-time fraud detection solution accelerator(Real-Time Mode with Lakebase)
- Reproduce the benchmarks: thelatency-benchmarks repository

## Frequently asked questions (FAQ) about real-time data processing

Real-time data processing is the continuous ingestion, transformation and delivery of data as events occur, rather than on a schedule. Applications and AI agents can act on each event in under a second, and dashboards and models work from fresh data.

Analytical workloads serve people and models. A person reads a dashboard or a model trains on fresh data, so seconds to minutes of latency is enough. Operational workloads serve machines. An application or AI agent acts on each event as it arrives, so the result is needed in under a second. Operational workloads are the case for Real-Time Mode.

Why do teams run separate stacks for real time and analytics?

Analytics grew up on batch engines such as Apache Spark. When applications needed sub-second answers, micro-batch processing was too slow, so teams added a specialist engine such as Apache Flink for the operational path. The result is two stacks to run, govern and staff. Real-Time Mode lets teams run both on Spark.

On Databricks, it was up to 92% faster than Flink in public benchmarks.

How do I evaluate a real-time data processing tool?

Test it in five areas: feature flexibility, speed, cost, simplicity and skills. Most mature engines meet the first two. The last three show the total cost of a design, including any second platform, its governance and the skills to run it.

Apache Spark vs. Apache Flink: which is better for real-time processing?

Both deliver sub-second latency. Flink is a specialist engine with mature event-time features and large-state backends. Spark Real-Time Mode runs on the same API as batch and ETL, so teams avoid a second stack. On Databricks, in benchmarks on customer feature-computation workloads, it processed events up to 92% faster than Flink. Teams choose on workload fit, operating cost and skills.

Watch:Spark or Flink? Short answer: Spark(2:54), a short from our webinar on unifying streaming architecture.

Is Apache Spark Streaming real-time?

Yes. Apache Spark Structured Streaming supports Real-Time Mode, which processes events as they arrive and is up to 100x faster than micro-batch mode. Coinbase runs it in production at under 100 ms P99 latency.

What is the difference between real-time data processing and real-time analytics?

Real-time data processing transforms and acts on events in flight. It's measured by end-to-end event latency. Real-time analytics queries fresh data quickly, often for many concurrent users. It's measured by query latency and concurrency. Most real-time systems use both.

Do I need Kafka for real-time data processing?

For sub-second, multi-consumer workloads, a message bus such as Kafka, Kinesis or Event Hubs remains the standard source. If the lakehouse is the only destination and about 5 seconds of freshness is enough, a direct ingest service such as Zerobus Ingest can write events to Delta tables without a message bus.

How much does real-time data processing cost, and how do you reduce it?

Real-time pipelines run continuously, so compute is the main cost. To reduce it:

- Run only latency-critical workloads in real time.
- Right-size compute to about 50% utilization.
- Let each task read multiple partitions.
- Use serverless compute.
- Consolidate onto one engine.

Coinbase estimates a 51% reduction in compute costs after moving streaming feature computation to Real-Time Mode.

How do AI agents use real-time data?

AI agents act on current context, not a snapshot from the last batch. A pipeline in Real-Time Mode can prepare that context as events arrive and write it to an operational database such as Lakebase for the agent to read. DraftKings uses this pattern to give its fraud AI agent fresh transaction data so more cases resolve automatically.

Data Engineering,Open Source,Data Streaming,Real-Time & Streaming DataandLakeflow

### Get the latest posts in your inbox

Subscribe to our blog and get the latest posts delivered to your inbox.

---

> 本文由AI自动翻译，原文链接：[The guide to real-time data processing tools in 2027](https://www.databricks.com/blog/guide-real-time-data-processing-tools-2027)
> 
> 翻译时间：2026-12-15 21:05
