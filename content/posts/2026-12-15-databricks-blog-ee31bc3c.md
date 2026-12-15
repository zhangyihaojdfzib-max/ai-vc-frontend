---
title: 'Ask don’t wait: four ways organizations are putting Databricks Genie to work'
title_original: 'Ask don’t wait: four ways organizations are putting Databricks Genie
  to work'
date: '2026-12-15'
source: Databricks Blog
source_url: https://www.databricks.com/blog/ask-dont-wait-four-ways-organizations-are-putting-databricks-genie-work
author: ''
summary: '[翻译失败，原文如下]


  - Natural-language data access: Genie empowers non-technical business users across
  every industry to query governed data directly, elimin...'
categories:
- 未分类
tags: []
draft: false
translated_at: '2026-12-15T21:05:06.285434'
---

[翻译失败，原文如下]

- Natural-language data access: Genie empowers non-technical business users across every industry to query governed data directly, eliminating engineering and data team bottlenecks.
- Built-in governance foundation: Unity Catalog enforces robust security and permissions, ensuring users only access authorized data before any natural-language queries are executed.
- Proven business impact: Real-world implementations demonstrate dramatic results, including a 93% cost reduction in banking check clearing and data workflows accelerated from hours to minutes.

Most organizations that invest in Databricks naturally see the earliest returns through their data teams. But the real value comes when everyone else, including non-technical teammates, can also gain access to governed data in Databricks without writing a query or opening a ticket.

Genie is Databricks’ AI coworker that lets business users ask questions in plain language and get answers from across their data estate. The SunnyData team has implemented Genie at scale across 30+ customers, and share four real-world examples of how Genie works across different sectors.

A global asset manager: one front door to the data

The problem:Data was already governed in Unity Catalog, and Genie Agents were built to support portfolio analytics, finance, and trading. But finding the right dataset meant understanding schemas and naming conventions, or knowing which specific Genie Agent to go to. Portfolio managers and traders didn’t know these nuances, so they were left sending questions to engineering and waiting on a response before they could move forward.

The solution:Before Genie One was available, SunnyData built a Databricks app with two modes, “Search” and “Ask.”Searchlooks across schema names, table names, table descriptions, column names, and column comments.Asktakes a plain-language question and uses a supervisor agent to route it to the right Genie Agent, or several Genie Agents, so every answer still comes from Genie. All searches and answers run under the user’s permissions.

The outcome:The firm now has one governed entry point to its data platform, meaning routine discovery no longer depends on engineering. Analysts now search by business terms, browse by domain and check lineage to see where a dataset comes from, all in the app, which surfaces Unity Catalog metadata.

A large Latin American bank: automated check clearing

The problem:The bank cleared around 650,000 checks a month, each one accompanied by a deposit slip. Analysts had to review each document and compare it against their two core systems manually, with high-value checks requiring two reviewers. The process hadn't changed in 30 years, and a recent acquisition had meant the manual review team couldn’t realistically grow to keep up.

The solution:A pipeline built entirely on Databricks. Images arrive via an API; Databricksai_parse_documentfunction reads the key fields, a purpose-built computer vision model onDatabricks Model Servingchecks the signature against the bank’s stored signatures, and a rules engine accepts or rejects. Unity Catalog tracks every image from raw file to decision. Only real exceptions reach a person. A check goes to an analyst when it can't be read cleanly (a missing amount, for example), when it needs human judgment (unclear corrections, or a value above a limit the bank sets), or when its signatures can't be matched to those on file. Furthermore, the operations team uses Genie to ask, in plain language, about volumes, exceptions, and accuracy, meaning how often the check amount the system reads from a check matches what a human reviewer reads.

The outcome:The approved business case shows analysis costs falling 93% (from over $1M per year to $60k per year for the platform) with a 4.8x return in year one. The project took 16 weeks with a core team of three.

A market research firm: from static dashboards to straight answers

