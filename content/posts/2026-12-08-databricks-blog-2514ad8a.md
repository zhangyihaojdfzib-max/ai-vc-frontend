---
title: 'SQL: The Supply Chain Scanner Gets a Sequel'
title_original: 'SQL: The Supply Chain Scanner Gets a Sequel'
date: '2026-12-08'
source: Databricks Blog
source_url: https://www.databricks.com/blog/sql-supply-chain-scanner-gets-sequel
author: ''
summary: '[翻译失败，原文如下]


  ## Introduction


  Last time I wrote about building an npm malware scanner on AWS: a fetcher, a few
  queues, some Lambdas, an ECS fleet runn...'
categories:
- 未分类
tags: []
draft: false
translated_at: '2026-12-09T14:32:21.207054'
---

[翻译失败，原文如下]

## Introduction

Last time I wrote about building an npm malware scanner on AWS: a fetcher, a few queues, some Lambdas, an ECS fleet running static analysis, and an LLM at the end deciding what a human should look at. It scanned about 20,000 packages a day and funneled them down to roughly 20 candidates. It worked. We called it malware-zoo, because that is what it was: a collection of cages, each one holding a single specimen, each specimen looked at once and then filed.

This post is about what happened when we moved that work onto a lakehouse and the scanner stopped being a pipeline. The new project is called Malware Aquarium. The joke is that a zoo keeps animals separately and an aquarium is one connected body of water. The engineering version of the joke is that a pipeline makes one decision per package and forgets, while a corpus lets you ask any question about everything you have ever collected, in SQL, today.

Four things changed, and they are the four sections of this post:

1. The linear pipeline became a multidimensional map of the crawler ecosystem.
2. Retroactive hunting across the entire corpus became a query instead of a project.
3. Identity correlation across GitHub and npm turned out to be the same problem a SIEM solves when it maps a user across Okta, AWS, and email.
4. All of that made it possible to put research itself on a schedule: a factory of agent roles that read the corpus and leave their work in a ledger.

## Why would you do this, again?

The original post gave three reasons to build instead of buy: understanding the problem space, controlling what counts as malicious, and no black boxes. All three still hold. But the zoo had a structural limit that only showed up once it had been running for a while.

Every stage filtered. The fetcher saw 20,000 packages, the enricher kept the 500 with install scripts, static analysis kept 200, the LLM kept 20. That funnel is exactly what you want for cost. It is exactly what you do not want for research. When a new campaign lands and you learn a new tell, the 19,500 packages the enricher dropped on day one are gone. You never stored the tarballs, you never stored the file inventory, and you certainly did not store the ones with no install script, which is where the campaign was hiding.

A pipeline answers "is this package bad?" once, at ingest time, with the rules you had that day. A corpus answers "which packages, ever, match this hypothesis?" with the rules you have now. The second question is the one researchers actually ask, and the zoo could not answer it.

The other limit was shape. Queue-connected stages are a line. Real supply-chain evidence is not a line. It is npm publish events, GitHub pushes, commit authorship, branch names, download counts, takedown holders, YARA matches, and LLM verdicts, all describing the same handful of operators from different angles. You cannot join across a line. You can join across tables.

## From a line to a heatmap

The AWS design was EventBridge, Fetcher Lambda, SQS, Enricher Lambda, SQS, ECS workers running GuardDog and YARA, SQS, Analyzer Lambda calling LLMs on Bedrock, S3. Each arrow was a queue and each box filtered the next.

The Aquarium keeps exactly one piece of that: capture. A small AWS service we call the firehose follows the npm changes feed, fetches every packument, downloads every tarball, and writes immutable manifests and content-addressed artifacts to S3. It never filters. Detection signals cannot delay or prevent collection, which is a deliberate inversion of the zoo, where the enricher decided what static analysis was allowed to see.

Everything after capture lives in Delta tables in Unity Catalog, organized by data domain rather than by processing stage:

The crawlers that used to be queue consumers are now jobs that read a readiness predicate and write their own column. The translation from the old design to the new one is mechanical, and writing it down was the moment the design clicked:

Backfill, reprioritization, and audit stop being features you build. They are queries you run.

The "heatmap" framing comes from what this does to coverage. In the zoo, coverage was a single number per stage: how many packages made it through. In the Aquarium, coverage is a matrix. One axis is the package version. The other is every producer that could have observed it: metadata snapshot, metadata diff, exploder, YARA ruleset version, deobfuscator, binary playbook, LLM, human. Each cell is either observed, pending, or not applicable, and each cell is a row in a table. The ingestion-health dashboard is literally that matrix rendered over time, and the factory's maintenance probes are SQL assertions over it.

The one thing that still gets rationed is the LLM, because it is still the only genuinely expensive component. In the zoo, a hand-tuned filter decided what reached it. In the Aquarium, each producer writes a calibrated log-likelihood-ratio contribution to an append-only table, partitioned by producer so writers never collide, and the threat score is aGROUP BYsum that the LLM gate reads. Weights are estimated from the labeled corpus, not typed in. Common signals like "new package" and "low downloads" fire on over a third of everything and end up with a likelihood ratio near one, which is to say they stop outvoting the rare signals that matter.

