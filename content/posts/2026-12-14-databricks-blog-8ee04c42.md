---
title: 'Breaking the Telco AI Glass Ceilings: How AT&T Built Open Telco (OTel) 2.5
  on Databricks'
title_original: 'Breaking the Telco AI Glass Ceilings: How AT&T Built Open Telco (OTel)
  2.5 on Databricks'
date: '2026-12-14'
source: Databricks Blog
source_url: https://www.databricks.com/blog/breaking-telco-ai-glass-ceilings-how-att-built-open-telco-25-databricks
author: ''
summary: '[翻译失败，原文如下]


  - Vision:AT&T is doing what telcos are not expected to do: training and open-sourcing
  its own telecom foundation models,Open Telco (OTel)...'
categories:
- 未分类
tags: []
draft: false
translated_at: '2026-12-15T21:25:49.550368'
---

[翻译失败，原文如下]

- Vision:AT&T is doing what telcos are not expected to do: training and open-sourcing its own telecom foundation models,Open Telco (OTel). OTel 2.5 adds four core models and uses synthetic data to close the gap in operational telecom knowledge. Databricks has broken molds of its own, from open-sourcing Spark to creating the lakehouse, opensourcing Delta Lake and MLflow, and is now helping AT&T continue its journey as anAI-firstcompany.
- The challenge:Generic models are expensive, inefficient and often fall short on expert-heavy, domain-specific work; They miss telecom context, which is why OTel is trained on material from 3GPP, ETSI, ITU, GSMA, O-RAN, CAMARA, Mplify and TM Forum. Expanding that knowledge base for OTel 2.5 meant processing more than 3 trillion tokens of training data from many models, training on about a trillion of them, and doing both on GPUs on demand across more than one cloud, without AT&T researchers managing infrastructure.
- The approach:Databricks supported OTel data preprocessing and training with a platform that is agnostic by design. Data generation drew on open and frontier models from multiple providers, and models were served through Unity Gateway as a governed access layer that made cost and usage visible. Preprocessing cleaned new data on serverless compute, and training ran on serverless AI Runtime GPUs. Genie worked as an AI coworker for the research team, and Unity Catalog governed the training data, the container image and every model output, so AI engineering ran next to the data, nothing was re-platformed between clouds, and AT&T could mix models, providers and clouds without committing to a single AI stack.

## Glass ceilings in telco AI

Most telecommunications companies hit the same walls when they try to move AI from pilot to production:

1. General models don't speak telecom:Telecom knowledge is spread across standards bodies (3GPP, ETSI, ITU, GSMA, O-RAN, CAMARA, Mplify, TM Forum) and the operators that run the networks. General-purpose models struggle with both the standards and day-to-day network operations. Frontier labs also have no access to the operational data and context to build a telecom model.
2. Data and AI live apart:Data sits in silos across platforms and clouds, and the context that makes it useful is locked inside each one. Models are scattered too: each frontier and open model provider comes with its own endpoint, keys, billing and access rules. Models are built away from the data and miss that context, and governance gets added after the fact.

Each wall is manageable on its own. Together they stall the industry: a model that doesn’t understand the telecom can’t be trusted to act on it, every agent has to be stitched across platform and cloud boundaries, which is exactly where security, governance and cost control break down.

AT&T breaks the first wallby training telecom-specific foundation models and open-sourcing the model weights, datasets and benchmarks through the GSMA, so every operator starts from a model that already speaks telecom.Databricks breaks the secondwith one data and AI platform on any cloud. Frontier and open models from multiple providers are served side by side through Unity Gateway, with one set of access controls, rate limits and cost visibility. Data, models and agents share the same governance, lineage and observability, and the work runs where the data and compute are, with no re-platforming.

Neither company is new to this. AT&T has a long record of doing what telcos are not expected to do, from open-sourcing ONAP1to going first on Open RAN2, OTel is the next step in telco’s AI future: the largest open-source model family built for telecom, built for the whole industry to use.3Databricks has worked the same way on the data side,open-sourcing Spark,Delta Lake,MLflowandUnity Catalogand betting on open models and AI governance before most of the market treated AI as part of the data platform.A telco that refuses to be just a telco and a data company that refuses to be just a data company were always going to work together, and the OTel 2.5 work on Databricks is one powerful example of how that shared mindset shows up today.

## OTel: open models that speak telecom

