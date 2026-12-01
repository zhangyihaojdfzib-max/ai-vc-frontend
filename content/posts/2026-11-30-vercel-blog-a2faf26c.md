---
title: Centralized firewall management now in public beta - Vercel
title_original: Centralized firewall management now in public beta - Vercel
date: '2026-11-30'
source: Vercel Blog
source_url: https://vercel.com/changelog/centralized-firewall-management-now-in-public-beta
author: ''
summary: '[翻译失败，原文如下]


  Centralized firewall management is now in public beta for Enterprise customers.
  You can configure shared rules in theVercel Firewall, and...'
categories:
- 未分类
tags: []
draft: false
translated_at: '2026-12-01T18:56:05.223266'
---

[翻译失败，原文如下]

Centralized firewall management is now in public beta for Enterprise customers. You can configure shared rules in theVercel Firewall, and they are applied automatically to all projects in a team.

Previously, shared rules had to be copied into each project. Now you can define rules centrally via the dashboard or CLI, and every project is protected under those policies.

## Copy link to headingHow it works

Centralized configuration adds a layer of team-level rule management on top of project-level rules. Projects keep their own rules, and centralized policies add:

- Shared rules that run before project rules:the centralized policy sets the conditions and the action, and every project enforces them. A project can't override, disable, or bypass shared rules that run before project rules. Use this for policies every project must follow, such as blocking a set of IPs or challenging traffic from a region.
- Shared rules that run after project rules:the centralized policy defines the conditions once and can set a default action. Each project can use the default action, pick its own action, or opt out. Use this when projects share conditions but need different actions or rollout timing.
- Lists:reusable IP addresses and CIDR ranges that any team or project rule can reference. Updating a list updates every rule that uses it.
- Shared conditions:reusable groups of match criteria, such as paths or hosts, that any rule can reference.
- Managed rulesets:turn on rulesets like the OWASP Core Ruleset for every project at once. When the team and a project set different actions, the stricter one applies.

Shared rules that run before project rules:the centralized policy sets the conditions and the action, and every project enforces them. A project can't override, disable, or bypass shared rules that run before project rules. Use this for policies every project must follow, such as blocking a set of IPs or challenging traffic from a region.

Shared rules that run after project rules:the centralized policy defines the conditions once and can set a default action. Each project can use the default action, pick its own action, or opt out. Use this when projects share conditions but need different actions or rollout timing.

Lists:reusable IP addresses and CIDR ranges that any team or project rule can reference. Updating a list updates every rule that uses it.

Shared conditions:reusable groups of match criteria, such as paths or hosts, that any rule can reference.

Managed rulesets:turn on rulesets like the OWASP Core Ruleset for every project at once. When the team and a project set different actions, the stricter one applies.

## Copy link to headingGet started

In the dashboard:

1. Open theFirewallpage onyour team's dashboard.
2. Add a shared rule, list, or managed ruleset.
3. SelectReview Changes, thenPublish.

Open theFirewallpage onyour team's dashboard.

Add a shared rule, list, or managed ruleset.

SelectReview Changes, thenPublish.

From theVercel CLI, pass--team-leveltovercel firewallcommands to create and manage team-level rules. No linked project is required.

```
12vercel firewall rules list --team-level3vercel firewall rules update "Challenge automated scrapers" --action deny --team-level4
56vercel firewall diff --team-level7vercel firewall publish --team-level
```

Centralized firewall management is available to Enterprise teams with Vercel Enterprise Defense.

Learn more in the Vercel Firewalldocumentation.

---

> 本文由AI自动翻译，原文链接：[Centralized firewall management now in public beta - Vercel](https://vercel.com/changelog/centralized-firewall-management-now-in-public-beta)
> 
> 翻译时间：2026-12-01 18:56
