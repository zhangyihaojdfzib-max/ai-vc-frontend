---
title: How to Build Your Own Local Agent
title_original: How to Build Your Own Local Agent
date: '2026-12-04'
source: Tomasz Tunguz
source_url: https://tomtunguz.com/ninety-days-of-failed-experiments/
author: ''
summary: '[翻译失败，原文如下]


  In short :Running an AI agent locally on a Mac for privacy & cost required building
  a five-layer harness around Ollama : pre-flight, QMD ...'
categories:
- 未分类
tags: []
draft: false
translated_at: '2026-12-30T08:55:19.650237'
---

[翻译失败，原文如下]

In short :Running an AI agent locally on a Mac for privacy & cost required building a five-layer harness around Ollama : pre-flight, QMD memory, skills, deterministic APIs, & validation. Between October 1 & December 4, that harness moved 71% of calls local & cut calls per task from 2.88 to 1.26, guarded by daily evals & a watchdog.

I have been running an AI agent locally on my Mac across email, calendar, CRM, & code. For both privacy & cost, I want to drive as much processing locally as possible.

It is not as straightforward as popping in a new model. Local models run 24/7 behind Ollama on a 128 GB Mac, & a single config flag lets us swap every agent from Qwen3.8-Flash-Next to Qwen4-35B. So that means I need to build a harness : a control system for a local model. The harness has five layers.

- Pre-flight : every query goes through a pre-flight system, a knowledge base that looks at my goal for a task & decides what information should be injected into the agent’s memory. This manages the context window well.
- Memory : the system needs long-term memory. I use QMD1to feed important context to the system. Overnight, an agent distills memories & draft edits to keep things fresh.
- Skills : another agent watches the way I work each day & optimizes skills, the step-by-step playbooks for drafting email, manipulating a calendar, & generating ideas for blog posts.
- APIs : smaller models sometimes make mistakes creating little programs on their own. An agent finds consistent patterns that can be rewritten as deterministic code so the system works well each time.
- Validation : the output of the model is checked with a decision model to identify false positives, especially on writes, alongside hard-coded gates that block bad emails, conflicting calendar invites, & broken blog publishes.

![Schematic of the five-layer local harness showing privacy-locked routing, pre-flight, QMD memory, skills, APIs, validation, plus daily evals & watchdog](/images/posts/c65055a5e713.jpg)

Some routing is a hard privacy boundary rather than a guess : email & tasks stay locked to the local model so inbox data never leaves the Mac, while heavy research & coding can escalate.

Once Qwen3.8-Flash-Next arrived on October 25 & local routing rules went live on November 20, local share jumped from 0% to 71%. Single-call completion reached 82.3% as local notes fed context upfront & tasks stopped bouncing across cloud retries.2

![Calls per task fell from 2.88 to 1.26 across five two-week windows with 95% confidence intervals tightening sixfold](/images/posts/19d5ecf0d0bd.jpg)

Calls per task fell from 2.88 in early October to 1.26 by early December. That tracks call count rather than a controlled cloud-plus-notes A/B test, so evaluation guards quality as volume moves local.

Local stacks are not free : an 82.9% classifier misses one in six emails, & the harness adds plumbing. Daily evals, 23 logged production misses, & our watchdog, tracking 875 friction events & 3 policy revisions, catch drift & feed weekly improvements.

A better local model opens the door ; the harness & watchdog around it are what move 71% of the work onto my Mac.

Next in this series : empowering your local agent with hybrid memory, & why 480 blinded tests proved you need both vector search & SQL.

1. QMD on GitHub :https://github.com/tobi/qmd↩︎
2. Charts label each AI call as an execution span in r2.db across 1,055 tasks. Single-call completion rose from 43.0% in Oct 1 to Nov 11 to 82.3% in Nov 26 to Dec 4 ; non-overlapping 95% confidence intervals tightened sixfold from ±0.55 to ±0.09, & task-level median fell from 2.0 to 1.0.↩︎

QMD on GitHub :https://github.com/tobi/qmd↩︎

Charts label each AI call as an execution span in r2.db across 1,055 tasks. Single-call completion rose from 43.0% in Oct 1 to Nov 11 to 82.3% in Nov 26 to Dec 4 ; non-overlapping 95% confidence intervals tightened sixfold from ±0.55 to ±0.09, & task-level median fell from 2.0 to 1.0.↩︎

Explore the topic :Read the AI product strategy pillar guide with 2022–2026 benchmarks and examples.

---

> 本文由AI自动翻译，原文链接：[How to Build Your Own Local Agent](https://tomtunguz.com/ninety-days-of-failed-experiments/)
> 
> 翻译时间：2026-12-30 08:55
