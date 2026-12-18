---
title: Accelerating Full-Text Search in the Lakehouse with Search Optimization
title_original: Accelerating Full-Text Search in the Lakehouse with Search Optimization
date: '2026-12-18'
source: Databricks Blog
source_url: https://www.databricks.com/blog/accelerating-full-text-search-lakehouse-search-optimization
author: ''
summary: '[翻译失败，原文如下]


  - Search Optimization is now generally available. It reduces the latency of selective
  substring and word searches on text columns in Unit...'
categories:
- 未分类
tags: []
draft: false
translated_at: '2026-12-18T07:37:02.656347'
---

[翻译失败，原文如下]

- Search Optimization is now generally available. It reduces the latency of selective substring and word searches on text columns in Unity Catalog managed tables by up to 95% on a 1TB+ table.
- One ALTER TABLE statement turns it on. Databricks chooses how to speed up the searches, and Predictive Optimization keeps that up to date in the background.
- Queries withsearch_substring,search_word,contains,startswith,endswith,LIKE, andILIKEget faster without being rewritten.

We're excited to announce the general availability ofSearch Optimization. It speeds up searches for specific words and substrings in text columns ofUnity Catalogmanaged tables. Search for an error code, a trace ID, or a phrase across billions of log lines, and Databricks will read only the data that might contain a match, so queries return faster.

## Finding a needle in the lakehouse

Many important questions about your data come down to text. Which requests failed with this error? Where else did this transaction ID show up? Which support tickets mention this product defect? The answer is often a handful of rows hidden in terabytes of logs, events, or documents.

![find the needle](/images/posts/4ab285a7e093.gif)

We see teams run these lookups in many areas:

- Observability and troubleshooting:Tracing a request ID or exception message across application and infrastructure logs.
- Compliance and audit:Finding records that reference a customer, contract, or case number.
- Customer support analytics:Finding tickets and chat transcripts that mention a specific product, feature, or failure.

These searches are selective: the pattern shows up in only a small fraction of the data. Partitioning and clustering help narrow a query by time or other columns, but they can't tell where a word or phrase appears inside free-form text. To keep lookups fast, teams build workarounds: they parse values like IDs and error codes into separate columns, or maintain their own lookup tables.

Search Optimization brings fast text search to the tables you already have. You turn it on for a text column, and searches on that column run faster across the table, with no extra pipelines or lookup tables to maintain.

## Enable Search Optimization with one statement

You enable Search Optimization on a column by naming the kind of search you want to speed up:

The statement that enables Search Optimization returns right away.Predictive Optimizationbuilds the Search Optimization in the background. Queries continue to return the correct results all the time.

There are two search modes:

- SUBSTRINGmatches text anywhere in a value. It speeds upsearch_substring,contains,startswith,endswith,LIKE, andILIKE. Patterns need at least 5 characters. This is the default option.
- WORDmatches whole words, split at Unicode word boundaries. It speeds upsearch_word. Words need at least 3 characters.

A column can use both modes. Search Optimization works on STRING columns with UTF8_BINARY collation and on searchable fields inside VARIANT, STRUCT, ARRAY, and MAP columns.

You state what you want to optimize for, and Databricks decides how to make it fast. It picks which supporting data structures to build, such as search indexes, and it can decide that none are needed. It can also change that choice later without any change to your queries.

![how search optimization works](/images/posts/8da4d6bf32b2.gif)

## Accelerate queries by 20× or more

With Search Optimization, queries return the same results while reading significantly less data. At scale, that reduction in scanning can translate into substantial performance gains: for example, on 1 TB+ datasets, queries can run over 20x faster or up to 95% lower latency. The speedup depends on how selective the pattern is. The fewer rows that match, the more data a query can skip.

![search optimization](/images/posts/4d8b9183a6db.png)

## Work with your existing SQL functions

Search Optimization doesn't make you learn a new query language. Filters that dashboards, alerts, and notebooks already use get faster once you turn on SUBSTRING Search Optimization on the column:

Two new SQL functions,search_substringandsearch_word, give you exact control over the search mode and case sensitivity:

