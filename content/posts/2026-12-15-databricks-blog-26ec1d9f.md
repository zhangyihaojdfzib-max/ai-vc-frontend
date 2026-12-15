---
title: How EOS built an AI agent for field service
title_original: How EOS built an AI agent for field service
date: '2026-12-15'
source: Databricks Blog
source_url: https://www.databricks.com/blog/how-eos-built-ai-agent-field-service
author: ''
summary: '[翻译失败，原文如下]


  - EOS had the knowledge to fix almost any machine issue, but it was spread across
  multiple systems and took up to 30 minutes to find.

  - A...'
categories:
- 未分类
tags: []
draft: false
translated_at: '2026-12-15T21:05:06.347124'
---

[翻译失败，原文如下]

- EOS had the knowledge to fix almost any machine issue, but it was spread across multiple systems and took up to 30 minutes to find.
- A custom AI agent on Databricks combines ai_parse_document, hybrid AI Search with reranking, Model Serving and Unity Catalog to return grounded, cited answers.
- Each question saves 2 to 15 minutes. Across more than 22,000 questions in 2026, that adds up to an estimated 730 to 5,500 hours.

When an EOS machine goes down at a customer site, the fix has often been found before, by another engineer in another country. Finding it again could take 15 to 30 minutes across five systems. EOS built a custom AI agent for field service on Databricks that searches more than 130,000 past service cases, manuals, spare parts data and training videos and returns a cited answer in seconds. The lesson for other service teams is that most of the accuracy comes from the data work, not the model: parsing visual manuals, checking part numbers against the product structure and scoring every answer.

## About EOS

EOS GmbH, headquartered in Krailling near Munich, Germany, makesindustrial 3D printingsystems for metals and polymers, along with materials, software and services. More than 250service employeesin more than 60 countries install, maintain, troubleshoot and optimize EOS systems for customers worldwide.

## Why field service knowledge is hard to find

A fix found once was searched for again and again. When a machine went down, the fix was often already documented. The hard part was knowing where to look, because service knowledge lived in five places:

- Enterprise resource planning (ERP): spare parts and product structures
- Customer relationship management (CRM): historical service tickets
- Document repositories:service manuals, installation guides and functional descriptions
- Technical knowledge repository:troubleshooting articles, best practices and support articles
- Training platform:repair videos and walkthroughs

A similar issue might already have been solved in another region, but finding that case took time. Troubleshooting also depended on individual experience, and newer engineers could not easily tap into what senior colleagues knew. Finding the right answer could take 15 to 30 minutes and often required an escalation.

## The goal: fixed once, found in seconds

Once a fix is found, every engineer should be able to reuse it. EOS wanted service teams to ask a question in plain language, the way they would ask an experienced colleague, and get an answer in seconds. Every answer had to show its sources, so engineers could check them before acting on the machine.

## How the AI agent answers a field service question

The governed custom AI agent works like a colleague who has read every manual, ticket and parts list at EOS.

It is a custom, code-first AI agent. The agent logic is packaged withMLflowand runs on a CPU Model Serving endpoint. It calls AI Search and a Databricks-hosted large language model (LLM) throughUnity Gateway. Engineers use it through a chat app onDatabricks Appswith enterprise single sign-on.

EOS chose a custom agent over a managed document Q&A tool because service questions need more control. The agent looks up tickets by machine serial number, normalizes product names (for example, "P7" → "P770") and checks every part number against the product structure before showing it.

How a question is answered:

1. Someone in service, from field service engineers to technical and 2nd-level support, asks a question in plain language in the app.
2. The agent, powered by OpenAI GPT-6 Luna, decides which tools to call. If a machine serial number is mentioned, it first looks up that machine's service tickets.
3. It then searches six AI Search indexes in parallel with hybrid (keyword + semantic) search, covering service tickets, troubleshooting articles, service manuals, functional descriptions, spare parts and training videos.
4. The results are reranked with theAI Search reranker, so the most relevant context comes first. About 10 results per index (30 for training videos), roughly 80 in total, are passed to the LLM, and the team tunes these numbers monthly to match the model's capabilities.
5. Every part number found in the results is verified with a second lookup against the product structure before it is shown.
6. The agent writes a structured answer, a short summary followed by detailed sections, with citations and links back to the source tickets, documents and videos.

## The data foundation

All sources are ingested into Databricks and governed in Unity Catalog, with full lineage from source system to answer. Automated pipelines keep knowledge current by following each source's update schedule.

The data follows the medallion pattern. The Bronze layer stores raw data from ERP, CRM, the document repositories, the knowledge repository and the training platform. The Silver layer standardizes, cleans and enriches it and applies quality checks and privacy controls. The Gold layer prepares search-ready datasets, embeddings and summaries for answer generation.

![image4.png](/images/posts/3c6bd8e06fca.png)

## How to make technical PDFs with diagrams searchable

Service documents are often visual. Manuals include diagrams, screenshots, drawings and photos that matter for troubleshooting. Databricksai_parse_documentextracts text, tables, figures and document structure from technical PDFs.

Diagrams, screenshots and illustrations become searchable through AI-generated descriptions, and 74 structured tables are extracted from the technical documents. Documents are then split by section headings rather than fixed page windows, so each chunk keeps its original structure.

