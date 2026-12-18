---
title: 'Beyond retrieval: Improving document reasoning with Databricks and NVIDIA'
title_original: 'Beyond retrieval: Improving document reasoning with Databricks and
  NVIDIA'
date: '2026-12-17'
source: Databricks Blog
source_url: https://www.databricks.com/blog/beyond-retrieval-improving-document-reasoning-databricks-and-nvidia
author: ''
summary: '[翻译失败，原文如下]


  - Answering complex questions over enterprise documents requires agents to do more
  than retrieve relevant information. Agents need contex...'
categories:
- 未分类
tags: []
draft: false
translated_at: '2026-12-18T07:37:02.694129'
---

[翻译失败，原文如下]

- Answering complex questions over enterprise documents requires agents to do more than retrieve relevant information. Agents need context, document structure, reporting conventions, and relationships across sources that help them interpret evidence correctly. Making that context accessible is essential to turning enterprise documents into agent-ready data.
- Databricks and NVIDIA collaborated to explore three approaches to improving document reasoning: contextual indexing, domain-specific instructions and persistent Python execution.
- Adapting selected techniques in Genie improved performance on OfficeQA Pro V2 by 11.2 percentage points, from 67.8% to 79.0%. Our experiments highlight the importance of teaching agents how to interpret the documents they retrieve.

Much of an enterprise’s knowledge lives in unstructured documents, from financial statements and regulatory filings to internal reports. As AI agents become increasingly capable of answering questions over enterprise data, we need to ensure that they can effectively reason over these documents.

At Databricks, we use benchmarks likeOfficeQA Pro V2to measure and improve document reasoning capabilities forGenie One, our AI coworker that gives every team instant access to governed data and AI, with business context built in.

In collaboration with NVIDIA, we explored several techniques for improving agent performance on this benchmark. NVIDIA developed a reference agent usingNVIDIA Object-Oriented Agents (NOOA)and NVIDIA Nemotron™ Embed, building on documents parsed with Databricks’Databricks Parse API. We then evaluated selected techniques from NVIDIA’s approach within our Genie research harness.

This work illustrates a core principle behind NVIDIA Agent Knowledge Foundation: agents need enterprise knowledge with the context required to use it. For document reasoning, that means preserving the relationship between a table and its headings, explaining domain-specific conventions, and giving agents tools to inspect and calculate over the underlying evidence. Together, these capabilities help turn enterprise documents into agent-ready data.

By integrating these techniques into Genie, we haveachieved a new state-of-the-art accuracy of 79% on OfficeQA Pro V2(see past resultshere). In this blog, we walk through the techniques we explored in collaboration with NVIDIA, the results of our experiments, and what we learned about building more effective document reasoning agents.

## Why is document reasoning so challenging?

OfficeQA Pro V2 is a benchmark consisting of 90 quantitative reasoning questions grounded in approximately 120,000 pages of U.S. Treasury reports spanning more than two centuries. We developed OfficeQA to capture many of the challenges that agents encounter when reasoning over real-world enterprise documents:

1. Finding the right information.An agent needs to identify relevant information across 1,435 reports, often when terminology and reporting formats have changed over time.
2. Understanding the information.Table headings, footnotes, units and domain-specific conventions can fundamentally change the meaning of a retrieved figure.
3. Reasoning over the information.Once the agent has identified the right evidence, it often needs to combine data across multiple documents and perform numerical calculations.

In order to improve performance on OfficeQA, we need to improve agents’ ability to perform these three steps.

## How to improve document reasoning

By partnering with NVIDIA and adapting new techniques from their approach via our internal autoresearch loop, we were able to improve the accuracy of the Databricks Genie harness on OfficeQA Pro V2 by 11.2 percentage points (about 16.5% relative).

Each of the following improvements contributed to these gains:

