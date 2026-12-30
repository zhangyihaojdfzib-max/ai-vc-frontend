---
title: Confidently plan your migration to the Databricks Lakehouse with Genie Migrate
  Assessment, now generally available
title_original: Confidently plan your migration to the Databricks Lakehouse with Genie
  Migrate Assessment, now generally available
date: '2026-12-29'
source: Databricks Blog
source_url: https://www.databricks.com/blog/confidently-plan-your-migration-databricks-lakehouse-genie-migrate-assessment-now-generally
author: ''
summary: '[翻译失败，原文如下]


  - Inventory your legacy estate and map every dependency: Genie Migrate’s migration
  assessment and planning catalogs legacy code in an ana...'
categories:
- 未分类
tags: []
draft: false
translated_at: '2026-12-30T08:56:04.742449'
---

[翻译失败，原文如下]

- Inventory your legacy estate and map every dependency: Genie Migrate’s migration assessment and planning catalogs legacy code in an analysis report and provides an interactive lineage graph of your estate’s dependencies.
- Generate a dependency-ordered migration plan in seconds: Genie Migrate turns your project lineage and business priorities into an editable, phased migration plan.
- Plan your migration from seven sources: Genie Migrate assessment is now generally available across Microsoft SQL Server, Azure Synapse Analytics, Teradata, Oracle, Snowflake, Amazon Redshift, and Google BigQuery.

Migrating from a legacy data warehouse requires teams to navigate years of accumulated tables, views, stored procedures, and scripts. The engineers who wrote the original code may no longer be at the company, leaving teams unsure what sits inside their legacy estate. Tangled dependencies across those scripts and tables make it even harder to know which objects can safely move together. Without a clear view of what they have and how it connects, teams can't confidently decide what to migrate first or in what order.

We're excited to announce thatmigration assessment and planning in Genie Migrateis now generally available.Genie Migrate for Lakehouseautomatically catalogs your legacy code in an analysis report and maps every dependency in a lineage graph. It then packages those findings into an editable, phased migration plan that outlines every step of your move to the Databricks Lakehouse. Once your plan is set, Genie Migrate launches agents to migrate each workload in parallel with one click.

Genie Migrate supports assessment and planning across Microsoft SQL Server, Azure Synapse Analytics, Teradata, Oracle, Snowflake, Amazon Redshift, and Google BigQuery.

To see assessment and planning in action, we'll walk through a sample 250-file SQL Server warehouse migration.

## Map every dependency in your legacy estate

To start the migration, we create a migration project in the Databricks workspace. A migration project keeps your legacy source code, analysis, plan, and conversion status together in one place.

Our 250-file sample SQL Server warehouse spans multiple business areas. We upload the files to a project, and clickAnalyze all. In seconds, Genie Migrate lists all 250 scripts and the tables each script reads and writes. If any dependencies are missing, Genie Migrate will flag them before you continue. This allows you to easily catch gaps that could make the conversion less accurate. In our example, Genie Migrate found 5 missing tables, which we resolved by adding a DDL script.

![GIF showing how to start a new migration project](/images/posts/4eb339765214.gif)

With one click, you get a complete inventory of your entire legacy estate in theReporttab. Genie Migrate analyzed 100% of 1,130 statements across 251 scripts, 791 objects, and 8,317 lines of code. The full report breaks objects down by type and ranks how often each object is used. This allows you to know exactly what is in scope for the migration and estimate the size of the work ahead.

![Example migration report analysis summary](/images/posts/1399f0f13842.png)

Once you know what is in your estate, you can deep-dive into your dependencies in theLineagetab. TheLineagetab displays an interactive graph that shows which tables each file reads and writes. You can zoom into any file, table, or view in your legacy estate. For example, inFocus viewwithHighlightset to upstream, we search for the customer lifetime value report to see the tables it reads from and the table it writes to. With theLineagetab, you can trace every table the customer lifetime value report depends on, so you can confidently recreate it in Databricks.

![Migration lineage tab](/images/posts/158cd49cb349.gif)

## Generate a step-by-step migration plan

Now that we have inventoried everything in the legacy estate and mapped its dependencies, we can use Genie Migrate to generate a phased migration plan. A phase is a set of files that moves together as a unit, stored as an editable group in your project. Moving in phases lets you deliver one business outcome on Databricks at a time instead of waiting to migrate the whole warehouse to realize value.

