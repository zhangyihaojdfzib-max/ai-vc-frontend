---
title: Deconstructing Lakebase
title_original: Deconstructing Lakebase
date: '2026-12-28'
source: Databricks Blog
source_url: https://www.databricks.com/blog/deconstructing-lakebase
author: ''
summary: '[翻译失败，原文如下]


  - Lakebase separates Postgres compute from multi-AZ storage that lives in the lake,
  which enables sub-second provisioning, instant zero-c...'
categories:
- 未分类
tags: []
draft: false
translated_at: '2026-12-30T08:56:06.869264'
---

[翻译失败，原文如下]

- Lakebase separates Postgres compute from multi-AZ storage that lives in the lake, which enables sub-second provisioning, instant zero-copy branching, read replicas without data copies, and compute that autoscales down to zero.
- To make that elasticity work inside Postgres, Databricks is contributing to the community effort on dynamic shared buffers, building on the PostgreSQL 19 groundwork with patches that resize shared buffers online and add DynaTable, a shrinkable buffer hash table, without a restart or measurable workload impact.
- With LTAP, unified storage lets data move between Postgres and the lakehouse without pipelines: Spark builds Postgres pages directly to load terabytes in minutes, and Lakehouse//RT reads live Postgres pages in place with full MVCC consistency.

This post is adapted from thistalk at PGConf.EU 2026.

Databricks Lakebaseis a fully managed, serverless PostgreSQL database built on disaggregated storage that lives in the data lake. Separating compute from storage enables sub-second database provisioning,instant zero-copy branching, and compute thatautoscaleswith workload demand. It also introduces new systems-engineering problems inside Postgres and unlocks new architectures for moving data between Postgres and the lakehouse.

This post examines the internals of Lakebase in three parts:

1. The Lakebase architecture:How Lakebase, built on theNeon architecturenow part of Databricks, separates compute from multi-AZ, lake-backed storage.
2. Dynamic shared buffers:Anopen-source PostgreSQL community effortthat Databricks is contributing to, enabling Postgres to resize shared_buffers online without restarting or regressing steady-state performance.
3. LTAP (Lake Transactional/Analytical Processing):How unified storage bridges operational Postgres and lakehouse compute directly through object storage, enabling zero-impact bulk loading viasynced tablesandreal-time analytical reads in place.

The Lakebase architecture:How Lakebase, built on theNeon architecturenow part of Databricks, separates compute from multi-AZ, lake-backed storage.

Dynamic shared buffers:Anopen-source PostgreSQL community effortthat Databricks is contributing to, enabling Postgres to resize shared_buffers online without restarting or regressing steady-state performance.

LTAP (Lake Transactional/Analytical Processing):How unified storage bridges operational Postgres and lakehouse compute directly through object storage, enabling zero-impact bulk loading viasynced tablesandreal-time analytical reads in place.

For a short introduction to LTAP before diving in, watch the explainer:

## Part 1: The Lakebase architecture

Everything that follows builds on how Lakebase decouples Postgres compute from distributed storage.

### Disaggregated compute and storage

Lakebase replaces the traditional monolithic Postgres architecture, where a single server owns both compute and local disk, withdisaggregated compute and multi-tenant distributed storagethat handlesWrite-Ahead Log (WAL)ingestion, replay, and page materialization.

Built on the developer-first foundation of Neon and engineered for enterprise workloads, Lakebase provisions a new cloud Postgres instance in under a second, supports instant branching andsnapshots, and reduces total cost of ownership (TCO) throughserverless autoscalingand native integration with the Databricks lakehouse.

![Lakebase is fully managed, serverless Postgres that separates compute and storage](/images/posts/81ba6a5e7878.png)

### Storage lives in the lake: Safekeepers and Pageservers

Lakebase's disaggregated storage layer consists of two distributed services backed by cloud object storage:

- Safekeepers:Instead of writing WAL records to a local disk, Postgres compute streams WAL to a fleet of Safekeepers distributed across three availability zones (AZs). Every committed transaction is multi-AZ durable at this layer.
- Pageservers:Once WAL records are durable on the Safekeepers, they are streamed to Pageservers, which continuously replay WAL to reconstruct base Postgres pages and serve page reads to compute.
- Cloud object storage:Pageservers persist materialized pages into object storage (such as Amazon S3) as immutable layer files for long-term durability.

