---
title: 'Delete the Paper, Beat the Authors: Introducing FrontierCS 2'
title_original: 'Delete the Paper, Beat the Authors: Introducing FrontierCS 2'
date: '2026-12-02'
source: Berkeley AI Research (BAIR)
source_url: http://bair.berkeley.edu/blog/2026/12/02/fcs2/
author: ''
summary: '[翻译失败，原文如下]


  We took 48 published CS papers, deleted each one''s key contribution from its own
  repository, and asked frontier agents to write it back b...'
categories:
- 未分类
tags: []
draft: false
translated_at: '2026-12-02T23:41:12.576392'
---

[翻译失败，原文如下]

We took 48 published CS papers, deleted each one's key contribution from its own repository, and asked frontier agents to write it back better than the authors did. The best agent pulls it off on 28 of them. The top three are within a point of each other.

Paper·Leaderboard·Code·Runs on Hugging Face·
Blog correspondence:lihanc@berkeley.edu

FrontierCS 2: 48 tasks in 13 domains, each built from a published paper.

![FrontierCS 2: 48 tasks in 13 domains, each built from a published paper](/images/posts/6a93c74ebe32.png)

TL;DRFrontierCS 2 is a benchmark of 48 open-ended R&D tasks across 13 CS domains, from ML systems and HPC to databases, cryptography and robotics. Each task is a real paperâs repository with the contribution removed. The agent gets five hours, a judge that scores every patch on development workloads, and one shot at the hidden suite. It passes only if its final patch beats the authorsâ code on every metric and every held-out workload. Across 20 models, Claude Opus 5.5 leads with 28 of 48 tasks passed (58%), with Gemini 4 Carbon and Gemini 4 Argon at 26 and Claude Sonnet 5.5 at 24.

## The question we actually care about

Think about what a second-year PhD student does most weeks. They pick up a published system, inherit its codebase, swap out one component, rerun the paperâs workloads, and check whether they beat the original numbers. A huge share of computer science R&D looks exactly like this. So the question we wanted to answer is not âcan an agent solve a puzzle?â but âcan an agent do that week of work?â

Existing benchmarks donât quite get there. Open-ended contest benchmarks, including our own FrontierCS 1, hand the agent a problem statement and grade one program after the run ends. Benchmarks that do drop the agent into a real environment tend to grade against unit tests or a leaderboard, stay inside machine learning, or compare against a rubric or a re-implementation instead of the authorsâ actual code. FrontierCS 2 closes that gap: the bar is the code the paperâs authors released, measured on the paperâs own workloads, inside the paperâs own repository.

## Building tasks by subtraction

Every task starts from a published paper and the code its authors released. We find the code that implements the paperâs contribution, delete it, and leave everything it depends on untouched. The deleted code becomes the human reference: a private oracle that already runs in this repository on these workloads. No re-implementation, no rubric, no guessing what the authors meant.

A concrete example:SVG-EAR, an ECCV 2026 sparse-attention method for video diffusion. From the Sparse VideoGen repo we remove the error-aware attention class and three routines (cluster averaging, choosing which cluster pairs to compute exactly, and estimating the rest). The agent gets the repo with those functions still declared and called, and may only edit the files that held them. To pass, its latency must be at most 0.96Ã the referenceâs, with PSNR within 0.25 dB, SSIM within 0.01 and LPIPS within 0.005, on every held-out clip.

Pass thresholds come from the referenceâs own measurements. The judge scores every submission on a development suite, but the final submission is graded on a final suite that adds held-out instances (different seeds, queries or input graphs) the agent never sees.

The 48 public tasks, grouped by domain: from databases, MLSys and HPC to cryptography, security and robotics.

![The 48 public tasks, grouped by domain](/images/posts/521f211cfb34.png)

## The agent works like a researcher, not a test-taker

Inside a run, the agent holds the repository and the judge holds everything that decides the outcome: the evaluator, the hidden suite and the reference. They run in separate sandboxes connected only by a driver, and the agentâs sandbox has no network access beyond it, so it cannot simply download the original code. On GPU tasks the agent can spin up its own development GPUs, while scoring happens on separate verifier hardware.

- Five hours of wall-clock timeper run.
- Submit a patch whenever you like.Each one returns a development score plus a sanitized message counting how many dev workloads meet each thresholdânever the referenceâs score or the evaluatorâs raw output.
- Pick your own final answer.At the end the agent names one patch as final, and only that patch is graded on the hidden suite. We donât rescue it by picking its best dev submission: deciding what to ship is part of research.

The judge. The agent reaches only the driver; the evaluator, the held-out suite and the reference stay on the judge side.

![The judge: the agent reaches only the driver; the evaluator, held-out suite and reference stay on the judge side](/images/posts/9f7fcb071bfb.png)

## A higher score is not a pass

