---
title: How Verana Health accelerated clinical research and patient treatments with
  Databricks Genie
title_original: How Verana Health accelerated clinical research and patient treatments
  with Databricks Genie
date: '2026-12-07'
source: Databricks Blog
source_url: https://www.databricks.com/blog/how-verana-health-accelerated-clinical-research-and-patient-treatments-databricks-genie
author: ''
summary: '[翻译失败，原文如下]


  - Verana Health built Agent Claire for Life Sciences on Databricks Genie Agents,
  enabling life sciences teams to explore regulatory-grade...'
categories:
- 未分类
tags: []
draft: false
translated_at: '2026-12-08T13:01:18.184298'
---

[翻译失败，原文如下]

- Verana Health built Agent Claire for Life Sciences on Databricks Genie Agents, enabling life sciences teams to explore regulatory-grade real-world data in natural language.
- Genie Agents run on Unity Catalog governance and deploy as code with Declarative Automation Bundles, and every answer comes with its SQL and citations.
- Verana built its agents in 6 weeks instead of 6 months, reached 97% response accuracy, and cut time to insight from 5 business days to as little as 1 hour.

Verana Health converts raw, unstructured clinical data into high-fidelity, regulatory-grade datasets that help life sciences organizations generate real-world evidence (RWE). At the center of this work isVeraQ®, Verana's proprietary platform, which ingests and curates data from more than 25,000 clinicians to produceQdata: disease-specific, research-ready real-world data (RWD) datasets that track the complete patient journey.

Verana's advantage is its exclusive access to de-identified, longitudinal data from world-class specialty registries: theAmerican Academy of Ophthalmology IRIS® Registry(Intelligent Research in Sight) and theAmerican Urological Association AQUA® Registry. Verana also maintains proprietary neurology and oncology registries. It turns more than 95 million patient records into insights that help partners make informed, human-centered decisions. Working closely with life sciences organizations, Verana helps accelerate clinical development, streamline market access, and optimize therapeutic strategies, so better treatments reach the patients who need them most.

## Life sciences teams depended on data scientists for routine clinical questions

Life sciences customers had rich Verana datasets in the form of data schemas, but they relied on specialized data scientists for routine feasibility counts, basic exploratory cohort analyses, and initial research query scoping. Generic AI tools didn't close this gap. Without domain specificity, they often returned inaccurate or non-reproducible results. To unlock the full value of disease-specific clinical data, these organizations needed an intelligent agent that understood Verana's data models, could streamline research framing, and supported self-service exploration.

Verana's early attempts to build domain-specific life sciences agents on solutions from other cloud providers were unsuccessful. The complexity of the data and the effort required to maintain context-aware semantic layers led to inaccurate, inconsistent results that researchers couldn't trust. The agents couldn't reliably interpret highly specialized clinical terminology, and there was no clear path to as-code deployments or to embedding the agent in a UI through APIs.

## How Verana built Agent Claire for Life Sciences on Databricks Genie Agents

To solve this, Verana built Agent Claire for Life Sciences which enables researchers to rapidly generate analytic insights. Researchers can query rich real-world datasets using conversational questions of varying sophistication. By leveraging specialized clinical training, the agent formulates execution plans and evaluates them against embedded clinical guardrails.

Life sciences teams get a conversational, natural-language interface that supports exploratory analytics through context-aware follow-up questions, with full SQL and query visibility, conversation history, and automatically generated charts and visualizations. Genie Agents are integrated directly into Verana's existing product,Qdata Explorer, through theGenie Conversation API.

The main advantage of Genie Agents is their deep integration with the Databricks data and governance ecosystem. Genie Agents operate on data registered inUnity Catalogand use Unity Catalog permissions, so each user can access only the data they're authorized to view. Data teams can also ground an agent's responses in curated datasets, example SQL queries, business definitions, metrics, and organization-specific instructions. Governed data access, combined with business context, gives organizations consistent, trusted answers while maintaining their existing security and governance controls at enterprise scale.

### From data delivery to interactive intelligence

Verana has moved beyond Data as a Service (DaaS) delivery to AI agent–based solutions with Agent Claire on Databricks Genie Agents. Users can now ask complex, exploratory questions such as"At what line of therapy is an autologous cellular therapy most commonly received?"

With Agent Mode, Genie Agents use a compound AI approach and multi-step reasoning to interpret clinical questions like this one. The agent first generates a Research Plan, a distinct, verifiable artifact that outlines its hypotheses and sub-tasks.

The agent then runs multiple queries and refines its approach based on what it finds. It delivers a structured report with findings, visualizations, and supporting tables, all grounded in the author-defined semantics of the knowledge store.

### Managing Genie Agents as code with automated deployment