1. Preserving document context during retrieval:Indexing individual document elements, such as tables and paragraphs, while enriching them with surrounding context and embedding them withNVIDIA Nemotron 3.5 Embed 1Bto enable more precise retrieval. Ablating contextual indexing accounted for 3 percentage points of Genie’s accuracy on OfficeQA Pro V2, and swapping out the Nemotron embedding model accounted for ~1 percentage point.
2. Incorporating domain-specific knowledge:Providing agents with instructions about how to interpret document-specific conventions, such as historical revisions, reporting periods and missing values. Ablating these instructions accounted for 7 percentage points of accuracy for Genie on OfficeQA Pro V2.
3. Enabling agents to reason over documents with Python:Giving agents the ability to store, inspect and programmatically reason over retrieved information across multiple turns without passing all of it into the model’s context window. In NVIDIA’s reference agent, context summarization reduced estimated input token usage by ~20% in attempts where it was used. Making similar Python tool improvements in Genie accounted for 3 percentage points of accuracy in ablation studies.

Let’s walk through how each of these techniques works.

### 1. Preserving document context during retrieval

One of the challenges with traditional retrieval approaches isdeciding how to chunk documents.

Larger chunks preserve more surrounding context but can reduce retrieval precision by embedding unrelated information together. Smaller chunks enable more targeted retrieval but risk losing important context, such as section headings or reporting periods. Fixed-length chunking can also disrupt document structure, for example by splitting a table across multiple chunks.

NVIDIA explored an approach that takes advantage of the document structure extracted byDatabricks Parse API. The parsed documents contain structured elements such as section headings, HTML tables, paragraphs, footnotes and captions.

Rather than splitting documents into fixed-length chunks, NVIDIA indexed these individual elements, creating approximately 225,000 text and table blocks across the OfficeQA corpus. Before embedding each block with NVIDIA Nemotron 3.5 Embed 1B, the indexer enriches it with contextual information, including the report name, title and relevant section headings. In our ablation studies, both the contextual block enrichment and the NVIDIA Nemotron 3.5 Embed 1B embedding model contributed to the retrieval accuracy gain.

![Adding the report name and section headings to an individual table gives the retrieval system important context about what the table represents.](/images/posts/9a9de829b422.png)

Adding the report name and section headings to an individual table gives the retrieval system important context about what the table represents.

For example, a table might contain columns labeled “Account Symbol” and “Net Transfers.” On their own, these labels tell us relatively little about the data. By including the report name and surrounding headings, we can help the agent retrieve the table corresponding to the specific type of transfer and reporting year it is looking for.

The reference agent also supports filtering searches by year, document name and block type, as well as retrieving the most relevant block from each document. This is particularly useful when a question requires finding the same table across several years of reports.

Semantic search is complemented by keyword search, which helps the agent find exact account names or other known terms.

### 2. Teaching agents how to interpret documents

Retrieving the right table is only part of the challenge. Agents also need tounderstand the conventions used by the organizationsthat produce those documents.

Consider the following example from OfficeQA. In the fiscal year (FY) 1990 Combined Statement, Medicare outlays for FY1990 are reported as $97,717 million. However, the FY1991 report revises that same figure to $98,102 million.

![image4.png](/images/posts/d2534859c663.png)

[翻译失败，原文如下]

The same fiscal-year figure appears in two different reports. The “r” in the later report indicates that the figure has been revised.

An agent that searches only the FY1990 report could find a seemingly correct answer while missing the subsequent revision.

This is similar to challenges we see in enterprise data. Organizations have their own conventions for reporting financial metrics, handling missing values and defining business terms. Information is also frequently revised over time. These conventions may not be obvious to an agent, even when it has access to all the underlying data.

NVIDIA explored a simple approach to addressing this: explicitly providing the agent with instructions about how to interpret Treasury reports. These include:

- Revisions:Search subsequent years for revised figures. When reports disagree, verify that the individual components sum to the reported total and select the most recent internally consistent figure.
- Reporting conventions:Account for differences in fiscal-year definitions, aggregation levels and changes in agency or program names.
- Blank cells and dashes:Interpret blank cells and dashes in listed rows as zero, unless the table totals suggest that data is missing.

