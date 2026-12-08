---
title: 'Introducing: Postgres Best Practices'
title_original: 'Introducing: Postgres Best Practices'
date: '2026-01-21'
source: Supabase Blog
source_url: https://supabase.com/blog/postgres-best-practices-for-ai-agents
author: ''
summary: '[翻译失败，原文如下]


  We are releasing a series ofAgent SkillsforPostgres Best Practicesto teach AI agents
  how to write better Postgres code. AI coding agents ...'
categories:
- 未分类
tags: []
draft: false
translated_at: '2026-12-08T13:01:21.020018'
---

[翻译失败，原文如下]

We are releasing a series ofAgent SkillsforPostgres Best Practicesto teach AI agents how to write better Postgres code. AI coding agents are good at writing code. They struggle with writingcorrectcode for systems they don't understand.

Postgres is one of those systems. It has decades of features, edge cases, and performance characteristics that matter in production. An agent might generate a query that works but creates a full table scan. It might suggest an index that makes writes slower. It might miss Row Level Security entirely.

The Agent Skills we’re releasing today will help guide your coding agent of choice to generate high quality, correct code.

## What's in the repo

The repository contains rules across 8 categories, prioritized by impact:

- Query Performance (Critical):Rules for writing efficient queries and avoiding full table scans
- Connection Management (Critical):Connection pooling, client lifecycle, and resource limits
- Security and RLS (Critical):Row Level Security policies and access control patterns
- Schema Design (High):Table structure, data types, and normalization decisions
- Concurrency and Locking (Medium-High):Transaction isolation, deadlock prevention, and lock management
- Data Access Patterns (Medium):Pagination, bulk operations, and query design
- Monitoring and Diagnostics (Low-Medium):Query analysis, performance tracking, and debugging
- Advanced Features (Low):Postgres-specific capabilities like CTEs, window functions, and extensions

Each rule follows a consistent format. Here is an example for configuring Row Level Security:

## How agents use these rules

This repo follows theAgent Skillsformat, an open standard for giving agents domain expertise. The format works with Claude Code, Cursor, GitHub Copilot, VS Code, Gemini CLI, and other tools.

Agent Skills are folders of instructions and examples that agents can discover and use on demand. Think of them as documentation written for machines. Instead of hoping an agent learned the right patterns from its training data, you give it explicit rules to follow. The agent reads the skill when it needs guidance and applies the rules to its work.

The format was developed byAnthropicand released as an open standard. It has since been adopted across the industry. Vercel used it to publishreact-best-practices, packaging ten years of React and Next.js optimization knowledge into 40 rules that agents can reference. Cloudflare releasedskills for Workers, Pages, D1, R2, and 40 other services. We're applying the same approach to Postgres.

When you install the skill, your agent gains access to all 30 rules. It can reference them when writing queries, reviewing code, or suggesting schema changes. The agent treats the rules as authoritative guidance rather than generating advice from its training data.

## Why we built this

Supabase runs Postgres for hundreds of thousands of projects. We see the same mistakes repeatedly:

- Missing indexes on foreign keys
- Queries that bypass RLS by accident
- Migrations that lock tables in production
- Connection pool exhaustion from poorly managed clients
- Full table scans hidden behind ORMs

Our support team, database advisors, and documentation already contain this knowledge. We packaged it into a format that agents can use directly.

## How this fits with the Supabase MCP server

If you've used theSupabase MCP server, you know it lets AI agents connect directly to your Supabase project. Agents can create tables, run queries, manage schemas, and configure settings through natural language.

The MCP server gives agents theabilityto work with your database. These best practices teach them to do itcorrectly.

Think of it this way: the MCP server is the steering wheel, and the best practices are the driving lessons. An agent with MCP access can execute any query you ask for. An agent with both MCP access and these rules will warn you before creating an index that locks your table, suggest RLS policies before you ship insecure code, and structure queries to avoid performance problems.

They work well together. The MCP server handles the connection and execution. The best practices handle the judgment.

## Contributing

The rules in this repo came from our internal knowledge base, but we know the community has insights we've missed.

If you've hit a Postgres gotcha that agents should know about, open a PR. Each rule needs:

- A clear title
- A priority level (critical, high, medium, low)
- An explanation of why it matters
- Good and bad code examples

TheCONTRIBUTING.mdfile has the full template.

## Get started

The repo is live atgithub.com/supabase/agent-skills.

To install a skill, you can useVercel’s skills npm packageto interactively install this skill on your agent.

If you’re using Claude Code, you can also install this skill as a plugin.

Try it on your next Postgres project, and let us know what rules are missing.

---

> 本文由AI自动翻译，原文链接：[Introducing: Postgres Best Practices](https://supabase.com/blog/postgres-best-practices-for-ai-agents)
> 
> 翻译时间：2026-12-08 13:01
