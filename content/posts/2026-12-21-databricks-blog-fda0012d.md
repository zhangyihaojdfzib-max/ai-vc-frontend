---
title: AI for insurance underwriting, built on your own data
title_original: AI for insurance underwriting, built on your own data
date: '2026-12-21'
source: Databricks Blog
source_url: https://www.databricks.com/blog/ai-insurance-underwriting-built-your-own-data
author: ''
summary: '[翻译失败，原文如下]


  - Genie for Financial Services, the first offering in Genie for Industries, includes
  Underwriting Intelligence, a Genie Context Engine fo...'
categories:
- 未分类
tags: []
draft: false
translated_at: '2026-12-22T08:18:41.735439'
---

[翻译失败，原文如下]

- Genie for Financial Services, the first offering in Genie for Industries, includes Underwriting Intelligence, a Genie Context Engine for insurers.
- Underwriting leads ask Genie about loss ratio, rate adequacy and accumulation. Answers come from your own data, with optional data from licensed partners.
- Governed metric views and example benchmark questions test answers on your data before go-live, then trace every number to its source table after.

It's renewal planning week. The head of underwriting needs a straight answer: which segments are growing, which are priced below technical, and where the losses are building up. The data is in the policy, quote and claims systems, not in any market feed. Pulling it together by hand takes days, and the loss ratio on one team's spreadsheet may not match the next.

That gap is why we built Underwriting Intelligence.

## Introducing Genie for Financial Services and Underwriting and Actuarial Intelligence

On December 10, Databricks launchedGenie for Financial Services, the first offering in Genie for Industries, with more industries to follow. Genie is Databricks' data-smart AI coworker for business users, grounded in governed enterprise context. Genie for Financial Services brings it to the core workflows of banks, insurers and capital markets firms throughGenie Context Engines, which pair proven industry definitions and metrics with your own trusted data.

Underwriting and Actuarial Intelligence is a Genie Context Engine for insurers. It brings a ready-made ontology for commercial property and casualty (P&C) underwriting work, and Genie Code maps it onto your policy, submission, quote, renewal and claims data. The result becomes part ofUnity Ontology, the open, governed context layer for enterprise AI, so every agent in the firm works from the same definitions.

The Context Engine is a pre-modeled ontology that maps to your own tables and deploys as a live Genie agent in your workspace, under your Unity Catalog governance. You install it from Genie One or Databricks Marketplace, and it answers from your own data.

## How underwriting teams act on Underwriting Intelligence

The Context Engine answers the questions that set an underwriting team's priorities and helps teams act on what they find:

- Track plan attainment and close the gap between new business and renewals
- Find lines and trade groups where rate change and retention are slipping, and correct pricing at renewal
- Catch segments being written below technical price before losses mature
- Watch property accumulation against capacity and adjust appetite before limits are breached
- Find where quoted business is being lost in the submission funnel

People make the calls. The Context Engine is read-only and never binds a policy or changes a rate.

"Which postcode districts are at or above 80% of our property capacity, and what hazard band are they in? Show it as a bar chart of utilization by district."

![A user asks which postcode districts are at or above 80% of property capacity. Genie answers with a bar chart by district, flags CF1 as over its limit in a high flood band,and names the metric view behind the numbers.](/images/posts/adef034083b5.gif)

In a demo on sample data, Genie flags CF1 as over its limit in a high flood band, names the metric view behind the numbers and traces them to the source tables. From there, underwriting leads can restrict new business where a district is over its limit and tighten appetite where districts are close.Pricing questions work the same way. Asked which trade groups have a loss ratio above 40% while the team still quotes below technical price, the agent then showed which underwriters and authority levels carried the deepest discounts on referred business, and how much of the segment's premium comes up for renewal soon. The result was a diagnosis with clear ownership and a lever to act on. From there, underwriting leads can set renewal targets for that segment and review referral rules for the discounts behind it.

The Context Engine also answers questions like:

- How is gross written premium tracking against plan, and how much of the gap is new business vs. renewals?
- Which trade groups have a loss ratio above 40% while we still quote below technical price?
- Which postcode districts are above 80% of property capacity?
- What is our quote ratio and hit ratio by channel, and where are we losing quoted business?
- Are we getting rate? Show premium-weighted renewal rate change and retention by trade group.

## Proven on your definitions: one definition of loss ratio, for everyone

The Context Engine's governedmetric viewslive in your Unity Catalog and cover:

- Plan performance:gross written premium vs. plan, new business vs. renewal split
- Pricing discipline:renewal rate change, retention and rate adequacy vs. technical price
- Underwriting funnel:submission count, quote ratio, hit ratio, declines and time to quote
- Portfolio risk:property accumulation vs. area capacity, loss ratio by trade group
- Referral discipline:referrals by rule and pricing discretion against technical price by underwriter

Business definitions include property accumulation against capacity limits and breach thresholds, loss ratio maturity (including understated losses in immature periods), rate change versus premium change on renewals, submission funnel metrics and technical price adequacy.

Each one is defined once and governed in one place, so underwriting and finance get the same answer to the same question.

