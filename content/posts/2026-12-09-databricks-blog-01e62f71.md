---
title: Running real-time analytics directly on Postgres storage
title_original: Running real-time analytics directly on Postgres storage
date: '2026-12-09'
source: Databricks Blog
source_url: https://www.databricks.com/blog/running-real-time-analytics-directly-postgres-storage
author: ''
summary: '[翻译失败，原文如下]


  - Lakehouse//RT now reads Lakebase Postgres storage directly, so you can run real-time
  analytics on live application data without a pipel...'
categories:
- 未分类
tags: []
draft: false
translated_at: '2026-12-10T16:13:54.651899'
---

[翻译失败，原文如下]

- Lakehouse//RT now reads Lakebase Postgres storage directly, so you can run real-time analytics on live application data without a pipeline, without a second copy, and without adding load to the database your application runs on.
- This is LTAP, and it’s made possible by the lakebase architecture. Postgres compute holds no durable state, storage is versioned by LSN, and two storage tiers give you both scan bandwidth (object storage) and the latest commits (pageservers).
- We tested Lakehouse//RT on a TPC-H-derived benchmark. Lakehouse//RT was 18.5x faster than Postgres across the full suite and up to 144x faster on complex joins and aggregations, while returning the same consistent snapshot of the data that Postgres would.

We recently announced that Lakehouse//RT can now run analytical queries directly on Lakebase Postgres storage.If you're a Lakebase user, this means you can run real-time analytics on your live application data, up to 144x faster than Postgres on complex queries, without adding load to the database your application depends on.

This isLTAP (Lake Transactional/Analytical Processing)working on real workloads: Postgres handles the transactions, a lakehouse engine handles the analytics, and both work on the same copy of the data in the lake, with no pipeline in between.

Lakehouse//RT is the first engine to do this at real-time speed. In this post, we'll take a deep dive into how we built it.

## How teams run analytics on operational data today (and why it's broken)

Before getting into the Lakehouse//RT architecture, let’s take a quick look at the status quo and why we wanted to fix it.

Teams that want analytics on their operational data today usually pick from two options:

1. Run the queries in Postgres: the simplest option (the data is already there) but not the most performant. Large scans and joins compete with your application's transactions for CPU, memory, and I/O, and Postgres's row-based executor isn't built for that kind of work.
2. Copy the data into an analytical system: you now can use an engine designed for analytics, solving performance, but the problem becomes operational - you're now keeping two copies of the data in sync.

Most teams end up with the second option, usually through a change data capture (CDC) pipeline. When that pipeline is fully managed, it's often sold as "zero ETL".

Zero ETL removes the work of building the pipeline, but not the pipeline itself. Under the hood it's still CDC, and CDC comes with problems, whoever runs it.

![Diagram of a change data capture pipeline. Postgres writes WAL to a replication slot, which holds it until the pipeline consumes it. The pipeline decodes and ships changes to a second copy in an analytical system, which analytics reads. Callouts: if the pipeline stalls, WAL piles up on the primary; schema changes and new tables have to be carried across; the copy is seconds to minutes behind.](/images/posts/e8a711d4074f.png)

### CDC pipelines come with replication slots, lag, and schema drift

Postgres records every change in its write-ahead log (WAL). A CDC pipeline creates alogical replication slot, decodes the WAL into row-level changes, ships them to the analytical system, and applies them to a second copy of each table. The slot is how Postgres knows where the pipeline is: it keeps every WAL segment the pipeline hasn't confirmed yet.

That design causes three problems.

1. The copy is always behind.Changes are decoded, shipped, and then applied to the target, usually in batches, because analytical storage formats are expensive to update one row at a time. Each step adds delay.
2. The pipeline can take down the primary.If the pipeline stalls or falls behind, the replication slot keeps holding WAL on the primary. WAL accumulates, storage fills up, and in the worst case the production database stops accepting writes because of a problem on the analytics side. Postgres can cap the retained WAL withmax_slot_wal_keep_size, but then the slot is invalidated once it goes past the cap, and the copy has to be rebuilt from scratch. You choose between protecting the primary and keeping the pipeline.
3. The copy is a second database.It has its own schema, its own permissions, and its own failure modes. Logical replication doesn't carry DDL, so schema changes have to be handled by the pipeline or by hand. Tables without a primary key need extra configuration (REPLICA IDENTITY) before updates and deletes can be replicated. Tables are typically opted in one by one. And the copy sits outside the access controls applied to the source, so governance has to be rebuilt on the other side.

