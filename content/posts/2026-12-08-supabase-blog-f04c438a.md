---
title: Scoped access for Supabase MCP
title_original: Scoped access for Supabase MCP
date: '2026-12-08'
source: Supabase Blog
source_url: https://supabase.com/blog/scoped-access-for-supabase-mcp
author: ''
summary: '[翻译失败，原文如下]


  Supabase MCP is now more secure: it can be scoped to the individual project, kept
  within the role of the teammate who connected it, and c...'
categories:
- 未分类
tags: []
draft: false
translated_at: '2026-12-09T14:32:25.630330'
---

[翻译失败，原文如下]

Supabase MCP is now more secure: it can be scoped to the individual project, kept within the role of the teammate who connected it, and configured to ask permission before making a risky change.

## Choose which projects an agent can connect to

When authorizing an agent through an OAuth app, Supabase asks which projects it can reach. ChooseAll current and future projects, or chooseSelected projects only. You can give an agent only your staging project for a refactor, or only your production project when you need it to look into an error spike. If it needs another project later, connect again and add it.

How Supabase MCP enforces project access

## Agents assume the role of the person who connects

Team members can connect their own agents through an OAuth app without waiting for an owner or admin, as long as their role covers what the app asks for. Each member's agent gets no more access than their role allows. If an admin changes that member's role, the agent's access changes on its next request, and if the member leaves your organization, the agent loses access.

Owners and admins get an email each time someone connects, and they can revoke an app for everyone underOrganization settings>OAuth Apps.

Manage OAuth app access

## Elicitations: Confirmation before risky changes

With MCP Elicitations, Supabase MCP stops and asks you in your agent's client before a risky action runs. It asks before running SQL it flags as destructive, whether the agent runs it as a query or a migration, and before creating a paid project or branch. When your agent adds a secret for an Edge Function, Supabase MCP sends you to the Supabase Dashboard to type the value yourself, so the secret never passes through the agent. Claude and Claude Code show the confirmation prompts, as do other clients that support elicitation.

MCP elicitations

## Where you can use it

The project and role controls above are two settings on a Supabase OAuth app:Ask for specific projectsandUse the permissions of the person who connects. Existing connections keep working as they do today, and the settings apply the next time someone connects.

- n8n Cloud, our launch partner, supports both today. Connect Supabase in n8n and choose your projects.
- Any app built on Supabase OAuth can turn them on today in public alpha, including your team's own app connected to Claude, Claude Code, ChatGPT, Codex, Grok Build, or Antigravity CLI.Scoped access for OAuth appsexplains each setting.

Each setting is one-way, so try it on a staging copy of your app first.

### Coming to more agents

We're working to bring both settings to the default Supabase connection in Claude, Codex, and other agents. Until then, ascoped personal access tokenlimits any agent that accepts a custom header to the projects and permissions you choose.

## Good habits for production work

A project limit controls where an agent can act, but inside that project the agent can still read whatever the connection allows. That includes text in a support ticket or log entry written to trick it into sharing private data. Keep tool approval on your agent, and test changes on adevelopment branchfirst.

MCP security recommendations

## Get started

- In n8n Cloud, connect Supabase and choose your projects.
- For your team, set up an OAuth app with themanual OAuth app guideand configure which of thescoped settingsyou want to try, then add it to Claude, Claude Code, ChatGPT, Codex, Grok Build, or Antigravity CLI.
- Building an integration? Start withScoped access for OAuth apps.

---

> 本文由AI自动翻译，原文链接：[Scoped access for Supabase MCP](https://supabase.com/blog/scoped-access-for-supabase-mcp)
> 
> 翻译时间：2026-12-09 14:32