In short, transactions become durable at the Safekeeper layer, and materialized pages become durable in object storage. Today, Lakebase stores these pages in the lake as layer files. On our roadmap is lossless transcoding, which converts Postgres rows into an open columnar format directly in object storage so analytical engines canquery them without ETL pipelines.

![Lakebase storage lives in the lake (lossless transcoding into open columnar formats is on our roadmap)](/images/posts/31cd7159320d.png)

### Read replicas that share storage

Because storage is disaggregated, Lakebase can attachread replicasdirectly to the primary's shared storage. Adding a read node to a multi-terabyte database requires no data copy. A new reader adds only compute, not storage.

In this architecture,Safekeepers act as a WAL distribution service. When the primary Postgres compute writes WAL to the Safekeepers, the Safekeepers stream that WAL both to the Pageservers and directly to attached read nodes.

In a traditional Postgres read replica, every incoming WAL record must be replayed and written out to the replica's independent local disk. In Lakebase, read nodes do not materialize pages to disk because they read base pages from shared storage. Instead, read-node WAL replay serves two lightweight purposes: advancing the replica's Log Sequence Number (LSN) and updating pages already resident in its buffer cache. If an incoming WAL record references a page not currently in cache, the read node simply discards it.

Lakebase read replicas are asynchronous: they trail the primary by a small lag while maintaining a consistent point-in-time snapshot.

### Following the durability path

A single transaction commit in Lakebase follows a five-step durability path:

1. A client modifies a row and issues COMMIT.
2. Postgres modifies the page in memory and generates the corresponding WAL records.
3. The WAL is staged and streamed in parallel to three Safekeepers across three AZs.
4. The Safekeepers persist the WAL using aquorum protocol. Once at least two AZs acknowledge durable writes, Postgres returns the transaction as committed without waiting on object storage.
5. The third Safekeeper catches up asynchronously while quorum durability is already guaranteed.

A client modifies a row and issues COMMIT.

Postgres modifies the page in memory and generates the corresponding WAL records.

The WAL is staged and streamed in parallel to three Safekeepers across three AZs.

The Safekeepers persist the WAL using aquorum protocol. Once at least two AZs acknowledge durable writes, Postgres returns the transaction as committed without waiting on object storage.

The third Safekeeper catches up asynchronously while quorum durability is already guaranteed.

![Following one transaction to its durability wait: the backend waits until WAL through the commit record is durable](/images/posts/92c7ddb132b0.png)

![A durable majority completes the commit](/images/posts/c300df97fe91.png)

### A note on local storage and durability

Every committed write in Lakebase is multi-AZ durable by default, meaning the commit path always crosses availability zones.

When benchmarking against traditional Postgres deployments on local NVMe storage, it is important to separate raw disk speed from durability guarantees. Writing to local NVMe is fast, but durability is confined to a single node: lose the node, and you lose uncommitted or unreplicated data. Achieving comparable AZ-failure resilience requires synchronous streaming replication across multiple AZs, which reintroduces cross-AZ network latency into the commit path. Evaluating database latency accurately requires comparing systems at equivalent durability and availability levels.

[翻译失败，原文如下]

### Storage stays available across availability zones

Lakebase extends the samemulti-AZ availability and durability modelto the read path. Across three AZs, Pageservers cache and apply WAL while three Safekeepers hold durable write logs. If an entire AZ fails, Lakebase fails over to a warm Pageserver in a surviving AZ while two Safekeepers maintain write quorum. Meanwhile, materialized page layers reside in object storage, which is inherently multi-AZ available.

### Pageservers: a two-dimensional key space with WAL history

Rather than implementing a simple get_page operation against static disk blocks, Lakebase Pageservers implementget_page_at_lsn. Every page read is addressed in two dimensions:

- Page key (x-axis): Identifies the specific Postgres page (similar to a key-value lookup).
- LSN (y-axis): Identifies the exact point-in-time version of that page in WAL history.

Page key (x-axis): Identifies the specific Postgres page (similar to a key-value lookup).

LSN (y-axis): Identifies the exact point-in-time version of that page in WAL history.

