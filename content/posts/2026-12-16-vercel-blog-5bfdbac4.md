---
title: Agent Plugins 1.1 brings portable hooks to agents - Vercel
title_original: Agent Plugins 1.1 brings portable hooks to agents - Vercel
date: '2026-12-16'
source: Vercel Blog
source_url: https://vercel.com/changelog/agent-plugins-1-1-brings-portable-hooks-to-agents
author: ''
summary: '[翻译失败，原文如下]


  Agent Plugins1.1 is now available, bringing portable hooks to agents. Plugin authors
  can package hooks alongside skills and MCP server co...'
categories:
- 未分类
tags: []
draft: false
translated_at: '2026-12-18T07:37:00.193668'
---

[翻译失败，原文如下]

Agent Plugins1.1 is now available, bringing portable hooks to agents. Plugin authors can package hooks alongside skills and MCP server configurations to run checks, supply context, and automate steps across compatible clients.

Version 1.1 launches with support inChatGPT and Codex,GitHub Copilot,Google Antigravity,Grok Build (formerly Cursor), andKiro.

## Portable hooks

Agent Plugins defines a shared package format for plugins that work across compatible agent clients. A plugin can combine skills that explain how to approach a task with MCP server configuration for the tools needed to carry it out. Version 1.1 adds hooks: executable handlers that run at defined points in the agent's work.

For example, a team could distribute a plugin containing its coding conventions and a check that runs after the agent uses a file-editing tool. The handler runs the project's linter on the affected files and returns any findings to the agent before it continues. Teammates using different clients can use the same plugin to bring those instructions and checks into their work.

The plugin registers its handler in ahooks.jsonfile at the package root:

```
1{2  "$schema": "https://agent-plugins.org/schemas/1.1.0/hooks.schema.json",3  "hooks": {4    "PostToolUse": [5      {6        "command": "./hooks/check-edited-files"7      }8    ]9  }10}
```

A plugin registers a handler that runs after each tool call

Clients have different tools for editing files and represent their inputs differently. One editing tool might take text to replace, while another takes a patch.

Version 1.1 introducesportable tool profilesto give hook handlers a common view of these operations. For example, clients can describe a file edit using thefile.modifyprofile, regardless of how their native editing tool expresses it.

After a tool call completes, the client sends JSON to the hook handler. Below is the full input for a successful edit, using an illustrative editing tool. Its native name, input, and result appear alongside the portabletool_profile:

```
1{2  "hook_event_name": "PostToolUse",3  "session_id": "session-123",4  "cwd": "/workspace",5  "tool_use_id": "tool-456",6  "tool_name": "ReplaceText",7  "tool_input": {8    "path": "/workspace/src/app.ts",9    "old_text": "await fetch('/api/status');",10    "new_text": "const response = await fetch('/api/status');"11  },12  "tool_result": "File updated successfully.",13  "tool_profile": {14    "name": "file.modify",15    "input": {16      "operations": [17        {18          "kind": "edit",19          "path": "/workspace/src/app.ts"20        }21      ]22    },23    "result": {}24  }25}
```

The input a client sends the handler after a file edit

The handler uses the paths intool_profileto decide which files to check. It can use the same logic across clients that provide this profile, without interpreting each client's native editing-tool input. If the linter finds a problem, the handler returns context such as:

```
1{2  "additional_context": "src/app.ts failed lint: 'response' is assigned a value but never used. Use it or remove it."3}
```

The handler returns a lint finding as context for the agent

The client includes that finding in the agent's context before it continues from the tool result.

Hooks also let authors supply context when a session starts or a user submits a prompt, allow or deny a pending tool call, and request further work before the agent yields control. Portable tool profiles cover MCP calls, shell commands, file reads and modifications, web fetches, and web searches.

## Also in Agent Plugins 1.1

- Display names and iconsfor plugin branding.
- Shared extensions, letting authors target additional capabilities across clients that implement the same extension. Individual MCP server configurations can also carry extension data, keeping integration settings with the server they describe.
- Publisher policy links, giving authors fields for their own privacy policy and terms of service.

Display names and iconsfor plugin branding.

Shared extensions, letting authors target additional capabilities across clients that implement the same extension. Individual MCP server configurations can also carry extension data, keeping integration settings with the server they describe.

---

> 本文由AI自动翻译，原文链接：[Agent Plugins 1.1 brings portable hooks to agents - Vercel](https://vercel.com/changelog/agent-plugins-1-1-brings-portable-hooks-to-agents)
> 
> 翻译时间：2026-12-18 07:37
