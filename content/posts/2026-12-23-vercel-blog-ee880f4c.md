---
title: MCP Observability now shows response sizes - Vercel
title_original: MCP Observability now shows response sizes - Vercel
date: '2026-12-23'
source: Vercel Blog
source_url: https://vercel.com/changelog/mcp-observability-now-shows-response-sizes
author: ''
summary: '[翻译失败，原文如下]


  You can now see how much data your Model Context Protocol (MCP) server returns to
  clients inMCP Observability.


  An agent reads every resp...'
categories:
- 未分类
tags: []
draft: false
translated_at: '2026-12-24T08:07:20.443892'
---

[翻译失败，原文如下]

You can now see how much data your Model Context Protocol (MCP) server returns to clients inMCP Observability.

An agent reads every response your MCP server returns, so large responses use up its context window. Previously, theMCPtab showed call volume, failures, and latency, with no way to tell which tools or methods send the most data.

![A line chart of P50 and P95 response size over the last 12 hours in the MCP tab](/images/posts/a9eec73449a8.jpg)

![A line chart of P50 and P95 response size over the last 12 hours in the MCP tab](/images/posts/914bbb6e1a54.jpg)

![A line chart of P50 and P95 response size over the last 12 hours in the MCP tab](/images/posts/e98bf733b049.jpg)

![A line chart of P50 and P95 response size over the last 12 hours in the MCP tab](/images/posts/172c7decbf19.jpg)

TheMCPtab in projectObservabilitynow includes:

- Tool Call Response Size: P50 and P95 response size of tool calls over time
- Tools:P95 Response SizeandTotal Response Sizefor each tool. Hover over a P95 value to compare P50, P95, and Max
- Methods: A new table with request count and response sizes for each MCP method, such astools/listandinitialize, which clients call before any tool runs
- Errors:P50 Response Sizeof failed calls

Tool Call Response Size: P50 and P95 response size of tool calls over time

Tools:P95 Response SizeandTotal Response Sizefor each tool. Hover over a P95 value to compare P50, P95, and Max

Methods: A new table with request count and response sizes for each MCP method, such astools/listandinitialize, which clients call before any tool runs

Errors:P50 Response Sizeof failed calls

Response sizes come from thevercel.rpc.response.sizespan attribute.mcp-handler2.6.0 and later sets it on each span it records, so upgrade to start collecting sizes:

```
1pnpm i mcp-handler@latest
```

mcp-handlerrecords the size in bytes and leaves tool arguments and results off the span. If your server emits its own MCP spans, setvercel.rpc.response.sizeto the response size in bytes.

You can also query sizes from the Vercel CLI with the newvercel.rpc.response_size_bytesandvercel.rpc.request_size_bytesmetrics:

MCP response sizes are available in public beta on Hobby, Pro, and Enterprise plans. Read theMCP Observability documentationor open theMCP tabin your project dashboard to get started.

## Contributors

Eric Dodds

---

> 本文由AI自动翻译，原文链接：[MCP Observability now shows response sizes - Vercel](https://vercel.com/changelog/mcp-observability-now-shows-response-sizes)
> 
> 翻译时间：2026-12-24 08:07
