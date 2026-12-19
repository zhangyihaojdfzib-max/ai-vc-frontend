---
title: Using Lakebase to make Lakebase more reliable
title_original: Using Lakebase to make Lakebase more reliable
date: '2026-12-18'
source: Databricks Blog
source_url: https://www.databricks.com/blog/using-lakebase-make-lakebase-more-reliable
author: ''
summary: '[翻译失败，原文如下]


  - We built an AI software factory that investigates Lakebase availability issues
  and proposes fixes. Every hour, it finds availability di...'
categories:
- 未分类
tags: []
draft: false
translated_at: '2026-12-19T07:18:50.790728'
---

[翻译失败，原文如下]

- We built an AI software factory that investigates Lakebase availability issues and proposes fixes. Every hour, it finds availability dips in production telemetry, and agents automatically investigate their root causes. A separate set of agents checks each cause, and when the evidence supports a fix, a worker opens a pull request.
- Lakebase Postgres is the factory's memory. Investigations, evidence, verdicts and test results live in ordinary Postgres tables. Each stage picks up where the last one stopped, and the work outlasts any single agent session. Transaction-scoped locks keep overlapping runs from claiming the same case.
- A Databricks App on the same database is where engineers review the work. They check the evidence and confirm or reject each cause, or send it back with feedback. Still, an engineer approves every pull request, and nothing deploys to production automatically (safe automatic rollout is next on our list).

Increasingly, code is written by factories of agents that run autonomously. When shipping speeds up, the rest of the software lifecycle has to keep pace, including reliability. If finding and fixing problems still depends on an engineer digging through logs, it becomes the bottleneck. We wanted the opposite: a system that does the investigating so engineers have less to investigate.

We felt that pressure on Lakebase. Big incidents already had a fast path: when error rates spike, engineers get paged and fix the problem right away. The harder part was everything below that alerting threshold, the smaller failures that never page anyone but still add up to our reliability problems.

Those were triaged automatically into a weekly report, and engineers then investigated them with the help of AI agents. But every investigation meant prompting an agent by hand, which took a lot of engineering time. Nothing one investigation learned carried over to the next, and there was no single view of which problems mattered most. Left to themselves, the agents also tended to grab the first error they found and write an explanation that sounded right but fell apart when we checked.

So we built a software factory to improve our reliability, which we call SLAyer. It finds availability dips on its own, investigates them with agents that check each other's work, and opens tested pull requests when the evidence supports a fix. We also designed it to get better as it goes: every dip that the factory investigates teaches it something for the next one. That makes it less of a pipeline and more of a flywheel.

