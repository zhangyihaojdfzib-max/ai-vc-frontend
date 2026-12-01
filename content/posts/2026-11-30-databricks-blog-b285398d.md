---
title: Databricks Ventures invests in Empirical Security to bring exploitation prediction
  to the security lakehouse
title_original: Databricks Ventures invests in Empirical Security to bring exploitation
  prediction to the security lakehouse
date: '2026-11-30'
source: Databricks Blog
source_url: https://www.databricks.com/blog/databricks-ventures-invests-empirical-security-bring-exploitation-prediction-security
author: ''
summary: '[翻译失败，原文如下]


  - Databricks Ventures invests in Empirical Security’s Series A and announces a new
  partnership to help security teams prioritize vulnerab...'
categories:
- 未分类
tags: []
draft: false
translated_at: '2026-12-01T18:24:41.737822'
---

[翻译失败，原文如下]

- Databricks Ventures invests in Empirical Security’s Series A and announces a new partnership to help security teams prioritize vulnerabilities using exploitation intelligence and data from their own environments.
- Free hourly EPSS scores on Databricks Marketplace let security teams combine vulnerability intelligence with their own findings and asset data to prioritize remediation.
- Empirical’s MCP server gives governed AI agents access to its Foundation and Radiant models, helping teams investigate exposures using global intelligence and predictions tailored to their environments.

We are excited to welcomeEmpirical Securityto the Databricks Ventures portfolio! Databricks Ventures has joined theSeries A roundled by our friends atBrightmind Partners. And today, we are also announcing a new partnership between Empirical Security and Databricks to bring Empirical’s unique vulnerability models to Databricks customers. In a world where security risks are growing exponentially, this powerful combination will help our shared customers determine which vulnerabilities are most important to tackle based on the characteristics of their own environments.

## Too many vulnerabilities, not enough time to patch them

On November 16, 2026, the Exploit Prediction Scoring System (EPSS) scored 406,741 published Common Vulnerabilities and Exposures (CVE) entries. For a vulnerability management team, open findings usually outnumber the hours available to fix them, and scanners add more every night. Many teams prioritize by Common Vulnerability Scoring System (CVSS) severity. CVSS describes how bad a vulnerability would be if exploited but says nothing about whether anyone is exploiting it.

EPSS estimates the probability that a given CVE will be exploited in the wild in the next 30 days. It is a free, data-driven model maintained by Empirical Security and served from the Forum of Incident Response and Security Teams (FIRST). Each CVE gets a score between 0 and 1, plus a percentile that shows where it ranks against every other scored CVE. The current model, EPSS v5, began publishing on June 15, 2026, and more than 100 security vendors build it into their products, according to Empirical.

Empirical Security's founders pioneered risk-based vulnerability management through their previous company, Kenna Security, and also co-created EPSS. Starting today, security teams on Databricks can use those scores and Empirical's broader exploitation intelligence directly alongside their own data.

## What is available today

TwoEmpirical integrationsare now live on Databricks Marketplace.

Empirical Security EPSS Modelis a free listing that delivers EPSS scores through Delta Sharing. Empirical updates the listing hourly. FIRST publishes EPSS once a day, so a CVE whose exploitation picture changes in the morning can move up your queue that afternoon. There is no file to download, schedule, or pipeline to maintain. Once you get the listing, the scores appear as a Unity Catalog table that you can access like any other.

Empirical MCPis a Model Context Protocol (MCP) server that gives Empirical customers' AI agents access to the Empirical platform and its Foundation and Radiant models.Foundationis a commercial model that outperforms EPSS and CVSS when benchmarked against real-world exploitation and includes real-time telemetry of what is being exploited this hour worldwide. When the Empirical research team ran a benchmark test with a fixed budget of 7,500 fixes against the same collection of vulnerabilities, Foundation V2 remediated 93% of vulnerabilities that were exploited in the subsequent 30 days, whereas EPSS remediated only 59%. (CVSS only managed 5%.)

![image1.png](/images/posts/12b2e9538837.png)

Radiant predicts which exposures will be exploited in your network, from a model trained and validated on your own data. Agents can search and filter exposures, look up remediations, and generate large exposure datasets for prevention, detection, and response use cases. Customers who have loaded their own asset and finding data, or who have custom models trained by Empirical, can query those too.

## Join exploitation likelihood to your own findings

If your security team already lands scanner output and asset inventory in Databricks, EPSS can sit right next to that data. The question then changes from "which CVEs are risky" to "which of our open findings are most likely to be exploited, and on which assets."

The query below ranks open findings by EPSS score and counts the affected assets for each CVE. The shared table, `empiricalsecurity.epss`, has one row per CVE with the current EPSS score (`epss`), its `percentile`, and the `epss_version`. Replace the findings table with your own, and the catalog name with the one you chose when you got the listing.

## Governed agent access to Empirical intelligence