A run passes only when its final patch beats the human reference on every metric and every held-out workload. That is deliberately strict. We want results the paperâs authors would accept as better, not a speedup bought with a quality regression or a fit to a few workloads.

This matters more than we expected. Most runs whose combined final score beats the reference still miss a threshold somewhere. On KV Compaction, for example, Claude Opus 5.5 posts the top score and sits above the human reference, yet falls short of the referenceâs accuracy on 2 of 24 articles, so the run fails. A single averaged score would have called that a win.

## Results: 28 of 48 at the top, and a three-way tie on FCI

The leaderboard now covers 20 models, each paired with its own harness (Claude Code, Codex CLI and others) and run once on every task. The headline numbers:

- Claude Opus 5.5 in Claude Code passes 28 of 48 tasks (58%).Gemini 4 Carbon and Gemini 4 Argon follow at 26, Claude Sonnet 5.5 at 24, and GPT-6 Astra at 22. Below the top eight, no model passes more than 11.
- A third of the benchmark is out of reach.In the paperâs 12-agent evaluation, no run passed 16 of the 48 tasks.
- The harness is part of what we measure.We name agents by model, but the same model in a different harness is a different agent.

Tasks where each model beats the human reference on every metric and every hidden workload, out of 48.

![Number of tasks each model passes, out of 48](/images/posts/76f5062c94fb.png)

### FCI: putting agents and tasks on one scale

Pass rate treats an easy task like a hard one and saturates once a model passes everything. So we also fit the FrontierCS Capabilities Index (FCI), an item-response model forked from Epoch AIâs Epoch Capabilities Index. Instead of raw scores, it learns from two things in every run: which of the taskâs metrics it beat, and how far its final score landed from the referenceâs. The same fit gives each task a FrontierCS Difficulty Index (FDI): the FCI at which an agent passes it half the time.

On FCI, the top of the board is a dead heat: Claude Opus 5.5 at 51.3, Gemini 4 Carbon at 51.0 and Claude Sonnet 5.5 at 50.7, with GPT-6 Astra and Gemini 4 Argon close behind at 48.6 and 48.4. Kimi K2.7 anchors the scale, and ten points equal one logit, so a three-way gap of 0.6 points is far inside the bootstrap intervals. The more interesting finding is on the task side: the median task sits at roughly the strongest agentâs FCI. The benchmark spans a wider difficulty range than the agents do, so there is real headroom above todayâs best.

FrontierCS Capabilities Index (FCI) on the 48 public tasks.

![FrontierCS Capabilities Index by model](/images/posts/9b686bd29577.png)

### What a pass costs

[翻译失败，原文如下]

Pass rate alone hides a 400Ã spread in cost. The top cluster (Claude Opus 5.5, both Gemini 4 models, Claude Sonnet 5.5 and GPT-6 Astra) all spend roughly$17â40per run, with Gemini 4 Carbon the most expensive of the group for two fewer passes than Opus. The value pick is GPT-6.1: Terra and Sol pass about 40% of tasks for around$3a run, roughly a sixth of the frontierâs cost. At the far left, DeepSeek V4.1 Flash costs about a dime per run and still passes about one task in eight.

Pass rate against mean cost per run (US$, log scale). Costs are estimates; Gemini 4 Carbon is priced at Gemini 4 Argon's rates.

![Pass rate against mean cost per run, log scale](/images/posts/137a54b26dc3.png)

### The leader depends on your budget

In the paperâs cost analysis, capping spending per run changes the ranking. A run still going when the budget runs out counts as having no final submission. At the smallest budgets, DeepSeek V4.1 Flash leads (with the caveat that its costs are lower bounds and depend on token pricing); at the largest, Claude Opus 5.5 does.

## What the agents actually invented

Pass rates tell you how often. Reading the patches tells you what. Three runs stood out, each with its own deep-dive post.

Two checksums shrink private lookups by 27%.In QuarterPIR, a private information retrieval scheme, the reference server returns a parity value for every database group, though the client needs only one. Muse Wonder 1.0 replaced them with two checksums, the same construction RAID-6 uses to rebuild two failed disks. Because the client already knows the only two groups where its values can differ, two checksums suffice. Bytes per lookup fell from 1,760 to 1,280, with privacy unchanged.Read the deep dive â

QuarterPIR: bytes per lookup at 67 million entries. Hollow points fail the task.

![QuarterPIR bytes per lookup at 67 million entries](/images/posts/3de817b3de90.png)

Two faster clocks for a hardware priority queue.BBQ is an FPGA priority queue for packet scheduling. Gemini 4 Argon kept the memory layout but resolved the read-after-write check while the read was still in flight. Claude Opus 5.5 moved every counter into registers and updated a whole tree level per cycleâup to 1.84Ã the referenceâs operations per second, versus 1.56Ã for Argon at the same memory. The catch: Opusâs circuit is among the largest, and the final score doesnât charge for size.Read the deep dive â