![On the left, a user asks what trade groups are running above their target loss ratio this quarter, and Genie shows the pages it used. On the right, the Unity Ontology page for loss ratio, maturity and premium bases shows its definition, the rules for using it and the metric views it relies on.](/images/posts/3b718925bd39.png)

## Proven before go-live, traceable after

Every number comes from a governed metric definition in Unity Catalog, with a traceable source. Genie Code creates the Context Engine's metric views, domains and pages in your Unity Catalog, where they become part of Unity Ontology. Your underwriting leads own the definitions. They can review and extend them so the agent reflects how your company prices risk.

Each Genie Context Engine also comes with example questions written by domain experts. Your data team runs them on your own data and reviews the answers before business users see the agent. After go-live, every answer shows the metric view it came from, with lineage to source tables.

## Proven where your data lives, with the partner data you already license

The Context Engine runs inside your Databricks environment and uses the Unity Catalog permissions, lineage and audit controls you already have. No data is copied. The Context Engine creates views over your existing tables, and it's read-only.

![Inside your Databricks environment, a business user asks a question in Genie One. The Genie Agent answers from your approved metric views in Unity Catalog and reads only the tables that user is allowed to see. Every answer traces back to the source data.](/images/posts/d6b13dcde433.png)

Partner data is optional and licensed directly from each provider. The Context Engine answers from your own policy, submission and claims data first. Genie for Financial Services launches with 10 data partners: Cotality, Dun & Bradstreet, FactSet, LSEG, Moody's, Morningstar, MSCI, Nasdaq, S&P Global Market Intelligence and Socotra. The connections available depend on the Context Engine. For Underwriting Intelligence, you can add:

[翻译失败，原文如下]

- Cotalityproperty data to check accumulation against area capacity, hazard scores and sum-insured adequacy in high-risk areas
- Dun & Bradstreetcompany and entity data to add the insured's financial profile to rate adequacy and submission funnel analysis
- Socotra: if your policies run on Socotra, connect it directly so hit ratios, time to quote and pricing against technical price reflect live policy administration data

![Your own data and optional licensed data from data partners come together in Unity Catalog. Business users ask in Genie One and get one answer that uses both, traced back to the source.](/images/posts/8c275228fa27.png)

Each partner connects through Model Context Protocol (MCP) under your existing license, and its data appears in the same governed answer as your own.

## A fast start, building on the data you trust

Your data team works with underwriting leads to confirm data sources, usually alongside a Databricks solutions architect. Genie Code skills for Discover, Map, Build, Configure and Validate profile your schemas, propose a mapping and show what they'll create before anything is written. A person approves every step, and a readiness report shows what mapped, what's included and what's missing. Then business users ask their questions in Genie. You don't move or restructure your data. Setup takes days, not weeks.

## How to get started with Genie in Insurance

Genie for Financial Services Context Engines are available today inDatabricks Marketplace, with configured agents accessible within Genie once deployed. A typical path looks like this:

- Choose the Genie Context Enginesthat match your teams' workflows in Databricks Marketplace.
- Install with Genie Code, which automatically maps the reference definitions to your tables.
- Review and approvethe proposed mappings with your domain experts.
- Run your benchmarkquestionson your data and confirm the expected answers.
- Deploy the Genie Agentto the business team, and build-in to existing research, prioritization, and approval workflows.

Watch the demoand Josue Bogran'sinterview with Marcela Granados, Global Head of Insurance GTM, on YouTube.

### What is Underwriting Intelligence?

Underwriting Intelligence is a Genie Context Engine for insurers, part of Genie for Financial Services. It gives underwriting leads governed answers about loss ratios, rate adequacy, accumulation and the submission funnel from their own policy and claims data.

### What is a Genie Context Engine?

A Genie Context Engine is a pre-modeled ontology for a business domain that maps industry definitions to your own tables and deploys as a live Genie agent. Each Context Engine includes metric view templates, domain pages, a Genie agent with domain instructions and a set of expert-written example benchmark questions, and a Genie Code setup skill. Genie for Financial Services includes several Genie Context Engines, and more are planned.

### Do I need to license third-party data to use it?

No. The Context Engine answers from your own policy and claims data first. If you already license data from a launch partner such as Cotality or Dun & Bradstreet, you can add it to the same governed answer under your existing license.

### Does my data leave my environment?

No. The Context Engine installs in your own Databricks platform inside your Unity Catalog perimeter. It creates views over your existing tables without copying data, and it's read-only.

### How long does setup take?

Setup takes days, not weeks. It's a fast start, not a turnkey install. Your data team runs the Genie Code setup with your underwriting leads, reviews the proposed mapping and validates answers on your own data with the Context Engine's example benchmark questions before business users see the agent.

Financial Services,Genie OntologyandGenie

---

> 本文由AI自动翻译，原文链接：[AI for insurance underwriting, built on your own data](https://www.databricks.com/blog/ai-insurance-underwriting-built-your-own-data)
> 
> 翻译时间：2026-12-22 08:18