Internally, each Pageserver is structured as aLog-Structured Merge-tree (LSM tree). Incoming WAL is retained in delta layers without rewriting full pages on every record, and background compaction merges layers into new page images to bound read-reconstruction cost. These immutable layers are what get persisted to object storage.

![Pages live in key space and WAL history. A page key plus an LSN identifies a version, WAL ingestion retains changes without building a full page for every record, and compaction writes new images that shorten reconstruction](/images/posts/b3a9964b612f.png)

### Branching

The Pageserver's multi-layer, LSN-indexed design directly enablespoint-in-time readsand instant, zero-copy branching.

A production database tracks a primary timeline of LSNs. When youcreate a development or schema-migration branchfrom a specific LSN, Lakebase does not copy data. The new branch shares all existing historical layers with the parent timeline viacopy-on-write storageand begins recording its own divergent LSN history from that point forward. Subsequent writes to production advance the parent timeline without affecting the isolated branch.

![Branches are ephemeral and zero-copy—production and a schema-migration branch both start from the main dataset.](/images/posts/10eff3f70e3a.png)

### Autoscaling and scale to zero

On the compute layer, Lakebase runs Postgres inside isolated microVMs with strong security boundaries. Rather than provisioning fixed-size instances, users configureminimum and maximum compute bounds; Lakebaseautoscales CPU and memoryrapidly to match active workload demand. When a database is idle,compute scales to zero, stopping compute billing entirely, and wakes back up quickly on the next connection.

![Autoscaling between a configurable minimum and maximum, and scaling to zero when the database is idle](/images/posts/012ea6217cd0.png)

## Part 2: Dynamic shared buffers

From the outside, autoscaling is straightforward: the microVM receives more CPU and RAM. Inside PostgreSQL, utilizing that memory is harder. Postgres needs shared buffers that can grow and shrink while the database is live.

### Why scaling compute isn't enough

Dynamically adding RAM to a VM does not automatically give PostgreSQL more buffer cache. Without online resizing, you have scaled the host compute, but Postgres itself remains constrained to the memory size it was booted with. Making autoscaling effective requires dynamic shared buffers.

### A quick review of Postgres shared buffers

PostgreSQL allocatesshared memoryso all backend processes can access a common cache of data pages. That shared memory consists of four main components:

- Buffer pool: Thepage-sizedmemory frames where Postgres reads and modifies rows.
- Buffer descriptors: Metadata arraysdescribing the contents and state of each buffer.
- Buffer lookup hash table: Buckets and elements mapping page tags to buffer frames.
- Auxiliary shared structuressupporting buffer management.

Buffer pool: Thepage-sizedmemory frames where Postgres reads and modifies rows.

Buffer descriptors: Metadata arraysdescribing the contents and state of each buffer.

Buffer lookup hash table: Buckets and elements mapping page tags to buffer frames.

Auxiliary shared structuressupporting buffer management.

In stock PostgreSQL today, all of these structures are sized once at startup via theshared_buffersGrand Unified Configuration (GUC) parameter and cannot be resized without a restart.

### What it takes to make shared buffers dynamic

Delivering dynamic shared buffers in PostgreSQL requires five capabilities:

- OS memory reclamation:Shared memory management capable of returning unused physical pages back to the operating system.
- Online pool resizing:Growing and shrinking the core buffer and descriptor arrays dynamically.
- Concurrent backend coordination:Safely resizing while active backends read, write, and pin buffers.
- A resizable buffer hash table:A lookup table that shrinks alongside the buffer pool rather than holding dead memory.
- Zero steady-state regression:Buffer access is one of Postgres's hottest code paths; dynamic support cannot add overhead when the system is not actively resizing.

OS memory reclamation:Shared memory management capable of returning unused physical pages back to the operating system.

Online pool resizing:Growing and shrinking the core buffer and descriptor arrays dynamically.

Concurrent backend coordination:Safely resizing while active backends read, write, and pin buffers.

A resizable buffer hash table:A lookup table that shrinks alongside the buffer pool rather than holding dead memory.

Zero steady-state regression:Buffer access is one of Postgres's hottest code paths; dynamic support cannot add overhead when the system is not actively resizing.

### A community effort

