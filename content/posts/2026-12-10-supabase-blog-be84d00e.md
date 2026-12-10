---
title: 'Connected Logs: find the root cause faster, with your agents'
title_original: 'Connected Logs: find the root cause faster, with your agents'
date: '2026-12-10'
source: Supabase Blog
source_url: https://supabase.com/blog/connected-logs-find-the-root-cause-faster
author: ''
summary: '[翻译失败，原文如下]


  When your backend has a problem, you want to find the root cause fast. More and
  more often, the one finding it is an agent working for yo...'
categories:
- 未分类
tags: []
draft: false
translated_at: '2026-12-10T16:13:57.651404'
---

[翻译失败，原文如下]

When your backend has a problem, you want to find the root cause fast. More and more often, the one finding it is an agent working for you.

A single request to your project can pass through several Supabase services, and each one writes its own logs. To find a root cause you need to connect them, and until now that meant writing SQL that joined log sources together. That SQL only worked if you knew how our logging system is put together, and that's knowledge we don't want you to need.

We've launched a collection of changes to make this easier for you and your agents. Supabase attaches a shared set of unique IDs to your logs, and you can use them everywhere you read those logs. The Dashboard gives you new views and shortcuts. Your agents get even more: the CLI, the MCP server, our docs, and our agent skills all describe the same IDs, so an agent can go from an error to the logs around it without you explaining how our logging works.

## Four questions, four IDs

When you debug a failure, you're usually asking: which request was this, who made it, what else were they doing, and how does it fit with what my app was doing? Each question has an ID that Supabase now records on your logs:

You don't need to learn the differences to get started. Start with whichever ID you have. Request ID, Auth user ID, and session ID need no setup. Trace ID is there if your app already uses tracing. If you send logs to your own tools through alog drain, they also line up with the traces you already collect.

## In the Dashboard

A log line in the Logs tab now has four tabs: Overview, Raw JSON, Timeline, and User.

Timeline:When a log line has a request ID, the Timeline tab shows what every service logged for that request, in order. Select any line to see its details, then go back to the timeline.

User:When a log line belongs to a signed-in user, the User tab shows who they are and links to their page in Auth, where you can open all of that user's logs.

You can also filter the logs list byrequestId,traceId, or user attributes.

## In your terminal, and for your agents

The same IDs work anywhere you can run a query: from your laptop, from a script on a server, or from a coding agent like Claude Code or Cursor. The steps are the same every time:

1. Start with an ID.Take one from a log line in the Dashboard, thesb-request-idheader your app logged next to an error, an Auth user ID from a support ticket, or a trace ID from your own tracing tool.
2. Point at the right project or branch.Every query takes a project ref, so you can investigate production, staging, or a preview branch without switching anything.
3. Ask for every log that carries that ID.Logs from all services come back together, in order.

## The Supabase CLI v3

Supabase CLI v3addssupabase logs, so you can read and search your logs from the terminal, with SQL when you need it.

Then pass relevant IDs to a SQL query to bring together all the logs which carry the same ID. Here's the query for a trace ID:

To search by a different ID, change the attribute you filter on:

--remotetakes any project or branch ref you have access to. A query covers up to 24 hours; set the range with--since, or with--fromand--to. Add--output-format jsonwhen a script or an agent will read the results instead of a person.

## The Supabase MCP server and agent skills

Coding agents can run the same queries with the read-onlyquery_logstool in theSupabase MCP server. Thesupabaseagent skillteaches them how our logs fit together: which IDs to look for and how to query them across services. Give your agent an ID and a project or branch, and ask what happened. It finds the related logs and works out the cause, so you're not writing the SQL yourself.

## Signal from noise

Logs are a bit like insurance. You collect them all the time, at a cost, and most days you never look at them. On the day something breaks, they're often the only record of what happened. A pile of unconnected log lines doesn't help much on that day, for you or for your agent.

That's what this release is about: the structure that turns noise into signal. The same IDs on logs across our services, recorded consistently, and described the same way in the Dashboard, the CLI, the MCP server, our docs, and our skills. You get shortcuts in the Dashboard. Your agents get everything they need to follow the trail on their own.

## Pricing and availability

Logs are available on all projects. Logs pricing will be based upon usage starting in 2027, you can follow along with ourchangelog.

## Getting started

- Dashboard:open the Logs tab and click into a log line.
- CLI:update to the latest Supabase CLI v3 and runsupabase logs --remote=<ref>. Seelogs in the CLI.
- MCP:connect theSupabase MCP serverto your coding agent.
- Skills:install the Supabase agent skills withnpx skills add supabase/agent-skills. SeeAgent Skills. TheSupabase Pluginsets up the MCP server and skills together in one step.

---

> 本文由AI自动翻译，原文链接：[Connected Logs: find the root cause faster, with your agents](https://supabase.com/blog/connected-logs-find-the-root-cause-faster)
> 
> 翻译时间：2026-12-10 16:13
