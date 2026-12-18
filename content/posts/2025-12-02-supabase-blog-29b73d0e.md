---
title: Introducing Supabase Pipelines
title_original: Introducing Supabase Pipelines
date: '2025-12-02'
source: Supabase Blog
source_url: https://supabase.com/blog/introducing-supabase-pipelines
author: ''
summary: '[翻译失败，原文如下]


  Update: October 2, 2026.BigQuery, ClickHouse, DuckLake, and Snowflake are now available
  in public alpha. The destination early-access for...'
categories:
- 未分类
tags: []
draft: false
translated_at: '2026-12-18T07:37:09.864696'
---

[翻译失败，原文如下]

Update: October 2, 2026.BigQuery, ClickHouse, DuckLake, and Snowflake are now available in public alpha. The destination early-access form has been retired. To get started, see thedestination guides. The original announcement follows.

Today we're introducingSupabase Pipelines: managed change-data-capture pipelines that replicate your Postgres tables to analytical destinations in near real time.

Pipelines reads changes from your Postgres database and writes them to supported destination systems. It uses logical replication to capture inserts, updates, deletes, and truncates as they happen.Setup takes minutes in the Supabase Dashboard.

The first supported destination is Google BigQuery.

Pipelines is powered by the open-source Supabase ETL engine. You can find the code on GitHub atgithub.com/supabase/etl.

## Why separate OLTP and OLAP?

Postgres is excellent for transactional workloads like reading a single user record or inserting an order. But when you need to scan millions of rows for analytics, Postgres slows down.

Analytical systems are designed for this. They can aggregate massive datasetsorders of magnitude faster, compress data more efficiently, and handle complex analytical queries that would choke a transactional database.

Pipelines gives you the best of both worlds: keep your app fast on Postgres while unlocking analytics on purpose-built systems.

## How it works

Pipelines captures the changes selected by your Postgres publication and delivers them to your analytics destination in near real time.

Here's how:

1. You create a Postgres publication that defines which tables to replicate
2. You add a destination that connects the publication to an analytical system
3. The pipeline reads changes from the publication through a logical replication slot
4. Changes are batched and written to your destination
5. Your data is available for querying in the destination

You create a Postgres publication that defines which tables to replicate

You add a destination that connects the publication to an analytical system

The pipeline reads changes from the publication through a logical replication slot

Changes are batched and written to your destination

Your data is available for querying in the destination

The pipeline starts with an initial sync of your selected tables, then begins ongoing replication. Changes are batched, so replication latency depends on source activity, network conditions, and destination throughput.

## Setting up Pipelines

You configure Pipelines entirely through the Supabase Dashboard.No code required.

### Step 1: Create a publication

A publication defines which tables to replicate. You create it with SQL or via the UI:

### Step 2: Enable Pipelines

Navigate toDatabasein your Supabase Dashboard. Select thePipelinestab, clickAdd destination, choose a Pipelines destination, and clickEnable Pipelines.

### Step 3: Configure the destination

Configure your destination details, choose a publication, and clickCreate and start pipeline.

### Step 4: Monitor your pipeline

The Dashboard shows pipeline status and lag. You can start, stop, restart, or delete pipelines from the actions menu.

## Available destinations

Our goal with Pipelines is to let you connect your existing data systems to Supabase. We're actively expanding the list of supported destinations. The first supported destination is Google BigQuery.

BigQuery is Google's serverless data warehouse, built for large-scale analytics. It handles petabytes of data and integrates well with existing BI tools and data pipelines.

When you replicate to BigQuery, Pipelines handles the ongoing change delivery so your analytical system stays up to date.

## Adding and removing tables

You can modify which tables are replicated after your pipeline is running.

To add a table:

To remove a table:

After changing your publication, restart the pipeline from the Dashboard actions menu for the changes to take effect.

Note:The pipeline does not remove data from your destination when you remove a table from a publication. This is by design to prevent accidental data loss.

## When to use Pipelines vs read replicas

Read replicas and Pipelines solve different problems.

Read replicashelp when you need to scale concurrent queries, but they're still Postgres. They don't make analytics faster.

Pipelines moves your data to systems built for analytics, keeping heavy analytical queries away from your production database. Query performance, storage format, compression, and destination costs depend on the destination you choose.

You can use both: read replicas for application read scaling, Pipelines for analytics.

## Things to know

Replication with Pipelines has a few constraints to be aware of:

- BigQuery requires every source table to have a primary key, and the publication must include its columns
- Generated columns are not supported
- Custom data types are replicated as strings
- Schema change support is currently in beta and limited to the supported BigQuery changes
- Data is replicated as-is, without transformation
- During the initial sync, changes continue accumulating in the WAL and are applied as each table catches up

## Pricing

Pipelines is billed for configured pipeline hours and Postgres row data processed during initial sync and ongoing replication. SeePipelines pricingfor the measurement definition, current rates, and billing examples. Destination-provider charges, such as BigQuery charges from Google Cloud, are separate.

## Get started

Supabase Pipelines is currently in public alpha.Follow thesetup guideto create a pipeline in the Dashboard.

If you want to dive into the code,the underlying Supabase ETL engine is open sourceand written in Rust. Check out the repository atgithub.com/supabase/etl.

Note:Supabase ETL is now Supabase Pipelines. This video was recorded before the rename; Supabase ETL now refers to the underlying engine that powers Pipelines.

---

> 本文由AI自动翻译，原文链接：[Introducing Supabase Pipelines](https://supabase.com/blog/introducing-supabase-pipelines)
> 
> 翻译时间：2026-12-18 07:37
