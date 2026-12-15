---
title: Building self-improving agents with Issue Detection powered by MLflow
title_original: Building self-improving agents with Issue Detection powered by MLflow
date: '2026-12-15'
source: Databricks Blog
source_url: https://www.databricks.com/blog/building-self-improving-agents-issue-detection-powered-mlflow
author: ''
summary: '[翻译失败，原文如下]


  - Issue Detection, powered by MLflow, continuously analyzes agent traces to uncover
  hidden failures, propose fixes, and monitor for regre...'
categories:
- 未分类
tags: []
draft: false
translated_at: '2026-12-15T21:05:06.847548'
---

[翻译失败，原文如下]

- Issue Detection, powered by MLflow, continuously analyzes agent traces to uncover hidden failures, propose fixes, and monitor for regressions in production.
- As teams scale agents to production, manual evaluation can't keep pace with thousands of daily traces. Issue Detection bridges this gap to maintain consistent quality, performance, and reliability.
- This establishes a continuous self-improvement loop, allowing agents to adapt to real-world usage patterns and improve over time.

Building self-improving agents starts with automating how you detect and learn from failures. Pre-launch evaluations cover the failures you anticipate, but once agents hit production, new features and unexpected user-agent interactions introduce failures you hadn't accounted for.

Evaluations need to extend beyond golden evalsets to uncover emerging patterns in production traces, from response quality and user sentiment to token efficiency and tool call retries. As agents scale to hundreds or thousands of runs, manual trace review becomes a bottleneck and automating issue discovery is the scalable way to keep pace while letting developers decide which issues to act on.

That’s why we’re introducingIssue Detection, powered by MLflow, to close the self-improvement loop. It continuously analyzes production traces, clusters related failures, surfaces root causes, recommends fixes and monitors for regressions.

This includes recurring failures that hide behind seemingly successful HTTP 200 responses:

- Multi-turn friction: Users repeatedly correct the agent before getting the right answer, adding frustration that can lead to abandonment.
- Silent tool fallbacks: A tool call fails, so the agent falls back to another tool, completing the task but increasing latency.
- Context bloat: The agent repeatedly pulls the same documents into its context window, wasting tokens and increasing costs.

By turning these failure patterns into new evaluation coverage, you can continuously improve your agents without needing to scale your evaluation team.

## Building self-improving agents

With MLflow, Issue Detection is part of a continuous evaluation lifecycle: trace → Issue Detection → verify & fix → monitor in production.

![image1.png](/images/posts/83dc224b7baf.png)

### 1. Trace: Capture agent behavior at Lakehouse scale

MLflow tracing captures every step of agent execution, including inputs, outputs, LLM calls, tool calls, latency and token usage, alongside user and expert feedback. MLflow automatically supports more than 20 frameworks, including OpenAI Agent SDK, LangChain (including LangGraph and Deep Agents) and Anthropic Claude Agent SDK, and the OpenTelemetry standard.

On Databricks, traces land directly in Unity Catalog Delta tables through Zerobus Ingest, a serverless ingestion service that scales automatically with traffic. Traces become queryable within seconds, and because they live in your own cloud storage, you can retain long-term production history and analyze it using SQL, Spark and custom dashboards too. Storing and analyzing billions of traces is a solved problem on the Lakehouse.

As your agents scale, so does the body of evidence to understand their behavior, discover failure patterns and evaluate improvements.

### 2. Detect: Find issues across quality, performance, and cost

Schedule Issue Detection to analyze new production traces on a recurring basis, so issue discovery keeps pace with how your agents evolve. It clusters related failures, merges duplicates and ranks issues by severity, making it easy to review and prioritize problems without needing to manually inspect individual traces.

![image3.gif](/images/posts/e0c2c15149ae.gif)

Each issue includes a description, root cause, category and supporting evidence linked directly to the affected traces. Quickly understand why an issue was flagged, where execution went wrong and whether to act on it.

