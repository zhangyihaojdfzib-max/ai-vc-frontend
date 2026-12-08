---
title: 'LTAP in action: Lakebase Postgres now supports real-time analytics on live
  operational data'
title_original: 'LTAP in action: Lakebase Postgres now supports real-time analytics
  on live operational data'
date: '2026-12-07'
source: Databricks Blog
source_url: https://www.databricks.com/blog/ltap-action-lakebase-postgres-now-supports-real-time-analytics-live-operational-data
author: ''
summary: '[翻译失败，原文如下]


  - Lakehouse//RT runs analytical queries directly on Lakebase Postgres storage,  delivering
  over 18x faster performance on average and ove...'
categories:
- 未分类
tags: []
draft: false
translated_at: '2026-12-08T13:01:18.414401'
---

[翻译失败，原文如下]

- Lakehouse//RT runs analytical queries directly on Lakebase Postgres storage,  delivering over 18x faster performance on average and over 100x faster for complex queries, with no impact on OLTP workloads and no pipeline to maintain.
- The LTAP architecture eliminates data movement between operational and analytical systems; queries execute on live, transactionally consistent data immediately after commit (via Postgres MVCC), cutting freshness delays and removing the reliability risks of CDC pipelines.
- Organizations can stop paying to build and maintain the CDC jobs, sync intervals and schema-drift handlers that move data from the lakebase to the lakehouse for analytics; eliminating these operations can reduce costs around 60% over the equivalent medallion pipeline.

Organizations want to run real-time analytics on live transactional data without sacrificing consistency, freshness or application performance. Historically, this hasn't been possible without overly complex, expensive systems.

Now, with theLake Transactional/Analytical Processing (LTAP) architecture, powered by Lakebase Postgres and Lakehouse//RT, analytical queries on live operational data can run over 18x faster on average and over 100x faster for complex queries. All this happens without impacting OLTP performance and while reducing TCO by 60%.

Previously, engineering teams offloaded analytical queries to OLAP systems, keeping them separate from the transactional system by copying and transferring data using pipelines. This approach increases compute costs, creates operational overhead, delays data availability for analytics (~5 minutes or more) and potentially bypasses data governance.

These limitations are no longer acceptable. Organizations need to run subsecond analytical queries on their operational data as soon as it’s available for real-time reporting, fraud detection, ad hoc investigation, and agentic AI use cases. Relying on brittle pipelines, regardless of how fast they can move data, isn’t the answer. They need consistent governance across every use case, so agents operate within guardrails and data isn't misused.

After introducingLakebase Postgres,we realized that its foundation enables a new type of data processing architecture that addresses these limitations.Lake Transactional/Analytical Processing (LTAP)allows you to keep a unified copy of data, serving transactions and analytics, without a pipeline in between which leads to significant savings.

![image4.png](/images/posts/34e73df55cd9.png)

This is not HTAP. HTAP promised real-time analytics on live data, but each database attempted to unify transactions and analytics inside a single new engine. Those engines lagged mature database features and ecosystems, and often ran both workloads on the same hardware so analytics competed directly against transactions. LTAP accomplishes what HTAP missed. Building on the lakehouse, it unifies operational and analytical data on disaggregated storage in the lake, so different engines can work on one copy, each the best fit for its job and fully isolated from the others, and it is significantly cheaper to operate.

We’ve released a key feature of the LTAP architecture by introducing the ability forLakehouse//RT to run analytical queries directly on Lakebase Postgres storage, with fresh, consistent results and no impact on your operational workloads.There's no pipeline to maintain, no second copy to reconcile, no federation layer in the middle and the performance compared to running analytics inside Postgres can be substantial.

## Lakehouse//RT on Lakebase is over 100x faster for complex queries

Cost matters, and we’ll get there. But first, the fun part: performance. We benchmarked Lakehouse//RT running directly on Postgres storage against running the same analytical queries inside Postgres.

The workload is derived from TPC-H, a standard decision-support benchmark of 22 analytical queries, at scale factor 10 (SF=10), which is roughly 10 GB of raw data. For the baseline, we ran the queries inside Postgres on a 112 CU instance using Postgres's own executor. For Lakehouse//RT, we ran the same queries on an X-Large cluster that reads Lakebase storage directly. This cluster is larger than the Postgres instance which is part of the point: LTAP lets you apply massive parallel processing (MPP) analytical compute to your operational data. It uses its own compute, so it doesn't compete with Postgres for resources. And its reads are strongly consistent and follow Postgres multi-version concurrency control (MVCC), so you're querying live data rather than a stale copy.

The full 22 query suite took 5.2 seconds on Lakehouse//RT on Lakebase and 96.4 seconds on Postgres:

![image5.png](/images/posts/62fa59665a4a.png)

However, for queries that involve a complex multi-way join with heavy aggregation, Lakehouse//RT on Lakebase significantly outperforms Postgres's row-based executor. In some cases, it’s over 100x faster:

![image3.png](/images/posts/4722f28e6933.png)

This is just a preview of the results. We will dive deeper into benchmarking in an upcoming post on how we built this feature.

## Simplify data movement by querying Lakebase storage directly

The magic of the LTAP architecture is that you don’t have to compromise. We can achieve both high performance OLTP and OLAP queries without moving data.

The analytics engine and Postgres don't share compute. Postgres provides the metadata to perform a strongly consistent read (a snapshot and a cutoff), and Lakehouse//RT does the heavy reading from storage. That's how you get fresh, consistent results without slowing down the operational database. Here’s what this can unlock for engineering teams.

