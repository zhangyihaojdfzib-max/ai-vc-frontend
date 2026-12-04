---
title: How to Build a Software Factory
title_original: How to Build a Software Factory
date: '2026-12-03'
source: Tomasz Tunguz
source_url: https://tomtunguz.com/dan-shiebler-office-hours-debrief/
author: ''
summary: '[翻译失败，原文如下]


  In short :Dan Shiebler, Co-Founder & CTO at Artemis Security, joined Theory Office
  Hours to explain how his team merged 72,000 pull reque...'
categories:
- 未分类
tags: []
draft: false
translated_at: '2026-12-04T03:02:19.189076'
---

[翻译失败，原文如下]

In short :Dan Shiebler, Co-Founder & CTO at Artemis Security, joined Theory Office Hours to explain how his team merged 72,000 pull requests in thirteen weeks with fewer than 25 engineers, ships feature requests in under 24 hours, & now spends its scarce judgment on specification rather than code.

Artemis merged 72,000 pull requests in thirteen weeks with fewer than 25 engineers. That is more than 220 per engineer per week, & the most productive of them run at 250 to 300.1A customer request arrives through a chat box inside the product & often ships to every customer the next day.

Dan Shiebler, Co-Founder & CTO at Artemis Security, joined Office Hours to explain how his team builds software at machine speed.2Here’s how he does it.

When building costs next to nothing, the scarce act is deciding what not to build.

“A lot of the problems that we face are not engineering throughput problems, but product specification and product precision problems.”

The factory has three parts:

- Test environments that mimic production.
- Telemetry that catches what the tests miss.
- A single monorepo with one pipeline at about six deploys a day.

A 500 error can trigger an agent to root cause it, write the patch, test it, & deploy it before a person reads the log. The bill arrives at the pipeline. The Artemis team bundles pull requests by test type to hold down CI costs, which is the sort of problem a team shipping tens of thousands of pull requests a month has to solve.

Then the job changes. Dan ran the architect role at Abnormal Security, & he thinks everyone now holds it.

“All engineers are going to become architects.”

Architecture is a judgment job, & judgment is what is left when typing is free. The engineer’s edge over the agent is context & the habit of questioning a dependency the agent introduced without asking.

The PRD is the instrument of refusal.

“In many ways, I would say it’s the most important document, because you can build anything, and the PRD will say, We’re not going to build this, we are going to build this.”

A customer asks for a big red button on the home screen. What does a PRD do when an agent can build it by lunch? It says no. Artemis fields 10 to 25 such requests a day & evaluates each with five agents across different model providers before a product manager sees it.

The technical design document, the TDD, coordinated teams so they would not duplicate work.

“Build something three times, as opposed to trying to really, really think hard and make sure you build it right the first time.”

Dan calls the reason hidden information. You learn what you did not know by mapping it or by building it, & building is now the faster route. You still have to understand what comes back. The teams that win the next two years will spend their scarce hours on specification & verification.

I’m grateful to Dan for sharing his insights at Office Hours!

1. Office Hours with Dan Shiebler, December 1, 2026, 24:58. The 72,000 figure, the fewer than 25 engineers, the 250 to 300 per week for the most productive engineers, the six deploys a day, & the 10 to 25 daily requests are Dan’s numbers from the recording.↩︎
2. Dan Shiebler, Co-Founder & CTO, Artemis Security.↩︎

Office Hours with Dan Shiebler, December 1, 2026, 24:58. The 72,000 figure, the fewer than 25 engineers, the 250 to 300 per week for the most productive engineers, the six deploys a day, & the 10 to 25 daily requests are Dan’s numbers from the recording.↩︎

Dan Shiebler, Co-Founder & CTO, Artemis Security.↩︎

---

> 本文由AI自动翻译，原文链接：[How to Build a Software Factory](https://tomtunguz.com/dan-shiebler-office-hours-debrief/)
> 
> 翻译时间：2026-12-04 03:02