Issue Detection looks across eight failure categories: correctness, latency, execution, adherence, relevance, safety, cost and user experience. You can extend coverage with custom categories and define detection priorities in natural language. When marking a finding as “Not an issue,” Issue Detection incorporates that feedback into future runs to learn continuously.

### 3. Verify and fix: Validate fixes against evalsets

A trace shows where an agent went wrong, but understanding why often requires looking at the code to determine if it's an ambiguous prompt, bug in a tool call or failure in orchestration logic that sent an agent down the wrong path.

By connecting your GitHub repository, Issue Detection can use both production traces and your agent's code to identify the source of the problem and propose a fix as a pull request. The supporting evidence travels with the proposed change, so you can review the fix in the context of the failure it addresses.

![image4.gif](/images/posts/7251a1deaf0b.gif)

Before deploying, verify the fix by adding the traces to an evaluation dataset, scoring the updated agent and comparing results across versions. Deploys go through your existing code review and CI processes, keeping your team in control of what ships.

### 4. Monitor: Run scorers on live traffic to catch regressions

Every issue you fix is an opportunity to expand what you monitor in production. Enable monitoring on an issue, and MLflow generates ascorerto detect a specific issue, applies it to recent traces to establish a baseline and evaluates a sample of new production traces. Scoring runs asynchronously, without adding latency to agent execution. The same scorers can also be used in offline evaluations, being applied to evaluation gates in CI pipelines and preventing new agent versions from reintroducing previously resolved issues.

![image5.gif](/images/posts/8242d0c651c4.gif)

As you fix more issues, your monitoring coverage grows, helping you improve the reliability of your agents. Meanwhile, scheduled Issue Detection continues to uncover new failure modes.

## Build agents that get better with use

Issue Detection helps both product and engineering teams build self-improving agents by:

- Continuously uncovering new issues: Surface hidden failures as your agents evolve
- Adapting issue discovery to your use case: Learn from human feedback to hone in on issues that matter to your team
- Strengthening agent reliability over time: Constantly expand evaluation coverage with each newly discovered failure

Product and engineering teams can collaborate in the MLflow UI to review issues, prioritize improvements and track agent quality over time. Issue Detection is also accessible through MLflow APIs, so developers can work directly from their favorite AI coding tools and product teams can build custom dashboards and workflows.

Get started for free with Issue Detection on MLflow byenabling the betatoday.

What is Issue Detection?

It's an MLflow capability that keeps analyzing your agent's production traces. It groups related failures, finds root causes, suggests fixes and watches for regressions. It checks inputs, outputs, spans, tool calls, timing, errors, assessments and metadata, then groups the evidence into issues you can investigate and fix.

Does Issue Detection work for non-agent traces?

Yes, it can analyze traces from LLM applications that do not use agent orchestration, such as retrieval and generation or document extraction workflows. Detection examines the recorded inputs, outputs, execution steps and timing.

How do I define custom detection criteria?

Open Issue detection settings using the gear icon on your experiment’s Issues tab, then describe your requirements under detection priorities. For example, specify “Treat authentication failures as high severity” or “Ignore cosmetic formatting issues.” You can also enable or disable built-in focus areas and add custom categories.Configuration details.

How do I sample traces for analysis?

[翻译失败，原文如下]

Issue detection automatically samples recent traces, and you can further control which traces are eligible using filters. Open the issue detection settings and specify metadata or tag filters, for example, that your environment equals production, to focus the analysis.

Do I still need manual evaluation and human review?

Yes. Issue Detection automates finding problems at scale, but it doesn't replace human judgment. Some quality problems can only be judged with context the traces do not contain. For example, whether a refund was appropriate may depend on company policy and on the customer's circumstances.

Announcements

---

> 本文由AI自动翻译，原文链接：[Building self-improving agents with Issue Detection powered by MLflow](https://www.databricks.com/blog/building-self-improving-agents-issue-detection-powered-mlflow)
> 
> 翻译时间：2026-12-15 21:05