## Always correct, maintained for you

Tables change all the time. Predictive Optimization keeps Search Optimization up to date as rows are added and deleted. SeePO documentationfor more details.

Freshness never affects correctness. Data written after the last maintenance run is still scanned, so every query returns complete results while the newest data catches up.

![new rows are searchable immediately](/images/posts/57c177d4bcdf.gif)

Search Optimizationis fully visible. When Databricks builds a search index for a table, you can inspect it and track its cost with tools you already use:

- DESCRIBE TABLE EXTENDEDlists the table's indexes in its # Indexes section.
- DESCRIBE INDEXshows the index's size, the latest table version it covers, and its staleness percentage: the share of rows written or deleted since the last refresh.
- Thesystem.storage.predictive_optimization_operations_historysystem table records every maintenance operation and its estimated DBUs.

## Example: Troubleshooting a service from its application logs

Suppose a payment service starts returning errors for some customers, and support shares a request ID from one of the failed calls. The service's logs land inmain.observability.app_logs, a managed Delta table with anevent_timetimestamp, aservicecolumn, and a free-formmessagecolumn.

First, set up the table once. Search Optimization needs row tracking and a partitioned or clustered table. Clustering by a timestamp also removes the 1 TB size limit for tables that aren't clustered by date or time.

Next, turn on substring search mode for message:

To follow the request across every service, an engineer runs a substring search:

The team's existing dashboard query,message LIKE '%circuit breaker open%', also runs faster without any change.

## Moving from full-text search indexes

If you used the full-text search index preview (CREATE SEARCH INDEX), Search Optimization replaces it. TheCREATE SEARCH INDEXsyntax is no longer supported. To migrate, please drop the existing indexes (DROP INDEX), turn on Search Optimization on the same columns, and switch your queries to search_substring and search_word. See themigration guide.

## What’s Next

In the future, we plan to introduce more Search Optimization modes, including but not limited to ENTITY searches (faster lookups for IPs, UUIDs, emails, and URLs). That will bring additional speedups for the already existingsearch_ipfunction.

## Get started

Search Optimization is generally available on Databricks Runtime 19 and above. To use it, you need:

- A Unity Catalog managed Delta or Iceberg table that is partitioned or clustered.
- Row tracking and Predictive Optimization turned on for the table.
- SELECT and MODIFY on the table.

Then run ALTER TABLE ... ALTER COLUMN ... ENABLE SEARCH OPTIMIZATION. See thedocumentationfor the full requirements and examples, along with thesearch_substringandsearch_wordfunction reference.

If you have feedback or questions, reach out to your Databricks account team.

### Which queries can benefit from Search Optimization?

search_substring,contains,startswith,endswith, andLIKEget faster with the SUBSTRING mode.search_wordgets faster with the WORD mode. Substring patterns need at least 5 characters, and words need at least 3.

### Can Search Optimization change my query results?

No. Queries always return correct, complete results. Data that isn't covered yet is still scanned.

### What are the current limitations?

Search Optimization is enabled only for UC managed Delta or Iceberg tables that are already partitioned or clustered. If the table isn’t clustered or partitioned by date or time, the maximum allowed size is 1TB.

[翻译失败，原文如下]

Search Optimization doesn't support tables with row filters or column masks, including masks and filters applied by ABAC policies. It also doesn't support streaming tables or materialized views. Queries aren't sped up on Delta Sharing tables or on time travel, CDF, and streaming reads. A table can have up to 10 Search Optimizations.

### How is Search Optimization maintained, and what does it cost?

Predictive Optimization maintains it in the background on serverless compute, and the compute is billed to your account. You can track the estimated DBUs insystem.storage.predictive_optimization_operations_historyand the storage used inDESCRIBE INDEX.

---

> 本文由AI自动翻译，原文链接：[Accelerating Full-Text Search in the Lakehouse with Search Optimization](https://www.databricks.com/blog/accelerating-full-text-search-lakehouse-search-optimization)
> 
> 翻译时间：2026-12-18 07:37
