---
title: 'Instructed-Retriever-2: frontier-quality search across enterprise data'
title_original: 'Instructed-Retriever-2: frontier-quality search across enterprise
  data'
date: '2026-12-11'
source: Databricks Blog
source_url: https://www.databricks.com/blog/instructed-retriever-2-frontier-quality-search-across-enterprise-data
author: ''
summary: '[翻译失败，原文如下]


  - What it is:Instructed-Retriever-2 is one small search model from Databricks. It
  writes search queries and reranks results across worksp...'
categories:
- 未分类
tags: []
draft: false
translated_at: '2026-12-11T17:27:26.683298'
---

[翻译失败，原文如下]

- What it is:Instructed-Retriever-2 is one small search model from Databricks. It writes search queries and reranks results across workspace assets (tables, dashboards), documents and enterprise apps like Slack, Jira and Google Drive, and it now runs search in Genie Agents and Genie One.
- The challenge it solves:Enterprise AI agents need the right evidence fast, but general frontier LLMs are slow and costly at search and often rank lookalike results first. Instructed-Retriever-2 is a dedicated agentic search model, fine-tuned once, that hands the main agent only the evidence that actually answers the question.
- **Results: ** On its own, it's more accurate than GPT-6 Luna, Claude Sonnet 5 and Claude Haiku 5.5 at about half their latency. With the new Wide & Deep search, it posts the highest retrieval score of any model tested and is up to 2x faster than leading frontier models, at a fraction of the cost.

Today, we're introducing Instructed-Retriever-2, a single agentic search model built for multiple types of enterprise data. It achieves frontier quality while running up to 2x faster than leading models, at a fraction of the cost.

Enterprise agents need to find reliable evidence across tables, documents, and business apps before they can answer a question. However, off-the-shelf frontier models are slow and expensive on the search critical path, and without search-specific training they still make avoidable retrieval mistakes (as we show in case studies below).

Rather than relying on a general-purpose frontier model for every search step, we have seen strong gains from training a dedicatedagentic search model. OurInstructed-Retrievermodel series is built specifically for this role: it generates targeted search queries and reranks results so the main agent gets the right information quickly and cheaply. Called by the main agent as a search tool or sub-agent, it returns only top-ranked evidence so raw search results never fill up the main agent's context.

Instructed-Retriever-1made agentic search over documents on Databricks fast with parallel test-time scaling. Building on this foundation,Adaptive Instructed-Retrievershowed how deeper, sequential search can find what a single search misses. Today, the Instructed-Retriever model powers search inGenie AgentsandGenie One, and processes billions of tokens per day since launch. Usage keeps growing as customers put more agents to work on their data.

Enterprise agents often need to look beyond documents to find the evidence for an answer (Figure 1). Even within a single Databricks workspace, finding the right asset can be hard: there may be hundreds of thousands of assets, many with similar names or incomplete descriptions.

![Figure 1: One search model for three enterprise data domains: workspace assets, documents, and third-party apps.](/images/posts/79ca18cb9ecb.png)

To address this need, we're introducingInstructed-Retriever-2, a single search model built for multiple types of enterprise data. It writes search queries and reranks results acrossworkspace assets,documentsandenterprise apps. Whether an agent is looking for a table, a dashboard, a financial contract, a Slack thread or a scanned receipt, it calls the same model. On its own, Instructed-Retriever-2 is more accurate than GLM-5.3, GPT-6 Luna, Claude Sonnet 5, Qwen3.8-27B and Claude Haiku 5.5 at abouthalf their latency.We also introduceWide & Deep search, which combines our two earlier test-time scaling strategies: parallel search for broad coverage and iterative search for depth. With it, Instructed-Retriever-2 achieves the highest cross-domain IR Search Index while running faster than Claude Opus 5.5 and GPT-6.2 Sol, and about 4× faster than Gemini 4 Neon.

![Figure 2: Instructed-Retriever-2 with standard and Wide & Deep search, compared with other models (details below). Higher IR Search Index (average across all benchmarks) is better; lower latency and cost are better. Models are evaluated with thinking disabled where supported, or at the lowest available thinking effort otherwise.](/images/posts/d98d598a1c53.png)

