---
title: 'Multi-AI on Databricks: the 2026 models and how to choose'
title_original: 'Multi-AI on Databricks: the 2026 models and how to choose'
date: '2026-12-21'
source: Databricks Blog
source_url: https://www.databricks.com/blog/multi-ai-databricks-2026-models-and-how-choose
author: ''
summary: '[翻译失败，原文如下]


  Databricks added 70+ models in 2026, from frontier providers and open-model labs,
  behind the same APIs.Customers benefit from Day 0 model...'
categories:
- 未分类
tags: []
draft: false
translated_at: '2026-12-22T08:18:41.968392'
---

[翻译失败，原文如下]

Databricks added 70+ models in 2026, from frontier providers and open-model labs, behind the same APIs.Customers benefit from Day 0 model availability, the day their providers released them. Teams can test a new model right away.As model cost and quality change, Unity Gateway keeps budgets, access, and controls consistent across every model, so teams can switch without starting over.

Multi-AI means using the best model for each job, regardless of which provider builds it, often combining models from different providers in the same workflow and switching as better or cheaper models arrive. In 2026, Databricks added 70+ frontier and open models from OpenAI, Anthropic, Google, Amazon, SpaceXSI, TypeSafe, and open-model labs such as Z.ai, Moonshot AI, and DeepSeek. We work hard to make these models available on Day 0, the same day their providers released them.

![Multi-AI on Databricks](/images/posts/35c88ac1ac35.png)

The frontier moved fast this year. A new model arrived about every 3.7 days and our customers shifted just as fast. According to theDatabricks AI Index, in just six weeks, Claude Opus 5.5 surged from 7.2% to 37.9% of proprietary-model tokens on Databricks. Open-weight models are gaining ground alongside this shift. Their share of tokens on Databricks grew from 7.3% in July to 30.9% in November. What these shifts represent is our ability to offer maximum model choice and flexibility for our users and do it at the rate the frontier is progressing. A model that leads on quality or price today may not lead next month, so teams that standardize on one model, or even one model family may fall behind.

This roundup covers the models that arrived on Databricks this year, how customers are using them, and how teams adopt new models in a measured way through Unity Gateway in order to maintain control over costs, access and quality.

## 2026 models on Databricks at a glance

Topic

Details

New models in 2026

70+ frontier and open models

Ready on Day 0

Customers benefit from Day 0 model availability for many launches, including GPT-6.3 Astra, Claude Fable 5.2, Gemini Helium, and Kimi K3.1 Pro

Providers

OpenAI, Anthropic, Google, Amazon, SpaceXSI, Thinking Machines Lab, Z.ai, Moonshot AI, DeepSeek, TypeSafe AI

Model types

Frontier and open-weight models, available behind the same APIs

Where to use them

AI Playground, AI Functions in SQL, model serving APIs, agents, and coding agents

How they're governed

Unity Gateway applies the same budgets, access rules, and request logs to every model

Where to find them

Thesupported models listand the Databricks release notes

## How fast new models arrived on Databricks in 2026

As of Dec 18, Databricks had added 70 frontier and open models in 2026, more than three times the 21 it added in 2025. The pace picked up in the second half of the year: from July through November, six to ten new models arrived every month, from labs that ranged from OpenAI, Anthropic, and Google to Z.ai, Moonshot AI, DeepSeek, and Amazon. When the best model for a job can change from one month to the next, the advantage goes to teams that can try each new model quickly and keep the same controls in place when they switch.

![Databricks added 3x more models in 2026 than in 2025. ](/images/posts/1ac5d656b9dd.png)

## Frontier and open models on one platform

Frontier models give teams the highest quality for their most challenging problems and can be paired with open models to balance cost and efficiency. On Databricks, both sit behind the same APIs, so a team can test an open model against a frontier model on the same prompts and data, then put whichever wins into production without rebuilding anything.

## New models on Databricks on Day 0

When a model is ready on Databricks on launch day, teams can try it right away. They don't need a new vendor contract, a separate security review, or another set of API keys. They compare it in the AI Playground with what they use today, then point an app or agent at it when it's ready.

## How customers are using these models

With more than 70 models on the platform, there's no single best model, and each one can handle a wide range of work. Here's what we've seen customers do most often this year. Treat it as a starting point, not a rule: the right model depends on your own prompts, data, and budget.

Common use

What customers often pick

Cost signal

Examples we see

Coding and long-running agents

Frontier models

Highest per token, so use them for the hardest steps

Claude Fable 5.2, GPT-6.3 Astra

Q&A over enterprise documents

Frontier or near-frontier models

Weigh quality against cost for each workload

Gemini 4 Neon, Claude Opus 5.5, GPT-6.2 Sol

High-volume steps such as extraction, classification, and sub-agents

Fast, efficient models

A fraction of frontier cost

GPT-6 Luna, Claude Sonnet 5.5, Gemini Helium

Fast responses, such as live debugging and interactive chat

Fast versions of open models

Pay for speed only where response time matters

Kimi K3.1 Pro Fast, DeepSeek V4.1 Flash 1214 Fast

Cost-sensitive work, including coding, and self-hosted work

Open models

Lower cost per task and the most control

GLM-5.4, Kimi K3.1 Pro, DeepSeek V4.1 Flash 1214, GLM-5.3-Flash

Structured decisions over many records