OTel is a family of LLM, embedding, reranker, safety and decision models built for telecom. OTel 1.0 first launched at MWC (paper), the models have passed~31M downloadsonHugging Faceand it is now leader onGSMA leaderboard, which ranks language models on telecom knowledge and reasoning across the Open Telco AI benchmarks. OTel is hardware- and software-agnostic by design, which gives users and enterprises freedom of choice: OTel models run on Azure or AWS cloud or on premises, and on hardware from AMD, NVIDIA, AWS, Intel, Apple and Tenstorrent. They are supported by 27 training and 9 inference software options, so teams can deploy in the cloud or on premises, from the data center to the edge. All code for training and inference is fully open-sourced in theOTel repositoryon GitHub.

The OTel 2.0 model card lists two gaps: no operational telecom data, and no readiness for agents. OTel 2.5 set out to close both. That meant solving a data problem first, then a training problem. The four OTel 2.5 models are:

- OTel-2.5-Embedding-740M (for search, built on google/embeddinggemma-2, released at AWS re:Invent)
- OTel-2.5-Reranker-1B (for re-ordering, built on nvidia/llama-nemotron-rerank-1b-v2, released at AWS re:Invent)
- OTel-2.5-Decision-26B-A4B (for classification, built on StrandsAgents/strands-decider-26B-A4B-gemma4-v2-261, released at AWS re:Invent)
- OTel-2.5-LLM-30B (for generation, built on meta-models/Muse-Glimmer-30B, released at Microsoft Ignite).

![image1.png](/images/posts/727a6d3f0c40.png)

## Stage 1 - Data: generation and preprocessing at scale

The data stage had three jobs: generate a large volume of synthetic and curated training data (more than 3 trillion tokens processed), generate it from many models rather than one, and turn the raw output into training-ready mixtures. Models from several providers contributed, including Nemotron Ultra and Super, Muse Spark, MAI, OSS 120B, Gemma4 31B and Phi-4, so no single model's bias dominated, and quality came from multi-model scoring and "popular vote" filtering. Only approved model providers could be used.

### What went into the data

The training data mixture for OTel 2.5 combines specialized telecom knowledge, operational network traces, and general domain datasets to build robust capabilities across standard and agentic tasks.

- Telecom sources: Synthetic Q&A built from the telco-common-corpus and from 3GPP, ETSI, ITU, GSMA, O-RAN, CAMARA, Mplify and TM Forum ODA material. Coverage spans mobile and core networks, radio access, network APIs, service architecture, operations, SLA/QoS and troubleshooting. The data includes specifications, technical documents, code, configuration and schema material, summaries, key facts, grounded Q&A, and RAG/RAFT examples.
- Operational sources: UTD network traces and trace-based Q&A, plus NOC and tool-agent conversations from Pleais and live MCP workflows generated with Red Hat SDG Hub's pipeline, in which agents called 84 tools across TM Forum, CAMARA and 3GPP APIs, a live router lab and a 5G core. RelationalAI processed TM Forum specifications and extracted an ontology expressed in Apache Ossie (formerly Open Semantic Interchange); the ontology was then used to generate realistic, cross-consistent synthetic data for the schemas underlying TMF-specified applications. This is the operational data the OTel 2.0 model card said was missing.
- Generic sources: Instruction-following, coding, mathematics, reasoning and tool-use data from OpenHermes, AI2 Tülu and Toucan, mixed in to limit catastrophic forgetting so the model gains telecom depth without losing general skills.

On the Databricks side, generation and preprocessing worked like this:

[翻译失败，原文如下]

- Foundation Model APIsgave the team open-weight and frontier models behind one interface on Azure Databricks, alongside models AT&T already ran in Microsoft Foundry. For the Databricks-hosted models there were no endpoints to deploy and no GPUs to manage, and switching models took a config change.
- Unity Gatewaywas the control plane. It allowed more than20M input / 2M output tokens per minuteper model and limited the pipeline to approved providers. It also showed usage, latency and spend for every model, which made it possible to plan budget day by day.
- Unity Catalogregisters the generated datasets and training mixtures with lineage, so each mixture can be traced back to the models and prompts that produced it.
- Genielets researchers ask questions of the data in plain English and find their way around the environment with minimal onboarding time.

## Stage 2 - Training: from smoke test to multi-node

OTel 2.5 trains four models, and AT&T trains them across cloud GPUs (A100, MI300, H100 and H200) and on-premises GPUs (MI355X and H200), picking the right compute for each step.Databricks AI Runtime(AIR) handles fine-tuning of OTel's 30B-parameter language model on serverless GPUs, so AT&T doesn't have to build or maintain a GPU cluster.

Getting from first test to full scale took days, not months:

- Their code, their image.The OTel team brings its own training code and container image; there's no new framework to learn. Researchers change training settings in a simple config file, and can try a new version of their training recipe without rebuilding anything.
- Scaling with one setting.Training started on a single machine with 8 GPUs. Moving to two machines with fast networking between them made it one 16-GPU job at nearly twice the speed, by changing one number in the config.The same change can eventually scale it to 64 or more GPUs.
- Fine-tuning and reinforcement learning on the same platform.After fine-tuning, the same setup runs reinforcement learning to improve the model further. Keeping the trainer running between steps made each step about 5× faster in early tests.
- Everything the job needs in one governed place.Unity Catalog holds the inputs and outputs of a training run: the training data and mixtures in Volumes, AT&T's container image in theArtifact Registry, and every checkpoint and converted model written back as governed artifacts, all over private networking. MLflow tracks every fine-tuning and reinforcement-learning run live, including which version of the team's training code produced it. The final checkpoint is converted to a standard open format and checked against the base model.

None of this ties the models to one platform. The same checkpoints move to on-prem GPUs for later post-training and evaluation, which is the point of OTel: operators choose their hardware, software and cloud, and the model family stays portable.

## Cloud-agnostic by design

The two stages ran on different clouds. Data generation and preprocessing ran on Azure Databricks, in AT&T's existing workspace, combining open and frontier models from multiple providers behindUnity Gateway, without locking AT&T into a single AI stack. Model services primarily used Microsoft Foundry, Managed Compute, Azure, Azure Databricks and Databricks Unity Gateway. Training runs onDatabricks AI Runtime (AIR) on AWS, where GPU capacity was available on demand. Across the full program, OTel 2.5 used NVIDIA and AMD accelerators in the cloud and on premises, which matches OTel's promise to stay hardware-agnostic.

AT&T didn't re-platform. The same platform, governance and tools worked in both places, each stage kept its data, models and lineage governed in Unity Catalog, with the same tools and permission model on both clouds. For an open model family built to run anywhere, a platform that runs anywhere is what keeps it open.

## The vision: from AI-curious to AI-first

AT&T and Databricks each got here by doing what their industries did not expect of them, and they share a view of where telecom AI is going:

- Open domain models do most of the work.A telecom model like OTel handles most tasks at lower cost. Unity Gateway gives governed access to frontier models for the hard cases, under one set of access controls, budgets and audit logs.
- AI engineering sits beside the data.Data preparation, training, evaluation and serving run on one governed platform. That removes the handoffs between teams that slow AI down.
- Telecom produces AI.Open-sourcing OTel gives every operator a head start, a model family that already speaks telecom, free to adopt and improve.
- The fastest path from open weights to production.For operators ready to put OTel to work, Databricks is the natural place to start. Teams can bring OTel into Unity Catalog next to their own network and customer data, fine-tune it on serverless GPUs with AI Runtime, evaluate it with MLflow, and serve it behind Unity Gateway alongside frontier models. Permissions, audit and cost controls cover it from the first experiment onward. It's the same path AT&T used to build OTel 2.5, on any cloud.

### At a glance

## What's next

AT&T plans to keep expanding OTel. The next step is enriching the models with more data, then putting them to work: first across AT&T business units, served on Databricks Model Serving behind Unity Gateway, and then for other operators.

Knowing the standards is not the same as running a network, so the longer-term goal is to test OTel inside a realistic operator environment. The OTel contributors are scoping a synthetic, operator world with planted incidents and known answers, where OTel agents can work tickets, trace outages and be scored against ground truth, with the results feeding back into training.

Get started:Foundation Model APIs·Unity Gateway·AI Runtime·Genie·OTel on GitHub·Artifact Registery·OTel on Databricks

## Sources

1. The Linux Foundation Announces Merger of Open Source ECOMP and OPEN-O to Form New Open Network Automation Platform (ONAP) Project
2. AT&T to Accelerate Open and Interoperable RAN in the United States through new collaboration with Ericsson” (Dec 2023).
3. AT&T's OTel 2.0 is now live: the largest and best performing open-source model built for telecoms” (Jul 2026).

Telecommunications,Unity Gateway,Unity CatalogandGenie

### Get the latest posts in your inbox

Subscribe to our blog and get the latest posts delivered to your inbox.

---

> 本文由AI自动翻译，原文链接：[Breaking the Telco AI Glass Ceilings: How AT&T Built Open Telco (OTel) 2.5 on Databricks](https://www.databricks.com/blog/breaking-telco-ai-glass-ceilings-how-att-built-open-telco-25-databricks)
> 
> 翻译时间：2026-12-15 21:25