In this post, we describe how the Instructed-Retriever-2 model handles these three different search domains, and how we train it with a single lightweight recipe that maintains the base model's general skills. We also show how Wide & Deep search lets agents choose how much compute to spend on each search, and that Instructed-Retriever-2 with Wide & Deep search is on the Pareto frontier of quality, latency and cost. Finally, we walk through some hard questions where Instructed-Retriever-2 outperforms other models, and describe infrastructure improvements that power our fastest and most reliable search model to date. To train a search model on your own data, you can get started withDatabricks AI Runtime (AIR)or reach out to your Databricks account team.

## Beyond documents: a single model for three search domains

Instructed-Retriever-1 focused on search over unstructured or semi-structured content, such as documents stored in Unity Catalog volumes and their metadata. However, enterprise agents on Databricks rely on discovering data well beyond a single volume. Instead of maintaining a separate search model for each type of data, a single unified model simplifies serving and lets search skills transfer across domains. With this in mind, we redesigned the training of Instructed-Retriever-2 from the ground up so that a single model supports search across three domains:

- Enterprise search:finding the messages, tickets, pages and files that answer a question across the enterprise apps an agent connects to, like Slack, Jira, Confluence and Google Drive.
- Workspace asset search:finding the right table, dashboard or Genie Agent in a Databricks workspace from a natural-language question.
- Content search:finding the passages that answer a question in documents, such as files stored in Unity Catalog volumes.

These three domains look very different to a search model. Enterprise apps, accessed via MCPs, hold informal messages, tickets and meeting notes; workspace assets are described by names, schemas and short, often ambiguous descriptions; documents can be complex PDFs with text, tables and diagrams thatai_prep_searchturns into searchable content. Thus, training one model to handle these different kinds of content access with a unified recipe is extremely challenging.

## Training Instructed-Retriever-2: one lightweight recipe

Two core skills underpin effective search:generating queriesthat retrieve the right candidates, andrerankingcandidates by whether they actually answer the question. Instructed-Retriever-1 learned both skills for content search. Instructed-Retriever-2 needs to learn them for workspace asset search and enterprise search too, without trading mastery of one domain for another, and without losing the general instruction-following abilities of its base model.

To this end, we developed a single lightweight recipe for fine-tuning Instructed-Retriever-2, shaped by three challenges:

[翻译失败，原文如下]

- Limited realistic training data.Realistic search examples beyond documents, such as questions about tables and dashboards or answers scattered across Slack threads and Jira tickets, rarely appear in public datasets. We synthesize candidate questions from a general ontology of enterprise intents and topics, and use a discriminator model to keep only the realistic, challenging ones, giving Instructed-Retriever-2 training data for workspace asset search and enterprise search. These questions also help reranking skills transfer across domains, whether it is ranking tables and dashboards, documents, or Slack threads and Jira tickets.
- Forgetting.Fine-tuning on domain-specific tasks tends to weaken general instruction following, and gains in one domain can lead to regressions in another. To limit forgetting, we intentionally use a compact mixture of high-quality training examples.
- Hard negatives. Reranking requires telling useful evidence apart from misleading candidates that only appear relevant to the question. Alongside reranking, we incorporate auxiliary training tasks that help the model capture relevance nuances.

The result is one model, trained once, that matches or beats the cost-efficient frontier models on our cross-domain IR Search Index.

## Wide & Deep search: a compute-quality tradeoff

SinceInstructed-Retriever-2is fast, we can afford to spend extra computation during search at test time to improve effectiveness. Wide & Deep search combines two ways to do it:

- Wide:generate and run several sets of search queries in parallel. This is the parallel test-time scaling behindInstructed-Retriever-1. It adds minimal latency, because they run at the same time.
- Deep:in each search path, use the previous step's results to generate follow-up queries. This is the idea behindAdaptive Instructed-Retriever. In each extra step, the model reads its earlier queries and the top results and writes new queries, for example using a name or a term that only appeared in the first results.

As illustrated below, a W×D setting runs W search paths, each taking up to D steps, where step 1 is the standard search. The results of every step of every path are then merged for reranking.

![Figure 3: Wide & Deep search, depicted with W × D = 3 × 4: three parallel paths take up to four steps, stopping at depths 3, 2, and 4. Results from every executed step are then merged and reranked.](/images/posts/6354d6b6de0b.png)

