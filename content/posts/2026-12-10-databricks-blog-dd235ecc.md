---
title: 'Genie Code CLI is Generally Available: A local coding agent for data and AI'
title_original: 'Genie Code CLI is Generally Available: A local coding agent for data
  and AI'
date: '2026-12-10'
source: Databricks Blog
source_url: https://www.databricks.com/blog/genie-code-cli-generally-available-local-coding-agent-data-and-ai
author: ''
summary: '[翻译失败，原文如下]


  - Work across local projects and Databricks: Genie Code CLI edits local files, builds
  resources, and runs queries and commands in your Da...'
categories:
- 未分类
tags: []
draft: false
translated_at: '2026-12-11T17:27:27.771871'
---

[翻译失败，原文如下]

- Work across local projects and Databricks: Genie Code CLI edits local files, builds resources, and runs queries and commands in your Databricks workspace.
- Specialized for data and AI work: Genie Code CLI is built to work effectively with Databricks and can access the Databricks CLI and Genie Ontology to build resources and answer questions about your data.
- Get started with zero setup: Usage requires no separate model subscription and is managed via existing Genie cost controls. Users can also use their free monthly Genie quota in the CLI.

We are excited to announce thatGenie Code CLIis now generally available. All Databricks users now have access to a local coding agent specialized for data and AI work out of the box. With zero setup on your end, Genie Code CLI works effectively across local projects and Databricks by accessing Databricks-authored skills and your business context. Getting started is simple: it requires no separate model subscription, can use your free monthly Genie quota, and is managed using the same budgets and controls that apply to Genie Code in the UI.

It’s now simple to use a native Databricks experience to work with local files, run commands and multi-step tasks, and deploy resources to your Databricks workspace. Take the following example:

![](/images/posts/7721b6108961.png)

![](/images/posts/14ee6ada409f.png)

In a single prompt, Genie Code CLI was able to clean the files locally, upload the data as a table in Unity Catalog, and create a corresponding dashboard for end users to consume. The agent followed best practices by reading Databricks-authored skills that gave instructions for working with data, dashboards, and Unity Catalog.

You can also ask your agent to work with apps, pipelines, models, or any other Databricks resource. For example, ask it to:

- “Build an app to display incoming orders ingested from our orders pipeline.”
- "Add a silver refunds table to my orders pipeline and backfill the last 90 days."
- "Train this script on Databricks and put the model behind a serving endpoint."

For any data-related work, Genie Code CLI will load the right Databricks-authored instructions to accomplish the task.

## Understand your data and build on it

Building pipelines, dashboards, apps, models, and other resources always starts with questions around which data should be used. Before an agent adds a table to your pipeline or builds an app on your orders, it needs to know which tables to use, which ones your team has certified, and how your team defines metrics like revenue or an active customer. Without that context, an agent can write code that runs cleanly but surfaces the wrong data.

In the example below, we start by asking Genie Code CLI a question about a jump in flagged payments and then ask it to build an app with that data:

![](/images/posts/e0fbc15dc992.png)

![](/images/posts/35efacfe920a.png)

Genie Code CLI is able to find the right data straight awayand start building an app using it because it already understands your data. It’s able to do this because it hasnative access toGenie Ontology, which provides organizational context. As a result, the agent understands which of your tables have the right information so you can ask natural language questions and get quick results with citations to data sources. Most importantly,our researchindicates Genie works in an accurate and token-efficient way. When compared to other frontier agents, it gives much more accurate responses while using fewer than half the tokens.

## Enterprise governance with zero setup

Until now, developers who wanted to work locally had to rely on third-party agents. To use these tools, admins and developers had to:

1. Get model access:Pick an agent provider and manage a separate enterprise subscription or contract.
2. Set up governance:Decide who can use agents, then set up budgets and track usage.
3. Add business context and instructions:Install agent skills and Model Context Protocol (MCP) servers to guide agents correctly, and ensure that this setup is unified on every developer's machine.
4. Keep it current:Update all of your skills and instructions as models and your enterprise context constantly evolves.

Genie Code CLI eliminates the lengthy setup and maintenance described above. What sets it apart from third-party coding agents are its native governance capabilities and Databricks integrations:

- Models included:Genie Code CLI uses frontier models through Unity Gateway, so there's no separate subscription to manage. You’ll also be able to switch models soon.
- Pre-configured instructions:Databricks fine-tuning and configuration ground the agent in Databricks’ best practices, which are constantly updated.
- Business-aware out of the box:Genie Code CLI natively integrates withGenie Ontology, so you can ask natural language queries about your data and get cited answers fast.
- Manage a single budget for all your data and AI work:Budgets and cost controls that you’ve set up for Genie Code apply to Genie Code CLI as it’s billed using the sameGenie pay-as-you-go pricing. As an added benefit, users can leverage their free monthly Genie quota in the CLI too.
- Governance through Unity Catalog:All operations run under the user’s identity and permissions, so Genie Code CLI isn’t able to do anything beyond the user’s capabilities.