## Meet data freshness SLAs for real-time use cases while keeping operational data available

Pipelines can greatly impact the performance of your systems. Even managed pipelines, such as Zero ETL, can have adverse effects on data freshness and availability.

The SLA for data freshness depends on the use case, but for real-time analytical use cases, many SLAs (e.g. less than 5 minutes) are simply too slow. Lakebase data can be queried by Lakehouse//RT immediately after it’s committed because Lakehouse//RT can read data just like Postgres; it executes strongly consistent reads that follow Postgres multi-version concurrency control (MVCC) system. These reads occur without waiting on background processing; Lakehouse//RT reads directly from the Lakebase storage system. Once a transaction commits, you can execute analytical queries on that data instantly and can guarantee that that data is transactionally consistent.

Pipelines can also affect reliability because it tails the database log and copies changes into a second system. If that pipeline stalls or falls behind, the primary has to hold on to log data it can't release yet. Pressure builds, storage fills up and in the worst case the production database goes down because of a problem on the analytics side. Even when the pipeline keeps up, the copy is a second database that can drift from the source and sits outside the governance applied to it.

With the LTAP architecture, operational and analytical workloads are isolated and do not compete with each other since compute is separated and interchangeable. This ensures performance is not impacted on either side and you can adjust compute accordingly to accommodate workload volumes. And because your Lakebase database is registered in Unity Catalog, analytical access to that data is governed by the same permissions, lineage and audit you use across the rest of the lakehouse.

## A unified foundation lowers operational costs and overhead

We’ve heard from our customers that they want to deliver real-time insights across the business to operators, analysts and application owners. This starts with a unified data foundation which can be your single source of truth.

[翻译失败，原文如下]

The LTAP architecture keeps a single, logical copy of data. There’s no second catalog or a second source of truth that can drift. By running Lakehouse//RT queries on Lakebase tables, organizations can combine live transactional data and years of lakehouse history in a single query, with no federation layer and no code to stitch systems together. Apps, agents, and analysts get the same consistent answer, no data movement or transformations required.

![image2.png](/images/posts/eeab30e26cd9.png)

Organizations can stop paying to build and maintain the CDC jobs, sync intervals and schema-drift handlers that move data from the lakebase to the lakehouse for analytics. According to our cost model, eliminating these operations can reduce costs by around 60% over the equivalent medallion pipeline at a mid-range query load.

Monthly run-rate per workload, pipeline vs LTAP (baseline footprint = 6 DBU/hr always-on):

In our cost model, eliminating operations removes about $1,584 a month for a 6 DBU/hr always-on workload. Query costs are the same, so the percentage you save depends on how much you query. We looked at a mid-range query load of about $1,050 a month which is around a 60% lower total monthly cost than the equivalent medallion pipeline.

## The next phases of LTAP

We plan to work closely with customers on real workloads and learn from the queries they run leveraging Lakehouse//RT on Lakebase. Many current Lakebase users have already taken advantage of the LTAP architecture:

- Afresh consolidated operational and analytical data
- DEICHMANN operationalized analytics data without pipelines
- Independer centralized on one platform to strengthen governance and eliminate replication

If you are a current customer and would like to get access toLakehouse//RT on Lakebase, reach out to your account team.

If you are new to Databricks and you’d like to try out Lakebase Postgres, you canget started here for free.

What is a lakebase?

A lakebase is a transactional database that keeps its data on the lake, for a modern, agentic app stack. Traditional databases run on single machines. A lakebase runs a stateless database engine and keeps data in durable cloud object storage, so compute can scale on its own and storage is used on demand. Lakebase Postgres is Databricks' fully managed, serverless Postgres database built on this architecture.

How does Lakebase Postgres make LTAP possible?

Lakebase’s storage architecture keeps data in a format that both Postgres and lakehouse engines can read directly. Because the data lives in shared cloud object storage rather than on the Postgres compute node, Lakehouse//RT can execute analytical queries on the same copy without a pipeline moving data between systems. This is what makes LTAP possible: one storage layer serving both transactional and analytical workloads with full isolation between them. To learn more about this topic watch:The Emerging Blueprint for Agentic Apps.

How is LTAP different from HTAP?

HTAP tried to unify transactions and analytics inside a single engine. Those engines lagged mature database features, and both workloads competed for the same hardware. LTAP takes a different approach: it unifies data on disaggregated storage in the lake, so purpose-built engines handle each workload independently. The result is full isolation between transactional and analytical compute with no performance trade-off on either side.

Does running analytical queries affect my application's performance?

No. Lakehouse//RT reads directly from Lakebase storage, not from Postgres compute. Analytical and transactional workloads use separate compute resources, so scaling up analytics has no impact on your application's write throughput or latency.

How fresh is the data when I query it with Lakehouse//RT?

Lakebase data is queryable by Lakehouse//RT immediately after a transaction commits. There is no replication delay or sync interval. Reads follow Postgres multi-version concurrency control (MVCC), so results are transactionally consistent.

LakebaseandAnnouncements

---

> 本文由AI自动翻译，原文链接：[LTAP in action: Lakebase Postgres now supports real-time analytics on live operational data](https://www.databricks.com/blog/ltap-action-lakebase-postgres-now-supports-real-time-analytics-live-operational-data)
> 
> 翻译时间：2026-12-08 13:01