These instructions are provided directly to the agent through its prompt, without additional model training. Rather than providing answers to specific benchmark questions, they encode general conventions for interpreting this collection of documents.

As we show in our experiments, these relatively simple instructions have a surprisingly large impact on agent performance.

### 3. Enabling agents to reason over documents with Python

Answering complex quantitative questions can require many rounds of searching, reading documents, extracting data and performing calculations. As agents work through these tasks, they need to balance having access to sufficient information with keeping their context windows manageable.

NVIDIA built its reference agent using NVIDIA Object-Oriented Agents (NOOA), which allows the model to iteratively generate and execute code in a persistent Python environment.

![image2.png](/images/posts/49ff955d807a.png)

The NVIDIA reference agent uses a persistent Python session to retrieve documents, inspect tables, perform calculations and iteratively verify its findings. It also gives the model control over its own context: the model decides what information to bring into the context window.

Rather than passing all retrieved information into the model’s context window, the agent can store tables and search results in Python variables, access them later and perform computations directly over them. For example, if a question requires calculating the change in expenditures over a ten-year period, the agent can programmatically retrieve the relevant tables, extract the values into a data structure and perform the calculation in Python.

This enables more efficient use of the context window throughmodel-driven context management: the model decides what information to inspect and when to summarize earlier steps in its investigation, while retaining access to the original evidence in the Python session. In NVIDIA’s experiments, the agent used this summarization mechanism in roughly one-third of attempts, with an estimated 20% reduction in input token usage for those attempts.

We ran our own autoresearch loops on top of NVIDIA’s library to take advantage of these techniques. Resulting optimizations in python tool output limits and programmatic document inspection accounted for 3 percentage points in our ablation studies.

## What this means for enterprise AI agents

Every organization has its own reporting conventions, terminology and business logic. For agents to answer questions reliably, they need to not only find relevant information but also understand how that information should be interpreted in the context of the organization.

Our work with NVIDIA highlights several opportunities for improving these capabilities: preserving document structure during retrieval, providing agents with relevant domain knowledge, and enabling agents to programmatically inspect and reason over the evidence they collect.

At Databricks, we use benchmarks like OfficeQA to continuously explore and evaluate new techniques for improving Genie’s ability to reason over enterprise data. We are excited to continue collaborating with NVIDIA and exploring how these approaches can improve performance across a broader range of enterprise document reasoning tasks.

We encourage researchers and developers working on document reasoning agents to exploreOfficeQA Pro V2and use it to evaluate their own approaches. Developers can also exploreNVIDIA’s ds agent repositoryto inspect the reference agent implementation and build on these techniques.

To learn more:

- Explore the OfficeQA Pro V2 dataset
- Explore NVIDIA Object Oriented Agents (NOOA)

What is OfficeQA Pro V2?

It is a benchmark of 90 quantitative questions based on 1,435 U.S. Treasury reports. It tests document retrieval, table interpretation and calculation.

What did NVIDIA contribute?

NVIDIA developed a reference agent combining persistent Python execution, contextual semantic retrieval, document inspection and report interpretation guidance.

4. How did Databricks evaluate NVIDIA’s techniques?

Databricks adapted selected techniques from NVIDIA’s reference agent within its experimental Genie harness via an internal autoresearch loop. It then conducted ablation studies to measure the impact of individual changes on OfficeQA Pro V2.

Are these techniques available in every Genie product?

The results describe an experimental Genie configuration. They do not establish availability across the Genie product family.

Where can developers get started?

Explore OfficeQA Pro V2 and use its questions to evaluate document retrieval and quantitative reasoning.

Data Streaming

### Get the latest posts in your inbox

Subscribe to our blog and get the latest posts delivered to your inbox.

---

> 本文由AI自动翻译，原文链接：[Beyond retrieval: Improving document reasoning with Databricks and NVIDIA](https://www.databricks.com/blog/beyond-retrieval-improving-document-reasoning-databricks-and-nvidia)
> 
> 翻译时间：2026-12-18 07:37
