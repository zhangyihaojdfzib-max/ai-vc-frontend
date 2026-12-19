---
title: 'The Databricks Decisions API is now generally available: 28x faster and 10x
  cheaper than frontier LLMs'
title_original: 'The Databricks Decisions API is now generally available: 28x faster
  and 10x cheaper than frontier LLMs'
date: '2026-12-18'
source: Databricks Blog
source_url: https://www.databricks.com/blog/databricks-decisions-api-now-generally-available-28x-faster-and-10x-cheaper-frontier-llms
author: ''
summary: '[翻译失败，原文如下]


  - The Databricks Decisions API is now generally available with multimodal support.
  On enterprise decision tasks, it delivers frontier acc...'
categories:
- 未分类
tags: []
draft: false
translated_at: '2026-12-19T07:18:48.679000'
---

[翻译失败，原文如下]

- The Databricks Decisions API is now generally available with multimodal support. On enterprise decision tasks, it delivers frontier accuracy at 70 ms median latency and 10x lower cost.
- Customers use the Decisions API to route requests, flag fraud risk, and verify agent work in critical interactive and batch workflows.
- Call the Decisions API through the REST API for interactive applications and Databricks SQL for large-scale batch workloads on your governed data.

Intelligence is eating software. Every day, we see developers migrate hard-coded rules in their software to automated decisions with AI. This shift is happening across the software stack from data pipelines to applications and across diverse use cases from fraud-detection to model routing. But for intelligence to become pervasive across applications, decisions need to be trusted, quick and cheap at scale.

That's why today, we're announcing the general availability of the Databricks Decisions API and new multi-modal support.At 28x the speed, 10x lower cost, and higher accuracy than Gemini 3.8 Flash, GPT-6 Luna, and Claude Haiku 5.5, the Decisions API makes it cost-effective to rewrite intelligence into applications. Unlike general-purpose LLMs built to generate text responses, the Decisions API specializes in classification, scoring and routing. Thousands of customers have already transformed their software with fast decisions:

#### Replacing hard-coded rules in applications

Decisions fail without fast situational context and sub-second execution.Averaging 70 ms per request, the Decisions API replaces hard-coded rules and human gates with dynamic decision-making in applications:

- Route incoming requests with live context: Inspect customer tier and active session history to send requests directly to the right human or specialized agent.
- Detect fraud risk in live support conversations: Flag suspicious messages as they come in and trigger protective actions with sub-second latency.
- Verify completed agent work: Check finished tasks against original ticket requirements, catching errors before they get closed out.

#### Running batch decisions at Lakehouse scale

Accurate batch decisions depend on rich historical and domain context, which already lives in your governed Databricks tables and volumes. By pairing that context with the Decisions API, teams can process millions of records in minutes:

- Classify support tickets at scale: Categorize hundreds of millions of historical tickets against product taxonomies to uncover recurring issues and prioritize engineering fixes.
- Generate training labels from domain records: Turn raw enterprise data into high-accuracy ground truths, accelerating model fine-tuning without manual labeling bottlenecks.
- Score search relevance across catalogs: Evaluate millions of query-product pairs against catalog and behavioral signals to improve ranking and conversion.

## How we benchmarked Decision AI

Before enterprises hand over their software to AI, they need proof that AI can deliver accurate answers at low latency. As we worked with customers during the Decisions API beta, we realized that existing public benchmarks diverge from enterprise applications.

To address this, our research team built a 1,200-question benchmark derived from public datasets and synthetic scenarios modeled on:

- Risk detection: Spotting unmasked personal information in shipping orders or verifying whether a login reset was completed for the intended account.
- Routing and classification: Distinguishing an invoice from a lease or rent roll or identifying why a customer contacted support.
- Relevance and accuracy verification: Checking whether a contract supports a specific claim, confirming an agent met task requirements or validating whether a product matches a search query.

Accuracy and speed are the key differentiators for decisions APIs. We compared decision models from Microsoft, OpenAI, Cloudflare, TypeSafe AI and Databricks on the Pareto frontier, looking at the optimal trade-offs between accuracy and latency.

