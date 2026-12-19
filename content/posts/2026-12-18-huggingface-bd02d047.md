---
title: 'The finest Qwen4 harness adapters: a single LoRA adapter for efficient agentic
  coding at every reasoning level'
title_original: 'The finest Qwen4 harness adapters: a single LoRA adapter for efficient
  agentic coding at every reasoning level'
date: '2026-12-18'
source: Hugging Face Blog
source_url: https://huggingface.co/blog/qwen4-harness-adapters
author: ''
summary: '[翻译失败，原文如下]


  # The finest Qwen4 harness adapters: a single LoRA adapter for efficient agentic
  coding at every reasoning level


  Think likehigh, spend l...'
categories:
- 未分类
tags: []
draft: false
translated_at: '2026-12-19T07:18:32.839118'
---

[翻译失败，原文如下]

# The finest Qwen4 harness adapters: a single LoRA adapter for efficient agentic coding at every reasoning level

Think likehigh, spend likelow. On SWE-bench Pro Hard, our Qwen4-35B-A3B harness adapter athighreasoning effort uses21% fewer output tokens per solved attemptthan the base model atlow. Athigh, both models achieve a solve rate of69.3%(avg@3, the mean solve rate over three attempts per task).

Figure 1 shows how accuracy and token use change as you switch betweenlow,highandxhigh. Themodel cardcompares the adapter with the base model. The chart uses a different set of tasks for token counts because it includes only those solved by every model shown.

Figure 1. Each line connects the three reasoning levels for one model. Switch benchmarks to compare the runs.

Get the adapteror run themerged GGUFlocally with llama.cpp.

## What is Qwen4-35B-A3B-pi-adapted?

Harness adaptersare small sets of weights trained with reinforcement learning (RL) inside an agent harness, the software that gives the model its prompts and tools. We uselow-rank adaptation (LoRA)to train those weights while keeping the base model frozen. An adapter can reduce the number of output tokens and tool calls per solved task. It can also improve scores on benchmarks like Terminal-Bench 2.1 and SWE-bench Pro.

Since releasing ourfirst harness adapters, we’ve added support for more harnesses, higher reasoning efforts and newer models you can run locally.

Our goal with Qwen4-35B-A3B-pi-adapted was to trainone adapter for all three reasoning levelsin thePi coding agent. We’re also sharing the training recipe. We used TRL’sAsyncGRPOTrainerto train on software engineering and terminal tasks from ourUltraTerminal dataset.

The community has built adapters for other harnesses and models, too. You can browse them on the Hub with theharness-adaptertag.

## GRPO training at a single reasoning level

Our previous recipes usedGroup Relative Policy Optimization (GRPO)at a single reasoning level. We trained the first Pi adapter for Qwen3.8-27B with thinking disabled. Later runs used the default reasoning level in the chat template, and theQwen4 preview adapterstrained atxhigh.

WithQwen4-35B-A3B, we found that gains at one reasoning level didn’t reliably transfer to the others. One possible explanation lies in the chat template. It changes a sentence in the system prompt to tell the model how much effort to use. An adapter trained at a single effort sees only one version of that instruction.

We saw better transfer across harnesses at the same reasoning level in our early Qwen3.8-27B experiments. Community members reported similar results. Figure 2 illustrates the difference.

Figure 2. An adapter trained athighsees a different instruction atlowandxhigh.

---

> 本文由AI自动翻译，原文链接：[The finest Qwen4 harness adapters: a single LoRA adapter for efficient agentic coding at every reasoning level](https://huggingface.co/blog/qwen4-harness-adapters)
> 
> 翻译时间：2026-12-19 07:18
