---
title: Building ChatGPT Apps with Supabase Edge Functions and mcp-use
title_original: Building ChatGPT Apps with Supabase Edge Functions and mcp-use
date: '2025-12-17'
source: Supabase Blog
source_url: https://supabase.com/blog/building-chatgpt-apps-with-supabase
author: ''
summary: '[翻译失败，原文如下]


  ChatGPT is no longer just a chat app. OpenAI recently launched theApps SDK, which
  turns ChatGPT into a platform where developers can buil...'
categories:
- 未分类
tags: []
draft: false
translated_at: '2026-12-11T17:27:31.127949'
---

[翻译失败，原文如下]

ChatGPT is no longer just a chat app. OpenAI recently launched theApps SDK, which turns ChatGPT into a platform where developers can build interactive applications. These apps run inside ChatGPT and can display custom interfaces, connect to databases, and perform real actions.

In this guide, you will learn how to build a ChatGPT app that connects to yourSupabase database. You will usemcp-use, an open source SDK that makes it easy to deploy MCP servers onSupabase Edge Functions. By the end, you will have an app that lets ChatGPT users explore your database schema, view table data, and run SQL queries, all through interactive widgets.

ChatGPT Apps Marketplace Now Open

OpenAI has launched theChatGPT Apps Marketplace, where users can discover and use apps built by developers. If you build an app following this guide, you can submit it to the marketplace. Check out theApp Submission Guidelinesto learn how to get your app listed.

## What are ChatGPT apps?

ChatGPT apps extend what ChatGPT can do. Instead of just answering questions, ChatGPT can now show interactive interfaces and connect to external services.

Every ChatGPT app has two parts:

- MCP server.This is your backend. It defines the tools and capabilities your app provides. When a user asks ChatGPT to do something, ChatGPT calls your MCP server to get the data or perform the action.
- Web component.This is your frontend. It renders inside ChatGPT as an iframe. Your MCP server can return UI metadata that tells ChatGPT which component to display and what data to pass to it.

The MCP server and web component work together. ChatGPT acts as the bridge. When a user asks a question, ChatGPT figures out which tool to call. Your MCP server runs the tool and returns both data and UI instructions. ChatGPT then renders your component with the data.

This architecture is powerful because it separates what your app can do from how it looks. Your MCP server handles all the logic. Your components handle all the display. ChatGPT handles the conversation.

## What is mcp-use?

mcp-use is an open source TypeScript SDK for building MCP servers. It solves a specific problem: the official MCP SDK uses Express, which depends on Node.js features that do not work in edge environments like Supabase Edge Functions.

mcp-use uses Hono instead of Express. Hono is a lightweight web framework designed for edge runtimes. This means your MCP server can run on Supabase Edge Functions, Cloudflare Workers, and other serverless platforms.

Here is what mcp-use gives you:

- Edge runtime support.Works on Deno, Cloudflare Workers, and Supabase Edge Functions.
- OpenAI Apps SDK integration.Built-in support for ChatGPT app widgets and UI components.
- Supabase Auth integration.Native support for authenticating users withSupabase Auth.
- Full MCP compliance.Scores 100/100 on the official MCP conformance tests.

## Why Supabase Edge Functions?

Supabase Edge Functions are a good fit for MCP servers for several reasons.

- Everything in one place.Your database, authentication, and server code all live in the same Supabase project. Your MCP server can query your database directly. It can check user permissions usingSupabase Auth. There is no need to manage separate services or configure connections between them.
- Fast cold starts.Edge Functions run on Deno and start quickly. When ChatGPT calls your MCP server, users do not wait for a container to spin up.
- Built-in authentication.Supabase Auth works out of the box with mcp-use. You can require users to log in before using your app. You can check their roles and permissions. You can scope data access to specific users.
- Simple deployment.A single command deploys your MCP server. Supabase handles scaling, HTTPS, and infrastructure.

## What you will build

You will build a ChatGPT app that exploresSupabase databases. The app provides four tools:

- List tables.Shows all tables in your database with an interactive schema explorer widget.
- Show table.Displays data from a specific table with sorting and filtering.
- Execute SQL.Runs read-only SQL queries and shows results with syntax highlighting.
- Supabase status.Shows the current status of Supabase services and recent incidents.

Each tool returns both data and a React widget. ChatGPT users see interactive interfaces, not just text responses.

## Full implementation

