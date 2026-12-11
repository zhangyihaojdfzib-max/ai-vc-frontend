---
title: Turn usage signals into answers with Computer, by DevRev, in Genie One
title_original: Turn usage signals into answers with Computer, by DevRev, in Genie
  One
date: '2026-12-10'
source: Databricks Blog
source_url: https://www.databricks.com/blog/turn-usage-signals-answers-computer-devrev-genie-one
author: ''
summary: '[翻译失败，原文如下]


  - Computer by DevRev''s MCP server brings live customer, support, IT, product, and
  engineering work into Genie One, so business teams can ...'
categories:
- 未分类
tags: []
draft: false
translated_at: '2026-12-11T17:27:25.288093'
---

[翻译失败，原文如下]

- Computer by DevRev's MCP server brings live customer, support, IT, product, and engineering work into Genie One, so business teams can ask, "Why did this change?" and get the actual tickets, issues, and owners behind it.
- Computer installs from Databricks Marketplace as an MCP service governed by Unity Catalog. Unity Catalog permissions decide who can call it, and Unity Gateway decides which tools are exposed and records MCP calls in audit and usage tables.
- The lakehouse keeps the signal; Computer keeps the story. Together they turn a dashboard number into an evidence-based next step a CSM can act on the same day.

### From signal to story in Genie One

Genie One gives business teams plain-language answers from their governed data. A dashboard can show that usage dropped 35%, but it can't show whether something broke or whether the customer simply changed how they work. That part of the story usually lives in another system, in tickets, issues, and updates. Computer, by DevRev, is available as an MCP server in Databricks Marketplace, so that context can sit right next to the number. It's installed once in Unity Catalog, and Genie can call its tools whenever someone asks a question.

DevRevis the company behind Computer, an AI teammate that resolves customer and employee requests end to end. It answers questions, takes action, gets approvals, diagnoses problems, and coordinates across people and systems. Computer continuously reconciles 150+ systems of record (CRM, support, ITSM, ticketing, code, chat) into a single organizational knowledge graph, and its shared memory retains that context across users, teams, and applications, so a question is answered from the live state of the business, not a stale snapshot. Its MCP server brings that context into Genie One, next to the data that shows what changed.

### What it took before

Usage, health scores, and engagement data often live in Databricks already. Explaining them meant bouncing between systems and piecing the story together by hand:

1. Spot the change in a dashboard or report.
2. Log in to the ticketing system and search for the account.
3. Ping the support engineer, who checks with the product team.
4. Find the engineering issue, if you know it exists and where it lives.
5. Rebuild the timeline in a doc or spreadsheet.
6. Present it with no citations, and hope nothing has changed since yesterday.

By the time the story was assembled, the week was gone, and the next account started over from zero.

### From "why did usage drop?" to an evidence-based next step

Check out Computer, by DevRev, in Databricks Genie One here!

Try it yourself: get Computer by DevRev on Databricks Marketplace

Here's what happens in the video. The account and data are illustrative.

1. Find the change in your own data.The user asks Genie One to compare Brightwater Health's API requests over the last 28 complete days against the 28 before. Genie One answers from the approved usage source in the workspace and reports a 35% drop. It doesn't guess at a cause or add a renewal-risk label. It gives the totals, the change, and the two time windows.

2. Pull the work behind the change.Without exporting anything into the lakehouse, the agent calls Computer's MCP server and retrieves the account's live work. That includes an open support ticket (TKT-8, "Webhook deliveries delayed by 30+ minutes"), its owner, and the engineering issue it's explicitly linked to (ISS-14). The latest internal update says root-cause work is ongoing, with no target date yet.

3. Get an answer that respects the evidence.The timing overlaps, but six other accounts with no webhook ticket fell the same way, and Brightwater's webhook requests didn't fall more than its other requests. So the data neither confirms nor rules out a link. The agent says so, cites the records, and proposes four concrete next steps. It suggests checking what the seven accounts have in common, asking the issue owner one specific question, confirming with the customer's account owner, and keeping the ticket's weekly updates going.