![SLAyer, our reliability factory, runs on our own stack: Lakehouse for telemetry, Lakebase Postgres for the factory's state, and a Databricks App where engineers review the work](/images/posts/2ab64aef279c.gif)

## Before the factory: a weekly loop of dips, tickets, and fixes

Before we built the factory, we'd already defined per-endpoint connection availability indicators against our 99.99% target, put them on a dashboard, and wired dips into our weekly service health review. We'd triage a dip, file a ticket for the owning team, and check the same indicator after a fix went out. That loop surfaced failures we'd missed, including system failures we'd been counting as user errors and single-database outages hidden by regional averages. The report made it easier to find something worth fixing, but an engineer still had to figure out what happened.

![Before the factory: an engineer investigates every dip by hand, and each case starts from scratch](/images/posts/9003dec8bc34.png)

When we planned the factory, we mapped out six stages of reliability automation:

1. ad hoc alerts and customer complaints
2. tracked indicators with manual review
3. AI-triaged dips with people still doing the root-cause analysis
4. agents doing the analysis while service owners validate it
5. agents opening tested fixes while people approve the PRs
6. fully autonomous remediation with automatic rollout and rollback

Our weekly loop was stage 3. SLAyer works at stages 4 and 5 today, for Lakebase Postgres on both Databricks and Neon, each with its own data sources and runbooks.

## SLAyer: a reliability flywheel that gets better with every case

We built the factory to take on the investigation and, where the evidence supports it, put a tested change in front of the team. Each dip becomes a case: a record in Postgres that holds everything the factory and our engineers learn about it. That turned our weekly loop into a reliability flywheel: the same availability data picks the dips to investigate and tells us whether a fix worked.

![The reliability flywheel: the software factory investigates, engineers review and fix, and each case speeds up the next](/images/posts/64062e8687c4.png)

What keeps the flywheel speeding up is that every case teaches the factory something. A case can leave behind a better runbook for the next investigation. Recurring failures get their own shortcut: one bad node pool can cause 20 or more dips over a few days, and investigating each one from scratch rediscovers the same answer. So when three or more cases end up under the same root cause with no reviewer rejections, an agent we call the Librarian turns that cause into asignature: a few conditions checked by code, plus up to six evidence-backed checks. A new dip that passes every check goes straight to an engineer for review. A dip that fails any check gets a full investigation. And if an issue we marked fixed comes back, its case jumps to the front of the queue.

We also wanted the factory to find its own work. It runs on a schedule, decides which failures to investigate next and, where it can, proposes a fix for the underlying cause. When an engineer rejects a finding, a later run picks the case back up with their feedback.

We wanted the work to outlive the agents that did it, too. Long-running agents in a chat session, or in a cron script with local files, break in predictable ways: sessions die mid-run, agents lose track of state, retries duplicate work, and prompt rules get ignored under pressure. The query results, the ruled-out hypotheses and the test runs have to be there for the next run, the next reviewer and the next fix.

Finally, we wanted code, not agents, to own the rules. Agents get bounded reasoning steps, and the only way they can write to the factory's state is through a CLI that validates every write:

Code (the CLI) owns

Agents own

Reading settled telemetry and grouping it into dips

Working out what caused each dip

Budgets: rounds, cases in flight, query sizes, open PRs per team

Choosing which queries, logs and code to look at next

Running queries and storing every result as evidence

Writing hypotheses with a testable prediction

Checking that a dip's minutes add up, and setting each cause's confidence

Challenging hypotheses and writing plain-language summaries

Running tests, recording results and enforcing diff limits

Writing the fix, the regression test and the PR summary

Because all durable state lives in Postgres, and the CLI rebuilds its view from the database on every command, sessions and workers are disposable. If one crashes, the next hourly tick reclaims its work from the database and carries on without losing history.

## The stack: Lakehouse, Lakebase Postgres, Databricks Apps

Here's how we built it:

![Databricks Lakehouse holds the source telemetry. Lakebase Postgres holds the factory's state. Engineers review findings in a Databricks App and code changes in GitHub.](/images/posts/3876ef0a838e.png)

[翻译失败，原文如下]

Every hour, a scheduled orchestrator calls a Python CLI to read settled telemetry fromLakehouse, our data warehouse, and file each dip as a case inLakebase Postgres. ("Settled" means the rows have stopped arriving; more on that below.) The orchestrator hands cases to the investigation agents; the CLI records their queries, predictions and results. An agent can write up a cause, for example, but the CLI computes its confidence score from the recorded checks.

### Lakebase Postgres holds every case, claim and result

The warehouse tells us which endpoints lost connectivity, and Lakebase Postgres tells us who's working on each case and what they've found. It's all ordinary Postgres, and it does five jobs:

- Coordinating the workers.Hourly ticks, fix workers and reviewers all write to the same tables. Transaction-scoped locks keep overlapping runs from filing or claiming the same work, and row locks (SELECT ... FOR UPDATE) protect verdicts. If a run stalls past its lease, the next tick reclaims the case, and any late writes from the stalled run are refused.
- Keeping one source of truth.Evidence and why-chains go in JSONB columns, and SQL views compute KPIs and attribution. The CLI, the orchestrator and the review app all read the same views, so their numbers never drift apart.
- Handing work from one stage to the next, and keeping the record.A fix worker starts from the recorded evidence for one cause and writes its test results back to the same tables. An engineer can review that cause hours later, long after the agent session that investigated it has ended.
- Costing almost nothing when idle.Factory traffic is spiky: an hourly tick that often finds nothing new, a few reviewers a day, then bursts of evidence writes during an investigation.Lakebase scale to zerosuspends compute when it's idle, so each of our factories gets its own isolated Postgres project.
- Testing changes safely.Branching lets us fork production state to test a schema migration or replay a factory change without touching live investigations.

### A Databricks App for reviewing evidence and recording verdicts

Engineers review the factory's work in a small FastAPI app, deployed as aDatabricks Appon top of the same database. Running it this way gives us:

- Very little web boilerplate.Attaching Lakebase as a postgres resource injects the connection settings (PGHOST, PGUSER, PGDATABASE, PGPORT, LAKEBASE_ENDPOINT) and creates a dedicated Postgres role for the app's service principal. Sign-in and group membership come from the Databricks Apps proxy, so we didn't build login flows or our own access control.
- No database passwords.The app and the CLI both get short-lived OAuth tokens on demand instead of storing a static Postgres password.
- Review without extra access.Engineers inspect the evidence and record a verdict in the browser. They don't get Postgres roles of their own, so nobody can bypass the app's checks with psql.
- Least privilege, checked at startup.The app's exact table, column and sequence privileges live in a grants.sql file, with no DELETE grants anywhere. On startup, the app checks its role against that file and refuses to boot if it holds one privilege more or less than expected.
- Separate lifecycles.We can redeploy the app without touching the case history, and engineers can keep reviewing even when the factory isn't running.

## Inside the factory: from dip to pull request

To illustrate how things work, let’s follow what happens to a single dip, from the moment it shows up in the telemetry to the pull request that fixes it.

### 1. Turning telemetry into dips

First, the factory has to decide what counts as downtime. Counting failed connection attempts gives too much weight to one unlucky database, because a client that loses its connection might retry dozens of times. A regional success rate has the opposite problem: one database that's completely down barely moves the average.

So the factory counts bad endpoint-minutes. A bad endpoint-minute is a minute in which a database endpoint saw at least one system error and no successful connection. Each endpoint counts once per minute, however many times its clients retried. A cluster of bad endpoint-minutes in the same region is adip, and one dip can have several causes.

### 2. Testing each cause

The factory doesn't accept an explanation unless it comes with a check that could prove it wrong. Here's what that looks like:

Say a dip includes computes that were slow to start, and one of them is a large compute that sat waiting for a machine. One hypothesis: it asked for more capacity than the warm pool, the spare capacity kept ready for new computes, had available. If that's true, the slow starts should show requests bigger than the pool could supply, followed by a wait for a machine. Starts that succeeded in the same region and time window act as a control: if they asked for the same capacity and started normally, the hypothesis is wrong or incomplete. An incident that overlaps the dip is a good lead, but overlapping timestamps alone don't show which endpoints it affected.

Five agents work each case, each with one job:

- Theincident matcherfinds related incidents. It looks for overlapping incidents, PagerDuty alerts and cloud-provider health notices, and records any matches as evidence.
- Theinvestigatorproposes hypotheses. It starts from a runbook and runs every query through the CLI, which stores each result as evidence. Each hypothesis names the endpoint-minutes it explains, gives a chain of whys and makes a prediction: a new check, limited to a time window, that would fail if the hypothesis were wrong.
- Theskeptictries to break them. Each objection has to say what would settle it. A blocking objection sends the investigator back to revise, up to three times per round.
- Theverifierruns the predictions blind. It sees only the checks, not the reasoning behind them, and a check only counts if it ran after the hypothesis was recorded.
- Thejudgewrites up what survives. It starts with a fresh context and turns the remaining causes into something a person can read, filing each one under a shared root cause.

Then code takes over. It drops any hypothesis whose prediction failed and gives the rest a confidence score, based on the checks, any objections still open and whether the investigator looked for a counterexample. Code also checks that the minutes add up: together, the causes have to account for every bad endpoint-minute in the dip. If they explain 20 of 60 minutes, the other 40 still need an account, even if it's just "unexplained."

![How a cause gets tested: five agents propose and challenge causes, code decides what counts](/images/posts/f139a2be444a.png)

### 3. Engineer review

Service owners review causes in the Databricks App. Each cause shows a one-line summary, a plain-language chain of whys, the confidence level, and links to the exact dashboard panel and time window. Code builds those links from a verified catalog, so agents can't invent broken URLs. Reviewers don't see the agents' back-and-forth: reading a debate makes people judge the debate instead of the failure.

For each cause, a reviewer can do one of three things:

1. Confirm it with one click.
2. Reject it with a note on what to check differently. The factory investigates again, without reopening the causes the team already confirmed.
3. Reassign it with the "Wrong team?" button, if the cause is right but belongs to another team. The cause moves without a new investigation.

Every verdict feeds back into the factory. After each review, the Librarian updates the relevant runbook, so the next investigation starts from what this one learned.

### 4. Proposing a fix

[翻译失败，原文如下]

Not every cause gets a fix. A cause qualifies if it's explained, no reviewer has rejected it, and it caused more than 5 bad endpoint-minutes in the past week. The factory then hands it to a fix worker, which gets its own isolated environment with clean copies of our repositories. Up to three workers run at once, and no team has more than three open factory PRs at a time, so reviewers don't get flooded.

Every worker follows the same four rules:

1. Decline when a fix isn't the answer.First, the worker checks Jira for planned work that already covers the problem. If it finds some, it adds that week's downtime to the ticket instead of opening a duplicate PR. Declining with a reason (already fixed, already planned, external cause or needs design) counts as a normal outcome. Without that option, an agent told to fix a bug will invent a change for everything.
2. Prove the test.If the worker can reproduce the bug, it commits a failing test before writing the fix. Code runs the test, using only approved test runners, and records the result and the commit. The factory only reports a red-to-green result if the same test failed before the fix and passes after it, without being edited in between. If the worker couldn't reproduce the bug, the PR has to say so.
3. Stay within limits.A fix can change at most 15 files and 1,000 lines. It also can't touch the code that decides whether an error counts as a system error or a user error, unless the cause is specifically a misclassification. Otherwise, an agent could improve measured uptime just by changing what counts as downtime.
4. Pass a blind review.A separate agent reviews the cause, the change and the test results, without seeing the fixer's explanation. It blocks any patch that hides a symptom or weakens a test.

![How a fix gets proposed: a worker either declines with a reason or writes a tested fix, and an engineer approves every PR](/images/posts/3a23d23b43fd.png)

After a PR opens, later hourly runs watch it for review comments, CI failures and merge conflicts. They can send the worker back up to three times before flagging the PR for its owner. An engineer approves every merge. Rolling changes out automatically, watching the original failure signal and rolling back on a regression are future work.

## How we measure factory health

We track eight KPIs on the factory health page in our Databricks App:

- Coverage.What share of downtime can SLAyer tie to a cause or a known issue?
- Reviewer agreement.How often do engineers confirm SLAyer’s findings? For full investigations, we also break this down by confidence level.
- Lead time.What’s the median time from spotting a dip to proposing the first cause?
- Investigation time.What’s the median time spent investigating a dip, excluding waits between rounds and for human review?
- Cost per investigation.What’s the median agent cost in dollars per investigated dip? We estimate it from token counts and model list prices, and show full investigations and signature matches separately.
- Recurrence.What share of downtime comes from errors we’ve seen in earlier dips?
- Signature matches.Of the dips with findings, what share did SLAyer handle with a signature match instead of a full investigation?
- Fixes.Of all the pull requests SLAyer has opened, how many have merged?

These KPIs help us identify potential factory improvement opportunities.

## What went wrong and what we changed

Running SLAyer against production taught us a few things we didn't plan for:

### Token costs climb quickly if you don't design for them

Four changes brought costs under control:

- Reuse what the factory already knows.Signatures let recurring causes skip the full investigation, which cut investigation costs by about 35%.
- Keep the bookkeeping out of the model.Sensing, triage, budget checks, PR tracking and confidence scoring all run as plain Python in the CLI. An hourly run that finds nothing new uses almost no tokens.
- Match the model to the task.Investigation, judging and code fixes run on Opus. Routine writing, like our twice-weekly factory changelog, runs on Haiku.
- Have an agent audit the factory.An agent that regularly reviews the factory's own transcripts found waste we'd missed by eye. For example, signatures were turning away dips that full investigations then filed under the same root cause. Sixteen dips went through that loop before we automated signature updates.

### Coding agents are bad at UX

Coding agents built most of our first review app, and it showed. Pages were walls of text full of agent jargon, with six generic dashboard links on every cause that reviewers rarely clicked. We redesigned it around real user journeys:

- Two views for two kinds of users.Service owners get /review: one-line causes, plain-language explanations, scoped links under "Check it yourself" and one-click confirm or reject. The factory owner gets /factory, with hypotheses, objections, a funnel from dip to merged PR, confidence calibration and the runbook editor.
- Grouping by root cause.The first screen was organized by dip, but engineers wanted to know what their team needed to fix. Now a team sees all 20 dips caused by one mechanism on a single card, links one Jira ticket and confirms them together.
- A "Needs Input" queue instead of Slack DMs.Alerts for the factory owner live in the database. Each tick checks them against their source and clears them once they're resolved.

### Observability still sets the ceiling

Agents can only find what your telemetry records. When the investigator can't find evidence for a cause, it doesn't guess. It has to list every telemetry source it checked and name the signal that would have answered the question. Over time, those dead ends added up to a concrete list of observability gaps for us to close, such as more detailed error codes from our proxy and Kubernetes events we could query from the warehouse.

The same goes for the factory's next step. Going from agents that propose fixes to agents that ship them safely on their own (stage 6) depends on infrastructure outside the agents: feature flags we can flip at runtime, progressive rollouts that watch health signals, and isolated environments for reproducing bugs.

## What’s next for SLAyer

We’re designing a way to track each root cause from the first dip through rollout. Service owners could confirm the cause, prioritize the fix, and see which regions have it. If the failure recurs, SLAyer could automatically reopen the issue.

We’re making our factory multi-tenant so teams can bring their own service level indicators (SLIs) and reuse those parts of the factory without turning on code changes.

We’re also working toward stage 6, where agents can merge, deploy, and verify fixes on their own. For example, an agent could use a feature flag to roll out a fix to a few endpoints, check whether the error rate drops, and automatically roll it back if it worsens.

## Wrap up: our top tips to build your own software factory

Building SLAyer taught us a lot about getting real work out of agents. Here's what we'd tell a team starting today:

### Human attention is the scarce resource

If 20 investigations point to the same root cause, ask the service owner to review it once. Limit how many pull requests you send each team at a time. Every time the factory stops for a person, ask whether it really needs their judgment. If it does, say exactly what you need them to decide.

### Let code enforce the rules

Agents should only be able to write state through a CLI that validates every write. Code, not agents, should enforce budgets, state changes, test runs, size limits on changes and confidence scores. And make "no, and here's why" a valid answer.

### Tame the probabilistic nature of models

Ask a model to investigate the same failure twice and you can get two plausible answers. Have the investigator make a prediction, ask a skeptic to look for a counterexample and let the investigator revise its explanation.

[翻译失败，原文如下]

### Feed every verdict back into memory

Confirmed causes, rejections and reassignments should update the runbooks and signatures in your database. That's what makes a factory cheaper and more accurate over time.

### Use the factory to improve the factory

Where did the factory get stuck? Which failures did it spend time investigating all over again? Each day, we ask an agent to review SLAyer’s metrics, failed runs, blockers and past recommendations. It can suggest up to three changes. For each one, it has to show the evidence, explain what would improve and spell out the trade-off.

### Use the right stack

A factory needs two things: a transactional database that disposable workers can come and go from, and a thin app where people make decisions.Lakebase Postgresgives you the first, and withscale to zero, every factory can have its own database without paying for idle time.Databricks Appsgives you the second, with sign-in and database credentials handled for you.

To get started, follow thetutorial for connecting a Databricks App to Lakebase.

LakebaseandDatabricks Apps

---

> 本文由AI自动翻译，原文链接：[Using Lakebase to make Lakebase more reliable](https://www.databricks.com/blog/using-lakebase-make-lakebase-more-reliable)
> 
> 翻译时间：2026-12-19 07:18