BBQ: operations per second as a multiple of the human reference, by tree size. Green: Gemini 4 Argon. Orange: Claude Opus 5.5.

![BBQ operations per second as a multiple of the human reference, by tree size](/images/posts/68f8cde28f3b.png)

The baseline no model could beat.On SVG-EAR, nobody passed. GPT-6 Astra came closest by measuring attention error rather than predicting it, picking the smallest per-head budget under an error bound, and fixing a centroid-estimate bias the paper leaves in. It was faster on every clip and closer to full attention on averageâand still failed image quality on two clips, clearing 43 of 48 checks. Speed was never the bottleneck on this task; quality bands were.Read the deep dive â

SVG-EAR: mean PSNR against mean time per clip on the twelve hidden clips. No run passes.

![SVG-EAR mean PSNR against mean time per clip on the twelve hidden clips](/images/posts/c10a92732a28.png)

GPT-6 Astra's 48 checks on SVG-EAR: 43 passed, with misses on two Wan 2.1 clips.

![GPT-6 Astra's 48 checks on SVG-EAR: 43 passed](/images/posts/19e2d43f2795.png)

## What our metrics still miss

The case studies are also a confession. The pass/fail bit canât tell a 27% byte reduction from a marginal one; on QuarterPIR, GPT-6.1 Sol actually scores slightly higher than Muse Wonder with a much smaller saving. The final score on BBQ rewards speed and ignores circuit area. On SVG-EAR, a run that is better on average fails on two clips. We think benchmarks of this kind need to report side costs like these next to the pass, and that FCI with honest intervals is a better summary than any single averaged number.

## Run it, submit to it, help us extend it

- Run it yourself.All 48 tasks, evaluators and the judge are public atgithub.com/FrontierCS/FrontierCS-2. It installs into your own AWS account; GPU tasks also use Modal, and any OpenAI-compatible model endpoint works.
- Know the cost.A full 48-task evaluation of Claude Opus 5.5 runs about$1,000in API fees,$300in GPU time and$100in CPU.
- Get on the leaderboard.Email per-task scores to bothqmang@berkeley.eduandwenhao.chai@princeton.edu.
- Inspect every run.Full trajectories are onHugging Faceand the Kaggle benchmark page.
- A private set is coming.Beyond the public 48, we hold more than 100 private tasks, to be announced later, so the benchmark stays ahead of contamination.

## Acknowledgments

Special thanks to Modal, our lead sponsor, for the compute behind FrontierCS 2, and to Kaggle, the Laude Instituteâs Slingshot program, Scale AI, Handshake and Snorkel AI for their support. Thanks to Epoch AI for the ECI and its released code, and to the authors of all 48 source papers whose open code made these tasks possible.

## Citation

```
@misc{mang2026frontiercs2benchmarkcomputer,
      title={FrontierCS 2: A Benchmark for Computer Science R\&D},
      author={Qiuyang Mang and Wenhao Chai and Runyuan He and Dongruixuan Li and Zihan Zheng and Yujun He and Xuanyi Zhou and Hao Wang and Siddhant Ray and Bo Peng and Ruyi Ji and Shuo Yang and Haocheng Xi and Boru Chen and Xinyang David Han and Melissa Pan and Mayank Mishra and Boxi Yu and Sijia Liu and Kerem Akillioglu and Yi Pan and Zirui Wang and Mert Cemri and Diogo Antunes and Yichuan Wang and Aiwei Ivy Zhang and Zhenyang Chen and Qizheng Zhang and Kaiyuan Liu and Wenyuan Huang and Sherry Ruan and Shu Liu and Dacheng Li and Zerui Cheng and Zeyu Shen and Shang Zhou and Hanfei Chen and Yuzhong Zhang and Bohan Lyu and Qu Ao and Han Zheng and Chonghe Jiang and Jingzhuo Hu and Xiaokun Chen and Kunjun Li and Zhiqing Zhong and Haoye Tian and Tong Zhao and Yunzhong He and Hanchen Li and Ofir Press and Jiantao Jiao and Kunle Olukotun and Karthik R. Narasimhan and Jingbo Shang and Koushik Sen and Matei Zaharia and Alex Dimakis and Ion Stoica and Joseph E. Gonzalez and Alvin Cheung},
      year={2026},
      eprint={2610.29932},
      archivePrefix={arXiv},
      primaryClass={cs.LG},
      url={https://arxiv.org/abs/2610.29932},
}

```

---

> 本文由AI自动翻译，原文链接：[Delete the Paper, Beat the Authors: Introducing FrontierCS 2](http://bair.berkeley.edu/blog/2026/12/02/fcs2/)
> 
> 翻译时间：2026-12-02 23:41
