---
title: 'Real-time speed, real-world results: What’s new in Lakehouse//RT'
title_original: 'Real-time speed, real-world results: What’s new in Lakehouse//RT'
date: '2026-12-14'
source: Databricks Blog
source_url: https://www.databricks.com/blog/real-time-speed-real-world-results-whats-new-lakehousert
author: ''
summary: '[翻译失败，原文如下]


  - Lakehouse//RT delivers low-latency, high-concurrency query performance directly
  on governed lakehouse data, without a separate real-tim...'
categories:
- 未分类
tags: []
draft: false
translated_at: '2026-12-15T21:25:50.143980'
---

[翻译失败，原文如下]

- Lakehouse//RT delivers low-latency, high-concurrency query performance directly on governed lakehouse data, without a separate real-time serving layer.
- New since beta: row-level security and column masks, spatial SQL, more drivers, broader SQL coverage, query result caching, and HIPAA support.
- Customers report up to 20x lower latency and 90% lower costs after moving off their separate real-time serving layers. Save 30% through January 2027.

Since launchingLakehouse//RTat Data + AI Summit 2026, over 1,000 organizations have used the new warehouse type to try real-time analytics directly on their lakehouse data. Teams are putting it to work in customer-facing applications, operational dashboards, and AI agents, bringing latency-sensitive workloads to the same platform where they already manage and govern their data. And they’re seeing serious results: up to 20x lower latency and 90% lower costs, all while eliminating the need for a separate serving layer that complicates architecture and governance.

Over the last few months, with feedback from beta users, we have shipped new features and performance improvements, expanded workload compatibility, and hardened the system for production-scale use.

## The challenge: why Lakehouse//RT exists

When weintroduced Lakehouse//RT, we laid out a fundamental tension in modern data architectures: organizations that need millisecond-level query responsiveness have historically been forced to bolt on separate real-time serving layers, creating data silos, synchronization headaches, and governance blind spots.

Lakehouse//RT eliminates that tradeoff. Powered by the Reyden engine, it delivers as low as 10ms query latency and up to 12,000 concurrent queries per second directly on your lakehouse data, with no data copying, no separate infrastructure, and fullUnity Cataloggovernance.

## Where Lakehouse//RT shines

Lakehouse//RT is purpose-built for workloads that demand speed and concurrency:

- Operational analytics:Real-time dashboards and monitoring that update as fast as your data arrives
- Application serving:Powering user-facing features (search, recommendations, personalization) directly from your lakehouse
- Observability and alerting:Sub-second queries over high-cardinality event data
- Customer-facing BI:Embedded analytics with the responsiveness end users expect
- AI agents:Fast, governed data access for agents that run many queries in parallel

These are workloads where traditional warehouses can introduce unacceptable latency, and where teams have historically been forced to maintain parallel systems. Lakehouse//RT brings them home to the lakehouse: one copy of data, one governance model, one platform.

## What's new in Lakehouse//RT

In partnership with our beta users, we have added new capabilities. The focus has been on running more of your workloads on Lakehouse//RT without changing your security model, your tools, or your queries.

- Row-level security and column masks.Unity Catalog ABAC policies, including row filters and column masks, now apply to real-time queries. You can serve multi-tenant applications from one governed copy of your data.
- More connectors.Connect through the SQL Statement Execution API, JDBC, Python, Node.js, Go, and ADBC drivers, or Power BI DirectQuery.
- Real-time spatial analytics.Spatial SQL, spatial joins, and H3 functions now run on Lakehouse//RT, up to 38x faster than a traditional cloud data warehouse with 50 concurrent users. Most existing spatial queries run unchanged.Read the geospatial benchmark blog.
- Broader SQL coverage.With new support for metric views, materialized views, streaming tables, SQL UDFs, VARIANT, full-text search, and collations, more than 99% of queries on supported tables succeed.
- Query result caching.Repeated queries, like dashboard refreshes, return instantly from cache. New queries run on the Reyden engine.
- High-compliance workloads.Lakehouse//RT can now support HIPAA compliance controls and other compliance certifications, so healthcare, financial services, and other regulated teams can run their real-time workloads on the lakehouse.

## Real-world results from customers

We can tell you Lakehouse//RT is fast, but our users say it better. Since the beta began, more than 1,000 customers have used Lakehouse//RT and over 140 have simplified their architecture by getting rid of their sidestack, while keeping their data governed and open. And that’s the real test of any system: how it performs on your workloads, with your data, under your concurrency patterns. Here's what 12 teams are seeing with Lakehouse//RT, all measured on their own workloads.

### Faster queries at high concurrency

Speed was the first thing users noticed. Fi cut query latency 20x to under 100 milliseconds. Anker Innovations saw 80%+ faster performance across thousands of concurrent users with near-zero queuing latency. FunPlus reports 2-8x faster queries, and Lupa Pets found it faster than anything else they've used to serve analytics, including querying their operational database directly.

