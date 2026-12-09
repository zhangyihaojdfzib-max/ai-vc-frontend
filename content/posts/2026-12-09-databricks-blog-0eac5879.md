---
title: Spark is now the best engine for batch and real-time processing
title_original: Spark is now the best engine for batch and real-time processing
date: '2026-12-09'
source: Databricks Blog
source_url: https://www.databricks.com/blog/spark-now-best-engine-batch-and-real-time-processing
author: ''
summary: '[翻译失败，原文如下]


  - Major architecture improvements: Spark Real-Time Mode (RTM) delivers up to 100x
  lower latency than micro-batch mode, and Spark 4.3 save...'
categories:
- 未分类
tags: []
draft: false
translated_at: '2026-12-09T14:32:20.515116'
---

[翻译失败，原文如下]

- Major architecture improvements: Spark Real-Time Mode (RTM) delivers up to 100x lower latency than micro-batch mode, and Spark 4.3 saves progress in the background with asynchronous progress tracking to eliminate processing pauses. On a stateless pipeline, P99 end-to-end latency, including Kafka reads and writes, falls by more than 90%, from 849 ms to 61.3 ms.
- Spark matches Flink: Spark RTM 4.3 now matches Apache Flink on stateless latency, achieving about 30 ms P99 pipeline latency, which excludes Kafka reads and writes, for both Scala and Python streaming workloads.
- Unified batch and streaming: Stateful queries now run in Real-Time Mode with the same DataFrame APIs and Spark SQL you use for batch, so more real-time workloads can stay on the engine you already run.

If you run Apache Spark™ and need millisecond latency, the answer had previously been adding a second engine, such as Apache Flink. That means two systems to deploy, two security models and two skill sets to maintain.Spark 4.3removes two of the biggest reasons for that choice: Real-Time Mode now runs stateful queries, and on stateless pipelines its latency matches Flink.

Wecontributed Real-Time Mode to Apache Spark in version 4.1so teams wouldn’t need that second engine. It processes each event as it arrives instead of in micro-batches, with up to 100x lower latency than micro-batch mode. The first release handled stateless queries only, which ruled out any workload that has to remember what it has already seen, like counting transactions per card. Spark 4.3 now adds streaming aggregation,dropDuplicatesand Scala/JavatransformWithState, the building blocks for fraud detection, system monitoring and personalization.

Spark 4.3 also cuts tail latency on stateless queries. Asynchronous progress tracking saves progress in the background, so processing no longer pauses. On a Kafka pipeline at 100,000 events per second, turning it on cut P99 end-to-end latency from 849 ms to 61.3 ms. In ourrerun of an independent third-party benchmark’sSpark 4.3 rerun, Spark’s P99 pipeline latency now matches Flink’s, 27.7 ms vs. 27.4 ms for Flink DataStream, and both have a median of about 6 ms. If you already run Spark, you can build low-latency stateless and stateful streaming applications with the DataFrame APIs and Spark SQL you already use for batch, no second engine needed.

## Asynchronous progress tracking cuts stateless P99 latency by more than 90%

Real-Time Mode saves its progress at the end of each checkpoint interval. A checkpoint saves progress and state, so your queries can recover after a failure. Spark 4.1 used a synchronous path. Processing waited for each save to finish, and that wait caused latency spikes. Spark 4.3 adds asynchronous progress tracking for Real-Time Mode (SPARK-58131), which saves progress in the background so records keep flowing.

Asynchronous progress tracking is on by default for stateless Real-Time Mode queries. Stateful queries, includingtransformWithState,don't support it yetand still save progress synchronously at each checkpoint.

![Synchronous progress tracking pauses processing to save progress. Asynchronous progress tracking saves in the background while records keep flowing.](/images/posts/fb4fb7bfce22.png)

We measured a stateless Kafka-to-Kafka pipeline at 100,000 events per second on Amazon Elastic Kubernetes Service (Amazon EKS). Spark ran on seven CPU cores and 14 GB of memory, the same resources the benchmark harness gives Flink, with durable checkpoints on Amazon S3. We compared Spark 4.3 with asynchronous progress tracking on and off.  With it off, Spark 4.3 saves progress synchronously, as Spark 4.1 did. With asynchronous progress tracking, Spark 4.3 cuts 99th-percentile (P99) end-to-end latency by more than 90%. End-to-end latency counts processing time in Spark plus the time spent reading from and writing to Kafka.