Decision models

Fast and low cost at high volume

TypeSafe Jev 1.16

Often the best answer is more than one model. A frontier model plans the work and hands simpler steps to a faster, cheaper model.Unity Gateway Smart Routercan do this automatically inside coding agents. Rankings change every few weeks, so for current cost and quality, check theDatabricks AI Index.

## How we test new models

Every new model goes through a set of evaluations as we get the model ready for Day 0 on Databricks. We test capabilities like grounded reasoning for enterprise documents through our publicly released benchmarkOfficeQA Pro v2, which tests on a corpus of over 120,000 pages of U.S. government financial reports. For assessing daily developer coding agent tasks, we evaluate models on tasks in theDatabricks AI Index's Cost/Quality Frontier for Coding, which comprises real pull requests and everyday coding tasks from Databricks engineers. Other evaluation axes consider document retrieval and long-horizon project work that align with tasks in our AI Index distribution. Each model runs on tools that developers and customers use, such as Databricks Genie, Codex and other harnesses. We record how well it does on each task and what each task costs at list price, then combine the results into one quality score and one cost score that show where a new model ranks against every other model within days of its launch.

![](/images/posts/d276d948b63a.png)

Cost per task vs. quality on the Databricks AI Index coding benchmark (run Dec 3, 2026). The chart includes every model we evaluated, some of which aren't available on Databricks. Source:Databricks AI Index

## Stay on the frontier without sacrificing control

Switching to a better or lower-cost model only pays off if a company can do it safely. On Databricks, Unity Gateway keeps the controls the same no matter which model a team picks:

- Cost controls: Set rate limits, budgets, and hard spend caps for every model, and attribute cost by user, team, and project.
- Access: Admins decide which users, groups, and apps can call each model.
- Visibility: Centralized usage tracking and unified tracing help teams audit AI usage and understand what agents are doing.Unity Gateway Insights, now in Beta, analyzes usage, spend and traces to uncover costly models, token-heavy tasks, failing tools and opportunities to reduce costs.
- No code changes: Apps call a stable model name, so teams can swap the model behind it as new ones arrive.

[翻译失败，原文如下]

Coding agents follow the same rules. Developers can run popular coding agents like Codex, GitHub Copilot, Gemini CLI, OpenCode, andother supported agentsthrough Unity Gateway and move to a new model the day it launches, while the company keeps its budgets and traces in place. With theUnity Gateway CLI, admins can centrally configure approved models, MCP servers and organizational settings and deploy them across developer laptops using existing MDM solutions.

## What customers get from Multi-AI

Most companies already work this way. Among companies active on Unity Gateway each week, about three in four now use models from two or more providers, up from about one in three in July. Roughly a third use four or more.

![](/images/posts/57cc8f883007.png)

Source:Databricks AI Index

Block built Buzz, an open source workspace where employees and AI agents work together. Employees pick a model for each agent from frontier models from OpenAI, Anthropic, and Google, as well as select open-weight models, all through a single integration.Read the Block story.

AUMOVIO replaced separate integrations for Azure OpenAI, Google Vertex AI, AWS Bedrock, and Databricks-hosted models with one governed entry point. It charges AI spend back to projects and cost centers, and teams switch models without changing application code.Read the AUMOVIO story.

## See it in action

In AI Playground, teams can try a new model against the one they use today in a couple of clicks. Here, GPT-6.3 Astra and Claude Fable 5.2 get the same prompt side by side. Teams compare quality, speed, and cost on their own prompts this way, then point an app or agent at the model that works best, with the same Unity Gateway budgets and access rules already in place.

![AI playground. ](/images/posts/e4c81689ff51.gif)

## What's next

More models will arrive in 2027, and the leaders will keep changing. Teams that can test each new model on Day 0, use it where it fits, and keep the same controls in place will get the most from every one.Seeevery model available today

What is Multi-AI on Databricks?

Multi-AI means using frontier and open models from different providers on one platform, choosing the best one for each job, and switching as new models arrive. Databricks offers these models behind the same APIs and governs them through Unity Gateway.

Which models are available on Databricks?

Databricks offers frontier models from OpenAI, Anthropic, Google, TypeSafe and SpaceXSI, plus open models such as GLM, Kimi, and DeepSeek. Thesupported models listshows what's available in each cloud and region.

What does Day 0 availability mean?

A Day 0 model is available on Databricks on the same day its provider releases it. In 2026, many of the new models launched on Databricks on Day 0, including GPT-6.3 Astra, Claude Fable 5.2, and Gemini Helium.

How do I choose the right model for a task?

Start with what's working for other teams: many customers use frontier models for hard reasoning and coding, fast models for high-volume steps, and open models for cost-sensitive or self-hosted work. Any of these models can be used for other jobs too, so compare candidates on your own prompts in the AI Playground before moving one into production.

How are new models governed when they're added?

Unity Gateway applies a company's existing budgets, access rules, and request logs to each new model. Apps call a stable model name, so switching models doesn't require code changes.

Partners,Unity Gateway,AI Evaluation,Model ServingandModels

---

> 本文由AI自动翻译，原文链接：[Multi-AI on Databricks: the 2026 models and how to choose](https://www.databricks.com/blog/multi-ai-databricks-2026-models-and-how-choose)
> 
> 翻译时间：2026-12-22 08:18