Installing Empirical MCP in Databricks creates a Unity Catalog connection and a governed MCP service in the catalog and schema you choose. From there, Genie Code or any other MCP client listed on the service page can use it.

Unity Catalog and AI Gateway put controls around that access:

- Scope.Tool selectors limit which Empirical tools an agent can call.
- Policy.Rate limits and service policies can be enforced on the server side, before a call leaves Databricks.
- Audit.Every tool call is recorded with the caller, the tool, the time, and the outcome in system tables, and policy denials appear in the audit log with the reason.

## EPSS in Lakewatch

Lakewatchis the Databricks security lakehouse, built directly on the Databricks Data + AI Platform. Legacy SIEMs charge by ingestion volume, so as telemetry grows, teams end up dropping data sources or cutting retention to stay on budget. Lakewatch stores security data at scale in open formats in your own cloud storage, governed by Unity Catalog, so teams can keep more of it for longer. Detections run directly on that data and surface as alerts for agents and human analysts to investigate.

Many of those alerts reference a CVE, such as an intrusion detection signature or an endpoint vulnerability finding. In a legacy SIEM, adding a feed like EPSS usually means one more ingest to pay for and maintain. Because Empirical's scores arrive through Delta Sharing as a Unity Catalog table, Lakewatch can add them to alert context without copying data or building a new pipeline. During triage, an AI agent or human analyst sees whether the vulnerability behind an alert is one attackers are likely to use. The same table can feed a detection-as-code rule that flags assets exposed to a CVE whose score just jumped, or raise the risk score on alerts tied to likely exploited CVEs. The security data, the exploitation intelligence, and the controls around both live in one place.

## Get started

1. FindEmpirical Security EPSS ModelonDatabricks Marketplaceand select Get instant access. The scores appear as a new shared catalog in your workspace, with the table empiricalsecurity.epss.
2. Join the scores to your own vulnerability findings with a query like the one above.
3. To add live intelligence for agents, find theEmpirical MCPlisting, select Install, and choose a catalog and schema for the service. Then sign in with your Empirical account from the service page and add the service to Genie Code.
4. To learn more about Empirical's global and environment-specific models, visitempiricalsecurity.com.

### What is EPSS, and how is it different from CVSS?

The Exploit Prediction Scoring System (EPSS) estimates the probability that a CVE will be exploited in the wild in the next 30 days. Each CVE gets a score between 0 and 1 and a percentile that ranks it against every other scored CVE. The Common Vulnerability Scoring System (CVSS) rates how severe a vulnerability would be if exploited and does not tell you whether attackers are using it. Used together, CVSS describes impact and EPSS describes likelihood.

[翻译失败，原文如下]

### How much does the Empirical Security EPSS Model listing cost, and how often is it updated?

The listing is free on Databricks Marketplace, and Empirical updates it hourly. Scores are delivered through Delta Sharing and appear as a Unity Catalog table in your workspace, so there is no file to download and no pipeline to maintain. FIRST publishes EPSS once a day, so the hourly listing can reflect a change in a CVE's exploitation picture the same day it happens.

### What is the difference between EPSS, Foundation, and Radiant?

EPSS is the free, public model that scores every published CVE on its likelihood of exploitation. Foundation is Empirical's commercial global model, which adds real-time telemetry on what is being exploited and outperforms EPSS and CVSS in Empirical's benchmarks against real-world exploitation. Radiant is trained and validated on a customer's own data to predict which exposures will be exploited in that customer's network. Foundation and Radiant are available to Empirical customers through the Empirical MCP listing.

### How does Databricks govern AI agent access to the Empirical MCP server?

Installing the Empirical MCP listing creates a Unity Catalog connection and a governed MCP service in the catalog and schema you choose. Tool selectors limit which Empirical tools an agent can call, and rate limits and service policies are enforced before a call leaves Databricks. Every tool call is recorded in system tables with the caller, the tool, the time, and the outcome. These controls align with DASF 70 in the Databricks AI Security Framework 3.0 and address the Excessive Agency risk (LLM06:2025) in the OWASP Top 10 for Large Language Model Applications.

### How do EPSS scores work with Lakewatch?

Because the scores arrive as a Unity Catalog table, Lakewatch can join them to alert context without copying data or building a new pipeline. During triage, an analyst can see whether the vulnerability behind an alert is one attackers are likely to exploit. The same table can feed a detection-as-code rule that flags assets exposed to a CVE whose score just jumped, or raise the risk score on alerts tied to likely exploited CVEs.

CybersecurityandNews

### Get the latest posts in your inbox

Subscribe to our blog and get the latest posts delivered to your inbox.

---

> 本文由AI自动翻译，原文链接：[Databricks Ventures invests in Empirical Security to bring exploitation prediction to the security lakehouse](https://www.databricks.com/blog/databricks-ventures-invests-empirical-security-bring-exploitation-prediction-security)
> 
> 翻译时间：2026-12-01 18:24