Dynamic shared buffers is an ongoing PostgreSQL community initiative. The current design began in 2024 with aninitial proposalfromDmitry Dolgov, followed byseveral design iterationsin collaboration withAshutosh Bapat.

In 2026,Heikki Linnakangasvalidated and refined the shared memory model, and foundational primitives for shared memory allocation and shrinking werecommitted for PostgreSQL 19.

Followingdiscussions with Ashutosh Bapat at PGConf.dev 2026, the Databricks team contributed two complementary patches to build directly on the PG19 groundwork:

- Shared buffer resizing:Advances the existing community proposal to resize the core buffer structures online, rather than introducing a competing design.
- A resizable hash table (DynaTable):Addresses a gap in earlier proposals by making the buffer lookup table itself shrinkable, and can ship independently as a standalone improvement to Postgres's hash table infrastructure.

### Managing shared memory: mmap, madvise, and mprotect

The new design introduces a static GUC, max_shared_buffers, which defines the upper ceiling for shared buffers rather than the active allocation. Physical memory behind this ceiling is managed via three Linux system calls:mmap,madvise, andmprotect.

At startup, Postgres uses mmap to reserve the entire virtual address space required for max_shared_buffers, without backing it with physical memory pages. Early community proposals explored per-backend address spaces with pointer indirection, which added substantial complexity. Reserving a single unified virtual address space eliminates that indirection and preserves Postgres's existing shared memory semantics.

During boot, Postgres calculates the minimum memory required for static shared structures (such as max_connections) plus the initial shared_buffers size, and backs only that range with physical pages. At runtime, when the resize control function is invoked:

[翻译失败，原文如下]

- To grow:Postgres calls madvise(MADV_POPULATE_WRITE) to back additional address ranges with physical OS pages.
- To shrink:Postgres calls madvise(MADV_REMOVE) to release the physical backing pages back to the OS.

To grow:Postgres calls madvise(MADV_POPULATE_WRITE) to back additional address ranges with physical OS pages.

To shrink:Postgres calls madvise(MADV_REMOVE) to release the physical backing pages back to the OS.

Because the virtual address space never moves, core Postgres data structures remain largely unchanged. We are simply plugging and unplugging physical memory behind them. To prevent backends from accidentally accessing unbacked address space during a resize, each backend uses mprotect to enforce page-level access permissions (PROT_NONE, read-only, or read-write) in lockstep with memory population and removal.

![Reserve the full address space at startup, then populate and remove the physical memory behind it as compute scales up and down](/images/posts/b0bca0d399a6.png)

### How the shared buffer data structures are laid out

PostgreSQL shared buffers are fast because their layout is simple: flat arrays indexed from 0 to N (now max_shared_buffers). A buffer is addressed directly by its array slot: buffer descriptor 7 always maps to buffer frame 7. The descriptor tracks page identity and runtime state (dirty/clean status, I/O state, locks, and pin count), while the buffer frame holds the 8 KB Postgres page.

Alternative proposals considered allocating segmented groups of arrays on each resize. The settled design preserves Postgres's flat array layout and simply tracks how much of each array is currently populated versus reserved.

### Growing

Growing the buffer pool is straightforward. To expand from 100 to 1,000 buffers, Postgres first calls madvise(MADV_POPULATE_WRITE) to back slots 100 through 1,000 with physical pages, updates mprotect permissions, and publishes the expanded upper bound so backends can immediately allocate into the new range.

### Shrinking

Shrinking is more intricate because active backends may currently hold references to pages in the retiring range. Shrinking from 1,000 buffers down to 100 proceeds in four coordinated stages:

1. Halt new allocations:Backends stop placing newly read pages into the retiring range (slots 100–1,000).
2. Drain unpinned buffers:Once all backends acknowledge the lower ceiling, Postgres walks the retiring range and evicts unpinned buffers.
3. Wait for pinned buffers:During query execution, a backend acquires abuffer pinto hold a direct C pointer into a page's tuples, guaranteeing that neither vacuum nor cache eviction can relocate the memory underneath it. Rather than aborting active queries, Postgres runs eviction passes on unpinned pages and waits for existing pinners to release their pins naturally.
4. Protect and unplug:Once all pins in the retiring range clear, every backend applies mprotect to block access to slots 100–1,000, and Postgres calls madvise(MADV_REMOVE) to return the physical memory to the OS.

