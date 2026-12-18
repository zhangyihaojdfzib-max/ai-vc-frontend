---
title: From Chat to Agents to Exploration
title_original: From Chat to Agents to Exploration
date: '2026-12-17'
source: Tomasz Tunguz
source_url: https://tomtunguz.com/from-chat-to-agents-to-exploration/
author: ''
summary: '[翻译失败，原文如下]


  In short :AI usage evolves through three stages : single-turn chat, parallelized
  agents, & exploratory swarms. The third stage pairs a co...'
categories:
- 未分类
tags: []
draft: false
translated_at: '2026-12-18T07:36:09.109845'
---

[翻译失败，原文如下]

In short :AI usage evolves through three stages : single-turn chat, parallelized agents, & exploratory swarms. The third stage pairs a coordinator with a shared task board so a swarm can add tasks as it learns, track dependencies, & escalate blockers to a human.

One of the most interesting things to come out of Anthropic’s paper1is that 26% of its research is conducted by agents running open-ended.

This adds a third part to the AI evolution story.

![Four robots in a left-to-right evolution lineup progressing from chat to parallel checklists to exploratory agents](/images/posts/4eb98bf6b2b5.jpg)

Question & answer is the way we all started using AI with ChatGPT. Then we learned how to develop agents : systems that could receive a list of 10 items & process them in parallel, whether Dots, Grokbot, or Muse. Though this diffusion is still early, it is incredibly powerful. The majority of those workflows, though, are ongoing, semi-repetitive workflows that over time will be handled by smaller & smaller models & through skill distillation.23

The third step in the evolution is exploration : an AI agent embarking on an adventure to identify new areas of opportunity. I decided to test this.4Here’s the experiment design :

In my understanding AI explorers need five things :

1. Missions : a clear objective & boundary so the swarm knows what problem to solve.
2. Evaluation criteria : explicit pass/fail rules so agents can judge candidate solutions.
3. Shared learnings : a persistent log of what worked & what failed.
4. Thompson sampling : balance exploring untried paths against exploiting known winners so the swarm does not lock onto the first decent answer.
5. Clear guardrails, especially for writes : explicit permissions so agents explore freely in read-only mode & never mutate live systems without approval.

I’ve kicked off five swarms. An agent monitors when my laptop is free, carves out 50% of the GPU time to explore, picks a mission & surfaces insights. I hope to report on some novel discoveries in the world of venture soon with this entirely new workflow for AI.

1. Anthropic Institute, “Evidence from scaling agents at Anthropic”, December 15, 2026↩︎
2. Anthropic, “Building effective AI agents”, December 19, 2024↩︎
3. Tomasz Tunguz, “Skill Distillation”↩︎
4. Anthropic, “How we built our multi-agent research system”, June 13, 2025↩︎

Anthropic, “Building effective AI agents”, December 19, 2024↩︎

Tomasz Tunguz, “Skill Distillation”↩︎

Anthropic, “How we built our multi-agent research system”, June 13, 2025↩︎

---

> 本文由AI自动翻译，原文链接：[From Chat to Agents to Exploration](https://tomtunguz.com/from-chat-to-agents-to-exploration/)
> 
> 翻译时间：2026-12-18 07:36
