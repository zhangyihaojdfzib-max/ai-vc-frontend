---
title: How we cut our coding agent costs by 50% in production with Unity Gateway Smart
  Router
title_original: How we cut our coding agent costs by 50% in production with Unity
  Gateway Smart Router
date: '2026-12-09'
source: Databricks Blog
source_url: https://www.databricks.com/blog/how-we-cut-our-coding-agent-costs-50-production-unity-gateway-smart-router
author: ''
summary: '[翻译失败，原文如下]


  • Unity Gateway Smart Router sets a new Pareto frontier for coding agent quality
  and cost. On coding benchmarks including Terminal-Bench ...'
categories:
- 未分类
tags: []
draft: false
translated_at: '2026-12-10T16:13:55.451100'
---

[翻译失败，原文如下]

• Unity Gateway Smart Router sets a new Pareto frontier for coding agent quality and cost. On coding benchmarks including Terminal-Bench 4.1 and SWE Atlas Q&A, it scores 30.2 points above the frontier at 71% lower cost than Opus 5.5, outperforming all models and competing routers we tested.• At Databricks, Unity Gateway Smart Router has cut our coding agent costs by up to 50% on real engineering tasks, with no drop in code quality or developer productivity.• Unity Gateway Smart Router is multi-AI by design. It works out of the box in Claude Code and Codex and routes across any model your team approves, from any provider.

- Unity Gateway Smart Router sets a new Pareto frontier for coding agent quality and cost.On coding benchmarks including Terminal-Bench 4.1 and SWE Atlas Q&A, it scores 30.2 points above the frontier at 71% lower cost than Opus 5.5, outperforming all models and competing routers we tested.
- At Databricks, Unity Gateway Smart Router has cut our coding agent costs by up to 50% on real engineering tasks, with no drop in code quality or developer productivity.
- Unity Gateway Smart Router is multi-AI by design.It works out of the box in Claude Code and Codex and routes across any model your team approves, from any provider.

Customers are telling us they are excited to expand access to coding agents and increasingly use them to build software factories that can run projects for days. The thing that is holding them back is soaring AI costs. Across thousands of enterprises tracked in theDatabricks AI Index, themedian user's AI spend has grown 10x since July.

The main reason costs climb so fast is that most teams we talk to use the most capable frontier model for every task. When we looked at our own usage at Databricks,82% of sessions ran on a frontier model even though only 12% of sessions demand the most capable model. The alternative is to use a model router to intercept prompts and, well, route them to a more cost-efficient model. Most model routers promise 50 to 80% savings, but in production most teams don’t see real savings while engineers see a drop in quality. To make things more challenging, the frontier shifts with new model releases every week. A router built a month ago soon feels outdated and is discarded by engineers who want to use the latest model.

We at Databricks wanted to build a model router that radically reduces costs while always keeping quality at the frontier. As we looked at this problem from first principles, we made three key design choices:

- A continuous improvement loop,using an agent loop that continuously evaluates new models, discovers new routing strategies, and optimizes the router quality.
- Build on real-world engineering tasks,and not just public benchmarks.
- Multi-AI by design,enabling it to run in popular harnesses like Claude Code and Codex while supporting any model on the Pareto frontier.

In production,Unity Gateway Smart Routercut our coding agent costs by up to half with no drop in code quality. On internal and public benchmarks, it beats the top Pareto frontier model on task success at 71% lower cost.

![](/images/posts/e5311b063a58.png)

## A continuous improvement loop

New frontier models now launch roughly every five days, and many of them may shift the cost and quality Pareto frontier. It is important to catch up: in our offline tests, routing across the 17 latest models instead of relying on the best single one raised achievable task success from 72.6% to 87.6% while cutting cost per task from $3.61 to $0.35! It is challenging for any team to keep up and re-decide model choices by hand every week.

![](/images/posts/f4ac0d034543.png)

So we created a self-improving research agent loop that optimizes the Smart Router’s routing strategy. The loop evaluates the latest models and produces a better router system design. In one recent run, the loop ran for 40 hours with an agent research team. Together they proposed and screened roughly 1.3 million ideas! Ten candidates cleared every qualification gate and beat the production router. Along the way, the agents even caught and fixed bugs in their own evaluation tooling, so the loop can keep evolving over time.

![](/images/posts/6f84d587be8b.png)

Each time a new model changes the landscape, we run the agent loop with our latest router to dispatch a new research-agent team and identify new strategies. The newest and best router ideas are reviewed and used to produce the next routing "recipe." We have been consistently shipping new recipes produced by the research agent loop and rolling them out to production. This runs even faster than the new model release cycle!

## Built on real-world engineering tasks

Most routers are tuned on public coding benchmarks, but those tasks are becoming saturated by the latest models during their training. So rather than tuning Smart Router on public benchmarks, we build it on the work our engineers do every day. Thousands of Databricks engineers run coding agents throughUnity Gatewayon real production work across our multi-million-line codebase. We capture those sessions and turn them into replayable benchmark tasks, complete with the tools and MCP calls each one uses, so the benchmark reflects the work our engineers actually do rather than a fixed set of puzzles. As engineers take on new kinds of work, new sessions keep coming in, and the benchmark keeps growing with them.

