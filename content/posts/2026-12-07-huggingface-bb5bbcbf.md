---
title: Harness Adapters for All, Now!
title_original: Harness Adapters for All, Now!
date: '2026-12-07'
source: Hugging Face Blog
source_url: https://huggingface.co/blog/harness-adapters-for-all
author: ''
summary: '[翻译失败，原文如下]


  # Harness Adapters for All, Now!


  The community is training harness adapters to make open-weight models work better
  in the tools people a...'
categories:
- 未分类
tags: []
draft: false
translated_at: '2026-12-08T13:01:02.617230'
---

[翻译失败，原文如下]

# Harness Adapters for All, Now!

The community is training harness adapters to make open-weight models work better in the tools people already use. We’ll show what we learned from training Inkling 2 Mini adapters for six harnesses, how we chose tasks and evaluated the results, and how to use the same recipe to train an adapter for your own model and harness.

Harness adapters are small sets of weights that you add to a language model to help it use a particular harness. They can improve performance in specific domains and help the model use the harness’s tools more efficiently. When an open-weight model has had little practice with your harness, it can spend more time figuring out how to use its tools by trial and error.

For example, on Terminal-Bench 2.1, theInkling 2 Mini Pi adaptersolved 70.8% of the 89 tasks in at least one of three attempts, compared with 56.2% for the base model. Both used Pi at high reasoning effort with a one-hour limit per attempt.

Thetraining recipesare available to try. Community members are already building their own, includingHermes Agent adaptersand3D coding models, and you can browse ~200 published runs under theharness-adaptertag on the Hub.

To see where to start, it helps to look at what the adapter learns during training.

## What the adapter learns

It’s common to try the same model in Pi and Codex CLI and get different results. Each harness gives the model different prompts, tools, and ways to work through the task. In ourharness adapter experiments, we kept the harness loop in place and trained a small set of extra weights, called aLoRA, while keeping the base weights frozen. At inference, you can load the adapter alongside the base model and use the harness it trained in. You can also merge the weights and serve a single model to simplify deployment.

During training, the harness runs a task in a sandbox and makes its normal model calls. A proxy records the tokens the model generates, and a verifier checks whether the result meets the task requirements, for example by running tests on a code change. TRL’sasynchronous GRPO trainerlearns from several attempts at the same task while the next attempts are already running. The reward gives successful attempts a higher score when they use fewer tool calls. In ourInkling-2-Mini recipeablations (temperature 1.0, learning rate 1e-5), capping the length penalty on correct rollouts at 65,536 tokens and replacing the fixed 0.1 reward bonus with a term that decreases as tool calls increase,0.1·clip(1 − n_calls/30, 0, 1), gave the best token efficiency without hurting downstream scores. Figure 1 traces one rollout through the four stages. The updated weights are then served for the next attempt.

Figure 1. The harness runs the work in a Hugging Face Job, the proxy records tokens, the verifier grades the result, and TRL’sAsyncGRPOTrainerupdates only the LoRA.

## Six harnesses for Inkling 2 Mini

To test whether this works across different setups, we trained six Inkling 2 Mini adapters at high reasoning effort. You can findPi,Hermes Agent, andCodex CLIin theInkling 2 Mini adapter collection, including GGUF files for running locally. We also trained adapters forOh My Pi,OpenCode, andDeepSeek Harness.

Each harness gives the model a different tool loop, so we evaluate every adapter inside the harness it trained in. In Pi, the adapter finishes tasks with fewer tokens and tool calls, so the difference shows up most clearly when a run hits a deadline. We found that the evaluation process was dependent on the time limit forPi result. In turn, the infra underneath the harness had a meaningful impact on performance. With a four-hour limit, the base model caught up to a similar pass rate, but the adapter still solved the same tasks using 38% fewer output tokens and 22% fewer tool calls. Figure 2 compares the final scores at the one-hour cutoff on Terminal-Bench 2.1. In a separate comparison within that hour, the adapter reached the base model’s one-hour score at the 25-minute cutoff.

Figure 2. Inkling 2 Mini versus the Pi adapter on Terminal-Bench 2.1 at high reasoning effort (89 tasks, three attempts per task, one-hour limit).

