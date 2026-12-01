---
title: Aurasell runs millisecond AI sales agents with Lakehouse//RT
title_original: Aurasell runs millisecond AI sales agents with Lakehouse//RT
date: '2026-12-01'
source: Databricks Blog
source_url: https://www.databricks.com/blog/aurasell-runs-millisecond-ai-sales-agents-lakehousert
author: ''
summary: '[翻译失败，原文如下]


  - One data foundation for AI sales agents: Aurasell replaces a stack of GTM tools
  with agents that prospect, manage pipeline, and coach r...'
categories:
- 未分类
tags: []
draft: false
translated_at: '2026-12-01T18:24:39.776346'
---

[翻译失败，原文如下]

- One data foundation for AI sales agents: Aurasell replaces a stack of GTM tools with agents that prospect, manage pipeline, and coach reps, all built on the Databricks Data + AI Platform, giving agents access to unified, governed business context.
- Production in months with one engineer: Building on Databricks took Aurasell from a blank page to production in four to five months, with Unity Gateway routing every agent call to the right model to balance quality, latency, and cost.
- Millisecond serving without copying data: Lakehouse//RT cut Aurasell’s serving costs 7x and average query latency from 1–2 seconds to 200–300 ms, directly on Unity Catalog-governed lakehouse tables.

Every sales organization wants AI agents that find the right buyers, write the right message, and flag deals that are about to slip. Few have the data foundation those agents need. Aurasell was built around that gap. By building on the Databricks Data + AI Platform, Aurasell brings together the data, governance, and real-time performance needed to power AI agents with enterprise context and turn that context into action.

## Why sales needs AI, and why today's GTM stack holds it back

Sales reps spend most of their week on work that isn't selling. In Salesforce's 2026 State of Sales report, reps said only 40% of their time is spent meeting with customers and prospecting. The other 60% goes to building quotes, planning, entering data, and other administrative work.

That work is where AI performs best, and sales teams have noticed. More than half (54%) already use AI agents, and Gartner found that sellers who partner effectively with AI are 3.7 times more likely to meet quota. The bigger opportunity goes beyond saving time. An agent can watch every signal on every account, follow up within minutes, and keep every opportunity current, which no team of humans can do at scale.

The catch is the data those agents depend on. The average seller uses eight tools to close a deal, and 42% say they feel overwhelmed by them. Each tool keeps its own data, and only a thin, structured slice makes it back to the CRM. A call recorder might push a transcript into the CRM, but the raw recording and the context around it stay behind. Web research, event leads, and social signals often fail to reach anywhere an agent can access.

Agents working from fragmented context produce generic outreach and unreliable recommendations. For AI agents to make informed decisions and take meaningful action, they need access to unified, governed data that reflects the full context of the business. As one Aurasell customer atImpala.aiput it, "What separates people who use AI in a good vs. great way is context."

There is also a design problem. CRMs, designed as the cornerstone of the sales tool stack, are built as systems of record: reps log what happened so managers can see the pipeline. Every other tool in the stack feeds the CRM, so its limits become the limits of the whole stack. The CRM is only as current as the last rep who had time to update it. Notes go in late or not at all, forecasts rest on stale data, and the first sign that a deal is in trouble sits unseen in an inbox or a call recording. By the time the CRM shows the problem, the deal is already gone. Teams pay twice: once in the hours reps spend feeding the system, and again in the revenue it fails to protect. Point an AI agent at that data, and it inherits every gap.

## What Aurasell built: a system of action

Aurasell brings top-of-funnel prospecting, opportunity management, and post-sales data into one platform (Figure 1). It keeps both structured and unstructured data at full fidelity so agents can use it all. On top of that data sits an agent harness that runs Aurasell's production agents and lets customers build their own. This approach gives agents access to the business context they need to move beyond answering questions and take action across the revenue cycle.