## Get started

Install Genie Code CLI with a single terminal command.

On macOS or Linux:

On Windows, in PowerShell:

Then run genie in your project directory. See the docsherefor full instructions.

## What's next

- Model selection:You’ll soon have the ability to switch between different models and effort levels (e.g. low to extra high) to control your experience. We’ll also offer theautoeffort level that exists for Genie Code in the workspace UI so that we can manage your experience for you.
- Omnigent integration:Genie Code CLI will be usable throughOmnigent. Omnigent is a meta-harness that enables you to perform tasks with multiple agents, collaborate in agent sessions with others, and use agents from your phone.
- Additional features native to Genie Code CLI:Use Genie Code CLI to visualize data, debug and optimize pipelines, import data from other BI tools, and more.

## Conclusion

For developers who work locally, Genie Code CLI complements Genie Code in the Databricks workspace with zero setup required.

- Get started quickly with a local coding agent optimized for data and AI workloads with Databricks skills and business context.
- Have your agent find the right data using certified tables, metric definitions, and business rules so you can confidently build pipelines, apps, and other Databricks resources.
- Govern Genie Code CLI with the exact cost controls and budgets that you use to manage Genie Code in the workspace.

By combining local file editing with Databricks-native coding agents, you’re empowered to work more effectively with Databricks than ever before.

## Learn more + next steps

To get started, check out the following documentation:

- Genie Code CLI(AWS|Azure|GCP) Get started with Genie Code in your local development environment.
- Genie Code(AWS|Azure|GCP) Use Genie Code in the workspace for the richest experience.
- Databricks agent skills(AWS|Azure|GCP) The skills Genie Code CLI ships with, which you can also use with other coding agents.
- Genie One MCP(AWS|Azure|GCP) Use Genie outside of the workspace to search your enterprise data, write SQL, and return answers grounded inGenie Ontology.
- Genie budgets(AWS|Azure|GCP) An overview of Genie pay-as-you-go pricing, the free monthly budget, and instructions on managing costs for Genie products.

### How is Genie Code CLI different from other coding agents?

Genie Code CLI works like other terminal coding agents, with these differences:

[翻译失败，原文如下]

- Preconfigured for Databricks: Genie Code CLI comes with instructions and fine-tuning for Databricks work, uses the Databricks CLI, and access toGenie Ontologyso you can build effectively on top of your data.
- No separate model subscription: Genie Code CLI uses models that Databricks provides, and usage is billed to your Databricks account the same way as Genie Code.
- Workspace operations are governed by Databricks: Operations in your Databricks workspace run under your Databricks identity, so Unity Catalog permissions apply.

### How do admins govern Genie Code CLI?

Genie Code CLI usage is tracked through Unity Gateway, and admins manage its access and budgets alongside other Genie products. SeeManage budgets and cost controls for Genie.

### How much does Genie Code CLI cost?

Genie Code CLI is billed the same way as Genie Code, with Genie pay-as-you-go pricing, and it shares the free monthly Genie quota that each user receives. There are no seats or separate model subscriptions.

Genie Code CLI usage also appears in thesystem.billing.usagesystem table withusage_metadata.genie.surfaceset toGENIE_CODE_CLI. SeeMonitor and understand your Genie cost.

For current pricing and the free usage amount, see theDatabricks pricing page.

### What data can Genie Code CLI access?

Genie Code CLI runs under your own Databricks identity, so it can only access the data and perform the workspace operations that your Unity Catalog permissions allow. Operations on your machine, such as editing files and running commands, aren't governed by Databricks.

### Which operating systems does Genie Code CLI support?

Genie Code CLI supports macOS, Linux, and Windows. See Install and set up.

In version 0.5.1 and above, Genie Code CLI uses Microsoft Execution Containers (MXC) by default on supported Windows 11 devices. MXC isolates local commands without administrator setup. If MXC is unavailable or blocked by policy or network settings, the CLI falls back to the Windows sandbox, if you configured one, or to read-only permissions.

### Which regions does Genie Code CLI support?

Genie Code CLI is aDesignated Service. Its availability depends on your workspace's region and on theEnforce data processing within workspace Geography for Designated Servicessetting. SeeAvailability of Designated Services in each Geo.

Announcements,Genie Code,Data Engineering,Data Science and MLandAI Engineering

---

> 本文由AI自动翻译，原文链接：[Genie Code CLI is Generally Available: A local coding agent for data and AI](https://www.databricks.com/blog/genie-code-cli-generally-available-local-coding-agent-data-and-ai)
> 
> 翻译时间：2026-12-11 17:27