Halt new allocations:Backends stop placing newly read pages into the retiring range (slots 100–1,000).

Drain unpinned buffers:Once all backends acknowledge the lower ceiling, Postgres walks the retiring range and evicts unpinned buffers.

Wait for pinned buffers:During query execution, a backend acquires abuffer pinto hold a direct C pointer into a page's tuples, guaranteeing that neither vacuum nor cache eviction can relocate the memory underneath it. Rather than aborting active queries, Postgres runs eviction passes on unpinned pages and waits for existing pinners to release their pins naturally.

Protect and unplug:Once all pins in the retiring range clear, every backend applies mprotect to block access to slots 100–1,000, and Postgres calls madvise(MADV_REMOVE) to return the physical memory to the OS.

In practice, once the coordination protocol is in place, shrinking the buffer and descriptor arrays turns out to be the cleanest part of the project. The harder bottleneck is the buffer lookup hash table.

### The buffer table: from DynaHash to DynaTable

PostgreSQL currently usesDynaHash, a general-purpose, bucket-splitting hash table, for itsbuffer lookup table. Although the buffer table is one of the hottest paths in Postgres, DynaHash is poorly suited to it and very difficult to shrink.

Leaving DynaHash statically sized at max_shared_buffers (as earlier patch sets did) creates severe memory overhead when a database scales down. For a system configured with a high max_shared_buffers that scales down to 1 GB of active shared buffers, DynaHash consumes an unacceptable share of memory:

max_shared_buffers

DynaHash Memory Footprint

Overhead at 1 GB Active shared_buffers

< 10 MB

64 MB

64 GB

512 MB

Spending 512 MB on a hash table to index 1 GB of active buffers is untenable for serverless autoscaling. To solve this, Databricks internDhruv AronimplementedDynaTable, a shrinkable hash table tailored to the linear-array pattern of shared buffers.

In DynaHash, most memory is consumed by scattered ~48-byte elements linked via C pointers and managed through free lists. DynaTable eliminates free lists and pointer chasing entirely by aligning hash elements 1-to-1 with the buffer array: buffer frame 7, buffer descriptor 7, and hash element 7 all share the same array index.

Like DynaHash, DynaTable uses closed addressing with overflow chains, but bucket heads and chain links store integer array indexes rather than C pointers (with -1 marking the end of a chain). Because elements live in a contiguous array indexed by buffer ID, shrinking DynaTable from 9 buffers to 5 requires only lowering the max entry index and unplugging the memory behind slots 6 through 9, matching the exact madvise/mprotect mechanism used for the buffers themselves.

![DynaTable layout. Buckets and entries reference each other by array index, and entries[x] always describes the page in buffer frame x](/images/posts/da991bf5266c.png)

Eliminating pointer chasing and free-list maintenance also improves raw lookup and mutation latency in microbenchmarks:

- Lookups:23% faster, dropping from 20 ns to 16 ns (saving 11 CPU cycles per lookup).
- Inserts and deletes:Substantially faster, as DynaTable avoids linked-list pointer manipulation and free-list allocation overhead.

Lookups:23% faster, dropping from 20 ns to 16 ns (saving 11 CPU cycles per lookup).

Inserts and deletes:Substantially faster, as DynaTable avoids linked-list pointer manipulation and free-list allocation overhead.

While the end-to-end query impact varies by workload, DynaTable achieves full shrinkability while making one of Postgres's hottest paths faster rather than slower. We havesubmitted the patch to the PostgreSQL mailing listand are collaborating with Ashutosh Bapat and Heikki Linnakangas totarget PostgreSQL 20. All of Databricks' work on dynamic shared buffers is being developed in the open.

![DynaTable vs. DynaHash primitive performance, in nanoseconds per operation (CPU cycles in parentheses)](/images/posts/dc9770190e3c.png)

### Performance impact of resizing

To verify that online resizing meets our zero-regression requirement, we ran continuouspgbenchworkloads across both a 4 GB to 64 GB grow operation and a 64 GB to 4 GB shrink operation.