![Figure 1.Aurasell's agents work across the full revenue cycle on a single data foundation.](/images/posts/a210d31ea50f.png)

Across the funnel, that looks like this:

- Targeting:Aurasell identifies a company's ideal customer profile and buyer personas from its website or documentation, then finds matching accounts and contacts from more than950 million contacts and 84 million accountsincluded out of the box.
- Signals:Website visits, event leads, LinkedIn activity, news, and job postings roll up into a single warmth score.
- Prospecting:Agents run a personalized sequence for each prospect across the channels where that person is most active, respond to replies, and book the meeting.
- Deal execution:Agents create and update opportunities, attach the right conversations and signals, forecast risk, and coach reps against the team's framework, such as MEDDPICC or SPICED.
- Close:When a deal is ready to close, agents draft the quote from the account's calls, recordings, and conversations, and the rep reviews and sends it.
- Custom agents:Customers describe a workflow in plain English. Aurasell selects the data, models, and MCP tools, applies role-based access controls, and deploys the agent on a schedule. WithAgent Builder, TCI Transportation connected a third-party intent signal in 10 minutes without code, and Xerox enriched and analyzed more than 85,000 customer accounts.

Customers see it in the results. After consolidating six GTM tools into Aurasell,Avo Automationincreased sales velocity by 35% and reduced research and manual tasks by 70-80%.TCI Transportationrolled the platform out to every rep within 45 days and has seen a 12.3% increase in close rate since then.

## Why Aurasell built on Databricks

Aurasell's first architecture decision was to put all of its data, from external sources and its own APIs, in one place. The team looked at assembling that from open source components and found it would mean stitching together five or six tools for ingestion, querying, ETL, and BI connectivity.Databricksprovided a unified foundation for data ingestion, processing, analytics, and AI, reducing the complexity of integrating and managing separate systems. With Unity Catalog, Aurasell can govern its data centrally while making that data available to the agents and applications that depend on it.

Aurasell started building its data foundation in January 2025 and was running in production by May, with a single engineer. The team estimates Databricks saved at least four to six months of effort, about 30 to 40% of the build time, plus roughly 20% in staffing that would otherwise have gone to operations.

The same reasoning applies to models. Aurasell is deliberately model-agnostic, so each agent task runs on the model that best balances quality, latency, and cost.Databricks Unity Gatewayhandles routing across providers and fails over when a provider has an outage, which is how Aurasell targets three nines of availability. Routing matters more over time: the team expects open-weight models to handle 70-80% of its workloads by the end of next year.

## AI agents need real-time data — and traditional data warehouses couldn't keep up

Aurasell's agents and dashboards generate roughly 300 to 400 queries per second around the clock. On a traditional data warehouse, queries averaged one to two seconds. Dashboards loaded slowly, agent conversations stalled, and powering that concurrency meant running several warehouse clusters at prohibitive cost.

The usual answer is to copy hot data into a separate real-time database. Aurasell evaluated that path, but it ran counter to the platform's core principle. A second copy brings a second set of pipelines, a second governance model, and a new silo. It also means agents can get different answers depending on which system they query.

## Lakehouse//RT results: 7x lower cost, millisecond latency

[翻译失败，原文如下]

All of Aurasell's data was in the Databricks Lakehouse. OnceLakehouse//RTlaunched, the team could test immediately with no data migration and no new infrastructure. Lakehouse//RT runs low-latency, high-concurrency queries directly on lakehouse tables governed byUnity Catalog, so there is nothing to copy. Lakehouse//RT extends the Databricks lakehouse to real-time analytics and AI serving workloads without requiring a separate serving layer. This allows Aurasell to deliver millisecond responses while maintaining a single, governed data foundation.

More than 80% of the analytics and data-discovery agent queries generated by the platform are now routed to Lakehouse//RT.

Agents now respond quickly, and in-product dashboards load without lag. Keeping the data in one place also preserves query flexibility: agents can join any table they need, without the query-pattern limits a specialized serving store can impose. Because the data never leaves the lakehouse, agents also query Aurasell's full GTM context layer directly: every signal, conversation, and account record, joined however the task requires, without the query-pattern limits a specialized serving store can impose.

By combining real-time performance with unified governance, Aurasell can scale agentic AI workloads without introducing additional data silos. This demonstrates how the Databricks Data + AI Platform helps organizations move AI agents into production while reducing infrastructure complexity and serving costs.

## Where agentic sales goes next

Aurasell expects the signals its agents watch to grow exponentially as companies trust AI platforms with more of their data. Every new signal means more data to ingest, more queries to serve, and less time to act on each one. For Aurasell, the data layer is the deciding factor.

If your reps are still feeding a system of record, it's time to put agents to work on the rest of the job.Explore how Aurasell's agents work the full revenue cycle, from the first signal to the signed contract.

And if you're building AI-native products of your own, Aurasell's experience shows that serving agents at scale doesn't require a second database or a second copy of your data.Learn how Lakehouse//RTdelivers millisecond performance and high concurrency directly on governed lakehouse data, then talk to your Databricks account team about putting it to work.

### What is Aurasell?

Aurasell is an AI-native go-to-market platform. It replaces separate prospecting, pipeline, and coaching tools with AI agents that work from one data foundation built on Databricks.

### What is Lakehouse//RT?

Lakehouse//RT is the real-time tier of the Databricks lakehouse. It runs low-latency, high-concurrency queries directly on lakehouse tables governed by Unity Catalog, so apps and agents don’t need a separate serving database.

### How did Lakehouse//RT improve Aurasell’s performance and costs?

Average query latency dropped from 1–2 seconds to 200–300 milliseconds, and simple lookups now return in 50–60 milliseconds. About 300 concurrent queries now run on one warehouse instead of several, and serving costs fell by about 7x.

### Do you need to copy data out of the lakehouse to serve real-time AI agents?

No. Aurasell looked at moving hot data into a separate real-time database but decided against it, because that would mean a second set of pipelines, a second governance model, and the risk of agents getting different answers. With Lakehouse//RT, its agents query lakehouse tables directly.

### How long did it take Aurasell to build its platform on Databricks?

Aurasell started building its data foundation in January 2025 and was in production by May, with a single data engineer. The team estimates Databricks saved at least four to six months of effort.

### How does Aurasell choose which AI model each agent uses?

Aurasell doesn’t tie itself to one model provider, so each agent task runs on the model that best balances quality, latency, and cost. Databricks Unity Gateway routes calls across providers and fails over during outages.

Partners

### Get the latest posts in your inbox

Subscribe to our blog and get the latest posts delivered to your inbox.

---

> 本文由AI自动翻译，原文链接：[Aurasell runs millisecond AI sales agents with Lakehouse//RT](https://www.databricks.com/blog/aurasell-runs-millisecond-ai-sales-agents-lakehousert)
> 
> 翻译时间：2026-12-01 18:24