TheHermes Agent adaptershowed its clearest accuracy gain on SWE-bench Pro. Given two hours per attempt on the 50 SWE-bench Pro hard tasks in the comparison, the adapter solved 42 tasks in at least one of three tries, compared with 36 for the base model. On the 18 tasks both versions solved every time, the adapter used 37% fewer output tokens. We also evaluated on Terminal-Bench 2.1. The average pass rate across three attempts was 60.9% for both models, and the adapter used 40% fewer output tokens on tasks both versions solved every time.

That brings us to the most impactful part of the recipe. Which tasks should the model practice on?

## Finding tasks worth training on

We want tasks that give the model room to improve. GRPO compares attempts at the same task, so when every attempt gets the same reward, that group provides no relative learning signal. In ourtask validation and scoring pipeline, we saw how much that depends on the model. On terminal use tasks attempted by both Qwen3.8-27B and Flash-Next, we found that tasks split roughly into thirds for all pass, all mix, and all fail. So we decided to work on these tasks to make more of them a mixture for the model we were training.

We builtUltraTerminalby bringing existing coding environments and new tasks into one format. We converted tasks from SWE-smith and SWE-Gym, used Tasksmith (our soon to be released RL data tool 🤫) to turn merged pull requests into new problems, and later added tasks such as spreadsheet analysis and business workflows. The inventory now catalogs ~5k tasks in Harbor format. Each bundle describes the task, the environment it runs in, and how to grade the result. Before training, we can score task difficulty for the target model and prioritize tasks more likely to produce groups with mixed rewards.

### UltraTerminal Hard: How do we qualify the difficulty of RL tasks?

Once the basic task pipeline was in place, we wanted to see whether it could teach models to perform longer tasks, like those found in Terminal-Bench 4.1 for domains like systems, science, and media. The Hard split extends UltraTerminal across all seven Terminal-Bench 4.1 domains, including systems, scientific, and media work.

We used GLM-5.3 and Qwen3.8-27B as reference models to check how well the Hard split covers different difficulty levels. We ran four attempts per task on each model, since the same task may give a useful mix of successes and failures for one model and be too easy or too hard for another. Figure 3 breaks down the GLM-5.3 pass-rate distribution across those 1,060 scored tasks.

To prevent leakage, we group related tasks before splitting the data into train and test so a task family stays on one side of the training and evaluation boundary.

Figure 3. GLM-5.3 pass-rate distribution across ~1k dual-qualified UltraTerminal Hard tasks (K = 4).

In Figure 3, 17.1% of scored tasks failed on every GLM-5.3 attempt, and 36.5% passed every time. Neither group produces group-relative variance on its own. The learning signal sits in the three middle bars, where 46.4% of the scored pool is mixed, with an overall GLM-5.3 mean pass rate of 61.1%. Those mixed tasks are good training candidates for GLM-5.3. When training a different model, repeat the scoring with that base model in the target harness and use its results to choose tasks.

[翻译失败，原文如下]

Combining GLM-5.3 with Qwen3.8-27B (47.7% mean pass rate, 38.6% mixed) widens the usable set. Across both models, 66.2% of scored tasks are RL-informative. Another 20.3% passed every attempt on both models and route to difficulty evolution, while 13.5% went unsolved and are quarantined. To see where that mixed signal comes from, Figure 4 splits the scored tasks by source pool, ordered from hardest to easiest. We can use this to filter our dataset, potentially based on the lineage of these task groups.

Figure 4. UltraTerminal Hard qualification bands and GLM-5.3 mean pass rates by source pool, ordered from hardest to easiest.

Source pools vary sharply in difficulty. The two hardest pools in Figure 4,mimo_codeandmimo_cyber, supply 65% of GLM-5.3’s mixed tasks. Middle-tier pools such astermgradeandtmax_13kadd systems and command-line variety, whilefrontier_synthandmimo_terminalskew toward all-pass. Across the ~2.3k UltraTerminal Hard tasks, qualification so far covers 47.6% of tasks. Ideally, we would now increase the pools with less learning signal by improving the solvable tasks, or collecting harder tasks.