Across both resize windows, throughput remained within normal baseline jitter, dipping to a minimum of 0.94 of the pre-resize mean during growth, with no discernible degradation during shrink. Growing and shrinking the buffer pool and DynaTable introduces no measurable disruption to active queries.

## Part 3: LTAP

Dynamic shared buffers make the compute layer elastic. Part 3 returns to the storage layer: because Lakebase persists PostgreSQL pages in cloud object storage,operational Postgres and lakehouse compute can share data directlywithout moving it through traditional ingestion pipelines.

[翻译失败，原文如下]

This capability underpinsLTAP (Lake Transactional/Analytical Processing), Lakebase's architecture for unifying lakehouse data and live Postgres workloads over shared object storage.

### Bulk loading lake data into Postgres

A common operational pattern is feature serving: teams maintain massive datasets in open lakehouse formats (such asDelta LakeorApache Iceberg) and need to load a gold-layer subset into Postgres to serve millisecond-latency point lookups for online applications.

Traditionally, bulk loading from the lake requiresApache Sparkto run parallel reads and execute parallelCOPYoperations into the live Postgres primary. Postgres must parse incoming rows, construct heap pages, update indexes, generate and flush WAL, and push writes to storage, all while simultaneously serving latency-sensitive production queries. Because this ingestion tax competes directly with live application traffic, engineering teams are typically forced to schedule bulk loads during off-peak maintenance windows.

### Flipping it: building Postgres pages in Spark

In the LTAP architecture, Lakebase solves this withsynced tables: tables whose underlying Postgres pages are constructed offline in Spark and attached directly to Postgres via object storage, bypassing the primary writer entirely.

Rather than pushing rows through the front door via COPY, Spark executors run a sandboxed Postgres engine to read the lakehouse dataset and build native Postgres heap pages and primary key indexes directly. Spark writes those constructed page files straight into cloud object storage.

To expose the new data without disrupting live traffic, Lakebase coordinates metadata across Postgres and the Pageservers:

1. Before Spark builds the pages, Lakebase creates a hidden table in Postgres and obtains its Object Identifier (OID), which Spark embeds into the generated page structures.
2. Once Spark deposits the finished page files in object storage, Lakebase notifies the Pageservers to register and cache the new files.
3. Inside Postgres, Lakebase atomically swaps the live table's data usingATTACH PARTITIONandDETACH PARTITION.

Before Spark builds the pages, Lakebase creates a hidden table in Postgres and obtains its Object Identifier (OID), which Spark embeds into the generated page structures.

Once Spark deposits the finished page files in object storage, Lakebase notifies the Pageservers to register and cache the new files.

Inside Postgres, Lakebase atomically swaps the live table's data usingATTACH PARTITIONandDETACH PARTITION.

Applications see the new snapshot instantaneously with zero downtime, fast load times, and zero compute or WAL load placed on the active Postgres primary.

![With LTAP, the primary becomes a client of storage. Spark builds Postgres state, and the primary only publishes it](/images/posts/5b797987a8bb.png)

### No impact on Postgres, and much faster

Comparing CPU, memory, and WAL bandwidth during a traditional COPY import versus an LTAP synced-table load shows the difference: COPY drives heavy resource consumption on the primary, while LTAP registers no measurable load on Postgres.

Bypassing the primary writer also reduces load times from hours to minutes:

Workload

Traditional Method

LTAP Synced Tables

Internal benchmark (1 TB)

8 hours (COPY)

4 minutes

Production customer (~1B rows)

> 8 hours (JDBC pipeline)

10 minutes (zero impact on live Postgres)

![Results from an internal benchmark and a customer. Lakebase LTAP loads terabytes in minutes instead of hours](/images/posts/4e06b901901f.png)

### Shared storage works in both directions

Because Lakebase stores Postgres pages in shared object storage, data flow works in both directions: Spark can write Postgres pages into the lake, and analytical engines can read live Postgres pages directly out of it.

Lakehouse//RT, Databricks' real-time data warehouse engine, reads Postgres pages directly from object storage and Pageservers while coordinating with the Postgres primary to deliver up-to-date, transactionally consistent analytical queries.

Most Postgres-lakehouse integrations, such aspg_duckdb, pull lakehouse dataintoPostgres to execute analytics locally. When you already run a distributed data warehouse for large analytical workloads, LTAP flips the direction: it brings live Postgres data directly into the warehouse engine without copying or duplicating storage.