![image2.png](/images/posts/ab93d0c266c3.png)

## Retroactive hunting across the entire corpus

This is the unlock. Everything else in the post is in service of it.

In the zoo, learning a new campaign tell meant writing a rule and waiting for the next matching package to arrive. In the Aquarium, it means writing a query and running it against every package, push, and commit we have ever stored. We formalized the loop and called it GRID: Generalize an incident, Retrohunt history, Investigate matches, Detect new ones.

The research object is a versioned SQL hunt, not a score. Each hunt has a stable identity, a hypothesis written in words, and a sequence of SQL revisions that are never edited in place. A hit means "this evidence matches this hypothesis," not "this account is malicious." There is no composite risk score and no severity ladder. We tried that first and the named incident cohorts did not beat the control's background alert rate. Changing a normalization rule changed which historical campaigns were visible, which told us the interesting variable was the query, not the weights.

Two recent retrohunts show the shape of the work.

GhostAction.GitGuardian published a reporton a GitHub Actions credential-harvesting campaign on October 7. Five days later we ran three revisions against the commit enrichment cache, pinned to a single Delta version so the comparison was honest. Revision one matched the report's exact commit subjects and found 236 commits in the window. Revision two generalized to "security or audit near workflow" and found 18,421. Revision three kept the new subject family revision two had exposed and dropped the cleanup noise, landing at 11,072. On October 8 alone, revision three found 8,310 repositories carrying an "Add security audit workflow" commit, each its own commit object rather than one commit copied across forks. Revision one found zero that day. The campaign had changed its subject line and the seed signature was already stale.

The point is not the count. The point is that the comparison between revisions ran on the same source version, the same date range, and the same UTC session, so the delta is attributable to the SQL and nothing else. The rendered SQL, result exports, and source anchors are archived alongside the hunt. A view is not a historical record because it changes when the source changes. A pinned retrohunt is.

![image3.png](/images/posts/dfaa6bba937f.png)

[翻译失败，原文如下]

The repo-spray gap.In early November we fixed a bug in the hourly push scorer: the daily per-actor rollup had been counting per batch-day rather than per-event day since the incremental path went live in August. Fixing it forward was an afternoon. The question that matters for a detection team is what the old logic missed. In the zoo that question was unanswerable. Here it was a read-only replay of the detector's own predicate against the stored pushes, compared to the gold table on the same keys. The recompute matched the fixed production logic exactly for the two post-fix weeks, which validated the method, and then showed the scorer had missed 83 percent of repo-spray actor-days and 84 percent of coordination windows for the eleven weeks before. Two of those weeks had nothing stored at all, which is a pipeline question we would never have found without the replay.

We did not backfill those alerts. The missed population was dominated by CI robots without the[bot]suffix, mirror accounts, and the same large collaborative repositories triage already treats as noise. Writing 106,000 weeks-old alerts into an append-only ledger would have drowned the people reading it. Instead the replay became the baseline revision of a hunt, and the next revision dropped actors whose repositories all belong to one owner. That decision was only possible because we could see the entire missing population at once and judge it, rather than discover it one alert at a time.

The npm side has the same property. When npm takes a package down with a security holder, the corpus already has its files. A daily query lists every held package that no narrow YARA rule or metadata signal ever flagged. Each of those is a specimen the Aquarium would not have surfaced on its own, and each is a rule waiting to be written. The zoo discarded exactly these: no install script, no static hit, never reached the LLM, gone.

## Identity: the GitHub analog to SIEM identity mapping

If you have run a SIEM, you know the identity problem. The same human shows up as an Okta user, an AWS principal, a Google Workspace email, a hostname, and a Slack handle. Detection logic that cannot map those identifiers to one entity either misses the lateral movement or alerts five times on it.Lakewatch, the Databricks security lakehouse, calls the fix actor profiles: correlate the identifiers of the same identity across systems so alerts match across key types.

Supply-chain data has the identical problem with different nouns, and the Aquarium solves it the same way.

An npm publisher is an email. A GitHub push is an actor login. A commit has a freely spoofable author name and email, and separately a linked GitHub account that GitHub resolved from that email, which is not spoofable. A malicious package declares a repository URL, which is usually the project it is impersonating rather than the attacker's. None of these keys match each other by string equality, and the ones that do often point at the victim.

So we built the mappings as tables, with the same discipline a SIEM applies:

Canonicalize before joining.An npm operator who registersa.y.al,ayal, andayal+walletat Gmail has one inbox. We collapse those to one canonical operator key, but only at Gmail domains where dots are insignificant, because stripping dots at a corporate domain would fuse unrelated people. That single helper is the join key for operator clustering, the email match path, and the flagged-operator-in-repo fusion join, so every consumer agrees on who is who.

Profile the hard-to-forge key.The per-account identity profile aggregates commit enrichment to the grain of the linked GitHub account, across every repo. One account committing under many distinct git names and emails is real evidence of impersonation tradecraft, because the account is resolved by GitHub and the author string is typed by the attacker. This is the pivot that ties the push-event world to the commit world, and the table you join against when a flagged repo needs to become a list of the humans behind it.

