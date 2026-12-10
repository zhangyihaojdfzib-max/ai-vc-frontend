---
title: 'Open-sourcing the new security-audit skill: Built from the bugs we found and
  the ones we missed'
title_original: 'Open-sourcing the new security-audit skill: Built from the bugs we
  found and the ones we missed'
date: '2026-12-09'
source: Cloudflare Blog
source_url: https://blog.cloudflare.com/new-security-audit-skill/
author: ''
summary: '[翻译失败，原文如下]


  Every security team is racingÂ to find and fix vulnerabilities before AI-assisted
  attackers do. In June, before most teams had a playbook...'
categories:
- 未分类
tags: []
draft: false
translated_at: '2026-12-10T16:13:45.743907'
---

[翻译失败，原文如下]

Every security team is racingÂ to find and fix vulnerabilities before AI-assisted attackers do. In June, before most teams had a playbook for this, we open-sourcedsecurity-audit-skillÂ alongside our post onbuilding a vulnerability research harness. It has since become the most-starred security skill on GitHub, with over 80,000 stars, so we thought it was time to repay the love and share a new and improved version.

Today weâre releasing that new version open source, built from everything weâve learned about finding bugs in source code. It doesnât need access to a special cyber model: we built it to run on whatever modern frontier model you already use. It finds bugs that other open source tools miss, and tries to really come to grips with your codebase. A full audit of a typical service costs about $15 to $100 in model spend, so itâs feasible to do it even on large codebases.

In our earlier blog posts, we talked about why a skill doesnât really cut it, so why are we releasing a skill? Well, itâs not really a skill anymore. Itâs kind of a harness pretending to be a skill. Itâs much more efficient than the first version, and weâve been running it at scale on our internal services to find and fix bugs before they become problems.

âThe only caller passes trusted input.â âItâs behind the firewall.â âIt needs admin first.â

Every team has a list of bugs that are real but not worth fixing yet, and every one of them comes with a reason like these. Theyâre reasonable calls. Weâve made plenty of them ourselves.

## The excuses are expiring

Each of those reasons depends on something else staying true: a caller, a firewall rule, a config default, a dependency, adjacent code. That used to change slowly. It doesnât anymore.

Agents are writing a lot of code now, and fast. An agent adding a feature reads the function in front of it. It doesnât read the ticket that says the function was only safe because of who called it. Every new caller, config change, and dependency bump is another chance for one of those reasons to stop being true, and nobody goes back to re-read the backlog when it happens.

At the same time, models are getting good at finding and exploiting bugs. They read code faster than any of us, they donât get bored, and nobody has told them which techniques are meant to be hard. We see AI-driven exploitation in our own bug bounty reports, and we know weâre not the only ones.

So what you want to fix is the invariant, not just the bug. Work out the rule the code is quietly relying on, like ârequest data never reaches the class loaderâ or âlog messages are never treated as instructionsâ, and make the code enforce it, instead of blocking the one path you know about. Some of the biggest bugs of the last few years were exactly this. Spring4Shell was a 2010 fix that blocked one path and got walked around when Java added another. Log4Shell was a lookup feature that sat there as expected behaviour for eight years until someone put attacker input through it.

Enforcing the rule properly is usually a few lines where the data gets used. Thatâs often cheaper than the meeting about whether the bug is exploitable.

## Every âlow severityâ is some attackerâs step two

I lead our Red Team, and recently Iâve been leading our agentic bug hunting efforts, but on the Red Team we always try to keep in mind that we donât really care about the severity label on a bug. If it gets us a step closer to the objective, weâll use it. Attackers think the same way. Nobody checks the CVSS score or written criticality before using a bug. A report that says ârequires prior accessâ really just means itâs step two.

Chaining used to take patience. Youâd find a weak signal in one system, go and read another, try something, fail, and try again. Models now do a lot of that tedious work, and theyâre good at it. Open source models, frontier models, and even ones from over a year ago can do this at scale, and fast. The genie is very much out of the bottle on this one, and for defenders, the only option is to be ready.

That changes what a backlog is. A long list of known low-severity bugs is really just attackÂ surface waiting for someone to join it up. You canât get every weakness out of a codebase. You canât remove every possible primitive and still have code that works. Users need to log in, make requests, and use the applications that you want them to use, all of which in the wrong circumstances could be used maliciously. But if you get rid of most of them, you make an attackerâs job so much harder. Remember, a low dismissed as expected behaviour that enables a breach is really a high.

## What we built

The first version of the skill leaned on the model to run the whole audit: cover every attack class, check its own findings, and keep track of what it hadnât looked at. Some runs did all of that and some didnât, and from the outside you couldnât really tell which kind youâd got. Models also make up evidence. Weâve had a model claim that it âsuccessfully executedâ an exploit when nothing had run, and a second model read that and agreed. Prompts ask, but they canât enforce.

So we moved the harness into the skill. You still ask for it the same way, âsecurity audit this codebaseâ, but most of what happens next is code. It reads the repo and tells you up front how many agents itâll run and roughly how long itâll take. It splits the code into small units and gives each one a read-only reviewer that only sees the bug classes that match its code. Each reviewer makes two passes: one following the code thatâs there, and one looking for the checks that should be there and arenât. Some bugs only show up between units, like a check in one file that another file skips, so a cross-unit pass later follows the leads that no single reviewer could settle.