### Why HTAP didn't fix it

These problems are well recognized by the industry, which has tried to remove the copy for decades. The most ambitious attempt was HTAP (hybrid transactional/analytical processing): an attempt to build a single engine to handle both transactions and analytics.

In practice, none of these systems ended up seeing wide adoption. Building one engine to do the job of two takes years, so they tend to lag on features. They start outside the Postgres and Spark ecosystems, without the drivers, extensions, and tools teams rely on. And many run both workloads on the same hardware, so an analytical query can still slow down a transaction.

The lakebase architecture (we’re about to get into it) opened up a door to a new solution: LTAP, Lake Transactional/Analytical Processing. This architecture keeps the engines separate and brings the workloads together at the storage layer instead.

Of course, that requires a database whose storage can be shared, which is where Lakebase Postgres comes in.

## The architecture requirements that make Lakehouse//RT possible

To run analytics directly on Postgres storage, fast and with fresh results, the database underneath has to meet three requirements.

### 1. Compute holds no durable state

In a traditional Postgres deployment, the write-ahead log (WAL) and the data files live on the same machine as the database engine. That single machine is the root of most operational pain: durability depends on its disk, scaling reads means cloning it, and a heavy analytical query competes with application transactions for its CPU, memory, and I/O.

We introduced the term lakebase for a new category of database built to remove that constraint: compute and storage are separated, and the durable copy of the data lives in low-cost, open cloud object storage instead of on any one machine.

InLakebase(our Postgres offering which is, of course, a lakebase), the WAL and the data files move off the compute node and into a storage system made of three components:

- Safekeepersstore the WAL. A transaction is committed once a quorum of safekeepers acknowledges its log record, using a Paxos-based protocol.
- Pageserversturn WAL into pages. They keep recent data on local NVMe and persist materialized history to object storage asynchronously.
- Object storageholds the long-term, immutable history of the database. Postgres never reads from it directly.

![Diagram of the lakebase architecture. Postgres compute holds no durable state. It writes WAL to the safekeepers, a WAL quorum, and reads pages from the pageservers with GetPage@LSN. The safekeepers feed the pageservers, which turn WAL into pages on local NVMe and exchange data with object storage, which holds the long-term history.](/images/posts/6e5522de6af7.png)

Because durable state lives in storage, another engine can read the same data without going through Postgres. Postgres becomes one reader of the storage among others.

### 2. Storage is versioned

Every page request names a page and an LSN (log sequence number, a position in the WAL), and storage returns the page as it existed at that point. This call is GetPage@LSN. To answer it, the pageserver starts from the nearest stored image of the page at or before that LSN and replays the WAL records on top of it.

[翻译失败，原文如下]