Label what the match means, not just that it matched.The watchlist join cross-references scanner ground truth against GitHub activity through three paths: same declared repo, publisher email in commit authorship, npm username equal to GitHub login. Each hit carries a role.fork_of_upstreammeans the match is inherited history.victim_maintainermeans an established maintainer of the declared repo published a malicious version, which is a compromised account, and their GitHub activity is the victim's ordinary work.impersonated_upstreammeans someone other than the publisher owns the declared repo. Onlypublisher_actorcan point at attacker infrastructure. Without the role, the join produces a list of popular open-source projects and the analyst spends the day clearing false positives against MetaMask.

Measure every scoring term against the whole population before keeping it.Three identity signals that sounded good were removed after being measured against the full enrichment cache. "Any unsigned commit" fired on 47 percent of repos, because unsigned is GitHub's default. "More than two distinct identities" fired on 20 percent, because that is collaboration. "One git email worn by several accounts" fired on exactly zero, because GitHub resolves an email to at most one account and the condition is structurally unreachable from this source. All three are still emitted as triage evidence. None contribute to a score. You can only do that audit when the whole population is a table.

The SIEM lesson transfers directly. Identity mapping is not a detector. It is the substrate that makes every detector's output mean something, and it has to be built once, canonically, and reused by every consumer.

![image1.png](/images/posts/d7b09306a7d3.png)

## The research factory

Once the corpus is queryable, the identity mappings are tables, and hunts are versioned SQL, the remaining bottleneck is a person sitting down to run the loop. So we started scheduling the loop.

The factory is a set of agent roles that run inside the Databricks workspace on Lakeflow Jobs, read the Aquarium's tables, and leave their results in a ledger, in GitHub issues, and in dated evidence documents. It is built in three layers, in a specific order: mechanical, then gated, then judgment.

1. Mechanical.A plain job task computes facts with SQL and writes them to a table. The maintenance probes evaluate every health assertion in a JSON file against the dashboard datasets and write one row per probe per run. No model is involved.
2. Gated.A condition task decides whether judgment is needed. The model is called only when at least one probe fails. A quiet day costs nothing.
3. Judgment.A job posts an invocation to an agent app with a role name. The app loads the role's prompt from the production Git Folder, runs the agent with the factory's tools, and the job mirrors the result into the run ledger.

The fences matter more than the prompts. The jobs run as a dedicated service principal that can read both catalogs, write only to the factory schema, and touch nothing else. The agent's SQL tool is read-only with a syntactic guard. Its ledger tools are parameterized writes to the factory schema. It cannot reach GitHub or Slack directly; it queues rows in an outbox that a relay on the operator's host drains every fifteen minutes, deduplicating issue creation against the live tracker. It cannot close issues, open PRs, deploy, or fetch any host but the npm registry. Every rule the roles follow is the kind of rule a good junior analyst follows: every number comes from a query you ran this run, name the table and the window, distinguish a signal from a finding from a clean result, say "queued" never "posted," never execute package contents.

[翻译失败，原文如下]

Two roles are live. The maintenance checker runs daily and classifies failing probes as a known condition, a transient, or a real failure, filing one deduplicated issue per real failure. The takedown triager runs daily after the holder alert, pulls the held-and-unflagged packages from the query I described above, inspects each one's file inventory and metadata snapshot, and records a verdict: spam, dependency confusion, test package, real loader, or unknown. For a confident real loader it posts an authoring pack to the YARA queue: the version to diff, the files to read, what to anchor a rule on.

That last role closes the loop the zoo could never close. Package gets taken down. Corpus already has the bytes. Agent reads them through SQL, never executing anything. Verdict lands in a table. Rule gets written. Rule runs against every blob the corpus has ever stored, not just tomorrow's.

## Wrapping up

The zoo had a good scanner. It found real malware and it taught us the problem space, which was the whole point of building instead of buying. What it could not do was remember or continuously reason. Every package got one look, with that day's rules, and then the evidence was gone.

The Aquarium changes this by persisting everything in standard tables, transforming supply-chain security into a modern detection engineering discipline. The same threat hunting practices used in Lakewatch and SIEM systems over CloudTrail or Okta logs now apply directly to developer ecosystems. A new campaign report triggers a retrohunt query over historical commits. A detector bug becomes a read-only replay that quantifies missed activity across prior weeks. And instead of analysts burning out on manual review loops, the AI research factory continuously operates over this corpus on a schedule—triaging takedowns, authoring detection rules, and leaving clean execution logs for human review.

Loops were an anti-pattern in the first post because they meant brittle Python scripts endlessly polling APIs and hitting rate limits. The loop that actually breaks the anti-pattern is the autonomous AI research factory running on top of the Aquarium: telemetry streams sit still in the lakehouse, while structured AI agents continuously execute research, reasoning, and detection loops without manual overhead.

Cybersecurity,Security and TrustandSecurity Threat Research

---

> 本文由AI自动翻译，原文链接：[SQL: The Supply Chain Scanner Gets a Sequel](https://www.databricks.com/blog/sql-supply-chain-scanner-gets-sequel)
> 
> 翻译时间：2026-12-09 14:32