![](/images/posts/bef7726ab1d2.png)

"When a dog gets out, every second counts, so our data has to move as fast as our alerts. Fi’s AI-powered GPS and Health Trackers help millions of dog owners keep their pets safe, and with Lakehouse//RT wecut query latency by 20x to under 100 milliseconds. That speed lets us power real-time behavior insights and geofencing alerts directly on the lakehouse, without maintaining a separate serving layer, so our team can spend less time on infrastructure and more time building for dogs and their owners.”

— Jonathan Bensamoun, CEO and co-founder of Fi

![](/images/posts/692d245cf212.png)

“Anker Innovations powers smart devices and consumer electronics used by over 200 million customers worldwide, and our BI dashboards need to keep pace with that scale. With more than two million queries running on Lakehouse//RT, we're seeing80%+ faster performancecompared to standard Databricks Serverless clusters with the same compute configuration—acrossthousands of concurrent users, with near-zero queuing latency. Previously, workloads requiring low-latency queries would rely on a separate query acceleration layer with its own duplicated data copy. Lakehouse//RT runs directly on the lakehouse instead, eliminating that extra layer and simplifying our analytics pipeline.

Before Lakehouse//RT, getting second-level performance on complex queries meant moving data out of the lakehouse into a separate acceleration layer. Now those same complex queries return in seconds directly on the lakehouse—zero data copying, zero extra infrastructure."

— William Sang, Director of Big Data, Anker Innovations

![](/images/posts/066ffe723dbc.png)

“As a global gaming company serving millions of players, FunPlus needs fast, responsive access to game insights. We're seeing2-8x faster query performancewith Lakehouse//RT, which lets us significantly improve query performance for AI and BI workloads.”

— Song Tao, Data Platform Architect, FunPlus

![](/images/posts/b6d08533c7d1.png)

"Lakehouse//RT makes multi-year analytics possible with fetch times measured in milliseconds. It’s faster than anything else we’ve used to serve analytics – even querying our operational database directly.The performance is blazing fast."

— Luca Schinnerl, Head of Data, Lupa Pets

### Lower cost and a simpler architecture

For many teams, the bigger win was what they no longer have to run. VisionHeight reports about a 90% cost reduction by removing their side stack. Aurasell reports a 10x improvement in infrastructure and cost efficiency. Arctic Wolf, nOps, and Vertex Games see a path to consolidating separate serving or analytics systems onto the lakehouse, with no data duplication.

![](/images/posts/dcfb0e59311b.png)

“Once we got Lakehouse//RT, it was very fast. No extracting data out, no maintaining infrastructure, and about a90% cost reduction. It all just works in Databricks now.”

[翻译失败，原文如下]

— Nitsan Daniel, CTO and Co-founder, VisionHeight

Read thefull VisionHeight case study here

![](/images/posts/fe1d46c92770.png)

“High query throughput is critical for our agentic workflows at Aurasell. Before Lakehouse//RT, reaching 200 queries per second required us to spin up several separate clusters, which added complexity. With Lakehouse//RT, a single small cluster easily sustained over 250 QPS whileexecuting queries 4-5x faster.

Beyond the10x improvement in infrastructure and cost efficiencyby consolidating clusters, the biggest win is architectural simplicity — we get the real-time performance we need directly in Databricks without having to move or index our data into external systems.”

— Srinivas Bandi, CTO, Aurasell

Read theAurasell case study here

![](/images/posts/420d062502b1.png)

“Arctic Wolf protects more than 11,000 organizations and processes over 10 trillion security events every week, with data and AI workloads growing rapidly. Operating at this scale requires continuous optimization and a focus on engineering efficiency across our platform. By partnering with Databricks, our early exploration of Lakehouse//RT has shownup to 4x lower latency on key workloads, giving us confidence that we can simplify our architecture byconsolidating low-latency serving and analytics on a single platformwhile continuing to deliver the performance, reliability, and scale required by modern cybersecurity operations.”

— Shiladitya Sircar, VP Engineering (Data Platform), Arctic Wolf

![](/images/posts/b02532f87393.png)

"Anyone would know that trying to move over 380 terabytes of data around to different platforms is a nightmare, and it's expensive. With Lakehouse//RT, we getreal-time capabilities with zero change to the underlying data."

— Jordan Stein, Director of Engineering, nOps

Read the fullnOps case study here

![](/images/posts/171c0834a4ec.png)

"For a mobile gaming studio like Vertex Games, understanding player behavior quickly is what drives better games. Lakehouse//RT delivered5x faster performanceon our analytics queries, which puts us on a path to retire our external analytics platform andrun everything natively on Databricks."

— Cui Yan, Data Engineering Manager, Vertex Games

### Apps, agents, and specialized workloads

