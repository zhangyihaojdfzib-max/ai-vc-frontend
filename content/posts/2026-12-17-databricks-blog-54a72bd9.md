---
title: AI for investment research, built on your own data
title_original: AI for investment research, built on your own data
date: '2026-12-17'
source: Databricks Blog
source_url: https://www.databricks.com/blog/ai-investment-research-built-your-own-data
author: ''
summary: '[翻译失败，原文如下]


  - Investment Research Intelligence is the Genie Context Engine for asset managers
  in Genie for Financial Services, built on a ready-made ...'
categories:
- 未分类
tags: []
draft: false
translated_at: '2026-12-19T07:18:49.240936'
---

[翻译失败，原文如下]

- Investment Research Intelligence is the Genie Context Engine for asset managers in Genie for Financial Services, built on a ready-made research ontology that becomes part of your Unity Ontology.
- Heads of Research, CIOs and PMs find which analysts beat consensus, where coverage is stale and which best ideas never reach portfolios, from the firm's own data.
- Answers trace to source in Unity Catalog, can include licensed market data from partners such as FactSet, LSEG, S&P Global Market Intelligence and Moody's, and are tested on your data before go-live.

Earnings just printed. The head of research wants to know which holdings moved furthest from the team's estimates. Consensus data alone can't answer that. The answer lives in the firm's own holdings, estimates and ratings, and pulling it together across attribution systems and research records normally takes days.

## Most AI works from the market's data. Genie works from yours.

Every firm can use the same AI models, and trusted market data gives every firm a shared view of the market. That shared view matters, but it isn't what sets a firm apart. An analyst uploading documents into a chat window one question at a time, then starting over the next morning, is activity. It isn't a return on AI. What no one else has is the firm's own record: its house estimates, its ratings, its research history and the judgment behind every adjustment its analysts make. That's the edge, and today it's scattered across attribution systems, research platforms and spreadsheets.That gap is why we built Investment Research Intelligence.

## Introducing Genie for Financial Services and Investment Research Intelligence

On December 10, Databrickslaunched Genie for Financial Services, the first offering in Genie for Industries. Genie is Databricks’ data-smart AI coworker for business users, grounded in governed enterprise context. Genie for Financial Services brings it to the core workflows of banks, insurers and capital markets firms through Genie Context Engines, which pair proven industry definitions and metrics with the firm's own trusted data.

Investment Research Intelligence is the Context Engine for asset managers. It gives Heads of Research, CIOs and portfolio managers a direct line into their research business: they ask Genie a question and get an answer calculated from the firm's own data. It brings a ready-made ontology for investment research, and Genie Code maps it onto your holdings, estimates and ratings data. The result becomes part ofUnity Ontology, the open, governed context layer for enterprise AI, so every agent in the firm works from the same research definitions.

