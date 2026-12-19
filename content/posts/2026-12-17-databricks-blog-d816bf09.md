---
title: How Databricks runs 700+ software factories on Omnigent
title_original: How Databricks runs 700+ software factories on Omnigent
date: '2026-12-17'
source: Databricks Blog
source_url: https://www.databricks.com/blog/how-databricks-runs-700-software-factories-omnigent
author: ''
summary: '[翻译失败，原文如下]


  - A software factory runs a whole line of engineering work: it finds the work, does
  it, checks it, hands the result to a person to approv...'
categories:
- 未分类
tags: []
draft: false
translated_at: '2026-12-19T07:18:51.978505'
---

[翻译失败，原文如下]

- A software factory runs a whole line of engineering work: it finds the work, does it, checks it, hands the result to a person to approve, and improves from earlier feedback.
- We built 700+ software factories on Omnigent that merged 46,000 PRs last month.
- Omnigent launched five new features for building your own software factory: orchestration tools, automations, workflows, Kanban boards, and cross-harness memory.

A prompt gets a task done once. An automation gets that task done every time an event occurs or on a schedule. A factory runs the whole line: it finds the work, does it, checks it, hands you the result to approve, and continuously improves from prior feedback. At Databricks we’ve built over 700 factories, which merged 46,000 PRs in the last month to tune service performance, migrate legacy codebases, smooth out customer UX friction and run code reviews.

For example, in the last ten days, a reliability factory merged more than 650 PRs, including 150 bug fixes and added 2000 tests into Databricks services. 92% of them merged without additional human iteration. An on-call factory that triages incoming pages, proposes fixes, and learns from on-call feedback accurately root-caused and fixed 65% of alert issues and prevented repeat outages. A support factory resolved 58% of escalation tickets autonomously and improved 24-hour resolution from 27% to 70%.

All of those run onOmnigent, which began as an open-source meta-harness: one interface for running Claude Code, Codex, and other harnesses and switching models between them. What we found is that the capabilities of a meta-harness are actually core ingredients for a factory: combining multi-agent work across harnesses, triggering work from intake, building consistent workflows that execute the same steps each time, managing hundreds of sessions in a single view and building a continual self-improving loop that takes feedback across harnesses.

This post covers how factories work and how engineering teams are automating recurring work using five new features in Omnigent: automations, workflows, Kanban boards, cross-harness memory and orchestration tools.

## How a factory runs with Omnigent

![image7.png](/images/posts/c6c5ddf4986e.png)

A factory starts with people. Engineers set the direction and priorities, grant access and budgets and approve what ships. They track and steer parallel sessions so when an agent requires a decision, it asks them.

Each task starts with an orchestrator session that breaks a task into subtasks and hands them to workers, each with its own harness and sandbox. Any of these sessions can run on a laptop, a dev box or a sandbox. A sandbox isolates the session so an agent can install packages and run builds and tests without touching anything else, and it keeps running as long as the work takes. You can also tailor each sandbox with a custom image, so a session starts with your packages, tools and configuration already installed.

Work can be triggered by a schedule or an event such as a Jira ticket, a Slack message or a PagerDuty alert. Steps are encoded as a workflow, meaning an agent runs tasks through the same steps, so the agent can't skip validation or improvise the plan.

Before each task, agents read from their memory and the repo's context. After it, they write what they learned to memory that carries across harnesses, so they don’t make the same assumptions or mistakes again.

Next, we’ll share how new features in Omnigent fit together to run a factory and what we’ve learned from our own teams at Databricks.

### Choose the right multi-agent coordination strategy for the job

Scaling a software factory means moving past single-loop execution and choosing the right type of coordination for the job. We’ve seen three agent patterns used across Databricks:

- Orchestrator-worker: Decompose work that exceeds a single context window. An orchestrator owns the plan (usually driven by a frontier model), splits tasks into isolated units for workers with clean context windows and verifies the outputs. Our migration factory uses this to turn massive migration workloads into hundreds of small, reviewable PRs.
- Fan-out: RunNindependent attempts across different models in isolated workspaces, then score them against a deterministic signal. Our performance engineering factory uses this to race optimization candidates against a baseline benchmark and only opens PRs for reproducible gains.
- Long-lived specialists: Persist an agent across tasks when accumulated state and consistent enforcement matter. We run a scheduled build-watcher bound to a single persistent session that tracks past CI failures and code ownership to route broken builds directly to the responsible agent.

Omnigent gives agents built-inorchestration toolsthrough the Omnigent MCP server, so an orchestrator can run whichever coordination strategy fits the work. An agent can start new sessions with any harness or model, each in its own git worktree or sandbox so they don't overwrite each other's changes. It can hand tasks to several workers at once and collect each result as soon as that worker finishes, with a cost budget per worker that asks for your approval before it spends more.

![image2.png](/images/posts/9b9a72b7ee4d.png)

Every worker is an Omnigent session, so you can open its transcript and steer it. You can also @-mention any session in a prompt. The agent can then read that session's recent history or send it a message, so you can point an orchestrator at an earlier run's findings without copying them over. For example, a Claude Code orchestrator can pick up a broken build. You @-mention the build-watcher session in your prompt, so the orchestrator can pull in its history of recent CI failures. It then has two workers try different fixes in parallel, one on Codex and one on Claude Code, each in its own sandbox, and keeps whichever passes the tests before you decide what ships.

### Start agents from where work already lands with automations

![image3.png](/images/posts/9f28d9f2473a.png)

Most factory work starts with intake: a ticket lands in Jira, a request comes in on Slack or an alert pages someone. Before automations, someone had to watch for new tickets, start each run manually or keep a cron job running on a laptop that stalled whenever it went to sleep. With newly released automations, Omnigent triggers agents based on a schedule or directly from these events.

