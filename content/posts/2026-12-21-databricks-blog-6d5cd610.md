---
title: 'Production ML for the agentic era: 2026 in review'
title_original: 'Production ML for the agentic era: 2026 in review'
date: '2026-12-21'
source: Databricks Blog
source_url: https://www.databricks.com/blog/production-ml-agentic-era-2026-review
author: ''
summary: '[翻译失败，原文如下]


  - Build ML workflows with Genie Code and train on serverless GPUs with AI Runtime.

  - Define features once with Feature Views and reuse th...'
categories:
- 未分类
tags: []
draft: false
translated_at: '2026-12-22T08:18:44.766378'
---

[翻译失败，原文如下]

- Build ML workflows with Genie Code and train on serverless GPUs with AI Runtime.
- Define features once with Feature Views and reuse them for training, batch inference, and real-time predictions.
- Serve predictive models, deep learning models and custom LLMs at scale with Databricks Model Serving.

As frontier models become more capable and widely available, one of the most durable advantages a business can build comes from its own data and expertise. A bank can combine a customer’s typical spending patterns with real-time signals to spot fraud as it happens. A retailer can use purchase history and live browsing activity to recommend products a shopper is likely to buy. A financial research firm can fine-tune an LLM on the work of its analysts to answer complex investment questions.

Realizing that advantage depends on how easily teams can turn their data into models, put them into production and improve them over time.

That's where we focused this year. In 2026, we shipped capabilities across the whole model lifecycle, from coding agents that help you build ML workflows and serverless GPUs for training to managed feature pipelines and low-latency model serving. All of it runs on the same governed foundation as your data.

Here's a look back at what we shipped, and what customers have done with it.

## Agents become part of the ML team

The way data scientists work changed fast this year. More and more ML code is written by coding agents, and the hard part has moved from writing code to trusting it: knowing the data, avoiding common data science mistakes, and getting from experiment to production without rebuilding everything.

At Data + AI Summit, we introduced upgrades toGenie Code for ML, an agentic coding partner with built-in ML and data science expertise. It understands your governed data in Unity Catalog, follows ML best practices (for example, handling class imbalance and avoiding leakage), and can take a workflow from data exploration to training and deployment. Because it runs inside Databricks, the work it produces is governed, traceable and ready to review.

![](/images/posts/f478d2d3fd76.gif)

## Serverless GPUs, generally available

Training custom models has long meant a painful choice: wrestle with GPU capacity, clusters and node failures yourself, or move your data to a separate GPU cloud outside your governance boundary

AI Runtimeremoves that tradeoff. We launched it at Data + AI Summit with a new CLI, custom Docker support and multi-node training, and made itgenerally available in October. AI Runtime gives teams serverless, on-demand NVIDIA GPUs with fast startup, multi-node distributed training, custom containers and private registries, and compatibility with the NVIDIA software ecosystem. It runs inside the Databricks and Unity Catalog governance perimeter, so training data never has to leave the platform.

![](/images/posts/cc64b75ffc6f.gif)

It's also built for how training happens now. Researchers and coding agents can launch, monitor and iterate on jobs straight from the command line, and our own Databricks AI Research team uses AI Runtime to train models in production.

Customers includingAT&T, Robinhood,FactSet,Flo Health,TinyFishand Tubi use AI Runtime to train and ship deep learning models.

## From notebook to production pipeline in hours

Most ML projects stall between "it works in my notebook" and "it's running in production." Feature logic written by data scientists often has to be rebuilt by ML engineers as production pipelines, and that handoff can take months per model.

Databricks’feature storefixes this with Feature Views. Teams define a feature once and use that same definition for historical training, batch inference and real-time inference. With a few API calls, Databricks turns those definitions into managed production pipelines, which keeps training and serving consistent. Streaming features reach 200 ms end-to-end p99 freshness, fast enough for fraud detection on sub-second transaction signals or personalization based on what a user is doing right now.