4. Stay inside the guardrails.Every record the agent returns is scoped to the connection's configured permissions, and the agent ends by saying plainly, "I haven't changed anything in DevRev." For actions that need human judgment, such as a refund, an account change, or a confirmed fix, the decision stays with a person.

### What changes when the context is one question away

When the number and the work behind it show up in the same conversation, a few things change.

- Teams act on measured changes the same day, not after a week of reconstruction.
- Every answer carries its evidence (ticket IDs, issue links, owners) so leadership can check the work.
- DevRev reports that Computer resolves up to 60% of IT tickets automatically; in Genie One, the same live context powers renewal-risk reviews, support triage, and product decisions.
- Access goes through Unity Catalog permissions, and MCP calls appear in Databricks audit logs, so you can see who called which tool and when.

### Where teams use it

### How it's set up with Marketplace, Unity Catalog and Unity Gateway

Business users don't need to configure anything. A Databricks admin connects it once:

- Install:From the Computer listing in Databricks Marketplace, an admin picks a catalog, schema, and service name, then completes the DevRev authentication step. This creates an MCP service and its connection in Unity Catalog.
- Govern:Grant EXECUTE on the service to the people who should use it, then choose which Computer tools to expose in Unity Gateway. Read-only tools are a good place to start.Service policiescan also block a tool or require approval before it runs, and calls are recorded in Databricks audit logs and usage tables.
- Respect roles:The connection's authentication method decides whose DevRev permissions apply. With a shared token, every caller acts as one service account. With per-user OAuth, each person acts as their own DevRev account. Pick the model deliberately and test with users of different access levels.

For requirements and step-by-step configuration, see Databricks'Marketplace installation guideandMCP governance docs.

### Get started in four steps

1. Ask your Databricks admin to install Computer, by DevRev, fromMarketplace.
2. Check that your signals (usage, health scores, engagement) are in Databricks.
3. In Catalog, open the Computer MCP service, click Add to Genie One, and sign in to DevRev from Genie One chat if prompted.
4. Ask one question that needs both your data and DevRev, such as "What changed, and what's the work behind it?"

## FAQ Section

What is an MCP server in Databricks, and what does DevRev Computer do?An MCP server exposes an external system's tools to agents. In Databricks it's installed as a governed MCP Service in Unity Catalog, and Unity Gateway controls which tools agents can call. Computer's MCP server makes its tools available inside Genie One, so users can ask about the live work behind a data signal without leaving Databricks.

Does this copy DevRev data into the lakehouse?No. The agent calls Computer on demand at the moment of a question and retrieves only the records the configured connection has permission to access. If you need continuous replication into Databricks, that's a separate integration design.

Can an agent do more than the user who is using it?Not with per-user sign-in. Each tool then runs as the signed-in DevRev user, so it only sees what that user can see. With a shared token, every caller acts as that shared account, so test with users of different access levels before rolling out. Unity Gateway can restrict it further.

Can the agent take actions in DevRev?The service exposes read tools alongside link and update tools, which Unity Gateway can gate behind approval. For actions that need human judgment, such as a refund, an account change, or a confirmed fix, the request is presented to a person to verify and approve.

[翻译失败，原文如下]

Who is this for?Any team that has to explain a change in the data: customer success, support, product, IT, and engineering. Users work in plain language in Genie One, with no code.

What if there's no linked issue?The agent says so. It returns the links that genuinely exist and leaves out records that only look related: a missing record is reported as missing, not guessed.

## Get Started Today

Button:Get Computer by DevRev on Databricks Marketplace

### Get the latest posts in your inbox

Subscribe to our blog and get the latest posts delivered to your inbox.

---

> 本文由AI自动翻译，原文链接：[Turn usage signals into answers with Computer, by DevRev, in Genie One](https://www.databricks.com/blog/turn-usage-signals-answers-computer-devrev-genie-one)
> 
> 翻译时间：2026-12-11 17:27