In Figure 2 above, we report two settings:10×1, ten parallel paths with one step each (wide only), and5×2, five parallel paths with up to two search steps each. Going wide adds about half a second per query; going deep adds a sequential step, about four seconds in our setup.

## Results: frontier quality at a fraction of the cost

We evaluated Instructed-Retriever-2 on a mix of public and internal benchmarks representative of the three domains it was optimized for: enterprise search, workspace asset search, and content search. TheIR Search Indexplotted in Figure 2 averages query-generation and reranking quality over all the benchmarks. We also report end-to-end search latency and cost per query. Figure 2 highlights:

- Instructed-Retriever-2 is the fastest and cheapest model in our comparison, achieving higher retrieval quality than smaller, cost-efficient models like GLM-5.3, GPT-6 Luna, Claude Sonnet 5, Qwen3.8-27B and Claude Haiku 5.5 at about half their latency or less.
- Wide & Deep search closes the gap to the strongest frontier models.At 10×1, Instructed-Retriever-2 matches Claude Sonnet 5.5 and Claude Opus 5.5 and outperforms GPT-6.2 Sol, while being 1.6x to 2x faster at a small fraction of their cost per query..
- At 5×2, Instructed-Retriever-2 has the highest IR Search Index of any model we tested.It’s still faster than Claude Opus 5.5 and GPT-6.2 Sol, and about 4× faster than Gemini 4 Neon.

Figure 4 breaks down the quality comparison between Instructed-Retriever-2 and other models by domain.

![Figure 4: Retrieval quality by domain. Vertical dotted lines mark the scores of Instructed-Retriever-2 and its Wide & Deep 5×2 configuration. Models are evaluated with the same thinking settings as in Figure 2.](/images/posts/115f90858a42.png)

- Frontier quality across domains.Instructed-Retriever-2 with Wide & Deep 5×2 leads on enterprise search and workspace asset search, outperforming both Claude Opus 5.5, GPT-6.2 Sol, and Gemini 4 Neon in both domains. On content search, it scores 58.8, within 0.2 points of Opus 5.5 and GPT-6.2 Sol, and 1.1 points behind Gemini 4 Neon.
- Cost-effective by default.Even without Wide & Deep, Instructed-Retriever-2 outperforms GPT-6 Luna, Qwen3.8-27B and Claude Haiku 5.5 in every domain, at lower cost per query.

Beyond search quality, we check whether fine-tuning affected Instructed-Retriever-2's general instruction following. OnIFEval, a standard instruction-following benchmark, Instructed-Retriever-2 closely matches its base model on every metric, with differences well within the confidence intervals. The search-focused fine-tuning leaves these general capabilities intact.

## Finding the right result

The most nuanced part of search is telling apart a result that answers the question from one that only looks like it does because of high lexical overlap or a shared topic. An agent that relies on such a result operates with the wrong evidence. The examples below compare how models rank the same set of candidates. In each case, several frontier models put a convincing near-miss first, while Instructed-Retriever-2 ranks first the result that actually answers the user's question.

### Same words, wrong diff

Several frontier models surfaced a pull request whose title echoes the question, even though it describes a different change.

Question:For the recent tool invocation tracking change, what was the staged rollout plan, and which kill switch gated it?

Both results contain a rollout plan and a switch, so finding those details is not enough. Instructed-Retriever-2 recognizes that "function-call telemetry" refers to the requested tool-call tracking, while the near-miss concerns model-request monitoring, a different change. This is one type of near-miss our hard-negative training tasks are designed to address.

### A status update instead of the rules

For a music-industry upsell pilot offering to complete albums that customers partly own, a project's status page and its rules page share the same name, but only one of them helps determine who qualifies.

Question:Should our upsell pilot target only the top-rated customer tiers? Check who actually qualifies.

On the surface, the status update is the better match: it names the same pilot and discusses customer tiers. The rules document reads like a technical runbook about joining purchases to tracks, albums and artists, and never mentions customer tiers. But it defines who qualifies for the pilot: a repeat buyer of an artist who comes back for a new track and owns part of an album whose remaining tracks fit under the price cap.

## Serving Instructed-Retriever-2: optimizing the full stack

