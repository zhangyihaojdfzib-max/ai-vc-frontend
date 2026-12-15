---
title: How to implement data retention policies with Auto-TTL
title_original: How to implement data retention policies with Auto-TTL
date: '2026-12-14'
source: Databricks Blog
source_url: https://www.databricks.com/blog/how-implement-data-retention-policies-auto-ttl
author: ''
summary: '[翻译失败，原文如下]


  - Auto-TTL turns data retention into one line of SQL: rows in Unity Catalog managed
  tables are deleted a set number of days after a date ...'
categories:
- 未分类
tags: []
draft: false
translated_at: '2026-12-15T21:05:08.258720'
---

[翻译失败，原文如下]

- Auto-TTL turns data retention into one line of SQL: rows in Unity Catalog managed tables are deleted a set number of days after a date or timestamp column value.
- Predictive Optimization runs DELETE, PURGE and VACUUM in the background, so expired rows leave both the table and storage without a custom cleanup job.

Every table eventually needs a retention rule. Regulations such as the EU’s General Data Protection Regulation limit how long you can keep personal data, storage costs grow with every row kept past its useful life and stale records add noise for the analysts and AI agents that query them.

Deciding how long to keep data is the easy part. Enforcing it usually means a scheduledDELETEjob for each table, aVACUUMschedule behind it so the files actually leave storage and someone to notice when either one fails. Across thousands of tables with different rules, that becomes a second set of pipelines to build and maintain.

This post shows how to replace those jobs withAuto time-to-live (Auto-TTL), a one-line data retention policy for Databricks’ Unity Catalog managed tables. You’ll set a policy, work out when expired data is physically gone, and monitor the deletes.

## What is Auto-TTL?

Auto-TTLis a generally available capability that deletes rows from Unity Catalog managed tables a set number of days after the value in a date or timestamp column. You declare the rule on the table.Predictive Optimizationthen deletes expired rows and clears their files from storage in the background, with no cleanup pipeline to write or schedule.

Auto-TTL works on managed Delta Lake tables, managed Apache Iceberg™ tables and streaming tables in Apache Spark™ Declarative Pipelines. Since its release in June 2026, hundreds of customers have used it to clean up petabytes of data.

One policy covers the most common retention needs:

- Control storage costs by removing records after their useful life
- Enforce time-based retention requirements consistently across tables
- Complete deletion workflows by starting the clock from a field such ascreated_at

## How to set up Auto-TTL in 3 steps

### Step 1: Check the requirements

Before you add a policy, confirm three things:

1. The table is a Unity Catalog managed table. To use Auto-TTL on an external table, first convert it withALTER TABLE ... SET MANAGED, which keeps the table’s name, permissions and history.Catalog commitslet external engines keep writing to the table safely after conversion.
2. Predictive Optimization is on. It’s on by default, and turning it off for a table stops Auto-TTL from running.
3. You haveMODIFYpermission on the table and Databricks Runtime 17.3 or above. Earlier runtimes can’t set a policy, but they can still read and write to tables that have one.

### Step 2: Add a retention policy

A policy has two parts: an expiration period in days and a time-to-live column:DATE,TIMESTAMPorTIMESTAMP_NTZ.

The following examples make each row eligible for deletion 30 days after itscreated_atvalue:

### Step 3: Confirm the policy is active

Check the table properties:

The policy is active whenautottl.expireInDaysandautottl.timestampColumnappear in the output. To remove it later, runALTER TABLE ... DROP ROW DELETION.

## How does Auto-TTL work?

Auto-TTL handles both halves of deletion: removing rows from the table and removing their data from storage. After a row expires, Predictive Optimization runsDELETE, thenVACUUM. On tables withdeletion vectors, it also runsPURGEin between to rewrite files without the deleted rows.

![Figure 1: A row with time column value t moves through four phases beforeVACUUMremoves its files. X is the expiration period and R is the deleted-file retention duration.](/images/posts/c557c6d0f25e.png)

These operations run asynchronously, so a 30-day policy doesn’t mean the data is gone on day 30.DELETEandVACUUMcan each lag by up to three days. Between them sits the table’sdeleted-file retention duration, seven days by default, when deleted rows are still reachable through time travel.

### Pick an expiration period for a hard deletion deadline

If data must be out of storage by a fixed deadline, work backward from it:

To remove rows from storage within 30 days on a table with the default seven-day retention, set the policy to 17 days. Exact timing isn’t guaranteed and varies with system load, so confirm deletions with the monitoring query in the next section.

## How to monitor Auto-TTL

ThePredictive Optimization system tablerecords every Auto-TTL operation, including failures and estimated Databricks Unit (DBU) consumption. This query returns all Auto-TTL operations from the past seven days:

For a single table,DESCRIBE HISTORYlists the same operations. To hear about failures, create analerton a query that checks the system table for failed operations.

## What’s next for Auto-TTL

Auto-TTL is the first step toward Predictive Optimization managing the full data lifecycle. Next, we’re working on tag-based policies that set retention across many tables at once, more expressive expiration rules and automated policy recommendations. Archival and tiering for data you must keep but rarely read are also on the roadmap, along with Auto-TTL observability inGovernance Hub.

## Get started

Pick one table with a clear retention rule, add a policy withALTER TABLE ... DELETE ROWSand check the system table over the following days. TheAuto-TTL documentationcovers streaming tables, cost queries and limitations in full.

### Which tables support Auto-TTL?

Auto-TTL works on Unity Catalog managed Delta Lake tables, managed Apache Iceberg tables and streaming tables in Spark Declarative Pipelines. It isn’t supported on materialized views or external tables. You can convert an external table withALTER TABLE ... SET MANAGED.

### How long does Auto-TTL take to permanently delete data?

Data is physically removed up to six days plus the deleted-file retention duration after a row expires. With the default seven-day retention, that’s up to 13 days after expiration. Exact timing isn’t guaranteed, so subtract this window from your target when you choose the expiration period.

### Does Auto-TTL require Predictive Optimization?

Yes. Predictive Optimization runs theDELETE,PURGEandVACUUMoperations behind Auto-TTL. If you turn it off for a table, Auto-TTL stops running on that table.

### How do I verify that Auto-TTL deleted my data?

Querysystem.storage.predictive_optimization_operations_historyforDELETE,PURGEandVACUUMoperations, or runDESCRIBE HISTORYon the table. The system table also reports failures and estimated DBU usage.

### Can I stream from a table that uses Auto-TTL?

Yes, as long as you setskipChangeCommitson the streaming read. Auto-TTL deletes appear as data changes, and without that option the stream fails when rows are deleted.

Lakehouse,Best PracticesandLakehouse Architecture

### Get the latest posts in your inbox

Subscribe to our blog and get the latest posts delivered to your inbox.

---

> 本文由AI自动翻译，原文链接：[How to implement data retention policies with Auto-TTL](https://www.databricks.com/blog/how-implement-data-retention-policies-auto-ttl)
> 
> 翻译时间：2026-12-15 21:05