The problem:The firm collects retail data and delivers it to global consumer brands through client portals, where each brand uses dashboards to track how its products perform, analyze stock changes, etc. Business users were limited to static views, and every new question about their own data went to a technical team and took hours or days to resolve. Its tables were in Hive Metastore and had to be migrated to Unity Catalog before Genie could be used, and competing clients’ data had to stay strictly separate.

The solution:SunnyData migrated about 400 tables into Unity Catalog, which uses row filters and column masks so each client sees only their own data. The same row filters and column masks apply to every Genie answer, so a client can never see a competitor’s numbers. Genie now lets business users query large retail datasets in plain language, and a Genie Agent configured with each client's jargon and acronyms suggests analysis the user may not have thought of.

The result:Data workflows that used to take 2 hours now take only 10 minutes, 20 data workflows were consolidated to 5, and validation time during the migration dropped by 65%. As they continue to scale, the in-house team can now build similar solutions for other business units.

A global consumer products company: proof in five weeks

The problem:A Genie turns a question into an answer in seconds, and that's most valuable when the data behind it is current. This company's data was slow to refresh. Itsaccount tablewas rebuilt from scratch only four times a day, andsales ordersrefreshed every 10 minutes. Furthermore, nothing checked the data for errors, and the four separate services it ran on each had their own access rules.

The solution:In a five-week head-to-head pilot on real data, SunnyData rebuilt two pipelines on Databricks. They changed only what was needed, and one set of Unity Catalog rules governs access. Analysts can now read the results in BigQuery, and also ask questions via three Genie Agents (sales orders, accounts, and daily sales & demand).

The outcome (measured in the pilot).Daily cost for account data came in 39% lower, sales data was ready in 30 to 90 seconds instead of 10 minutes, and 99.999% of the 63 million accounts matched. Both pipelines are live in production. Across all of the company’s data, SunnyData projects about $913,000 in savings over three years. That figure is a projection, not a measured result.

What the four have in common

- Genie opens data access to the whole company:Portfolio managers, traders, bank operations staff, market research users, and sales analysts get answers directly, with no engineering ticket in between.
- Governance comes first:In every instance, Unity Catalog determined who could see what before anyone asked a question.
- Each Genie Agent covers one domain:portfolio, finance, and trading; sales orders and accounts. Focused agents on trusted data are easier to get right than one agent for everything.
- Trusted, not guessed:Genie answers from a curated layer the data team & SMEs control — table and column descriptions, natural-language instructions, certified example queries, and Unity Catalog metric views that define each KPI once, so Genie computes it the business' way rather than its own.
- Answers are only as good as the data behind them:Genie sits on top of fresh, checked, and governed pipelines. The results above come from the full build, not Genie alone.

Genie opens data access to the whole company:Portfolio managers, traders, bank operations staff, market research users, and sales analysts get answers directly, with no engineering ticket in between.

Governance comes first:In every instance, Unity Catalog determined who could see what before anyone asked a question.

Each Genie Agent covers one domain:portfolio, finance, and trading; sales orders and accounts. Focused agents on trusted data are easier to get right than one agent for everything.

[翻译失败，原文如下]

Trusted, not guessed:Genie answers from a curated layer the data team & SMEs control — table and column descriptions, natural-language instructions, certified example queries, and Unity Catalog metric views that define each KPI once, so Genie computes it the business' way rather than its own.

Answers are only as good as the data behind them:Genie sits on top of fresh, checked, and governed pipelines. The results above come from the full build, not Genie alone.

Genie

### Get the latest posts in your inbox

Subscribe to our blog and get the latest posts delivered to your inbox.

---

> 本文由AI自动翻译，原文链接：[Ask don’t wait: four ways organizations are putting Databricks Genie to work](https://www.databricks.com/blog/ask-dont-wait-four-ways-organizations-are-putting-databricks-genie-work)
> 
> 翻译时间：2026-12-15 21:05