We use automations to review pull requests in the Omnigent repo. When a PR opens, the automation triggers both a Codex agent and a Claude Code agent to review the PR separately so one model’s blind spots don’t go unchecked. Their findings are combined and posted as a comment in the PR with suggested fixes. So engineers start their review with this context and decide whether to merge.

Because each automation lets you choose the compute it runs on, automations can keep running after you shut your laptop. And each run lets you continue from an existing Omnigent session or spin up an isolated session so when an event fires, you have a live view of the work and can ask follow-up questions.

### Encode your plan in a workflow so the plan runs in order every time

Prompting your agent with the same task doesn’t always lead it to the same outcome. Your agent might skip a step, run steps in a different order or stop before validation.

To ensure consistency and debuggability of multi-step tasks, we’re introducingworkflowswhere you describe the plan to your agent, refine it as a workflow diagram, and run it with each step inspectable.

Our code migration factory learned this firsthand. A target can't migrate until its upstream dependencies are green. Before encoding a workflow, the agent decided on its own what to migrate next and which steps to run: it migrated targets out of order, skipped validation, and had workers trampling each other's changes.

![image8.png](/images/posts/e1d89fac38d0.png)

[翻译失败，原文如下]

So we saved the migration as an Omnigentworkflow, with the dependency graph deciding which target goes next. Each target then runs its own small workflow in its own git worktree:

1. Migrate.The worker rewrites the target.
2. Build and test.The step finishes only when the build and test script passes. A recovery agent gets a fixed number of retries before the step fails.
3. Review.The step stays open while the worker addresses feedback and closes when the PR is approved.
4. Merge.A human engineer approves.

Each step of the workflow is visible both in the Tasks tab and on the workflow diagram. Expand any step to see its inputs, what the agent did, its outputs and when it ran to figure out what went wrong and refine your workflow.

![image1.png](/images/posts/5cf92a2e9080.png)

### Get a bird’s-eye-view of all your work with self-updating Kanban boards

When agents execute work at a higher level, engineers need a bird’s-eye view to see what’s running, what’s blocked, and what’s ready for review. We kept seeing teams vibe-code Kanban boards just to track multiple agents. Whereas boards used to quickly go stale without constant human updates, in a factory, the cool part is that the board updates itself as agents progress.

In Omnigent, we’re introducingKanban boardsfor projects with each session as a card. Cards move across lanes automatically based on the session's actual runtime state. Engineers can triage work directly from this view, open cards in a side panel to inspect the transcript and steer the agent, and launch new sessions from the board.

![image4.png](/images/posts/af6e69d13b67.png)

### Make the factory learn across harnesses and runs

Many of our developers have built a self-improvement cycle where agents retain what worked, skip approaches that already failed and adapt to reviewer feedback by refining their memories and rules.

But it’s difficult to create an automated feedback loop when your agent runs are fragmented across different harnesses: one harness doesn’t have access to what happened in another, so there are gaps when consolidating learnings.

This is why we are bringingcross-harness memory, built onAgent Bricks memory, to Omnigent. Claude Code and Codex each keep their own memory, so a lesson learned in one is lost when the next run uses the other. Omnigent memory belongs to the user, not the harness. Every session, on any harness or model, regardless of where the agent is running, reads the same memory at startup and can write back to it.

It captures preferences in real time while overnight dreaming jobs replay, compress and reorganize memory in the background. Writes are versioned in an immutable history, giving teams the ability to track changes and roll them back when needed. In our internal benchmark, memory triples the agent's pass rate over stateless runs while using 31% fewer tokens and running 26% faster.

With cross-harness memory, our performance factory runs two loops. In the inner loop, an agent checks past attempts on a service before proposing a change, across sessions from every harness, so it doesn't retry ideas that have already failed. In the outer loop, the factory reviews results, groups them by theme, and drafts changes to its prompts, rules and policies. Results include benchmark changes, what validation caught and which PRs were merged or closed. A human approves those changes before the next run picks them up.

## Build your own factory on Omnigent

Getting started on Omnigent is easy. Omnigent brings over your existing coding agent setup: your harnesses, MCP servers, skills and plugins. You can also import your past sessions from each harness, so your agents pick up where you left off.Get startedwith the open source meta-harness today.

1.What is a software factory?A software factory is a system of agents that runs a whole line of engineering work. It finds the work, does it, checks it, hands the result to a person to approve, and improves from earlier feedback.

2.What is Omnigent?

Omnigent is an open-source meta-harness, meaning it’s an orchestration layer that sits above your harnesses. It gives you one interface for running coding agents such as Claude Code and Codex, and for switching models between them, so it works with those harnesses instead of replacing them.

3.What does Omnigent add for building factories?Omnigent provides the core ingredients for a software factory. We added five new features to support this: orchestration tools, automations, workflows, Kanban boards, and cross-harness memory. Together they let one agent split work across workers, start work from a schedule or an event such as a Jira ticket, run the same steps every time, show every session on one board, and carry what agents learn across coding agents such as Claude Code and Codex.

4.Do engineers still review what a factory ships?Yes. Engineers set the direction and priorities, grant access and budgets, and approve what ships. When an agent is missing access or needs a decision, it asks a person.

5.Do I have to rebuild my coding agent setup to use Omnigent?No. Omnigent carries over your existing setup, including your harnesses, MCP servers, skills, and plugins. You can also import past sessions from each harness, so agents pick up where you left off.

Announcements

### Get the latest posts in your inbox

Subscribe to our blog and get the latest posts delivered to your inbox.

---

> 本文由AI自动翻译，原文链接：[How Databricks runs 700+ software factories on Omnigent](https://www.databricks.com/blog/how-databricks-runs-700-software-factories-omnigent)
> 
> 翻译时间：2026-12-19 07:18