On enterprise applications, theDatabricks Decisions API achieved the highest accuracy with a median latency of 70 ms.Compared to the smallest frontier LLMs Gemini 3.8 Flash, Claude Haiku 5.5, and GPT-6 Luna, the Decisions API is, on average, 28x faster and 10x lower cost.

![quality versus latency on the benchmark of Decision AI models](/images/posts/c963b5cfda57.png)

## How Databricks uses the Decisions API

Our own engineering teams run Decisions API in production, passing direct speed and cost savings back to customers:

- Smart routing in Unity Gateway:Unity Gatewayacts as the centralized control plane for enterprise AI traffic, managing routing, governance and model selection across organizations. Itssmart routeruses Decisions API to evaluate the complexity of incoming coding prompts, sending routine tasks to lighter models while reserving heavy reasoning models for complex engineering work. That context-aware routing makesmodel selection 7x faster and cuts overall task costs by up to 50%without sacrificing quality or adding latency.
- Personalized campaigns in Databricks Customer Lake:Customer Lakeunifies fragmented customer records into governed profiles so marketing and growth teams can activate their data directly. Decisions API automatically structures diverse data, eliminating manual data tuning, and evaluates behavioral and demographic signals to match millions of customers with the right marketing offer10x faster than Claude Opus 4.6 and Sonnet 5.5at equal or better quality.
- Faster Document AI:Document AIparses and extracts structured data from messy enterprise files like contracts and invoices for agentic workloads. Using Decisions API, Databricks inspects each document's layout complexity, sending standard pages through lightweight parsers while reserving heavier vision models for dense tables or complex forms,cutting extraction latency by 2x while maintaining accuracy.

## Make your software intelligent today

Reach for decision models when you're calling frontier models for classification, writing rules against a select number of fields when richer context is available, adding more if/else branches to handle edge cases or building workflows that block on human judgment. These are all opportunities to simplify your code and build more intelligent software.

Databricks Decisions API is generally available today. Use theREST APIorSQLfor real time and large-scale data applications.

1. What is the Databricks Decisions API?

TheDecisions APIanswers one or more questions about text, structured data or images and returns a probability, a choice or a score for each. You can use it to route support tickets, decide whether an event needs attention or prioritize work with your own rubric.

2. What kinds of decisions can the Decisions API make?

The Decisions API supports three question types, and you can mix them in one call:

- Yes/no: returns the probability that a statement is true.
- Choice: picks one label from 255 named choices and returns probabilities for each label plus a confidence score.
- Score: rates the input on an ordered scale of 2 to 10 criteria and returns a probability-weighted score.

3. When should I use the Decisions API instead of a general-purpose LLM?

Use the Decisions API for classification, scoring and routing. Use a general-purpose LLM throughai_querywhen you need to generate content or control the prompt, model or output format more precisely. Databricks recommends starting with a task-specific AI Function when one fits your goal. The blog reports 28x faster speed and 10x lower cost than frontier LLMs for these tasks.

4. Is my data secure when I use the Decisions API?

[翻译失败，原文如下]

Your data is processed inside the Databricks security perimeter. Databricks doesn't store the inputs you pass to the function. It keeps only run metadata, such as the Databricks Runtime version. Availability varies by region, so check that your region is supported.

5. How do I call the Decisions API from SQL or an application?

In Databricks SQL or Databricks Runtime, callai_decidewith astate(your input), a set ofquestionsandoptions => map('version', '2.0'). To call it outside SQL, such as from a live application or agent, use the AI Functions REST API.

Announcements

### Get the latest posts in your inbox

Subscribe to our blog and get the latest posts delivered to your inbox.

---

> 本文由AI自动翻译，原文链接：[The Databricks Decisions API is now generally available: 28x faster and 10x cheaper than frontier LLMs](https://www.databricks.com/blog/databricks-decisions-api-now-generally-available-28x-faster-and-10x-cheaper-frontier-llms)
> 
> 翻译时间：2026-12-19 07:18
