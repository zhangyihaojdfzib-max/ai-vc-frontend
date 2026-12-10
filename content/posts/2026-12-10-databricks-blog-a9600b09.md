---
title: Genie for Financial Services brings proven AI to banks, insurers and capital
  markets firms, grounded in their own governed data.
title_original: Genie for Financial Services brings proven AI to banks, insurers and
  capital markets firms, grounded in their own governed data.
date: '2026-12-10'
source: Databricks Blog
source_url: https://www.databricks.com/blog/genie-for-financial-services
author: ''
summary: '[翻译失败，原文如下]


  - Genie for Financial Services is the first offering in Genie for Industries, featuring
  five Context Engines for key banking, insurance a...'
categories:
- 未分类
tags: []
draft: false
translated_at: '2026-12-10T16:13:53.739745'
---

[翻译失败，原文如下]

- Genie for Financial Services is the first offering in Genie for Industries, featuring five Context Engines for key banking, insurance and capital markets workflows.
- Each Genie Context Engine maps proven definitions, metrics and benchmark questions from an industry ontology to your governed data, so you can deploy agents that deeply understand your business.
- Answers trace back to source data in Unity Catalog, and can be enriched with licensed data from 10 leading financial services data providers.

Today we're launchingGenie for Financial Services, the first offering in Genie for Industries. Five new Genie Context Engines, available in theDatabricks Marketplace, bring proven industry ontologies and agents into the core workflows behind trillions of dollars in business decisions at banks, insurers and capital markets firms. They cover workflows in credit risk, finance and treasury, anti-money laundering, insurance underwriting and investment research. Each Context Engine gives a business team a Genie Agent coupled with an industry ontology that can be adapted to their firm's own definitions and governed data, allowing it to always produce answers that trace back to a verified process and source data.

Every financial firm defines and runs its business uniquely on its own definitions. Two banks can both report net interest margin to two decimal places and still calculate it differently — different adjustments, different source systems and a different person who signs off. That difference means that pre-built agents and financial services skills files on their own rarely help any firm automate its core business decisions or workflows with AI. Genie for Financial Services goes beyond generic skills to provide proven agents that can be mapped directly to your unique data via an industry reference ontology - everything needed to deploy agents quickly that truly understand your business.

Financial services is just the beginning of Genie for Industries; offerings for manufacturing, retail, healthcare and life sciences follow in January 2027. Each industry solution includes an ever-growing library of Context Engines for key industry use cases, backed by Databricks forward-deployed engineering (FDE) services for rapid deployment and customization.

## Why AI for financial services needs your business context

AI can summarize a filing in seconds. Explaining why a bank's margins fell, or whether an insurer's pricing is adequate, takes something a capable model doesn't have on its own: knowledge of how your firm runs its business.

A skills file can teach an agent how to calculate net interest margin (NIM). It can't tell the agent how your bank defines NIM, which data tables are authoritative or which adjustments finance has approved. When a number drives a credit, capital or compliance decision, close isn't good enough. Leaders need answers they can verify, trace to source data, and defend in front of risk committees, auditors and regulators.

That's the problem Genie for Financial Services is built to solve. Genie is Databricks' data-smart AI coworker for business users, grounded in governed enterprise context. Genie for Financial Services ships with domain-specific Context Engines, each bringing finance industry expertise for a specific industry workflow — including industry definitions, metrics and benchmark questions — that can be automatically mapped to your unique data.

## What is a Genie Context Engine?

A Genie Context Engine is a pre-built agent coupled with a reference ontology for one industry domain, which is then automatically mapped to a customer’s unique data and processes. Each Context Engine includes:

- Industry definitions and metrics in a reference ontology.The core metrics each use case runs on, with the calculation and business definition behind each one.
- Automated mapping to your trusted data.A Genie Code installation skill maps each metric to your own data tables, so every figure is calculated the same governed way. Anything it can't match with confidence goes to your experts to validate.
- Benchmark questions with expected answers. Questions built for each use case, so you can test the agent before it goes live.
- Skills and data connections.Skills for each use case's analysis, plus optional connections to third-party data you already license, with more connections to follow.

Deploying a Context Engine results in a Genie Agent designed to answer questions or automate workflows for that domain with deep understanding of your specific data and business. Genie Ontology keeps adding context as your business changes, so the agent stays accurate after launch. Because each Context Engine covers a whole workflow, Genie can bring together factors that look harmless on their own but add up to a risk or an opportunity, so teams see it sooner. Setup takes days, not weeks. It's a fast start, and your experts stay in the loop on every mapping.