Lakehouse//RT is also changing what teams build on their lakehouse data. Block reports materially improved database responsiveness for sellers, plus new AI-powered insights and reporting. CipherOwl is on a path to serve its AI agents directly from the lakehouse, with point lookups completing in under 130 milliseconds. Ordnance Survey is leveraging Lakehouse//RT for its most demanding geospatial workloads, with up to 9x lower median latency on point lookups and up to 13x higher throughput.

![](/images/posts/914f56a9b750.png)

“At Block, we build technology that gives Square sellers the intelligence they need to understand their businesses and make informed decisions. Delivering that intelligence depends on fast, responsive access to data.

In our testing, Lakehouse//RT, powered by Reyden, hasmaterially improved database responsiveness, strengthening seller experiences available today, andenabling new AI-powered insightsand reporting capabilities.”

— Willem Avé, Head of Product at Square

![](/images/posts/b2dd9965ba60.png)

"CipherOwl builds AI agents for onchain financial crime that help investigators trace crypto funds and uncover compliance risks in real time. In our testing, Lakehouse//RT delivered up to8x faster query performanceon our blockchain transaction lookups, with point lookups completing inunder 130 milliseconds. We're now on a path to serve our AI agents directly from the lakehouse instead of copying data through multiple serving databases, which simplifies our architecture and keeps everything governed in one place."

— Zhanwu Xiong, Software Engineer, CipherOwl

![](/images/posts/2c6385b99d4b.png)

"Lakehouse//RT is helping us explore a much simpler architecture for serving demanding geospatial workloads directly from our lakehouse. In our testing, it delivered up to9x lower median latencyon point lookups, up to6x faster national spatial queriesand up to13x higher throughputat the same concurrency. That gives us the potential to reduce the need for separate serving infrastructure while keeping our data on a single governed platform."

— Joe Easley, Solution Architect, Ordnance Survey

## What's coming next

As with all Databricks products and solutions, we’re continuously improving based on user feedback. Here's what we're building next:

### Expanded query options

Lakehouse//RT is coming to Genie One, so business users can ask questions in natural language and get real-time answers. Support for Sigma and other BI tools follows, along with Terraform and API support for managing warehouses as code.

### Even more SQL coverage

We're continuing to expand SQL support, including recursive CTEs and more metric view patterns, so more of your existing queries run on Lakehouse//RT without changes.

### Fresher data, in seconds

Next, we're shortening the time from when an event happens to when you can query it. Ingest with Zerobus, transform in your pipelines, and query on Lakehouse//RT, all within seconds and on one platform.

### Higher concurrency

For the most demanding applications, a high-concurrency mode arriving in early 2027 will scale to 20,000 QPS.

## Get started with Lakehouse//RT

Lakehouse//RT is now broadly available across regions and clouds. Any Databricks customer can turn it on, with no waitlist and no approval process.

### Get up and running in three steps

1. Turn on the preview.In your workspace, open Previews andenable Lakehouse//RT.
2. Create a real-time warehouse.Choose a size from Small to X-Large. Autoscaling adds compute as concurrent queries grow, and auto-stop shuts down idle warehouses so you aren't paying for unused time.
3. Run your queries.Start with your most latency-sensitive dashboards, applications, or APIs. Connect through AI/BI dashboards, the SQL editor, Power BI, or the JDBC, Python, Node.js, Go, and ADBC drivers. Then compare P50, P95, and P99 latency against your current setup.

### Save 30% through January 2027

You get a30% promotional discounton Lakehouse//RT through January 31, 2027. It's applied automatically: your workloads are billed at 30% fewer DBUs. Your existing contract discounts still apply on top of the promotion. That makes now the best time to move your latency-sensitive workloads and see the price-performance on your own data.

Real-time analytics no longer needs a separate system, a second copy of your data, or another governance model. With Lakehouse//RT, it runs where your data already lives. We can't wait to see what you build.

What is Lakehouse//RT?

Lakehouse//RT is a real-time warehouse type on Databricks that runs low-latency, high-concurrency SQL queries directly on your governed lakehouse data. It's powered by the Reyden engine. You don't need a separate real-time serving layer or a second copy of your data, and Unity Catalog governance still applies.

What's new in Lakehouse//RT?

New capabilities include row filters and column masks through Unity Catalog ABAC policies, spatial SQL and H3 functions, more drivers, broader SQL coverage, query result caching, and high-compliance workload support including HIPAA. Together they let you run more of your workloads on Lakehouse//RT without changing your security model or tools.

What workloads is Lakehouse//RT built for?

Lakehouse//RT is built for workloads that need speed and concurrency. These include operational analytics, application serving, observability and alerting, customer-facing BI, and AI agents that run many queries in parallel.

Lakehouse,Data WarehousingandReal-Time & Streaming Data

---

> 本文由AI自动翻译，原文链接：[Real-time speed, real-world results: What’s new in Lakehouse//RT](https://www.databricks.com/blog/real-time-speed-real-world-results-whats-new-lakehousert)
> 
> 翻译时间：2026-12-15 21:25
