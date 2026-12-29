---
title: A Billion Tokens in a Backpack
title_original: A Billion Tokens in a Backpack
date: '2026-12-27'
source: Tomasz Tunguz
source_url: https://tomtunguz.com/tokenmaxxing-local-first/
author: ''
summary: '[翻译失败，原文如下]


  In short :After hitting 250m cloud tokens in a day on April 1 & ~2b tokens/day in
  September, on Dec 26 my local agents processed 1.2b tok...'
categories:
- 未分类
tags: []
draft: false
translated_at: '2026-12-29T09:00:23.269299'
---

[翻译失败，原文如下]

In short :After hitting 250m cloud tokens in a day on April 1 & ~2b tokens/day in September, on Dec 26 my local agents processed 1.2b tokens (more than 4.7x my entire tokenmaxxing day in April). Over the last 7 days, 73% of all my tokens have run locally. Turns per day fell 72%, tokens per turn fell 69%, & cloud tokens fell 83%.

Tokenmaxxing is expensive. I discovered this on April 1 when I hit 250m cloud tokens in a day,1& then again in September when I hit 2.2b tokens in one day, 3.9x up from my previous max.2

Since then I have pushed as much work locally as possible. On Dec 26, my local agents processed 1.2b tokens, more than 4.7x my entire tokenmaxxing day in April. Over the last 7 days, 73% of all my tokens have run locally.34

My goal is 80% GPU utilization, which means my laptop should work without fail for about 18 hours each day. Then I am really getting my money’s worth.

The secret : trim long chats, boil processes into skills,5keep tool calls tight,6harden the local setup,7& run smarter models.

![Compactions and skill distillation drive most of the gains (seven drivers, full model R2 = 0.71): compactions 40.6%, SKILL.md reads 34.4%, session duration 22.6%, tool failures 21.9%, unique tools 12.9%, tool retries 12.2%, subagent 0.2%](/images/posts/c612ebb7ddcc.jpg)

The efficiency gains are also real : turns per day (the number of steps to achieve a goal) fell 72%, tokens per turn fell 69%, & cloud tokens fell 83% even as merged PRs climbed to 457 over the last week.8

Over the last 7 days, local agents opened 506 pull requests across 10 active repositories & merged 457 of them, averaging 72 a day & peaking at 122 on Dec 26. A 90.3% merge rate at that pace turns a single desk into a real shipping engine, clearing meaningful code changes while cloud spend keeps falling.

![Daily pull requests: 448 across 6 complete days from Dec 22 to Dec 27, 2026: average 75 PRs/day, peak 122 on Dec 26](/images/posts/258ba405f41d.jpg)

Compactions & skill distillation drive most of the gain.9

A quick math check keeps that honest : an M5 Mac running flat out can work through roughly 8b tokens a day once you count cached prompt reads, not just new words written.

The setup is simple : a frontier cloud model plans the work, & local models run it. At night, bounded missions fix what broke, trim code, & scout new research while I sleep.

One of the key contributors has been the strength of recent releases in local models approaching frontier quality.10

![Local models over time: from Qwen3.8 to Qwen4, Oct 4 to Dec 22, 2026 (7.85b total). Qwen3.8-Flash-Next (4.75b), Qwen4-35B-A3B (2.57b), NemoChonk-Nano-95B (421m), Qwen3.6-35B-A3B (83.4m), and Inkling-2-Mini (25.4m)](/images/posts/5ea83a311aa0.jpg)

Many firms now cap engineer compute.11Moving work onto laptops trades cloud API bills for owned hardware, & adds control.

Maxxing used to need a data center ; now it fits in a messenger bag.