Before scaling up, we ran a short 24-step Inkling 2 Mini canary in Pi comparing ~70 Hard tasks against ~1.3k tasks from the original mix. Training on the Hard sample peaked at step 16 on the held-out dev panel, before overfitting back to baseline by step 24 (Figure 5). That derisked the multi-GPU pipeline and confirmed that tasks could be learned. Ideally, we would scale up this de-risking across all task pools.

Figure 5. Inkling 2 Mini canary results in Pi on the ~75-task held-out dev panel, comparing ~70 Hard tasks against ~1.3k original-mix tasks over 24 steps.

On Terminal-Bench 4.1’s 52-task CPU subset, we collected 246 graded trials across three repeats. Coverage was too sparse for a reliable estimate of lift. The development result gives us a reason to compare more checkpoints on a larger mix of qualified tasks.

## What to watch out for during GRPO?

Based on our experience from the previous Qwen3.8 iterations and Inkling-2-Mini, in addition to classic metrics (reward, tool calls on solved tasks, etc.) that we advise you to constantly look at during training, the following signals are indicative of a run to be likely successful:

### Healthy harness execution

Make sure that the amount of dropped tasks during training is not that high and errors not infra-related. We had to come up with many fixes on OpenEnv to address harness-specific issues during training. All fixes for the harnesses we support (Pi, OMP, Hermes, DeepSeek Harness, OpenCode, Codex) at the moment are merged into the main branch of OpenEnv.

Watch for harness-specific failure patterns that look like model errors on the surface: suddenturn_mismatchdrops on long tasks, runaway compaction loops, or rollouts ending at a suspiciously exact token count. In our Codex runs, context compaction sent a tool-less request that the capture proxy labeled auxiliary while Codex logged it as an agent step, causing training to reject about 12% of rollouts on long tasks untilOpenEnv reconciled auxiliary steps. In DeepSeek Harness, a default 65k compaction headroom sized for a 1M context window collapsed the compaction threshold to 32k on a 131k window; agents compacted 452 times across 19 Terminal-Bench trials (spending 72% of attempt time compacting), and 41 of 86 attempts timed out compared with 1 to 14 on other harnesses until wezeroed the extra headroom. Pi showed two different traps: models outside its catalog inherited a hidden 16,384-token per-call cap that cut 17 of 89 Terminal-Bench rollouts mid-reasoning (all 17 failed) before wewrotemaxTokensintomodels.json, and any task whose prompt started with"- "crashed Pi in one second as an unknown CLI flag until"--"was placed before the prompt.

### Sufficient groups per step

This metric indicates how many different RL tasks the trained step has been trained on. If the amount of groups per step is low, the gradient updates will be ‘noisy’, which will hurt the training stability and expose the model to potentially not generalise well on the target reward and task distribution that we want. Usually, higher groups per step is better, and this can be fixed by increasing the token budget of your training setup, and the gradient accumulation steps. Figure 6 compares groups per step across three Qwen3.8-27B harnesses at gradient accumulation (GA) 8 versus 16.

Figure 6. Groups per optimizer step (5-step rolling mean) for Qwen3.8-27B across Pi, OpenCode, and Hermes at gradient accumulation 8 versus 16.

From the experience above, we can see that carefully tuning the gradient accumulation steps leads to the number of groups per step increasing smoothly under a fixed optimization step budget (note that does not mean that the model will converge faster under a fixed time budget, but rather helps training stability and possibly generalization).

Look for optimizer steps dipping to 1 to 3 groups, which is a clear sign that long rollouts are filling each batch with too few distinct tasks. In Figure 6, GA 8 left Hermes and OpenCode hovering near 3 groups per step (means of 3.2 and 3.1, frequently dropping to 1 or 2) and Pi at 4.9. Doubling gradient accumulation to GA 16 lifted the average 2.5 to 3.5x across all three harnesses: 12.2 groups per step in Pi, 10.7 in OpenCode, and 8.7 in Hermes (climbing past 11 after step 120 as trajectories shortened). We saw the same pattern in UltraCyber, where early runs seeing 1 to 3 tasks per step produced noisy updates until raising gradient accumulation to 16 with a 65k token budget brought each step up to roughly 7 to 8 distinct mixed groups.

As a matter of comparison,MiMo-V2.6-Flash reportsthat it has been trained on 30 steps with a batch size of 1568:

![MiMo-V2.6-Pro and MiMo-V2.6-Flash RL training dashboard showing 30 steps with a train batch size of 1,568 × 16 sequences and benchmark curves on DeepSWE v1.1 and In-house Coding Bench.](/images/posts/85182eff174f.png)

### Limited truncation rate

Many rollouts can hit the output token limit if the token-budget is too low. This usually happens more often when the harness has a big system prompt and stores the previous reasoning turns. The fix is to increase the token-budget in order to be able to fit longer rollouts. Figure 7 shows the effect of doubling the token budget in our Inkling-2-Mini DeepSeek Harness run.

Figure 7. Share of truncated rollouts (5-step rolling mean) for Inkling-2-Mini in DeepSeek Harness under a 32k-token versus 65k-token budget.

In the example above, increasing the token budget for our initial DeepSeek Harness (DSH) run diminished the truncated rollouts rate by more than 2x, leading to smoother training and better convergence. For your setup, make sure that you are monitoring this metric carefully.

Look for a truncation rate stuck above 20% alongside flat reward on longer coding tasks, or rollouts ending early with"step budget exhausted"after only 15 to 25 tool calls. In Figure 7, the 32k-token DeepSeek Harness run averaged 27.5% truncated rollouts (peaking near 31% smoothed), while doubling the budget to 65k tokens cut the average more than in half to 13.2%. An earlier Inkling-2-Mini Pi run hit the same bottleneck when a 32,768-token context cap stopped 38% of coding rollouts after 16 to 23 tool calls (Pi assumed a 128k window and never compacted); 86% of those cut rollouts scored zero, keeping coding reward flat at 0.32 to 0.38. On UltraTerminal Hard, raising the token limit from 8k to 24k on 49 previously truncated all-fail tasks unlocked 53% of them into solvable or mixed-signal tasks.

### Sufficient groups with learning signal

[翻译失败，原文如下]

In GRPO, a group where all rollouts succeed or fail will have 0 advantage and will not contribute to the gradient. To fix that, you need to make sure the RL tasks you have built are neither too easy nor too hard for the target model. Figure 8 tracks the share of zero-advantage groups across unfiltered and difficulty-filtered task mixes for Inkling-2-Mini in Pi.

Figure 8. Share of GRPO groups with zero advantage (5-step rolling mean) for Inkling-2-Mini in Pi across unfiltered coding, unfiltered hard, and difficulty-filtered task mixes.

Figure 8 shows a small ablation that we performed on our side with Inkling-2-Mini under Pi: the share of GRPO groups with no learning signal during training, i.e. groups where all 8 rollouts of a task either succeed or fail, so the advantage is zero and the group adds nothing to the gradient. With our first, unfiltered task mixes, about half of every step was wasted.

A coding-only mix stayed at 50–60% zero-advantage groups throughout training, and a mix of hard tasks at about 45%. We then filtered the data, dropping tasks that the model always or never solved in earlier runs. With the filtered set, only 20–30% of groups had no signal, so each step learned from roughly twice as many useful groups for the same compute. The filtered run also started from a higher training reward (0.60 vs 0.34–0.40) and kept improving.

When zero-advantage groups climb past 40 to 50%, check whether they are mostly all-pass or all-fail because the two need opposite fixes. In an Inkling-2-Mini training audit across 26.8k rollouts, OpenFGA had 80% all-correct groups (too easy, needing downsampling or harder tasks), while unfiltered coding had 49% all-zero groups (driven largely by context-cap cutoffs and broken test environments). Across the full Figure 8 runs, filtering cut the average zero-advantage rate from 53.4% on unfiltered coding and 45.5% on unfiltered hard tasks down to 23.2%. Also watch for all-pass groups late in training when a length or tool-call bonus is active: in UltraCyber v3, we gated reward shaping so 8/8 all-pass groups receive a flat 1.0 reward (std = 0, skipped by GRPO) rather than letting easy tasks drive premature stopping.

---

> 本文由AI自动翻译，原文链接：[Harness Adapters for All, Now!](https://huggingface.co/blog/harness-adapters-for-all)
> 
> 翻译时间：2026-12-08 13:01
