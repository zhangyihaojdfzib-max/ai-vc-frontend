---
title: Accelerating Vector Search in the Lakehouse with Vector Optimization
title_original: Accelerating Vector Search in the Lakehouse with Vector Optimization
date: '2026-12-07'
source: Databricks Blog
source_url: https://www.databricks.com/blog/accelerating-vector-search-lakehouse-vector-optimization
author: ''
summary: '[翻译失败，原文如下]


  - Run batch vector search directly on lakehouse data in open table formats with
  the NEAREST BY SQL join.

  - Batch vector search in the lak...'
categories:
- 未分类
tags: []
draft: false
translated_at: '2026-12-08T13:01:18.495337'
---

[翻译失败，原文如下]

- Run batch vector search directly on lakehouse data in open table formats with the NEAREST BY SQL join.
- Batch vector search in the lakehouse supports a variety of applications, including entity resolution and data deduplication.
- Accelerate approximate nearest-neighbor search with the Vector Optimization Beta, which introduces an index to make searches more efficient.

We’re excited to announce the Beta of Vector Optimization, which uses a vector index to accelerate approximate nearest-neighbor (ANN) searches. For customers running vector search on lakehouse data with theNEAREST BYSQL join, this means faster searches at lower costs.

## Batch Vector Search with NEAREST BY

Vector search services have traditionally focused on real-time applications, such as a chatbot answering questions live or a search bar returning relevant results in milliseconds.Lakebase Searchin Databricks is great for these serving workloads, helping enterprises build applications that need fast, relevant results.

Beyond serving real-time applications, enterprises also use vector search for analytics and machine learning. These batch workloads focus on maximizing throughput by finding nearest neighbors for many query vectors in parallel, often across large datasets that already live in the lakehouse.

We’ve seen enterprises run vector search in the lakehouse across a variety of use cases:

- Entity resolutionto reconcile records across fragmented datasets, such as matching transactions to merchants or linking supplier identities across systems.
- Data deduplicationfor machine learning teams seeking to remove duplicate documents, images, and records from training datasets.
- Classification and taggingto label documents, categorize support tickets, and map products to large taxonomies.
- Recommendation generationto produce personalized product or content recommendations for millions of users through offline pipelines.

Traditional vector databases and serving architectures are not designed to support these workloads. Running a batch query through them means orchestrating requests and managing serving capacity to search thousands or millions of query vectors against a large corpus. The result is high cost and low performance.

To address this gap, we brought vector search into the lakehouse withNEAREST BY: a SQL join that enables enterprises to run vector search directly in Databricks Runtime against lakehouse data in open table formats.

## Accelerating Search with Vector Optimization

Vector search against a large candidate table can be slow and costly. A brute-force search usingEXACT NEAREST BYcompares every query vector with every vector in the candidate table. For workloads that can tolerate approximate results, Vector Optimization provides faster performance while maintaining high recall.

When vector optimization is enabled on the embedding column of a candidate table,APPROX NEAREST BYqueries against the candidate table automatically use an index to narrow vector searches to promising candidates. For large batch searches against billion-vector datasets, this can deliver a performance speedup of more than 20×.

You can enable vector optimization on an embedding column with a single SQL statement, specifying the scoring function used to compare vectors:

Databricks builds an index asynchronously and maintains it automatically throughPredictive Optimization(PO) as the table changes. Newly appended data is included in search results even before it has been added to the index.

![Predictive Optimization](/images/posts/dc5c7d1c8755.gif)

For example, to find the top ten recommended products for a group of customers across a catalog of millions of products, you can run the following query.

The query searches the product catalog for every customer in parallel and returns up to ten products recommended per customer. Because the search runs in SQL, you can join the results with other tables, apply business logic, or save them for downstream pipelines – all within Databricks.

![candidate table](/images/posts/692d34e9c18d.gif)

## Example: Curating Training Data from Support Tickets

Suppose a nightly Databricks pipeline adds resolved support tickets to a dataset for fine-tuning a support assistant. Before adding each batch, you want to filter out question-and-answer pairs that closely repeat existing training examples.

The tablessupport_training_examplesanddaily_resolved_ticketscontain a uniqueticket_id, aquestion, aresolution, and anembeddingof typeARRAY<FLOAT>. Both use the same embedding model to represent the combined question and resolution.

First, enable row tracking and vector optimization on the existing training table.

Once the index is ready, stage each daily batch with row tracking enabled.

Next, find up to ten candidate matches for each ticket. Keep matches scoring0.95or higher to identify likely duplicates.

Finally, add only new tickets with no candidate match at or above the threshold.

The next training run reads the updated Delta table directly. Each nightly batch reuses the index, and predictive optimization maintains it as the dataset grows.

![example](/images/posts/0d40a2f29ae4.gif)

## What’s Next

We’re working to make large vector search workloads faster and more cost-effective as datasets grow.

Improvements to the query optimizer and execution kernels will let searches reuse data across more query vectors, reducing repeated reads from memory. This helps batch workloads get more work done with the same compute, with or without a vector optimization.

We’re also working on quantization to store and compare vectors more compactly, reducing the storage and compute needed to search large corpora. Automatic retraining will help maintain search quality as new data changes the makeup of the dataset, reducing the need for teams to monitor and rebuild indexes themselves.

## Get started

NEAREST BYis generally available. To try it, run a nearest-neighbor query over your embedding tables. See thedocumentationfor syntax and examples.

To use the vector optimization beta, enable “SQL: Vector Index Optimization” in the Previews portal and follow the documentationhere.

For more on howNEAREST BYworks, see ourengineering blog.

If you have feedback or questions, please reach out to your Databricks account team.

### What is vector search?

Vector search finds similar items by comparing their numerical representations, called embeddings. It can identify related documents, images, or records even when their wording or appearance differs.

### What isNEAREST BYand how does it relate to vector search?

NEAREST BYis a SQL join in Databricks Runtime for running vector search against lakehouse data in open table formats. For every query row, it finds the most similar vectors in a candidate table.

### Which workloads benefit fromNEAREST BY?

NEAREST BYis particularly useful for batch workloads in data analytics and machine learning pipelines that need to find matches for many query vectors in parallel. Common workloads include entity resolution, training-data deduplication, classification, and recommendation generation.

### What is the difference betweenEXACTandAPPROX?

EXACTfinds the guaranteed top-k matches through exhaustive search.APPROXaccelerates search by narrowing down the search to promising candidates when a vector optimization is enabled. Choose based on your workload’s requirements for speed and recall.

### How does Vector Optimization make searches faster?

Vector Optimization uses an index to narrow the candidates compared during approximate nearest-neighbor search. CompatibleAPPROX NEAREST BYqueries can use the index automatically, and predictive optimization maintains it as the data changes.

### When should I use lakehouse vector search instead of Lakebase Search?

[翻译失败，原文如下]

Lakebase search is well suited for applications that need low-latency responses to individual requests. Lakehouse vector search is designed for batch analytics and machine learning workloads that search many query vectors together, directly over lakehouse tables.

---

> 本文由AI自动翻译，原文链接：[Accelerating Vector Search in the Lakehouse with Vector Optimization](https://www.databricks.com/blog/accelerating-vector-search-lakehouse-vector-optimization)
> 
> 翻译时间：2026-12-08 13:01