1. Tokenmaxxing(April 1, 2026) : burning 250m cloud tokens in a single day through parallel agent workflows.↩︎
2. Deduped September peaks : 2.14b on Sep 8; 2.06b on Sep 11.↩︎
3. Localmaxxing: shifting AI inference from the cloud onto local hardware.↩︎
4. Snapshot through Dec 26 + partial Dec 27. On Dec 26, the three-laptop fleet processed 1,179.69m local tokens across 30,595 requests (vs. 136.38m cloud tokens, 89.6% local share).↩︎
5. Teaching Local Models to Call Tools Like Claude: distilling large-model tool-calling behavior into a local 20b model using DSPy & GEPA prompt optimization.↩︎
6. Tighter tool-calling determinism : stricter schemas, explicit parameter checks, & smaller tool sets so local models hit the right call on the first try instead of burning retries.↩︎
7. Local system hardening : automatic health checks, fail-closed timeouts, bounded context caps, & clean queue recovery so overnight runs finish without human babysitting.↩︎
8. Turns per day fell 72.3% (8,929 to 2,472/day, deduped) & tokens per turn fell 68.8% (203.6k to 63.4k). Cloud token volume (monthly daily average, no invoice dollar series in logs) fell from 1,134.5m/day in Sep (34.03b across 30d) to 273.9m/day in Oct (-75.9%), 212.5m/day in Nov (-81.3%), & 192.7m/day in Dec 1 to 23 (-83.0%). One runaway cloud health-check session (766.8m cloud tokens across Dec 18 to 22; 565.6m in Dec 20 to 22) is excluded deterministically across all historical datasets & charts above.↩︎
9. OLS model across 3,678 sessions (Aug 21 to Dec 22, 2026) : compactions 40.6% (+12.9% unique), loading saved instruction playbooks (SKILL.mdreads) 34.4% (+8.5% unique), session duration 22.6% (+0.8% unique), tool failures 21.9% (+4.1% unique), unique tools 12.9% (+0.0% unique), tool retries 12.2% (+7.0% unique), & subagent session 0.2% (+0.0% unique).↩︎
10. On agentic & coding benchmarks : Qwen3.8-Flash-Next, Qwen4-35B-A3B, & NemoChonk-Nano-95B reach Opus 4.8-like levels.↩︎
11. For example, Apple is capping daily budgets, Meta is rolling out token allowances, & Accenture is enforcing limits.↩︎

Tokenmaxxing(April 1, 2026) : burning 250m cloud tokens in a single day through parallel agent workflows.↩︎

Deduped September peaks : 2.14b on Sep 8; 2.06b on Sep 11.↩︎

Localmaxxing: shifting AI inference from the cloud onto local hardware.↩︎

Snapshot through Dec 26 + partial Dec 27. On Dec 26, the three-laptop fleet processed 1,179.69m local tokens across 30,595 requests (vs. 136.38m cloud tokens, 89.6% local share).↩︎

Teaching Local Models to Call Tools Like Claude: distilling large-model tool-calling behavior into a local 20b model using DSPy & GEPA prompt optimization.↩︎

Tighter tool-calling determinism : stricter schemas, explicit parameter checks, & smaller tool sets so local models hit the right call on the first try instead of burning retries.↩︎

Local system hardening : automatic health checks, fail-closed timeouts, bounded context caps, & clean queue recovery so overnight runs finish without human babysitting.↩︎

Turns per day fell 72.3% (8,929 to 2,472/day, deduped) & tokens per turn fell 68.8% (203.6k to 63.4k). Cloud token volume (monthly daily average, no invoice dollar series in logs) fell from 1,134.5m/day in Sep (34.03b across 30d) to 273.9m/day in Oct (-75.9%), 212.5m/day in Nov (-81.3%), & 192.7m/day in Dec 1 to 23 (-83.0%). One runaway cloud health-check session (766.8m cloud tokens across Dec 18 to 22; 565.6m in Dec 20 to 22) is excluded deterministically across all historical datasets & charts above.↩︎

OLS model across 3,678 sessions (Aug 21 to Dec 22, 2026) : compactions 40.6% (+12.9% unique), loading saved instruction playbooks (SKILL.mdreads) 34.4% (+8.5% unique), session duration 22.6% (+0.8% unique), tool failures 21.9% (+4.1% unique), unique tools 12.9% (+0.0% unique), tool retries 12.2% (+7.0% unique), & subagent session 0.2% (+0.0% unique).↩︎

On agentic & coding benchmarks : Qwen3.8-Flash-Next, Qwen4-35B-A3B, & NemoChonk-Nano-95B reach Opus 4.8-like levels.↩︎

For example, Apple is capping daily budgets, Meta is rolling out token allowances, & Accenture is enforcing limits.↩︎

Explore the topic :Read the AI product strategy pillar guide with 2022–2026 benchmarks and examples.

---

> 本文由AI自动翻译，原文链接：[A Billion Tokens in a Backpack](https://tomtunguz.com/tokenmaxxing-local-first/)
> 
> 翻译时间：2026-12-29 09:00