Full details are in thecode and results for the benchmark run by Databrickson GitHub.

![Synchronous progress tracking pauses processing to save progress; asynchronous progress tracking saves in the background while records keep flowing.](/images/posts/ab9c2ccbfe28.png)

## Why Spark RTM 4.3 is a better choice

Spark RTM 4.3 now matches Apache Flink on stateless latency, delivering about 30 ms P99 latency all within the same processing engine used today for batch and micro-batch transforms.

Inour rerun of an independent third-party benchmark, Spark 4.3 and Flink 2.3 ran the same stateless Kafka pipeline at 100,000 events per second on Amazon EKS, with identical resources and durable 60-second checkpoints:

- Scala API:Spark's P99 pipeline latency measured 27.7 ms vs. 27.4 ms for Flink DataStream, a statistical tie, and medians were nearly identical at 6.3 ms and 6.1 ms, respectively.
- Python API:For pipelines built on DataFrame operations, PySpark Real-Time Mode beats PyFlink at the median (6.3 ms vs. 8.6 ms), and ties it at P99 (30.1 ms vs. 30.7 ms).
- End-to-End:In a separate single Spark 4.3 Scala run by Databricks, over a 10-minute window, P99 pipeline latency was 29.3 ms and end-to-end latency was 61.3 ms.

An olderindependent third-party benchmarkcomparing Spark 4.1 and Flink 2.2 on the same stateless Kafka pipeline found that while median latency was similar on both engines, P99 latency was 702 ms for Spark's Scala API versus 33 ms for Flink DataStream. The benchmark traced the gap to Spark’s synchronous progress saves, which caused the same tail latency described above. Improving this cut Spark’s P99 latency from 702 ms in Spark 4.1 to 27.7 ms in Spark 4.3, on par with Flink.

![Bar chart of stateless pipeline latency at 100,000 events per second. Spark 4.3 with the Scala API and Flink 2.3 with the DataStream API have nearly identical latency: 6.3 vs. 6.1 ms at the median and 27.7 vs. 27.4 ms at P99.](/images/posts/917a13787f49.png)

Source:our rerun of an independent third-party benchmark. Figures are geometric means across runs. Spark figures use the Scala API, and Flink figures use its Java DataStream API.

## Spark 4.3 adds stateful transforms to Real-Time Mode

Many operational streaming applications need state. Fraud detection tracks transaction volumes per card, system monitoring keeps running aggregates and personalization engines update each user's context as events arrive. Apache Spark 4.3 extends Real-Time Mode to these workloads.

Spark 4.3 adds streaming aggregation,dropDuplicatesand Scala/JavatransformWithStateto Real-Time Mode (SPARK-58635,SPARK-58508,SPARK-57228). You write them with the same Structured Streaming APIs you already use. In theSpark 4.3 release benchmarks, all three stateful workloads tested stayed under 150 ms at P99 end to end.

Stateful queries don't use asynchronous progress tracking yet, so they still pause to save state at each checkpoint. Expect higher tail latency than on stateless pipelines, and benchmark with your own state size and checkpoint interval before you set a latency target.

Example: Maintain a running count per device.

The only real-time-specific line istrigger(realTime=...). Everything else is ordinary Structured Streaming.

## How stateful Real-Time Mode works

Enabling stateful operators in Real-Time Mode requires changes to how Spark manages stage boundaries and data movement. Under traditional Spark shuffle semantics, producing stages must fully finish before consumer stages begin. While optimal for bounded batch jobs, this model is incompatible with long-running real-time streams where producer stages run indefinitely. To solve this, Spark 4.3 adds two general engine changes: concurrent stage scheduling and pipelined shuffle (SPARK-58508,SPARK-58263,SPARK-58185). Stages connected via a pipelined shuffle are co-scheduled as a unified execution group. Spark now formalizes two distinct shuffle execution modes:

[翻译失败，原文如下]

1. BlockingShuffle, the traditional model, materializes shuffle output before downstream execution begins.
2. PipelinedShuffle runs producer and consumer stages concurrently, moving records incrementally to the downstream task that owns each key.