![Two stacks showing one page's history on a pageserver, with LSN increasing upward. A GetPage@LSN request starts at the top and walks down to the nearest base image of the page, then replays the WAL deltas above it. On the left, the image is far back, so 8 deltas are replayed. On the right, images are created more often, so only 3 deltas are replayed.](/images/posts/844a68866fa8.png)

Nothing in the protocol requires the latest version. A reader can ask for the database as of any recent LSN and get a stable view of it (we explain how this works in more depth here). This is what lets an analytical query read a consistent snapshot while the application keeps writing.

### 3. Storage is both fast to scan and fresh

Lakebase storage has two tiers, and they're good at different things:

- Pageservers have the most recent page versions and serve them with low latency from NVM
- Object storage has the bulk of the data and very high aggregate bandwidth, but it is slightly behind and each individual request is slow.

Postgres is designed to avoid object storage on its read path:more than 99.99999% of Lakebase Postgres page reads never touch it. An analytical engine wants the opposite. It needs to scan a lot of data quickly, which is exactly what object storage's bandwidth is for.

An analytical query needs both the bandwidth and the freshness, and Lakehouse//RT uses both tiers, as we'll see.

### Put together: one copy for transactions and analytics

Together, these make a new architecture possible. If the data lives in shared, versioned storage rather than on the Postgres server, an analytics engine can read it directly, without going through Postgres and without a pipeline making a copy. That'sLTAP:

- Instead of putting the two workloads in one engine, LTAP brings them together at the storage layer
- There is a single copy of each table, in the lake
- Postgres serves transactions on it with full ACID semantics, and lakehouse engines serve analytics on it, each on its own compute
- Every table in Postgres is available for analytics automatically

![Side-by-side comparison. Left, "CDC pipeline: two databases, two catalogs": Postgres feeds a pipeline that tails the WAL into a second copy that lags behind, and analytics reads that copy. Right, "LTAP: one database, one catalog": Postgres reads and writes, and a lakehouse engine reads, a single copy of the data in lakebase storage.](/images/posts/ccc4aa608cdf.png)

But shared storage only gets you halfway. An engine reading it still has to know which version of each page to read, and which rows on those pages a query is allowed to see, exactly as Postgres would decide. That's what Lakehouse//RT does.

## How Lakehouse//RT reads Lakebase tables

Lakehouse//RTis a real-time analytics engine built to serve low-latency, high-concurrency queries directly on lakehouse tables. It's been around for a while, built for a different job: serving dashboards, applications, and agents fromDeltaandIcebergtables. Now, it can also read Lakebase tables straight from storage.

The main problem it has to solve is consistency. Delta and Iceberg tables are built to be read by analytical engines, but Lakebase storage was built for Postgres. To read it correctly, Lakehouse//RT has to see exactly what Postgres would see: the right version of each page, and only the rows that are visible to the query. And it has to do that without asking Postgres to do the work.

To solve this, Lakehouse//RT  starts each query with a single metadata exchange with Postgres, which tells it which version of the data to read and which transactions are visible. Everything after that happens on Lakehouse//RT's own compute: it reads the pages directly from Lakebase storage, filters out the rows the query shouldn't see, and runs the query.

![Diagram of a Lakehouse//RT query on Lakebase. Postgres sends the catalog, statistics, an MVCC snapshot, and a read LSN to the Lakehouse//RT driver, which plans the query for the executors. Postgres writes WAL to the safekeepers, which feed the pageservers. Executors read recent pages from the pageservers and image layers directly from object storage. Inside each executor, Postgres pages become columnar batches, pass an MVCC filter, and are executed.](/images/posts/dd4be301b051.png)

Three systems take part in every query:

- Lakebase Postgreskeeps running your application's transactions, as usual. Its only role in the query is answering that metadata request.
- Lakehouse//RTsplits the work between a driver, which plans and optimizes the query, and executors, which read Lakebase storage (and any lakehouse tables in the same query) and process the data.
- Unity Catalogmakes Lakebase tables discoverable and controls who can query them. Analytics reads the same tables as the application.

Here's how those three work together when you run an analytical query on a Lakebase table:

1. The query lands on the Lakehouse//RT runtime, which first checks with Unity Catalog that you're allowed to read those tables. It's the same check as for any other Unity Catalog table, with the same Databricks identities and permissions. Once you're cleared, Lakehouse//RT gets short-lived credentials to read Lakebase storage, so nobody has to manage storage credentials by hand.
2. Next, the driver asks Postgres for what it needs to plan the query and read the data consistently: the table definitions, planning statistics, a transaction snapshot, and an LSN. The LSN tells it which version of storage to read, and the snapshot tells it which transactions' results are visible. That one exchange is all Postgres does for the query.
3. With a plan in hand, the executors fetch the pages they need directly from Lakebase storage, taking most of them from object storage and the most recent ones from the pageservers. This is the bulk of the work, and none of it touches Postgres.
4. Finally, each executor decodes the Postgres pages, keeps only the rows the snapshot can see, and runs the filters, joins, and aggregations on its own compute. If the query also references Delta or Iceberg tables, the join happens here too.

Steps 3 and 4 are where the interesting problems are, so let's look at each one more closely:

### Two paths into storage

Lakehouse//RT reads most of a table from object storage, and fills in the most recent changes from the pageservers. The query's LSN tells it exactly where one ends and the other begins.

![Timeline of a table's changes along the LSN axis. Most of the history is already in object storage, which provides bandwidth. Recent commits up to the snapshot LSN come from the pageservers, which provide freshness. Commits made during the query, after the snapshot LSN, aren't included.](/images/posts/e52dc79fd410.png)

This works because, as we saw earlier, the two storage tiers are good at different things:

- Object storage has bandwidth.It holds nearly all of the data, and executors can read many pages from it in parallel, which is what a large scan needs. But pages reach it in the background, after the pageservers have materialized them, so it's always slightly behind.
- Pageservers are fresh.They apply WAL as it arrives, so they always have the newest version of every page. But they're built to serve Postgres's page requests one at a time, with low latency, not to stream an entire table.

An analytical query needs both: the bandwidth to scan a lot of data, and the freshness to include commits from a moment ago.

When a query runs, executors split the work by page:

[翻译失败，原文如下]

- Unchanged pages come from object storage. For pages that haven't changed since they were last materialized, executors read the page image directly from object storage. That's most of the table, and reading it in parallel uses object storage's total bandwidth rather than a single server's.
- Recently changed pages come from the pageservers. For pages that changed after the last materialization, executors ask a pageserver for the page as of the query's LSN, the same GetPage@LSN request Postgres uses. That's a small amount of data.
- The LSN keeps the two in step. Everything committed up to the query's LSN is included, from whichever tier has it. Anything committed after it is outside this query.

Sometimes a pageserver hasn't quite finished processing the WAL a read needs. In that case, the read waits until the pageserver catches up to the query's LSN. This can add a little latency, but compare it with the pipeline above: there's no copy to refresh and no batch to wait for. A commit can be read as soon as it's durable.

### Picking which rows a query sees

We've now explained how we read the right pages, but Lakehouse//RT also has to pick the right version of each row inside those pages, using the same rules Postgres uses.

Postgres keeps several versions of a row while transactions are still using the old ones. This is calledmultiversion concurrency control (MVCC). So a single page can contain, for example, both the old and the new balance of the same account.

This matters for correctness. Imagine a transaction that moves 50 from Alice's account to Bob's, subtracting from one row and adding to the other. A query that sums all balances should see both rows from before the transfer, or both from after it. If it saw only half of the transfer, the total would be wrong.

![Table of four row versions: transaction T1 wrote alice 100 and bob 0, and T2 wrote alice 50 and bob 50. A snapshot taken before T2 sees only T1's versions, and a snapshot taken after T2 sees only T2's. Both totals are 100, so neither snapshot sees half of the transfer.](/images/posts/83a1f457e9d5.png)

The snapshot that Lakehouse//RT gets from Postgres at the start of the query prevents that. It records which transactions had committed when the query started. For every row version it reads, from either storage path, Lakehouse//RT checks it against the snapshot and keeps only the versions that belong to it:

- Committed before the snapshot: visible. The query sees the newest version written by a transaction that had already committed.
- Still in progress: invisible. A transaction that hadn't committed when the snapshot was taken stays hidden, even if it commits while the query runs. If it was updating or deleting a row, the query sees the earlier committed version instead. A later query takes a new snapshot and sees the change.
- Aborted: ignored. A transaction that rolled back contributes nothing.
- Locked rows: still visible. A row lock on its own doesn't hide a row.

Lakehouse//RT also captures the table definitions together with the snapshot. That way it reads the data using the columns and types that were in effect at that same moment, even if someone changes the schema while the query runs.

### Handling long-running queries and VACUUM

The previous section showed how a snapshot decides which rows a query sees. That's simple enough for a query that finishes in a second, but analytical queries can run for minutes, and the application keeps updating and deleting rows the whole time. So what happens to the old row versions a long query still depends on?

On standard Postgres, this is a well-known source of trouble. Old row versions are normally cleaned up byVACUUM, Postgres's maintenance process. But VACUUM can't remove a version that a running query might still need. So a single long analytical query holds back cleanup across the whole database, and dead rows pile up (bloat).

Lakehouse//RT doesn't cause this, for two reasons:

- It doesn't keep a transaction open in Postgres. Its only contact with Postgres is the metadata exchange at the start of the query. After that, it reads storage on its own, so Postgres has no long-running transaction holding VACUUM back.
- Storage keeps the old versions it needs. When VACUUM cleans up a page, the change is recorded in the WAL like any other write. Lakebase storage is versioned, so the page as it was at the query's LSN is still available. Lakehouse//RT keeps reading that version, and VACUUM runs as usual.

The result is the same guarantee a Postgres user expects. Commits that happen after the snapshot don't change what the query sees, however long it runs. The whole query reads from one consistent snapshot, just like a single statement in Postgres.

## Performance

All of this wouldn't be much more than a clever design if it weren't fast. To recap, three parts of the design are what keep Lakehouse//RT on Lakebase performant:

1. An analytical engine does the analytical work.Scans, joins, and aggregations run on Lakehouse//RT's vectorized execution, not Postgres's row-based executor. The difference is biggest on complex multi-way joins with heavy aggregation.
2. Reads go wide.Executors read most of the data from object storage in parallel, using its aggregate bandwidth for large scans. The pageservers only supply the recent pages.
3. Each workload runs on dedicated compute.Postgres hands over a snapshot and some metadata, and nothing else. You size Postgres for your application's transactions and Lakehouse//RT for your analytical load, and neither competes with the other for CPU or memory.

To put some numbers behind this, here’s a benchmark.

### Benchmark setup

We ran the same analytical queries over the same data in two ways: inside Lakebase Postgres, using Postgres's own executor, and on Lakehouse//RT, reading Lakebase storage directly.

- The workload is derived fromTPC-H, the standard decision-support benchmark of 22 analytical queries, at scale factor 10 (SF10), roughly 10 GB of data (it's not an official TPC result)
- Lakebase Postgres ran on a 112 CU instance
- Lakehouse//RT ran on an X-Large cluster
- We measured the median wall-clock time over 5 runs per query

Note that the Lakehouse//RT cluster is larger than the Postgres instance. That's the point: LTAP lets you put massively parallel analytical compute on your operational data without adding load to the database that serves your application.

### Results

The full suite took 5.2 seconds on Lakehouse//RT and 96.4 seconds on Lakebase Postgres, 18.5x faster overall.

![Bar chart of total runtime for 22 TPC-H-derived queries at SF10, as the sum of median times over 5 runs. Lakehouse//RT on Lakebase took 5.2 seconds and Lakebase Postgres took 96.4 seconds, 18.5x faster.](/images/posts/ece5820b24c4.png)

Total runtime is dominated by the slowest queries, so it's important looking at each query on its own.

Lakehouse//RT was faster on 21 of the 22 queries, with the largest gap being on complex joins and aggregations, where Lakehouse//RT was up to 144x faster.

Across all 22 queries, the geometric mean speedup was 5.7x.

![Log-scale bar chart of how much faster Lakehouse//RT on Lakebase is than Lakebase Postgres for each of the 22 TPC-H-derived queries. Lakehouse//RT is faster on 21 of them, with a geometric mean of 5.7x. The largest gains are on Q13 (144x), Q18 (110x), Q17 (37x), Q1 (24x), and Q2 (12x). Postgres is faster on Q19 (0.22x).](/images/posts/6b6170d68ef8.png)

Here's a summary of the queries that stand out. For the full list of all 22, see the appendix at the end of this post or theTPC-H specification.

Query

What it does

Speedup

Pricing summary: scans almost all of lineitem, the biggest table, and aggregates it into a handful of groups

National market share: joins eight tables, filtered down to one part type, one region, and two years

Customer distribution: outer-joins customers with their orders, counts orders per customer, then groups those counts again

[翻译失败，原文如下]

Small-quantity orders: compares each line item with the average quantity for its part, using a correlated subquery over lineitem

Large-volume customers: joins customers, orders, and line items, keeping only orders whose total quantity passes a threshold

Discounted revenue: joins lineitem and part with three selective groups of conditions on brand, container, quantity, and shipping mode

0.22x (Postgres is faster)

Global sales opportunity: finds customers in certain country codes with above-average balances and no orders

- One query was faster on Postgres.Lakehouse//RT doesn't use Postgres indexes today, so it scans the tables a query reads, while Postgres can use an index to go straight to the few rows a selective query needs.
- Joins and aggregations see the most performance gain on Lakehouse//RT.Q13 dropped from 15.8 seconds to 0.1 (144x), Q18 from 47.7 to 0.4 (110x), and Q17 from 10.9 to 0.3 (37x). These queries combine multi-way joins with heavy aggregation, the work a row-at-a-time executor handles worst and a parallel, vectorized engine handles best.
- Large scans also gain performance from bandwidth.Q1 (24x) scans and aggregates most of lineitem, the biggest table. Spreading that read across executors and object storage pays off directly.
- Selective queries see the least impact.Q8 (1.1x) and Q22 (1.7x) do less work overall, so there's less to parallelize, and fixed per-query costs make up a larger share of the runtime: planning, the metadata exchange, and scheduling tasks.

## Analytics on operational data no longer needs a pipeline

For decades, getting fresh analytics on operational data meant choosing between slowing down the database and maintaining a pipeline that creates a second copy. Zero ETL made that pipeline easier to set up, but not cheaper to run or safer to operate. HTAP tried to remove the choice by building one engine for both and never caught on. LTAP removes it at the storage layer, with one copy of the data, the right engine for each workload, and no pipeline in between.

That's only possible because of the lakebase architecture. Lakehouse//RT can read Postgres data without Postgres because compute holds no durable state. It can read a consistent snapshot while the application keeps writing because storage is versioned by LSN. And it can be both fast and fresh because object storage supplies the bandwidth and the pageservers supply the latest commits.

Try it for free on Lakebase Postgres.

## Appendix: TPC-H queries used in the benchmark

All 22 queries are derived from theTPC-H specification. Table includes the speedup of Lakehouse//RT on Lakebase over Lakebase Postgres (median of 5 runs, SF10).

23.8x

Minimum-cost supplier: joins five tables to find, for each part, the supplier with the lowest cost, using a correlated subquery

12.0x

Shipping priority: joins customers, orders, and line items for one market segment and returns the top unshipped orders by revenue

Order priority: counts orders in one quarter that had at least one late line item, by priority

Local supplier volume: joins six tables to compute revenue by nation within one region and year

Revenue change forecast: scans lineitem with range filters on date, discount, and quantity, and sums the result

Volume shipping: joins six tables to compute shipping volume between two nations, by year

Product type profit: joins six tables to compute profit by nation and year for parts matching a name pattern

Returned items: joins four tables to find the top customers by revenue lost to returns in one quarter

Important stock: finds parts whose stock value in one nation exceeds a fraction of the total, using a grouped subquery

Shipping modes: joins orders and line items for two shipping modes and counts late deliveries by order priority

Promotion effect: joins lineitem and part for one month and computes the share of revenue from promoted parts

Top supplier: aggregates revenue per supplier over a quarter and returns the supplier with the highest total

Parts/supplier relationship: counts distinct suppliers per brand, type, and size, excluding suppliers with complaints

36.9x

0.22x (Postgres 4.5x faster)

Potential part promotion: finds suppliers in one nation with excess stock of certain parts, using nested subqueries over lineitem

Suppliers who kept orders waiting: joins lineitem with itself through EXISTS and NOT EXISTS subqueries to find suppliers who delayed shared orders

---

> 本文由AI自动翻译，原文链接：[Running real-time analytics directly on Postgres storage](https://www.databricks.com/blog/running-real-time-analytics-directly-postgres-storage)
> 
> 翻译时间：2026-12-10 16:13