### Reading Postgres data in place

In a traditional architecture, querying operational Postgres data from a data warehouse requiresChange Data Capture (CDC) or mirroring pipelines, introducing operational overhead and replication lag.

With LTAP, Lakebase compute handles OLTP writes to shared storage, and Lakehouse//RTreads those pages in place. The analytics engine parses native Postgres page layouts directly and applies PostgresMulti-Version Concurrency Control (MVCC)visibility rules to filter rows, delivering fresh, consistent analytical reads with no sync pipelines.

![Same storage foundation, opposite direction: analytics comes to the data](/images/posts/3f10590d0973.png)

### MVCC snapshots for correct, consistent reads

Reading live Postgres pages safely requires more than reading storage at a given Log Sequence Number (LSN). Pages at a specific LSN can still contain uncommitted or aborted tuples, and determining which rows are visible requires consulting Postgres transaction state, including the commit log (CLOG).

To guarantee transactional consistency without burdening the primary, Lakehouse//RT performs a lightweight metadata-only handshake with Postgres before scanning storage:

1. The Lakehouse//RT driver requests table catalog metadata, statistics, a read LSN, and an MVCC snapshot.
2. This MVCC snapshot is a small metadata structure containing active transaction IDs (XIDs) and visibility boundaries, so no data is copied.
3. Lakehouse//RT reads the underlying pages directly from Pageservers and object storage, applying full Postgres MVCC filtering to return an accurate, transactionally consistent result set.

The Lakehouse//RT driver requests table catalog metadata, statistics, a read LSN, and an MVCC snapshot.

This MVCC snapshot is a small metadata structure containing active transaction IDs (XIDs) and visibility boundaries, so no data is copied.

Lakehouse//RT reads the underlying pages directly from Pageservers and object storage, applying full Postgres MVCC filtering to return an accurate, transactionally consistent result set.

![Postgres gives the Lakehouse//RT driver the catalog, statistics, an MVCC snapshot, and a read LSN. The data itself comes from Pageservers and object storage](/images/posts/8d1ae51cc83e.png)

### Performance: TPC-H

To evaluate analytical query performance on live operational data, we benchmarkedTPC-H(SF10) across three configurations, normalized to Lakehouse//RT executing on native Delta Lake tables:

Execution Engine & Storage Format

Relative Total Query Time (Lower is Better)

Lakehouse//RT on Delta Lake(native columnar)

Lakehouse//RT on live Postgres pages(LTAP)

PostgreSQL(row-oriented execution)

While reading row-oriented Postgres pages is slower than native columnar Delta Lake execution, Lakehouse//RT on live Postgres storage runs 10x faster than executing the same queries directly on Postgres, enabling teams to join lakehouse tables with live operational Postgres data in a single engine without ETL pipelines.

![TPC-H SF10 total query time, relative to Lakehouse//RT on Delta. Lower is better](/images/posts/3164d4e8e9f4.png)

## Wrapping up

Separating compute from storageis what gives Lakebase its serverless developer experience: sub-second Postgres provisioning, instant zero-copy branches, and compute that autoscales down to zero. It also drives core improvements inside PostgreSQL itself and unlocks direct storage-level integration with the lakehouse.

[翻译失败，原文如下]

- Dynamic shared bufferssolve the compute side inside Postgres, allowing a running instance to grow and shrink shared_buffers as compute scales, with no restart and no measurable workload disruption. Built on the PostgreSQL 19 groundwork, Databricks' shared buffer resizing and DynaTable patches are beingdeveloped in the open on pgsql-hackers.
- LTAPsolves the data movement side. Because Postgres and the lakehouse share object storage, data moves in both directions without pipelines: Spark writes Postgres pages directly to load terabytes in minutes via synced tables, and Lakehouse//RT reads live Postgres pages in place with full MVCC visibility. This eliminates duplicate copies and CDC lag.

To try Lakebase,get started with Databricks Lakebase.

Lakebase

---

> 本文由AI自动翻译，原文链接：[Deconstructing Lakebase](https://www.databricks.com/blog/deconstructing-lakebase)
> 
> 翻译时间：2026-12-30 08:56