In our example, we want to migrate customer reporting first because it is most critical to the business. To create a migration plan, we prompt Genie Migrate with our goals:

"Organize this migration into phases. Customer reporting goes first."

Genie Migrate reads the project lineage and organizes all 251 files into 7 dependency-ordered phases. It pulls the prerequisites for customer reporting into Phase 1 and groups the remaining business areas into Phases 2 through 7.

![Example of how phases are sorted in the lineage tab](/images/posts/82ccc8d65d2d.png)

We can explore every phase in theLineagetab before converting any code. We filter the graph to Phase 1 and Phase 3, then setHighlightto upstream. Selecting the campaign attribution report in Phase 3 traces its Phase 1 staging tables, customer functions, and marketing loaders. This allows you to zoom in, visually explore what is in each phase, and confirm every dependency sits in the right order before work starts.

![Example of exploring the lineage tab](/images/posts/5841321e704b.gif)

With one plain-language prompt, Genie Migrate lets you create a complete migration plan in seconds. Instead of tracing dependencies by hand and guessing what is safe to move first, data engineering leads and business owners see exactly what migrates and when before any code moves.

## Convert one phase at a time

Each phase in your migration project is a unit of work that agents can execute in parallel. Once the migration plan is set, you can kick off agents to convert code, migrate data, and validate that everything moved correctly.

To start the migration in our example, we clickConvert this groupon Phase 1 to translate all 76 files in Phase 1 into ANSI SQL. Genie Migrate converts 95% of the files cleanly on the first run. In the remaining 4 stored procedures, Genie Migrate adds action items to the converted code where an engineer should confirm a behavior choice. For example, one action item asks whether DATEPART weekday numbering should start on Sunday.

![Example of file conversion](/images/posts/6ead45561fb8.gif)

For each action item, we can use Genie Migrate to help debug and take next steps. Genie Migrate explains each cause, recommends fixes, and saves them as a custom skill. We can reuse that custom skill to resolve the action items in Phase 1 and apply those fixes when we convert Phases 2 through 7.

Once Phase 1 moves, you can kick off the other phases in parallel. Breaking the warehouse into self-contained units of work lets you move faster and start realizing value on Databricks sooner.

## Get started

Teams can run Genie Migrate on their own or with the help of a Databricks partner. Databricks migration partners are already using Genie Migrate to help customers plan and execute their move to the Databricks Lakehouse:

Legacy data warehouse migrations no longer have to start with manual code tracing and guesswork. With Genie Migrate, you can inventory your legacy estate, map every dependency, and build an executable, phased plan around your business priorities. To assess and plan your own legacy warehouse migration, read theGenie Migrate documentationor connect with your Databricks account team.

### What is Genie Migrate?

Genie Migrate uses AI to automate the end-to-end migration lifecycle, from assessment and code conversion to data migration and validation. With migration assessment and planning, Genie Migrate catalogs your legacy code, maps lineage, and builds a phased migration plan from a plain-language priority. Each phase then converts in the same migration project.

### How do I plan my Databricks migration?

[翻译失败，原文如下]

Create a migration project in Genie Migrate, upload your legacy SQL, and click Analyze all to review your inventory in the Report tab and trace dependencies in the Lineage tab. Describe what should move first to Genie Migrate in plain language and Genie Migrate groups files into dependency-ordered phases. Explore a phase in the Lineage tab, edit the groups as needed, and clickConvert this groupto migrate Phase 1. Read theGenie Migrate documentationto get started.

### Which sources can Genie Migrate analyze, and which support grouping into phases?

Genie Migrate analyzes Microsoft SQL Server, Azure Synapse Analytics, Teradata, Oracle, Snowflake, Amazon Redshift, Google BigQuery, and Informatica PowerCenter (Beta). Grouping into phases is available for SQL sources.

Data Warehousing,LakehouseandGenie

---

> 本文由AI自动翻译，原文链接：[Confidently plan your migration to the Databricks Lakehouse with Genie Migrate Assessment, now generally available](https://www.databricks.com/blog/confidently-plan-your-migration-databricks-lakehouse-genie-migrate-assessment-now-generally)
> 
> 翻译时间：2026-12-30 08:56