On our latest internal coding benchmark, Smart Router matched or beat every frontier model we tested in terms of task success, at 94% lower cost per task than Opus 5.5. It also scored more than 6 percentage points higher than OpenRouter Auto-Code at 70% lower cost.

![](/images/posts/f65a57f3fa33.png)

To see whether these gains held up outside our own codebase, we also evaluated Smart Router on two public coding benchmarks, Terminal-Bench 4.1 and SWE Atlas Q&A, in both Claude Code and Codex. In the combined Claude Code results, it scored 22.4 percentage points higher than Gemini 4 Carbon, one of the highest-scoring fixed models, at 87% lower reported cost. In a separate Codex evaluation, it beat every frontier model we tested and OpenRouter Auto-Code, scoring 12 percentage points higher than GPT 6.2 Astra at 85% lower cost.

![](/images/posts/3bea08a327b0.png)

Smart Router also spreads work across model tiers more evenly than the other routers we tested, which relied more heavily on proprietary models. It sent 43% of tasks to open-weight models in Claude Code and 38% in Codex. That gives teams more choice across providers and cost tiers.

![](/images/posts/7835984ce542.png)

When we rolled out this router to our engineers, we wanted to see what happened in their day-to-day work. We ran a two-week randomized crossover study across nearly 800 of them, with each person spending one week with routing on and one without, so every engineer served as their own control. We saw the biggest savings exactly where agent costs were growing the fastest before: the longest sessions cost nearly half as much, and typical interactive sessions cost more than a third less. But needless to say that our engineers worried more about quality than cost, so we watched it closely, and neither developer feedback nor workflow metrics showed any measurable drop in code quality or productivity. Most engineers never noticed the router at all, and they opted out of fewer than 2% of sessions.

![](/images/posts/b72176734341.png)

## Multi-AI in native coding agent harnesses

Unity Gateway Smart Router works out of the box with popular harnesses like Claude Code and Codex. It leverages both the most capable frontier models and efficient ones to collaborate together in complex coding workflows.

[翻译失败，原文如下]

To see what this looks like in practice, let’s look at a session from one of our own engineers. They started investigating a production issue, with evidence scattered across metrics, dashboards, and logs. Opus 5.5 led the session. It sent GPT-6.1 Terra through the metrics and dashboards while GLM-5.3 Flash queried the logs in parallel, then weighed what both found and decided where to look next. When that turned up a second issue, GLM-5.3 Flash took the next round of exploration. The engineer got a frontier model's judgment on a high-stakes problem, while most of the legwork was done by models that cost a fraction as much.

![](/images/posts/64cdbb79cb7e.png)

## Try Unity Gateway Smart Router on your own codebase

The same router our engineers use every day is now available through Unity Gateway. Smart Router works with coding harnesses like Claude Code and Codex and routes across frontier models, open-weight models, and your own models.

Admins can set up routing once and roll it out across teams. Developers and admins can see which models handled the work and how much Smart Router saved. Teams can also create their own routing recipes to tune model choice for their workloads.

Try Smart Router on your own codebase and measure the savings on the work your team does every day.

Get started with Unity Gateway Smart Router

## Frequently Asked Questions

What is Databricks Unity Gateway Smart Router?

Unity Gateway Smart Router is an AI model router that optimizes coding agent costs and quality by dynamically routing work across AI models. It enables frontier and cost-efficient models to collaborate within the same coding agent session, using the most capable models where they are needed most.

How can I reduce coding agent costs without sacrificing quality?

Unity Gateway Smart Router reduces coding agent costs by routing work to more cost-efficient models while maintaining access to the most capable frontier models. In a two-week randomized crossover study with nearly 800 Databricks engineers, Smart Router reduced coding agent costs by up to 50% in production, with no measurable drop in code quality or developer productivity.

How is Unity Gateway Smart Router different from other AI model routers?

Unity Gateway Smart Router is optimized on real-world engineering tasks rather than just public benchmarks. It uses a self-improving AI research loop to evaluate new models, discover better routing strategies and continuously optimize routing quality and cost as new models become available.

Does Unity Gateway Smart Router work with Claude Code and Codex?

Yes. Unity Gateway Smart Router works out of the box with Claude Code and Codex. It is multi-AI by design, supporting routing across frontier models, open-weight models and your own models while allowing organizations to control which models are approved for use.

How can enterprises manage and customize AI model routing with Unity Gateway Smart Router?

Administrators can centrally configure Smart Router in Unity Gateway and roll it out across teams. Developers and administrators can see which models handled the work and how much Smart Router saved. Teams can also create custom routing recipes tailored to their own workloads.

Unity Gateway

### Get the latest posts in your inbox

Subscribe to our blog and get the latest posts delivered to your inbox.

---

> 本文由AI自动翻译，原文链接：[How we cut our coding agent costs by 50% in production with Unity Gateway Smart Router](https://www.databricks.com/blog/how-we-cut-our-coding-agent-costs-50-production-unity-gateway-smart-router)
> 
> 翻译时间：2026-12-10 16:13