Verana applies the same engineering rigor to AI configurations that it applies to software development. UsingDeclarative Automation Bundles, the team defines, deploys, and version-controls Genie Agents as code. Bundle variables and target-specific configurations let Verana promote the same agent definition across development, staging, and production while adapting to environment-specific catalogs, schemas, warehouses, and other resources. The result is a repeatable deployment process that minimizes manual UI changes and supports peer review, change history, and reproducibility, all of which are essential for clinical evidence.

This approach also maintains Databricks governance controls. Bundle configurations manage permissions at the Genie Agent level, while Unity Catalog governs access to the underlying tables, views, and metrics. Verana can promote a consistent, thoroughly tested agent across environments without compromising security or access controls.

### Real-time visualizations that support follow-up analysis

When a question involves a trend, comparison, ranking, distribution, or relationship between metrics, the agent can decide that a chart is more useful than a table and generate one from the query results in real time.

Visualizations also support follow-up analysis. A customer can ask Agent Claire to drill into the practices driving a trend or to compare two patient cohorts, which makes the experience more interactive and exploratory than returning raw analytical data.

## Faster clinical research and speed to insight

Self-service RWD exploration has accelerated Verana's customers' speed to insight. WithAgent Claire on Databricks Genie, the platform delivers comprehensive reports with citations and the underlying SQL, so researchers can verify the agent's work right away.

Life sciences teams can now explore treatment patterns, comparative effectiveness, and safety studies in real time. They can identify eligible patients for clinical trials and optimize therapeutic strategies faster, helping deliver life-saving treatments to patients sooner.

- 6 weeks instead of 6 months:Databricks Genie helped Verana build a series of life sciences agents in 6 weeks, compared with 6 months.
- 97% response accuracy:Agent Claire reached 97% response accuracy on complex longitudinal EHR datasets across oncology, ophthalmology, and urology, spanning 25,000+ clinicians and 95+ million patients.
- From 5 business days to as little as 1 hour:Business users at Verana's customers can answer complex analytics and inference questions on demand, with queries, visualizations, and results, instead of waiting for custom SQL development and dashboards. That's a potential 97% reduction in analysis turnaround.
- Up to 75% lower maintenance costs:Moving to fully managed Databricks Genie Agents reduced AI agent maintenance costs by up to 75% by minimizing custom code and ongoing engineering overhead.

[翻译失败，原文如下]

## What's next: unifying structured and unstructured clinical data

Genie Agents can bring together structured data, including tables, views, and business metrics, with unstructured sources such as PDF documents and Word files. Users can query enterprise data and retrieve context from documentation in a single conversation, combining quantitative analytics with document-based knowledge.

Verana Health leverages Databricks today to process and analyze real-world clinical data at scale, generating meaningful insights from its healthcare datasets using Genie Agents.

What makes Verana Health's data unique?

Verana Health has exclusive access to longitudinal, de-identified data across oncology, ophthalmology, urology, and neurology. The data comprises more than 95 million patient records and insights from 25,000+ clinicians, sourced from registries such as the AAO IRIS® Registry and the AUA AQUA® Registry.

What is Agent Claire for Life Sciences?

Agent Claire is Verana Health's set of disease-specific AI agents, built on Databricks Genie Agents, that lets life sciences teams explore Verana's real-world data in natural language. It is embedded in Verana's Qdata Explorer product through the Genie Conversation API and returns answers with SQL, citations, and visualizations.

How does Genie Agent Mode improve on standard SQL generation?

Agent Mode uses multi-step reasoning instead of single-shot SQL generation. It creates a Research Plan, tests multiple hypotheses, and iterates based on the results. The output is a comprehensive analytical report with findings, visualizations, and citations.

What is the benefit of managing Genie Agents as code?

Managing Genie Agents as code lets Verana Health treat AI agents like standard software packages. Agent definitions undergo peer review in Git, deploy reproducibly via target-specific configurations, and propagate across development, staging, and production with Declarative Automation Bundles.

How is data security maintained when an AI agent generates queries?

Unity Catalog enforces security based on the end user's identity. Even when the agent writes the SQL, Unity Catalog applies that user's permissions, including row filters and column masks, so only authorized data is returned.

Want to give life sciences and business teams governed, conversational access to their data? Learn howGenie Agentsturn data governed inUnity Cataloginto trusted, verifiable answers.

Solutions,Customers,InsightsandHealthcare & Life Sciences

### Get the latest posts in your inbox

Subscribe to our blog and get the latest posts delivered to your inbox.

---

> 本文由AI自动翻译，原文链接：[How Verana Health accelerated clinical research and patient treatments with Databricks Genie](https://www.databricks.com/blog/how-verana-health-accelerated-clinical-research-and-patient-treatments-databricks-genie)
> 
> 翻译时间：2026-12-08 13:01