## How the agent finds the right spare part

Product structures in enterprise systems are deeply hierarchical. A single machine can contain thousands of components across assemblies and sub-assemblies. Engineers often describe parts by function or appearance, while systems store them by formal product structure.

EOS created a searchable product-structure view in which every replaceable component carries its assembly lineage. The assistant combines semantic search over natural-language part descriptions with structured filters for machine type and attributes, then verifies each result against the product structure and replacement relationships. This helps engineers find the right spare part without needing to know the full product hierarchy.

## The architecture: what happens between question and answer

![image2.png](/images/posts/c315c5ce8afd.png)

## How EOS measures answer quality in production

Every request is traced in MLflow, so the team can see what was retrieved and how each answer was built. Engineers rate answers with a thumbs-up or thumbs-down and can add a comment to a negative rating, which is logged against the trace.

On top of user ratings, every answer is scored automatically for groundedness, relevance and F1, a score that measures how closely an answer matches a reference answer. Because there are no hand-written reference answers, a second model, OpenAI GPT-6.2 Sol, generates the reference that F1 is measured against. Answers above a quality threshold are written to a separate scored Q&A index.

Unity Gateway provides visibility into model usage, token consumption and governance controls. Together, these tools give the team a practical view of quality, usage and system behavior in production.

## Results: hours saved across 22,000 questions

[翻译失败，原文如下]

- Faster issue resolution:each answer saves 2-15 minutes. Across more than 22,000 questions in 2026, that adds up to an estimated 730 to 5,500 hours (22,000 questions × 2–15 minutes).
- Scaled service expertise:more than 130,000 historical service cases are available to engineers across locations and experience levels.
- Clearer knowledge gaps:usage and feedback show which documents are missing, outdated or underused.
- Growing adoption:the assistant has reached the entire service organization. More than 250 service employees used it in 2026, about 160 of them every month, and it answered more than 22,000 questions.

## What's next

- File upload and voice input: both features are built and running in development. Engineers will be able to attach photos and documents or ask questions by voice.
- Keeping pace with new models:the team regularly evaluates newer LLMs, such as GPT-6.2 Sol, and tunes retrieval settings, such as the number of reranked results, to match each model's capabilities.
- Broader automated ingestion:more EOS enterprise systems will be connected through automated pipelines, so new service knowledge becomes searchable without manual effort.
- Independent evaluation:the team is testing different LLM providers for writing reference answers, and for judging them, so no single model grades its own work.
- Predictive service:future use cases will combine service history with machine telemetry to detect issues before a machine fails.
- Lakebase for live context:low-latency operational data, such as conversation history, user preferences and live service context, will sit alongside the lakehouse.

## Lessons for other field service teams

EOS never lacked service knowledge. The challenge was getting it to engineers at the moment they needed it. Most of the accuracy came from the data work, not the model. Five lessons apply to any service team building a similar agent:

- Check structured IDs with a fixed lookup.Every part number in an answer is verified against the product structure before it is shown, so engineers never get a part number that doesn't exist.
- Normalize product names before searching.Engineers write "P7" while systems store "P770". Mapping short forms to official names makes sure the search finds every relevant case.
- Chunk documents by heading, not by page.Splitting manuals by section keeps each procedure together, and AI-generated figure descriptions make diagrams searchable.
- Retune retrieval whenever the model changes.The team reviews the number of reranked results per index every month, because a stronger model can use more context.
- Use a second model to write reference answers.Without hand-written answers, a second LLM creates the reference for F1, and the team is testing other providers so no single model grades its own work.

### Why a custom agent?

Service questions need more than document Q&A. The agent searches six indexes, looks up tickets by serial number and verifies every part number. A code-first agent on Model Serving gives EOS full control over that logic, with end-to-end tracing in MLflow.

### Which data sources does the assistant use?

About 1,000 service documents, more than 130,000 historical service tickets, spare parts data for 37,000 materials across 155 machines, 420 troubleshooting articles and 246 training videos, all governed in Unity Catalog.

### How does the assistant handle diagrams and tables in technical PDFs?

EOS uses Databricks ai_parse_document to extract text, tables, figures and document structure from technical PDFs. Figures get AI-generated descriptions so they become searchable, and documents are split by section headings to preserve their original structure.

### How does it find the right spare part when an engineer describes it informally?

It combines semantic search over natural-language part descriptions with structured filters for machine type and attributes. Results are then verified against the product structure and replacement relationships, so engineers don't need to know the full product hierarchy.

### What results has EOS seen so far?

Engineers now get cited answers in seconds instead of searching for up to 30 minutes. Each question saves 2 to 15 minutes, an estimated 730 to 5,500 hours across more than 22,000 questions in 2026. The assistant has reached the entire service organization: more than 250 service employees, about 160 of them active each month.

Want to build a governed knowledge assistant over your own technical documents? Learn howai_parse_document turns PDFs into structured, searchable contentand howreranking improves retrieval quality.

Talk to a Databricks expert →

---

> 本文由AI自动翻译，原文链接：[How EOS built an AI agent for field service](https://www.databricks.com/blog/how-eos-built-ai-agent-field-service)
> 
> 翻译时间：2026-12-15 21:05