For Real-Time Mode, Spark 4.3 addsStreaming Shuffle, a pipelined implementation for long-running streaming tasks (SPARK-57141). Producer and consumer stages run concurrently rather than waiting for the full shuffle to materialize. Real-Time Mode stateful operators continue to use Structured Streaming's existing state store and checkpointing for durability and recovery, so low latency does not change the recovery model. Concurrent stage scheduling is a general scheduling primitive in Spark's engine. Real-Time Mode uses it first.

## One engine from daily batch to sub-second streaming

![Latency scale from 40 ms to minutes. Real-Time Mode covers 40 ms to under 1 second, and micro-batch mode covers 1 second to minutes. Operational use cases span 40 ms to seconds, and streaming ETL spans seconds to minutes.](/images/posts/0fb8338c61a8.png)

With Real-Time Mode, you can use the same DataFrame APIs, Spark SQL and Structured Streaming semantics for queries that need sub-second latency. Your code, catalog definitions, governance model and operational tooling stay the same, and you choose the latency target per query.

Real-Time Mode supports a defined set of sources, sinks, and operators and runs only in update-output mode. Check thesupported operationsbefore you switch a query.

Freshness needed

Trigger

How the query runs

What you pay for

Once a day or once an hour

trigger(availableNow=True)

Processes new data, then stops

Compute only while the query runs

Seconds to minutes

trigger(processingTime="1 minute")

Runs continuously in micro-batches

Compute for as long as the query runs

Sub-second

trigger(realTime)

Always on. Processes each event as it arrives

Always-on compute

## Start with Spark 4.3 today

Spark 4.3 is available now. Download it from theApache Spark downloads page, or runpip install pyspark==4.3.0. Enable Real-Time Mode withTrigger.RealTime(...)in Scala, or trigger(realTime=...) in PySpark. To try it on Databricks, use Databricks Runtime 19, which includes Spark 4.3.

To try it, start with a stateless pipeline, whereasynchronous progress trackingis on by default, then add a stateful query. These resources cover the details:

- Apache Spark 4.3.0 release notes
- Apache SparkReal-Time Mode documentation
- Stateful processing with transformWithState
- Code and results for the benchmark run by Databricks
- Third-party Spark 4.1 vs. Flink benchmark write-up
- Previous blog:Real-Time Mode without a second engine

What is Real-Time Mode in Apache Spark?

Real-Time Mode is a Structured Streaming execution mode that processes each event as it arrives instead of in micro-batches. You turn it on by changing the query's trigger: trigger(realTime=...) in PySpark or Trigger.RealTime(...) in Scala.

What's new for Real-Time Mode in Apache Spark 4.3?

Spark 4.3 adds stateful processing and asynchronous progress tracking to Real-Time Mode. Streaming aggregation, dropDuplicates, and Scala/Java transformWithState now run in Real-Time Mode. Stateless queries save progress in the background, so records keep flowing with consistent latency.

How does Spark Real-Time Mode compare with Apache Flink on latency?

On stateless pipelines, Spark 4.3 now matches Flink. Inour rerun of an independent third-party benchmarkat 100,000 events per second, Spark 4.3's Scala API P99 pipeline latency was 27.7 ms vs. 27.4 ms for Flink 2.3's DataStream API, and both had a median of about 6 ms. For Python pipelines, PySpark had a lower median than PyFlink, 6.3 ms vs. 8.6 ms.

Does asynchronous progress tracking work with stateful queries?

No. In Spark 4.3, asynchronous progress tracking is on by default for stateless Real-Time Mode queries only. Stateful queries, including transformWithState, still save progress synchronously at each checkpoint.

When should I use Real-Time Mode instead of micro-batch or availableNow?

Use Real-Time Mode when you need sub-second freshness and can run always-on compute. For freshness of seconds to minutes, use micro-batch with trigger(processingTime=...). For hourly or daily freshness, trigger(availableNow=True) processes new data and then stops, so compute runs only while the query does.

Data Streaming

### Get the latest posts in your inbox

Subscribe to our blog and get the latest posts delivered to your inbox.

---

> 本文由AI自动翻译，原文链接：[Spark is now the best engine for batch and real-time processing](https://www.databricks.com/blog/spark-now-best-engine-batch-and-real-time-processing)
> 
> 翻译时间：2026-12-09 14:32