This guide provides the key points for building a ChatGPT app. For the full implementation, please visit or clone the repository:github.com/mcp-use/supabase-mcp-server

## Project setup

Start by creating a new project with mcp-use:

This creates a project with everything you need: the mcp-use SDK, widget templates, and build configuration for Supabase Edge Functions.

Note: the defaultapps-sdktemplate includes a "fruit shop" demo to show how widgets work.You will need to modify or replace these filesto align with the Supabase explorer tools described in this guide.

Next, initialize Supabase in your project:

You can find your project ID in your Supabase dashboard under Project Settings.

## Building the MCP server

Openindex.tsand set up your MCP server:

## Adding UI widgets

Widgets can be organized in two ways:single-file widgetsorfolder-based widgets. Choose the organization style that best fits your widget's complexity.

See the widgetsimplementation hereand thewidget docs.

### Two types of widgets

mcp-use SDK supports two widget patterns.

1. Display-only widgets
2. Display and return data widgets

### 1. Display-only widgets

Display-only widgetsdo not fetch data on the server. They receive tool parameters as props and render UI. The supabase-status (resources/supabase-status.tsx) widget works this way. It fetches status data client-side from the Supabase status API in the React component.

You don't need to register the widget as tool inindex.tsbecause it doesn't need custom logic on the tool side, and mcp-use automatically registers all thedisplay-only widgets inresources/folder as MCP tools.

As we defined in the widgetMetadata propsdaysBack, the MCP tool expects an argument specifying the number of days to retrieve incidents from the LLM.

### 2. Display and return data widgets

Display and return data widgetsfetch data server-side and pass it to both the LLM and the widget. The list-tables tool works this way. The server queries the database, returns data to ChatGPT for reasoning, and passes the same data to the widget for display.

This separation is useful. Sometimes you want to show the user more than you tell the LLM. Sometimes you want to tell the LLM more than you show the user. You control both independently.

You need to register the widget as a tool inindex.ts. The following section goes through it.

## Adding tools

Tools define what your app can do. Each tool has a name, parameters, and a callback function. For tools that return UI widgets, as in our case, we need to specify thewidgetargument and set the widget name from the component inresources/, in this case: "schema-explorer".

Here is thelist-tablestool that returns theschema-explorerwidget:

The tool queries your database for table information. It returns both text content for the LLM and widget metadata for the UI. ChatGPT uses the text content to understand the data. The widget renders in the chat for the user.

## Deploying to Supabase

Supabase Edge Functions provide a great place to host your server. They are fast, scalable, and easy to manage.

For the complete step-by-step guide, see ourSupabase deployment documentation.

Prerequisites: Docker must be running before deployment

mcp-use includes a deployment script that handles everything:

This script checks your authentication, builds your application, sets environment variables, and deploys to Supabase Edge Functions.

After deployment, your MCP server is live at:

## Connecting to ChatGPT

Check out theOfficial Developer Mode Guideto enable it in your ChatGPT profile.

To use your app in ChatGPT:

[翻译失败，原文如下]

1. Go to your ChatGPT profile settings
2. Enable developer mode:Go toSettings → Apps & Connectors→Advanced → Developer mode.
3. Click on "Create App" to add the MCP server and enter your Edge Function URL with/mcpat the end.

Open a new ChatGPT App:

1. Click the "+" button to add a new connector
2. Select "More" and then select the MCP Server you just added.

Now you can start a new chat and use your tools. Ask ChatGPT to list your tables, show data from a specific table, or run a SQL query. ChatGPT will call your MCP server and display the interactive widgets.

For example, with the execute-sql tool, you can ask ChatGPT to write queries, execute them, and display the results.

## Next steps

You now have a working ChatGPT app powered by Supabase Edge Functions. Here are some ways to extend it:

- Add more tools that interact with your specificdatabase tables
- Build custom widgets for your data types
- Implement write operations with proper authorization checks
- Add tool chaining so ChatGPT can combine multiple operations

For more details on mcp-use, see themcp-use documentationor themcp-use GitHub repository. For more on Supabase Edge Functions, see theEdge Functions guide.

For the full implementation, please visit or clone the repository:github.com/mcp-use/supabase-mcp-server

---

> 本文由AI自动翻译，原文链接：[Building ChatGPT Apps with Supabase Edge Functions and mcp-use](https://supabase.com/blog/building-chatgpt-apps-with-supabase)
> 
> 翻译时间：2026-12-11 17:27