For data and AI teams, this is the shortest path to a working ontology: a reference model of the domain, mapped to the data your firm already governs.

![Description: A Genie Code skill installs the Genie Context Engine by mapping your columns to its metric view templates. After someone who knows the tables approves the mapping, it builds metric views in Unity Catalog on your own tables and creates a Genie Agent. Business users reach the agent through Genie One.](/images/posts/89d5d0476664.png)

## Five Genie Context Engines for core financial services workflows

Each Genie Context Engine is designed around the core decisions and workflows in a specific industry domain.

### For Banks

#### Context Engine for Credit Intelligence

Chief risk officers (CROs) and credit committees use Credit Intelligence on the commercial loan book to spot deteriorating exposures early, check deals against exposure limits and decide where to rebalance risk. It covers expected losses, risk grade migration and sector concentration. A question like "Which loan vintages are driving our non-performing loan (NPL) ratio?" returns an answer in seconds that a credit committee can verify.

![Description: A user asks whether a proposed revolving credit facility would breach the bank's single-obligor house limit. Genie answers with a summary and a chart comparing current and proposed exposure against the limit.](/images/posts/a36fb9e4a75b.gif)

#### Context Engine for Finance and Treasury Intelligence

CFOs and treasurers use Finance and Treasury Intelligence to find where pricing and capital allocation can improve margin. It works from net interest margin, liquidity, capital headroom and budget variances. A question like "What drove net interest margin decline in Q3?" goes from days of analysis to an answer in seconds, with the definition behind it.

![Description: A user asks what drove the quarter's net interest margin variance against budget. Genie splits the variance into margin and volume effects and charts it by business line.](/images/posts/a2ab2ca0f954.gif)

#### Context Engine for KYC and AML Intelligence

Know your customer (KYC) and anti-money laundering (AML) leaders use KYC and AML Intelligence to prioritize investigator capacity and keep cases moving. It tracks alert volumes, false positive reasons and aging cases, so teams can find where the backlog builds and decide where tuning would cut noise.

![Description: A user asks which monitoring scenarios have the highest false positive rate this quarter. Genie ranks the scenarios in a bar chart and lists alert volumes for each.](/images/posts/2a85d4b24894.gif)

### For Insurers

#### Context Engine for Underwriting and Actuarial Intelligence

Chief underwriting officers use Underwriting and Actuarial Intelligence to decide where to reprice, tighten or grow before renewals. It compares the commercial book against plan and flags where loss ratios run high or actual pricing sits below technical pricing — the expected price for the risk.

[翻译失败，原文如下]

![Description: A user asks which trade groups are running above their target loss ratio and whether they are priced above or below technical price. Genie answers with headline figures and a loss ratio chart by trade group.](/images/posts/53dc3d721040.gif)

### For Capital Markets

#### Context Engine for Investment Research Intelligence

Portfolio managers and research teams use Investment Research Intelligence to find out-of-consensus views, rebalance portfolios and run profit and loss (P&L) attribution, so the best ideas make it into portfolios. Answers come from your own holdings, estimates and ratings, with partner data optional.

![Description: A user asks which sectors drove the underperformance of active returns last quarter. Genie breaks the result into selection and allocation effects in a sector attribution chart.](/images/posts/8b63c787a124.gif)

People make the decisions. Genie Context Engines are read-only. Genie doesn't approve credit, place trades or file suspicious activity reports. Its job is to help teams find accurate answers to help make key decisions in financial workflows, with every number traceable. Many firms will use more than one Genie Context Engine, and a rich roadmap for expanding use cases and domains will follow throughout the year.

## Proven AI on data you trust

"Proven" means validated on your own data before go-live. Three principles shape how Genie for Financial Services works.

### Proven on your definitions

Your definitions win. Each Genie Context Engine ships reference definitions as a starting point. Once installed, themetric viewslive in your Unity Catalog and your team owns them. You can change a formula, adjust dimensions or add institution-specific filters, and every answer uses the version you approved.

![Description: On the left, a user asks what drove the quarter's net interest margin variance against budget, and Genie shows the pages it used. On the right, the Genie Ontology page for net interest margin shows its definition, the rules for using it and the metric views it relies on.](/images/posts/a70313da97eb.png)

### Proven before go-live, traceable after

Benchmark questions with expected answers let you test an agent on your own data before a business team relies on it. That discipline matters. In a benchmark built with Turing on enterprise data tasks, Genie with Genie Ontology passed91% of task runs, 1.6×the rate of the strongest frontier agent, while using less than half the tokens. After go-live, every answer shows the definition it used and traces back to the source data.

### Proven where your data lives

Genie runs inside each firm's own Databricks environment, under its existing Unity Catalog permissions, lineage and audit controls. You own and control your data, and Genie sees only what each user is allowed to see. Answers draw on governed calculations in Unity Catalog, with a trace back to the source data.

![Description: Inside your Databricks environment, a business user asks a question in Genie One. The Genie Agent answers from your approved metric views in Unity Catalog and reads only the tables that user is allowed to see. Every answer traces back to the source data.](/images/posts/f2983a6285d5.png)

## How financial institutions use Genie today

Financial institutions already use Genie to turn business data into trusted answers and actions. More than 20,000 organizations rely on Databricks, including nine of the top 10 global systemically important banks and more than 2,000 financial services customers.

## How partner data joins the same governed answers

You can combine your own data with licensed third-party data from data partners, including Cotality, Dun & Bradstreet, FactSet, LSEG, Moody's, Morningstar, MSCI, Nasdaq, S&P Global Market Intelligence and Socotra. Together they bring credit ratings and risk benchmarks, company and entity data, market pricing and estimates, index and factor analytics, published research, property data, and insurance policy and quote data into the same analysis as your own loan book, ledger, policies and claims, and investment holdings.

Partner data is optional and licensed directly from each provider. You connect supported data you already license, so external context stays inside the governed analysis of your own business. Supported partner connections vary by Genie Context Engine, and each listing (Credit,Finance and Treasury,KYC and AML,Underwriting and Actuarial,Investment Research) inDatabricks Marketplaceshows what's available.

![Description: Your own data and optional licensed data from data partners come together in Unity Catalog. Business users ask in Genie One and get one answer that uses both, traced back to the source.](/images/posts/f2b78fa30aa7.png)

## How to get started with Genie for Financial Services

Genie for Financial Services Context Engines are available today on the Databricks Marketplace, with configured agents accessible within Genie once deployed. A typical path looks like this:

1. Choose the Genie Context Engines that match your teams' workflows in Databricks Marketplace.
2. Install with Genie Code, which automatically maps the reference definitions to your tables.
3. Review and approve the proposed mappings with your domain experts.
4. Run the benchmark questions on your data and confirm the expected answers.
5. Deploy the Genie Agent to the business team, and build-in to existing research, prioritization, and approval workflows.

## Explore Genie for Financial Services

Explore Genie for Financial Services is available today. Explore the Genie Context Engines inDatabricks Marketplaceto find the ones that match your teams' workflows, or ask your Databricks account team about a first deployment with forward-deployed engineering (FDE) support.

To learn more:

- See how Genie for Financial Services works for banks, insurers and capital markets firms
- Read the Genie for Financial Services launch announcement
- Watch Genie for Financial Services in action
- Read the Genie Ontology benchmark results

### What is Genie for Financial Services?

Genie for Financial Services is the first offering in Genie for Industries, built for the core workflows of banks, insurers and capital markets firms. It launches with five Genie Context Engines for credit risk, finance and treasury, anti-money laundering, underwriting and investment research. Each one gives a business team a Genie Agent that answers from your own definitions and governed data, with a trace back to the source.

### What is a Genie Context Engine?

A Genie Context Engine is a reference ontology for one financial domain. Each includes industry definitions and metrics, a mapping to your trusted data, benchmark questions with expected answers, and skills and data connections for that use case. A Genie Code installation skill maps the definitions to your own tables, and the result is a Genie Agent built for that domain.

### How is Genie for Financial Services different from AI skills files?

A skills file teaches an agent how to calculate a metric, while a Genie Context Engine maps that metric to how your firm actually defines it. It connects those definitions to your governed data and tests the agent before it goes live. Answers are calculated from your data, not from a model's general knowledge.

### What if our definitions of NIM, NPL ratio or loss ratio differ from the Genie Context Engine's?

Your definitions win. Each Genie Context Engine ships reference definitions as a starting point. Once installed, the metric views live in your Unity Catalog and your team owns them, so you can change formulas, adjust dimensions or add institution-specific filters.

### How does Genie for Financial Services keep data secure?

[翻译失败，原文如下]

Genie runs inside your own Databricks environment, under your existing Unity Catalog permissions, lineage and audit controls. You own and control your data, and Genie sees only what each user is allowed to see. Every answer shows the definition used and traces back to the source data.

Announcements,NewsandFinancial Services

---

> 本文由AI自动翻译，原文链接：[Genie for Financial Services brings proven AI to banks, insurers and capital markets firms, grounded in their own governed data.](https://www.databricks.com/blog/genie-for-financial-services)
> 
> 翻译时间：2026-12-10 16:13