A separate checker goes back to the source for every finding, including the ones the later passes find. It isnât a vote. It has to establish who controls the input, what happens if the input is controlled in a certain way, and what other prerequisites have to be true. If it canât settle it, it says âunclearâ instead of guessing. The skill tries to sort whatâs left into findings an attacker can use now and primitives that need another bug first. Itâs AI, not magic, and as a result, on your codebases it may not always draw that line in the right place. One of the ways we mitigate this is by attempting to chain primitives. When the skill finds two weaknesses that join up, it reports the chain as one finding, rated by what the chain reaches, and points at the link thatâs simplest to break.

You can give it a threat model file so it knows what you care about, and thereâs a mode that reviews one change at a time in CI, with guidance on how to set it up. We run it on every merge request across our internal repositories, so most problems get caught before theyâre merged rather than in the next full audit.

![](/images/posts/319bd0905142.jpg)

## Where its knowledge comes from

We built the skillâs sense of what bugs look like from three places.

The first was our own history. We went through thousands of our own vulnerability and incident records and mapped every kind of bug to the skill. Weirdly, it already knew about most of them. The problem was getting the right knowledge in front of the reviewer that was looking at the relevant code, and a lot of the work since has been about that.

The second was everyone elseâs history. We built an attack catalogue from two years of public disclosures, CVEs, and HackerOne reports, sorted them into nearly 500 classes, and used them to find the gaps in the skill and fill them.

[翻译失败，原文如下]

The third is a benchmark that ships in the repo: 451 cases from 90 public security advisories across 90 open source projects. It tells us when a change helps and, just as usefully, when it doesnât. We had a file of âlensesâ we were fairly attached to: a list of about ten common ways a change adds a bug, such as a check that gets removed or narrowed, a new path to an old operation, or two parts of the code reading the same input differently. Every diff reviewer got the list. On the benchmark it made no measurable difference, so itâs gone.

## How well it works

We tested it on bugs people had already found the hard way. We took 10 real bugs from 10 of our own repos, found by bug bounty hunters, pen testers, and our own security teams and since fixed. We checked out the code from before each fix and ran the skill blind. It had never been tuned on any of them. One run found seven, found the critical part of an eighth, and missed two. Both misses were in third-party library code it didnât read. That run cost $190 across all 10 repos, about $19 a repo (this depends on how large your repos are). Itâs also pretty consistent. When we ran it twice on the same code, the two runs agreed on nearly 90% of the known bugs they found. The next-most consistent of the open source tools we tested managed roughly 50%. Along the way it found similar patterns in multiple places and a variety of other bugs that weâve since fixed. Neither our old skill nor any open source alternative found those.

It isnât tied to one setup either. With the same one-line prompt, every completed run in each of the harnesses we support, on modern frontier models at around medium reasoning effort, found the same suite of known bugs.

## What to do with what it finds

Some of you will run this and get a long list. Nobody fixes all of it in one sprint. The report is written to help with this; it ranks findings by severity, includes each chain as a separate finding where appropriate, and then attempts to semantically rate them against âwhat could an attacker do right nowâ. Start by fixing whatâs reachable now, criticals and highs first, along with anything that breaks a chain to one of them. Then tackle the weaknesses that sit next to something an attacker can already reach. Then the invariants in code that changes a lot, or that agents are writing. Then make a plan to get the rest to zero, and actually work through it.

The same AI thatâs writing these bugs can do most of the legwork of fixing them. Internally weâve built pipelines that propose a patch, test it before and after, and hand it to a human to review. Reviewing is still the slow part. But weâd much rather burn the list down on our own schedule than wait for someone else to chain it together for us.

So next time someone says âitâs behind the firewallâ or âitâs locked down behind authâ, ask what happens when it isnât.

## Try it

The new skill is in the same place,cloudflare/security-audit-skill, and it works inOpenCode,Claude Code,Codex,Â andoh-my-pi. If you used the old one, ask for a âsix-phase auditâ and youâll get the workflow youâre used to.

Copyskills/security-auditÂ into your agentâs skills directory, then ask for what you want:

- âsecurity audit this codebaseâ
- âsecurity review of this branch against mainâ
- âwrite a threat model file for this repositoryâ

For day-to-day use, run the diff review on every pull request, an incremental audit perhaps daily (it only re-reads what changed, for about a fifth of the cost of a full one), and a full audit before a release or after a big feature. The README has a table of setups for each case.

Each run still turns up a few things the last one didnât, so run it more than once on your most important code.

### Running it at scale

We donât just run it on laptops. Each audit gets its ownCloudflare Container, with the code read-only and the network locked down. You can do the same with any harness: the skill only needs Node.js, git, and a strong model.

If you want more than a skill for your most important code, such as help getting access to the right models or a team working alongside yours, have a look at ourcontext-aware vulnerability discovery and remediation service, which is in early access.

Give it a try on your own code withcloudflare/security-audit-skill. If you find bugs in the skill itself, open an issue or a pull request on GitHub.

## Related tags

Follow on Social Media

- Cloudflare

## Subscribe to receive notifications of new posts

Weâll never share your email address.

Thanks for subscribing! You're all set to receive our newest blog posts.

---

> 本文由AI自动翻译，原文链接：[Open-sourcing the new security-audit skill: Built from the bugs we found and the ones we missed](https://blog.cloudflare.com/new-security-audit-skill/)
> 
> 翻译时间：2026-12-10 16:13
