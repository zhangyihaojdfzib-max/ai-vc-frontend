---
title: Introducing Supabase CLI v3 with agentic debugging
title_original: Introducing Supabase CLI v3 with agentic debugging
date: '2026-12-10'
source: Supabase Blog
source_url: https://supabase.com/blog/supabase-cli-v3-agentic-debugging
author: ''
summary: '[翻译失败，原文如下]


  We''ve released a newSupabase CLIwith a focus on agentic debugging. It''s designed
  to work with AI coding agents to identify and diagnose i...'
categories:
- 未分类
tags: []
draft: false
translated_at: '2026-12-10T16:13:57.825548'
---

[翻译失败，原文如下]

We've released a newSupabase CLIwith a focus on agentic debugging. It's designed to work with AI coding agents to identify and diagnose issues in your project. The agent reads your logs and queries your database from the terminal, in read-only mode.

CLI v3 also changes how commands run: commands now run locally by default. The CLI asks you to confirm before it makes changes to a remote target, so you always know which project is impacted.

Every project now usespg-deltaas its default schema diff engine, and new projects useconfig.jsoncby default.

CLI v3 introduces breaking changes.We releasedCLI 3.0.0on November 2, 2026. Read theSupabase CLI v3 migration guidebefore you upgrade. ItsCI quick referencemaps each v2 command to its v3 form.

## Local target by default

Supabase CLI v3 uses yourlocal stackas the default target for every command that can run locally. When your coding agent runs thesupabase db pushcommand, the migrations go to your local database:

Each command prints aTarget:line first. For this command, the line isTarget: local stack (127.0.0.1:54322). If you linked a project with thesupabase linkcommand, the line also names that project.

When the CLI detects a coding agent, it answers in JSON, and an error can include a suggested next step.

For the full list of commands and targets, readRunning commands against local and hosted projects.

## Remote changes with confirmation

To use the linked project, add the--remoteflag:

Commands that work only on a remote target, such assupabase functions deploy, use the linked project without the flag. The--remoteflag also accepts a project ref, a branch, or a database URL, such as--remote=<project-ref>.

Every command that makes changes to a remote target lists the changes and asks you to confirm. For a push, a deploy, or a delete, the default answer is No. If you press Enter, the Supabase CLI makes no change. TheTarget:line now names the project:

The CLI doesn't ask a coding agent to confirm a change. The command stops, makes no change, and returns an error with the next step: "This is an agent run: ask the user before re-running with --yes."

The CLI can't verify that the agent asked you, so add thesuggested Supabase CLI instructions for coding agentsto yourAGENTS.mdorCLAUDE.mdfile.

CI pipelines run unattended too. The command fails and makes no change unless you add the--yesflag. To upgrade a pipeline from v2, add--remoteto every command that must use a remote target. Then add--yesto every command that makes changes to one:

## Agentic debugging

Agentic debugging means that your coding agent looks for the cause of a problem in your project for you. CLI v3 gives the agent two ways to read your project without a confirmation step. Thesupabase logscommand reads your logs, andsupabase db query --read-onlyreads your database in read-only mode.

With the--remoteflag, thesupabase logscommand reads the logs of your linked project. In your terminal, it opens a viewer that you can browse. When a coding agent runs it, the command reads the logs once and returns them as JSON. The agent can filter the logs by service, level, and time, as shown onLogs in the CLI.

Supabase gives each request an ID, and every API response returns it in thesb-request-idheader. The API Gateway, Auth, Storage, and Edge Functions record that ID in their logs. Give your coding agent the ID of a failed request, and ask what happened. The agent can get every log line for that request with one SQL query:

Query logs with SQLhas more queries for a request ID, a trace ID, or a user ID. TheConnected Logs postexplains the IDs, the Dashboard views, and the Supabase MCP server tools.

To check the data behind an error, the agent runs a query with the--read-onlyflag. The command then accepts only statements that read:

## config.jsonc for new projects

config.jsoncis a new config file format for Supabase projects. It uses JSON syntax, and it allows comments. Since CLI 3.4.0, thesupabase initcommand createsconfig.jsoncby default for new projects. Existing projects keepconfig.toml, and the Supabase CLI continues to support it.

Your coding agent can learn your config settings from the file itself. Comments explain the settings, and the$schemaline points to ourJSON Schema for the config file, which lists every setting and its valid values. To check its own changes, the agent can runsupabase config validate. It reports every problem in one run and suggests a close match for an unknown key. Add this line to yourAGENTS.mdorCLAUDE.mdfile:

Your editor can use the same JSON Schema to autocomplete settings, show descriptions and default values, and flag wrong keys and values as you type. JetBrains IDEs load the schema automatically. VS Code needs one setting, as theVS Code setup stepsshow.

To convert an existing project, run thesupabase config convertcommand, and add--to tomlto go back. Your teammates and your CI pipelines need CLI 3.1.0 or newer to readconfig.jsonc.

## More changes in CLI v3

These changes can also affect your project when you upgrade:

- Every project now usespg-deltaas the schema diff engine, so the SQL from thesupabase db diffandsupabase db pullcommands can change. To keep migra, setexperimental.pgdelta.enabledtofalsein your config file.
- Flags and environment variables now override the config file. To see what a push will change, runsupabase config diffbefore your firstsupabase config push.
- CLI v3 removes deprecated commands, flags, and config keys. A removed command stops and prints its replacement. If your config file has an[inbucket]section, rename it to[local_smtp]. For the full list, readRemoved commands and flagsin the migration guide.

## Get started

- Update to CLI v3 withnpm install supabase@latest --save-dev, or choose another install method inInstall and run the CLI.
- Give your coding agent the Supabase agent skills withnpx skills add supabase/agent-skills, asAgent Skillsexplains.
- Check your config file withsupabase config validate, and set up your editor with theConfig file formats guide.
- Generate typed tables for Flutter and Swift withsupabase gen types.
- Send us your feedback with thesupabase feedback addcommand, oropen an issue in the Supabase CLI repo.

---

> 本文由AI自动翻译，原文链接：[Introducing Supabase CLI v3 with agentic debugging](https://supabase.com/blog/supabase-cli-v3-agentic-debugging)
> 
> 翻译时间：2026-12-10 16:13