This declarative approach also makes it easier for coding agents to build production ML workflows. An agent can define a feature in a notebook, and Databricks handles the underlying pipelines that compute and serve it.

Weintroduced Feature Views at Data + AI Summitalong with on-demand features that run Python logic at inference time. Customers like Skyscanner are using it to cut feature code and spend more time improving the recommendations travelers see.

![](/images/posts/5b57f12f27cc.gif)

Feature Views works with theOnline Feature Store(powered by Lakebase) and Custom Model Serving to form a single, managed stack for real-time ML. You no longer need a DIY pipeline, a separate key-value store and a standalone serving layer stitched together.

## Serving custom models at scale

From fraud detection and recommendation engines to custom LLMs, production models have different requirements for latency, throughput and cost. This year, we expanded Databricks Model Serving to support a wider range of workloads and give teams more control over performance and efficiency.

Here’s what we added toCustom Model Servingthis year:

- Custom LLM servinglets you serve fine-tuned and custom LLMs on vLLM behind an OpenAI-compatible API, including models that Foundation Model APIs don't support.
- Scale and efficiency:300K+ QPS with sub-10 ms p99 serving overhead, and up to 90% lower infrastructure cost for customers moving off self-managed stacks.
- Enterprise readiness and observability:AWS GovCloud availability, customer-managed keys, persisted service logs, and system metrics you can export to Unity Catalog or Datadog.

Superhumanmoved a custom grammar-correction LLM from a self-managed vLLM stack to Databricks Model Serving, reached more than 200K QPS with sub-second p99 latency, and improved per-GPU throughput by 60%.

## From experimentation to production on one platform

A data scientist can explore governed data with Genie Code, train a model on serverless GPUs, reuse the same feature definitions in production and deploy the model to serve live predictions. Throughout that process, Unity Catalog provides a consistent foundation for access control, lineage and auditing.

For teams building their own models, that means less time integrating infrastructure and more time improving the decisions those models make.

## What's next

In 2027, we're focused on helping teams get more value from the models they already run. We're exploring how agents can help data scientists test improvements, measure their impact on business outcomes and decide which changes to put into production.

Happy holidays from the Databricks ML team, and thank you to every customer who built with us this year. We’ll have more to share in January!

What did Databricks ship for production machine learning in 2026?Databricks expanded its ML capabilities across development, training, feature engineering, and serving. Genie Code gained ML workflow capabilities, AI Runtime and Feature Views became generally available, and Custom Model Serving added more options for serving custom LLMs and GPU-bound models.

How does Genie Code help data scientists build ML workflows?Genie Code helps data scientists explore data, train models, and build deployment workflows on Databricks. It works with data governed by Unity Catalog and applies ML practices such as checking for data leakage and handling class imbalance. Teams can review the work it produces.

Can I train and fine-tune models on Databricks without managing GPU clusters?Yes. AI Runtime provides on-demand serverless NVIDIA GPUs for training and fine-tuning models on Databricks. It supports multi-node training and custom containers, so teams can use their own training environments.

[翻译失败，原文如下]

How do Feature Views support real-time machine learning?Feature Views lets teams use the same feature definition for historical training data, batch inference, and real-time inference. Databricks turns those definitions into managed pipelines, and the Lakebase-powered Online Feature Store makes features available for low-latency access at inference time.

Can Databricks serve both traditional ML models and custom LLMs?Yes. Databricks Model Serving supports traditional models such as XGBoost, deep learning models, and custom or fine-tuned LLMs. Custom LLM serving uses vLLM and exposes an OpenAI-compatible API.

Data Science and ML

### Get the latest posts in your inbox

Subscribe to our blog and get the latest posts delivered to your inbox.

---

> 本文由AI自动翻译，原文链接：[Production ML for the agentic era: 2026 in review](https://www.databricks.com/blog/production-ml-agentic-era-2026-review)
> 
> 翻译时间：2026-12-22 08:18
