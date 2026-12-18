---
title: The new Supabase power for Kiro
title_original: The new Supabase power for Kiro
date: '2025-12-03'
source: Supabase Blog
source_url: https://supabase.com/blog/supabase-power-for-kiro
author: ''
summary: '[翻译失败，原文如下]


  Today we are announcing new Supabase powers forAmazon''s Kiro IDE. With these powers,
  you can build full-stack applications faster by givi...'
categories:
- 未分类
tags: []
draft: false
translated_at: '2026-12-18T07:37:08.516129'
---

[翻译失败，原文如下]

Today we are announcing new Supabase powers forAmazon's Kiro IDE. With these powers, you can build full-stack applications faster by giving Kiro deep knowledge of your Supabase project, best practices for database migrations, edge functions, and security policies.

## What are Kiro powers?

Kiro powersbundles MCP tools and steering files into a single install, giving your agent specialized knowledge without overwhelming it with context. Traditional MCP servers load all their tools into context immediately, overwhelming the agent. Powers load only when relevant.

When you install a Supabase power in Kiro, the AI assistant gets immediate access to:

- YourSupabase databaseschema
- Best practices for writing edge functions
- Security guidelines forRow Level Security(RLS) policies
- SQL syntax optimized for Postgres

YourSupabase databaseschema

Best practices for writing edge functions

Security guidelines forRow Level Security(RLS) policies

SQL syntax optimized for Postgres

## What you can do with the Supabase powers

The Supabase powers connect Kiro to your Supabase projects and gives you one-click access to common development tasks. We're releasing two powers—one for developing on hosted projects, and one for developing with the local Supabase stack throughSupabase CLI.

### Manage database schemas

Kiro can read your database schema, suggest migrations, and help you structure tables following Postgres best practices. The powers uses Supabase's CLI and MCP server to understand your current schema and make informed suggestions about changes.

### Review edge functions

Click a button and Kiro will review your edge functions for common issues, performance problems, and best practices. The powers includes specific guidance on howSupabase edge functionswork, including the Deno runtime, environment variables, and local testing.

### Check security and performance

The powers includes automations to check advisors that scan your local project for security issues and performance bottlenecks. Kiro can identify missing RLS policies, inefficient queries, and common security mistakes before you deploy.

### Write better SQL

Kiro gets context-aware help for writing SQL that works well with Postgres. The powers include guidance on formatting queries, naming conventions, writing secure database functions, and structuring complex queries with CTEs. Kiro helps ensure your SQL follows Postgres standards and Supabase best practices.

## How it works

Kiro powers use the Model Context Protocol (MCP) to connect AI assistants to external tools and knowledge. The Supabase power bundles:

- MCP server configurationthat connects to your hosted or local Supabase project
- Steering filesthat tell Kiro how to use Supabase tools correctly
- Manual triggersthat give you one-click access to reviews and checks
- Dynamic contextthat loads only when you're working on database, security, or edge function tasks

MCP server configurationthat connects to your hosted or local Supabase project

Steering filesthat tell Kiro how to use Supabase tools correctly

Manual triggersthat give you one-click access to reviews and checks

Dynamic contextthat loads only when you're working on database, security, or edge function tasks

When you ask Kiro to help with a database migration or edge function, it automatically loads the right context without cluttering the conversation with unnecessary information. Kiro also unloads the context when the power is no longer needed.

## Get started

To use the Supabase powers:

1. InstallKiroand add the Supabase power for local or hosted development
2. Ask Kiro to setup your Supabase project
3. Start building

InstallKiroand add the Supabase power for local or hosted development

Ask Kiro to setup your Supabase project

Start building

## Built on open standards

Kiro powers use the sameSupabase MCPServer used by other AI coding assistants, ensuring that your app development experience in Kiro remains familiar to you.

We're committed to delivering a great Supabase development experience across every tool. These Kiro powers gives developers instant access to best practices, security checks, and deep platform knowledge without leaving their editor.

Try the Supabase powers today and let us know what you build.

---

> 本文由AI自动翻译，原文链接：[The new Supabase power for Kiro](https://supabase.com/blog/supabase-power-for-kiro)
> 
> 翻译时间：2026-12-18 07:37