Investment Research Intelligence is a pre-modeled ontology for investment research that maps to your own tables and deploys as a live Genie Agent in your workspace, under your Unity Catalog governance. It works on your own data alone. If you license market data from one of our 10 launch partners (Cotality, Dun & Bradstreet, FactSet, LSEG, Moody's, Morningstar, MSCI, Nasdaq, S&P Global Market Intelligence and Socotra), you can add it to the same governed answer.

## What research and investment teams answer with a Context Engine

The Context Engine answers the questions that drive a research team's accountability: whether analysts are right and better than consensus; whether research is current on what the firm holds; whether the best ideas reach the portfolios; and whether approved ideas outperform rejected ones. It helps portfolio managers and research teams identify out-of-consensus views, rebalance portfolios and run P&L attribution, so the best ideas win.

For example, the head of research wants to know which sectors drove the flagship fund's underperformance last quarter and, within the worst-performing sectors, which individual names had the largest negative selection contribution.

![Description:  Ask in plain English. One question covers the sector and the names behind the worst quarter.](/images/posts/f85390f99807.png)

On sample data for a fictional asset manager, the Investment Research Intelligence agent took one question to trace the Flagship fund's worst quarter back to its source. Health Care and Industrials dragged the fund down by −287 bps in Q3 2026, driven by two positions: SEC0031 in Health Care at −169 bps and SEC0076 in Industrials at −84 bps.

![Description: Two positions did the damage: SEC0031 in Health Care and SEC0076 in Industrials, together 88% of the combined sector drag.](/images/posts/4728dddd0a13.png)

The follow-up revealed two distinct accountability scenarios. One analyst maintained high conviction right up to a large earnings miss. The other hadn't updated coverage in four months while the fund stayed invested. A post-mortem that normally takes days was answered in one follow-up question, from the firm's own data, with every number one click from its source table and the definition behind it. And because it runs on the firm's own definitions, the same check can run across every fund, every quarter, not just the one that missed.

![Description: Both names carried a Buy rating with high conviction. The last note on SEC0076 was 214 days old at quarter-end.](/images/posts/c43a946daefb.png)

The Context Engine also answers questions like:

- On which holdings are the team's estimates furthest from consensus, and is the Street moving toward the house view?
- Did positions where the house view differed from consensus outperform positions where it agreed?
- How accurate were 12-month price targets issued two years ago, by analyst?
- Which high-conviction Buy-rated names are not held or underweight in the portfolio?
- Did ideas the investment committee approved outperform the ones rejected, at 6 and 12 months?
- Has any analyst's rating hit rate fallen this year, and if so, whose and why?

## Governed metrics, built in for research accuracy, coverage and fund performance

The Context Engine's governedmetric viewslive in your Unity Catalog and cover:

- Research accuracy:estimate accuracy, earnings surprise, rating hit rate, price target accuracy
- Coverage and timeliness:research coverage of held positions, days since last note, time to publish after earnings
- Idea conversion:high-conviction names not held, conversion of Buy ratings into positions
- Portfolio results:active return, tracking error, information ratio, Sharpe ratio, maximum drawdown, attribution by allocation, selection and factor
- Committee effectiveness:approved versus rejected idea performance at 3, 6 and 12 months

Business definitions include rating hit rate conventions, house versus consensus methodology, beat-consensus accuracy measurement, investment restrictions and headroom, and investment committee process and decision tracking.

Each one runs on the firm's own estimates, ratings and decisions, defined the firm's own way and governed in one place, instead of spread across separate tools.

![Description: Genie shows the pages it used. The Unity Ontology page for Active Return bps shows its description.](/images/posts/b1e850616152.png)

## Proven on your data before your teams rely on it

Every number comes from a governed metric definition in Unity Catalog, with a trail back to the source, so the analyst, the PM and the CIO get the same answer to the same question. "Divergence from consensus" or "stale coverage" is defined once as a metric view, so it's the same number in Genie, the dashboard and the investment review pack. Genie Code instantiates the Context Engine's metric views, domains and pages in your Unity Catalog, where they become part of Unity Ontology. Your research leads own the definitions. In Ontology Manager, they can review and correct those definitions by domain, with every change governed in Unity Catalog. They can change a formula, adjust dimensions or add firm-specific filters, so the agent reflects how your firm evaluates its own work.

[翻译失败，原文如下]

The Context Engine ships with 30+ benchmark questions written by domain experts. Your data team runs them on your own data and reviews the answers before business users see the agent. If the mapping can't cover enough of the required metrics, setup stops and shows what's missing instead of building half-empty views. After go-live, every answer shows the metric view it came from, with lineage to source tables.

## Runs where your data lives, with the partner data you already license

The Context Engine installs in your own workspace, inside your Unity Catalog perimeter. No data is copied: it creates views over your existing tables, and it's read-only, so it never initiates or submits anything on your behalf.

![Description: Inside your Databricks environment, a business user asks a question in Genie One. The Genie Agent answers from your approved metric views in Unity Catalog and reads only the tables that user is allowed to see. Every answer traces back to the source data.](/images/posts/922dc1a9ad03.png)

Partner data is optional and licensed directly from each provider. The Context Engine answers from your own holdings, estimates and ratings first. The connections available depend on the Context Engine. For Investment Research Intelligence, you can add:

- Market pricing and estimatesfrom FactSet, LSEG and Nasdaq, to compare house estimates with consensus, track earnings surprises and price tracked ideas over time
- Company data and credit ratingsfrom S&P Global Market Intelligence and Moody's, to add fundamentals, sector context and agency rating actions to covered names
- Published researchfrom Morningstar, as an outside benchmark for rating hit rates and for approved versus rejected ideas
- Index and factor analyticsfrom MSCI, for attribution, tracking error and factor risk

Each partner's data joins the same governed answer as your own, zero-copy and under your existing license.

![Description: Your own data and optional licensed data from data partners come together in Unity Catalog. Business users ask in Genie One and get one answer that uses both, traced back to the source.](/images/posts/0d1f1cf8e4f0.png)

Your data team sets up the Context Engine with your research leads, usually alongside a Databricks solutions architect. Genie Code skills for Discover, Map, Build, Configure and Validate profile your schemas, propose a mapping with confidence scores and show what they'll create before anything is written. A person approves every step, and a readiness report shows what maps, what's included and what's missing. Setup takes days, not weeks.Fast setup matters, but the bigger question is what you get once your own research sits alongside trusted market data. As David Coluccio of S&P Global Market Intelligence puts it, "Every investment team we work with is asking the same question: How do we put AI to work on research without losing what makes us different?"

## How to get started with Genie in capital markets

The Genie Context Engines in Genie for Financial Services are available today inDatabricks Marketplacewith configured agents accessible within Genie once deployed. Your Databricks account team can help your data and research teams set up Context Engines, but a typical path looks like this:

- In Databricks Marketplace, choose the Genie Context Engines that match your teams' workflows.
- Install with Genie Code, which automatically maps the reference definitions to your tables.
- Review and approve the proposed mappings with your domain experts.
- Run the benchmark questions on your data and confirm the expected answers.
- Deploy the Genie Agent to the business team, and build-in to existing research, prioritization and approval workflows.

Watch the demoand Josue Bogran'sinterview with Andrea DeSosa, Global Head of Capital Markets GTM, on YouTube.

### What is Investment Research Intelligence?

Investment Research Intelligence is a Genie Context Engine for asset managers, part of Genie for Financial Services. It gives Heads of Research, CIOs and PMs governed answers about research accuracy, coverage, idea conversion and fund performance from the firm's own holdings, estimates and ratings.

### What is a Genie Context Engine?

A Genie Context Engine is a pre-modeled ontology for one financial domain thatextends your Unity Ontology, maps industry definitions to your own tables and deploys as a live Genie Agent.Each Context Engine includes metric view templates, domain pages, a Genie Agent with domain instructions, 30+ benchmark questions and a Genie Code setup skill.

### Do I need to license third-party market data to use it?

No. Investment Research Intelligence answers from your own holdings, estimates and ratings first. If you already license data from a launch partner such as FactSet, LSEG, S&P Global Market Intelligence, MSCI, Nasdaq, Morningstar or Moody's, you can add it to the same governed answer under your existing license.

### Does my data leave my environment?

No. Investment Research Intelligence installs in your own workspace inside your Unity Catalog perimeter. It creates views over your existing tables without copying data, and it's read-only.

### How long does setup take?

Setup takes days, not weeks. It's a fast start, not a turnkey install: your data team runs the Genie Code setup with your research leads, reviews the proposed mapping and validates answers on your own data with the Context Engine's benchmark questions before business users see the agent.

Financial Services

---

> 本文由AI自动翻译，原文链接：[AI for investment research, built on your own data](https://www.databricks.com/blog/ai-investment-research-built-your-own-data)
> 
> 翻译时间：2026-12-19 07:18
