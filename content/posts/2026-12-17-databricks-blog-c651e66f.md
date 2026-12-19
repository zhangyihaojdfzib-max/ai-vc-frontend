---
title: The Most Underestimated Dataset In Your Data Estate
title_original: The Most Underestimated Dataset In Your Data Estate
date: '2026-12-17'
source: Databricks Blog
source_url: https://www.databricks.com/blog/most-underestimated-dataset-your-data-estate
author: ''
summary: '[翻译失败，原文如下]


  - AI agent traces record every model call, retrieval and tool use behind a result,
  yet most observability tools delete them after about t...'
categories:
- 未分类
tags: []
draft: false
translated_at: '2026-12-19T07:18:51.451839'
---

[翻译失败，原文如下]

- AI agent traces record every model call, retrieval and tool use behind a result, yet most observability tools delete them after about two weeks.
- Retained and governed, traces power a learning loop: flagged failures become evaluation test cases, and traces reveal how work, cost and quality actually flow.
- Treat traces as first-class data: capture to OpenTelemetry, attach join keys, redact at capture, set retention by field and name an owner.

A support agent that handles a million conversations a month leaves behind about 1 TB of trace data, roughly 1,000 times more than the tickets it resolves. Popular observability tools keep traces for about two weeks (15 days in Datadog APM, 14 in LangSmith), so most of that record of how the agent actually worked expires by default.

The more sophisticated AI teams already know the limit is rarely the model, which is commoditizing fast, but how well they feed it their own data as context. Yet even these teams tend to overlook the data their own agents generate.

Each request an agent handles produces a trace: a detailed history of the model calls, data retrievals and tool use behind the result. A typical agentic request generates dozens of individual records, known as spans, each capturing its inputs, outputs, timing, resource consumption, execution status and quality assessments.

## Traces are a record of behavior, not engineering exhaust

It's tempting to treat traces as engineering exhaust. In traditional software, where behavior is largely predetermined, telemetry is mostly useful for troubleshooting: Why is the app slow? Why did this transaction fail? There was little reason to keep it for long.

Those questions still matter, but what we trace has changed. Product analytics spent decades studying how people use software. As agents take on more of the work and act on people's behalf, we also need to understand how the software itself behaves, and that behavior varies from one request to the next. Traces are the durable record of what the application actually did.

The code only tells you what it could do.

We underestimate trace data in three ways:

- From observability to learning.Retained over time, traces turn real failures into test cases, and fixes produce better traces. This cycle, the learning loop, makes the product a source of data for its own improvement.
- From transactions to work.Traces record each step of the work, where transaction systems record only the result.
- From linear to multiplicative growth.The number of interactions, the steps in each, the detail captured and the length of retention are all rising at once, so volume multiplies. Much of that volume is customer content, so the governance burden grows with it.

Traces deserve the same treatment as any other critical data asset: open to the teams who can learn from them, and governed like the rest of your data estate.

## From observability to learning: every failure can become a test case

An AI trace carries far more than a traditional one. Each span is typed (a model call, a retrieval or a tool call), and it often holds the full prompt, the documents retrieved and the model's complete answer, along with the tokens and cost of that step. Session and user IDs tie related traces together, so a multi-turn conversation reads as one story. What's new is that quality judgments can be attached after the fact, whether a customer's thumbs-down or a score from an automated judge running on a sample of production traffic.

Those judgments close the loop. A trace flagged as wrong, paired with the answer it should have given, becomes a test case that the next version of the agent must pass before it ships. Over time the evaluation set reflects how customers actually use the product, not how the team imagined they would, which is the strongest argument for keeping richer traces for longer.

Not every use of a trace runs on the same time horizon. There are three distinct feedback loops. Within a single request, the execution loop checks and retries the agent's steps in milliseconds. Over seconds to days, the operational loop uses trace metadata (latency, tokens, cost, errors) to tune routing, caching and capacity. Over weeks or months, the learning loop turns flagged traces into evaluations and into better prompts, context and models. Observability tools are built for the operational loop, and two weeks of retention suits it. The learning loop runs on a much longer time horizon, and its evaluation set keeps growing.

An evaluation set is also a record of what your company considers a good answer: the refund edge case a senior agent knows by heart, the tone legal signed off on, the step that must never be skipped. Built from authentic traces, it captures institutional knowledge and expertise in a form that can be leveraged for every new version of the agent, independent of the model.

## From transactions to work: traces show how the job gets done