As we apply Instructed-Retriever-2 in more search domains, workloads take more varied shapes and Wide & Deep search multiplies the model calls behind each search. Keeping search fast and reliable under this load and growth requires optimizing our entire stack, including our search library and model serving.

We redesigned our core Instructed-Retriever search library to handle more searches concurrently, make performance bottlenecks easier to identify, and improve portability, security, and ease of adoption. Under heavy load, the library handles4x the throughput and reduces mean latency by 25%-65%, depending on load and fanout, while using less memory and CPU. Since the rollout, this library has served billions of tokens daily with no observed search errors.

[翻译失败，原文如下]

By optimizing the inference engine for our workloads and hardware, we reduced median latency by about77%while maintaining baseline throughput, and cut network overhead by31.5%. In production, on the same hardware, GPU serving time is down33.5%.

Together, these optimizations make each Instructed-Retriever-2 model call1.5xfaster in production than an Instructed-Retriever-1 call. Note that this is a per-call speedup, separate from the end-to-end search latency reported in Figure 2.

## Conclusion

Instructed-Retriever-2 shows that one small model, fine-tuned once with a lightweight recipe, can search across workspace assets, documents and enterprise apps at frontier quality, with lower latency and a fraction of the cost. On its own, it is the fastest and cheapest option we tested; with Wide & Deep search, it matches the strongest frontier models while being up to 2x faster, and with Wide & Deep search 5×2 it has the highest IR Search Index of any model we tested.

Instructed-Retriever-2 now powers search for multiple use cases inGenie AgentsandGenie One, interfaces where Databricks users can converse with their data in natural language. These results highlight the potential of small, specialized models. To train and fine-tune specialized models for your own enterprise domains and performance needs, get started withDatabricks AI Runtime (AIR)or reach out to your Databricks account team.

Contributors:Cheng LiMark RizkallahMichael BenderskyAbhay GuptaCrystina ZhangCindy WangShubham ToshniwalXing ChenMatei ZahariaSudarshan SeshadriSiyuan WangShanshan ZhengYi LiuWei HeYu GongZero Qu (Zero)Yu GuoSergei Tsarev

### What is Instructed-Retriever-2?

Instructed-Retriever-2 is a Databricks search model that enterprise AI agents call as a dedicated search sub-agent. It writes targeted search queries, reranks the results and returns only the top-ranked evidence to the main agent. It runs search in Genie Agents and Genie One.

### What types of enterprise data can Instructed-Retriever-2 search?

Instructed-Retriever-2 searches workspace assets, documents and enterprise apps with a single model. That includes tables, dashboards and Genie Agents, files in Unity Catalog volumes, and messages, tickets and pages in apps like Slack, Jira, Confluence and Google Drive. Using one model makes serving simpler and lets search skills carry over from one data type to another.

### What is Wide & Deep search?

Wide & Deep search lets agents spend extra compute at search time to get better results. "Wide" runs several sets of queries at the same time and adds about half a second. "Deep" writes follow-up queries based on earlier results and adds about four seconds per extra step.

### How does Instructed-Retriever-2 compare to frontier models?

Instructed-Retriever-2 is the fastest and cheapest model tested, and it's more accurate than models like GPT-6 Luna and Claude Haiku 5.5 at about half their latency. With Wide & Deep search, it matches Claude Opus 5.5 while running 1.6x to 2x faster at a small fraction of the cost. In its deepest setting, it has the highest IR Search Index of any model tested.

### How was Instructed-Retriever-2 trained without losing its general skills?

Instructed-Retriever-2 was fine-tuned once on a small set of high-quality examples so it wouldn't lose skills its base model already had. On IFEval, a standard instruction-following benchmark, it closely matches its base model. To train a search model on your own data, start with Databricks AI Runtime (AIR) or contact your Databricks account team.

AI Research

### Get the latest posts in your inbox

Subscribe to our blog and get the latest posts delivered to your inbox.

---

> 本文由AI自动翻译，原文链接：[Instructed-Retriever-2: frontier-quality search across enterprise data](https://www.databricks.com/blog/instructed-retriever-2-frontier-quality-search-across-enterprise-data)
> 
> 翻译时间：2026-12-11 17:27