Transaction systems record outcomes: a refund issued, a claim approved, an order shipped, a ticket closed. Traces record the path to the outcome. For a refund, the trace shows which policy the agent retrieved, which customer records it checked, where it handed off to a person and how long that took, and which model calls cost money without changing the answer.

Process mining built a whole discipline on reconstructing paths like this from scattered event logs. With agents, the path is recorded step by step, as a byproduct of doing the work. Across thousands of runs, that record shows where a process still needs people, and where policy and practice have drifted apart, which is knowledge no transaction table holds.

## From linear to multiplicative growth: volume compounds, and so does risk

Each of the four multipliers is modest on its own. Together they compound, and the support agent from the opening shows how fast. Assume each conversation runs about 10 requests of about 10 spans each, at roughly 10 KB per span. That's about 1 MB of trace data per conversation against about 1 KB for the ticket it resolves, or about 1 TB a month in traces against about 1 GB in tickets.

The bytes themselves are cheap; what they contain is not. A year of full-content traces at that scale is roughly 12 TB of customer prompts, retrieved documents and model answers, much of it personal or confidential. Left in engineering tools, that data spreads across vendors, notebooks and sandboxes, each with its own access rules, until no one can say who has seen a customer's data, whether it has outlived policy, or how to delete it on request. Data like this needs real stewardship: deciding what to capture or redact, who can see it, and what to keep, for how long and at what cost.

Retention, more than capture, is the hardest of those decisions. Privacy rules push toward keeping less, for less time, while evaluation pushes toward keeping more, for longer. The emerging answer combines tiering with encryption: metadata broadly, full content briefly or for a sample of runs, and aggregates long term, with sensitive fields encrypted or tokenized so they stay protected for as long as they're kept. Each tier serves a different loop: metadata feeds day-to-day tuning, a reviewed sample of full-content traces feeds evaluation, and long-term aggregates show how the work itself is changing and how the product should evolve.

Governance is often framed as the cost of keeping traces, a risk mitigation requirement. But it's also what makes the data usable. If traces are encrypted or redacted at capture, and access can be controlled the same way it is for all customer records, traces can be retained for learning, and data teams can query them without a time-intensive legal review each time. Without that, the only safe choice is to delete them after a short period, and with that the learning loop is lost. At the limit, the "safest" data is data nobody ever has access to, and at that point it offers no value.

[翻译失败，原文如下]

Where traces live matters for the same reason. If each use gets its own tool (gateway logs and application performance monitoring for operations, a separate evaluation tool for learning, notebooks for analysis), you end up with several copies of customer content, each under its own access model. That creates a governance nightmare, or unnecessary friction for anyone trying to learn from them (or both).

## Traces belong with the rest of your business data

We still often see traces handled the way they were when they only helped diagnose outages: kept briefly, in specialized tools, and read mostly by engineers. Once traces feed product decisions and financial planning, that setup stops fitting. Enriched with billing data, customer records, product telemetry and quality scores, a trace showing that an agent made seven model calls also shows whether those seven calls were worth making, and for which customers.

Agentic applications tend to use 5 to 25 times the tokens of a conventional chat turn, and traces show where those tokens go. Cost per customer or per successful task is only visible at the span level.

## Your agents' history is proprietary data

Companies usually list customer records, transaction history, industry datasets and intellectual property as their unique data. Few include the accumulated history of how their agents actually work.

Prompts get rewritten and models get replaced, but the traces, eval sets and judges carry over. A team with a year of evaluation data can tell within a day whether a new model is worth switching to. When everyone has access to the same models, the edge goes to the company that learns fastest from how its own agents work, and that record lives in the traces.

## The companies that learn from their traces will pull ahead

As code gets cheaper to generate, it's worth less as an asset. The value moves to the data that running software produces, and to how well a company learns from it.

The inputs to that software (specifications, business rules, policies) are still written by people, and they change only when someone edits them. Traces are produced with every request, and they keep growing. They're where specifications, evaluations and outcome measures get checked against what actually happened, and where the expertise unique to your company is recorded.

Transaction records, clickstreams and sensor readings each became central to the business once companies learned to use them, and trace data is on the same path. Most companies will end up with a great deal of it. The open question is whether they can learn from it, and the answer will separate the AI products that keep improving from those that stall.

## Five steps to start treating traces as first-class data

1. Capture to an open standard.Instrument agents with OpenTelemetry-compatible tracing, so your traces don't depend on any one tool.
2. Attach join keys.Record request, session and customer IDs on every trace, so it can be joined with billing, customer and product data later.
3. Redact at capture.Decide which fields are masked before traces are stored, not after copies have spread. Swapping names and account numbers for stable tokens, and keeping full content only for a reviewed sample, preserves what evaluation needs without keeping everything.
4. Set retention by field, not by trace.Agree how long each tier is kept, and who signs off on exceptions, before the volume arrives.
5. Name an owner.Give trace data an accountable owner for quality, access and cost. We recommend the data platform team. Its job has already grown from storing records, to opening up access, to supplying trusted context for agents. Owning the record of how those agents work is the next step.

## Why Databricks

At Databricks, we believe trace data belongs with the rest of the data estate. We think the lakehouse is the best place for it, for five reasons.

- Trace any agent, wherever it runs.MLflow Tracing is built on OpenTelemetry, so agents built with any framework, in any language and deployed on any platform can send traces in. Wherever the application runs, its traces are stored, governed and evaluated in one place on Databricks, so openness never means sprawl.
- Control access, cost and capacity at runtime.Unity Gateway sits in front of the models and tools your agents call: foundation models on Databricks, external providers and MCP servers. The same Unity Catalog permissions that govern your tables decide who can call what, rate limits and fallbacks keep capacity and spend in check, and usage tracking records requests, tokens and latency by user and endpoint. That's the operational loop, run on the same platform as your traces. Gateway data shows what each caller spent on each model, and traces show which step in a task drove the cost.
- Answer business questions with SQL.Join traces to billing, customer and product data without exporting anything. Traces are stored in OpenTelemetry format as Delta tables in Unity Catalog, and third-party OTel clients can write to those tables directly.
- Govern traces like customer data.Traces often contain personal information and proprietary documents, and Unity Catalog applies the same access control, lineage and auditing you already rely on for the rest of your data. Export what you need to tools like Datadog, but keep the governed system of record in Unity Catalog.
- Turn what you see into improvements.The same traces drive debugging, evaluation and production monitoring, closing the learning loop, and they can feed AI/BI dashboards and Lakeflow pipelines. Teams can explore them in natural language with Genie, so insight isn't limited to observability specialists.

In practice, the question from earlier, whether those seven model calls were worth making and for which customers, becomes a single query joining trace tables to billing and customer data. Because traces are governed centrally, anyone with the right access can answer it, whether they write SQL or ask in plain language.

### What is an AI agent trace?

A trace is a detailed history of the model calls, data retrievals and tool use behind an agent's result. A typical agentic request generates dozens of records, called spans, each capturing inputs, outputs, timing, resource consumption, execution status and quality assessments.

### Why should companies keep traces longer than observability tools do?

Short retention suits troubleshooting, but not learning. Popular observability tools keep traces for about two weeks, while the learning loop runs over weeks or months, turning flagged traces into evaluation test cases that every new version of an agent must pass.

### How much trace data does an AI agent generate?

Far more than the transactions it completes. A support agent handling a million conversations a month can produce about 1 TB of trace data, roughly 1,000 times the size of the tickets it resolves, or about 12 TB of full-content traces per year.

### How should sensitive data in traces be governed?

Govern traces like customer data. Redact or tokenize sensitive fields at capture, tier retention (metadata broadly, full content briefly or for a reviewed sample, aggregates long term) and apply the same access controls used for other customer records, so traces can be retained and queried without repeated legal review.

### How does Databricks help teams manage trace data?

Databricks stores and governs traces alongside the rest of the data estate. MLflow Tracing is built on OpenTelemetry, traces are stored as Delta tables in Unity Catalog, Unity Gateway controls access and spend for models and tools, and teams can analyze traces with SQL, AI/BI dashboards or Genie.

## Where to learn more

[翻译失败，原文如下]

- MLflow Tracing on Databricks: end-to-end observability for GenAI apps and agents
- Storing traces in Unity Catalog: governed Delta tables, SQL access, no per-experiment limits
- Agent observability and quality: the loop from finding issues to monitoring in production
- Evaluate and monitor AI agents: measuring quality, cost and latency
- Unity Gateway: permissions, rate limits and usage tracking for models and tools

### Get the latest posts in your inbox

Subscribe to our blog and get the latest posts delivered to your inbox.

---

> 本文由AI自动翻译，原文链接：[The Most Underestimated Dataset In Your Data Estate](https://www.databricks.com/blog/most-underestimated-dataset-your-data-estate)
> 
> 翻译时间：2026-12-19 07:18
