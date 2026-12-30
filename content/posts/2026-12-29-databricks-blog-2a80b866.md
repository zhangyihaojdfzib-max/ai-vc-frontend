---
title: How a global trading firm runs real-time dashboards on 100x more data
title_original: How a global trading firm runs real-time dashboards on 100x more data
date: '2026-12-29'
source: Databricks Blog
source_url: https://www.databricks.com/blog/how-global-trading-firm-runs-real-time-dashboards-100x-more-data
author: ''
summary: '[翻译失败，原文如下]


  - A global trading firm moved its trading dashboards to Lakehouse//RT, and they
  now cover 100x more data in the same amount of time.

  - Tr...'
categories:
- 未分类
tags: []
draft: false
translated_at: '2026-12-30T08:56:04.455760'
---

[翻译失败，原文如下]

- A global trading firm moved its trading dashboards to Lakehouse//RT, and they now cover 100x more data in the same amount of time.
- Traders and quants can look at any time period and add their own metrics, without waiting on engineering.
- One copy of the data now serves real-time trading and historical research, and dashboard changes that took days now take hours.

For a proprietary trading firm, dashboards are the main way to see, minute by minute, whether its algorithms are performing. One such firm trades tens of thousands of products across many markets and venues, and its traders need to go from a high-level view down to a single product within minutes of an event. After moving its dashboards toLakehouse//RT, the firm now calculates results on demand, covering 100x more data in the same amount of time. One copy of the data serves both real-time monitoring and historical research.

### Precomputing every answer couldn't scale across tens of thousands of products

The firm started with a single dashboard on Postgres. It let traders break down trading activity by product, venue, and time, and drill into the numbers behind it. The dashboard had to reflect an event within a few minutes, and many views looked back over long periods, such as a product's performance over the past month. Postgres was fast enough, but every new customization added work, and it was hard to scale.

Two groups depend on these dashboards:

- Tradersmonitor how the trading system is performing in real time. With so many products and venues to cover, they start from a high-level view of whether things are on track, then drill down to investigate edge cases and incidents as they happen.
- Quantitative researchersuse the dashboards for historical analysis. But the original setup wasn't designed for year-long aggregations, so quants couldn't use the same dashboard as traders for their research.

When the firm adopted Databricks as its data platform, the team first rebuilt that dashboard as a classic pre-aggregated cube, calculating every metric across every possible dimension ahead of time, but only for preset time periods. Keeping the cube up to date took a large Spark cluster running almost nonstop, and it still wasn't fast enough. Activity also varies widely from product to product: some instruments trade constantly, while others may not trade for weeks but still need a monthly view. Precomputing every combination for that mix couldn't scale.

### Keeping real-time analytics on one platform

The team decided to stop precomputing and calculate results on demand instead, and began assessing options. A standard warehouse wasn't built for this workload. Rendering a single dashboard takes several queries for metrics, dimensions, pivots, and drill-downs, and with dozens of users working at once, those requests backed up behind concurrency limits. Planning overhead also added a few seconds to each view, which was too slow for a dashboard that needs to feel smooth.

ClickHouse was the alternative the team first considered for real-time analytics. Some team members had experience with it, and thought ClickHouse could handle the aggregations well. But as a data engineer at the firm explained, "It would be a separate tool on top of our data. We would have to move our data from the data lake to do it efficiently."

Instead, they tried Lakehouse//RT, which runs directly on the data the firm already keeps in Databricks. It fully met their needs, so they were able to avoid the data movement and synchronization a separate real-time serving layer would have required.

### Calculating answers on demand with Lakehouse//RT

Now each dashboard generates its queries when a user clicks, and Lakehouse//RT calculates the results, typically in under a second. Traders and quants are no longer limited to fixed time periods and can look at whatever period they need. They can also add their own custom metrics to a dashboard and get answers without waiting on engineering. "It really covers all our use cases," the data engineer said. "As we got rid of the precalculated cube, we saved on the compute to calculate it, and now we are more flexible."

Most of the engineering effort went into the data layout, not the engine. A pipeline joins and enriches the raw data, then builds summary tables, or rollups, at one-minute, five-minute, and hourly levels and stores them in Delta tables. The team manages liquid clustering and file organization so scans stay efficient and deletion vectors don't pile up. They didn't need to tune anything on the Lakehouse//RT side, and even on default settings, the team says the user experience is strong.

Trader dashboards and quants' historical research now run on the same summary tables. Each group uses its own warehouse, but there's only one copy of the data. Because data never has to move from the lake into a separate real-time store, there's no layer in between that can break.

![Illustrative diagram of the firm's architecture before and after Lakehouse//RT](/images/posts/ffea891c056b.png)

Illustrative diagram of the firm's architecture before and after Lakehouse//RT

### 100x more data at the same speed, with far less maintenance

The clearest result is how much work each dashboard click now does. On Postgres, a query mostly looked up totals that had already been calculated. With Lakehouse//RT, each click adds up the much more detailed data behind those totals, in real time. "When you click something on the dashboard, the query latency stayed the same, but the amount of data that we were able to process went up 100-fold," another data engineer said. Response times are in line with Postgres and an order of magnitude faster than a standard warehouse, and most dashboards stay under a second for almost any amount of data the team needs.

Concurrency changed the cost picture, too. "The economics of Lakehouse//RT make much more sense for BI use cases," the engineer noted. "With BI nowadays, you need to send a lot of small queries at the same time. You want to fetch all the filters, all the group-bys, all the nice things that make the UI and UX super convenient for the end user. With a normal warehouse, we would need to scale it up purely because of the number of queries we send. Now with Lakehouse//RT, we are fine with one warehouse that serves a lot of dashboards and all concurrent users, without bottlenecking the whole flow."

Operations got simpler, too. "Much less maintenance. I couldn't stress it more," the data engineer said. "The amount of maintenance that goes into all of our pipelines just drops significantly, because we don't have to engineer around latency." Because dashboards read the summary tables directly, data shows up as soon as it lands, and traders can spot trends and act on fresher numbers. Outages are easier to catch as well. With no extra pipeline between the raw data and the dashboards, if something looks off, the team knows to check the raw data first, so they can react to issues much faster.

### One copy of data for real-time and historical analytics

For the firm, the biggest change is architectural. Real-time dashboards and historical research now run on the same data in Databricks. Traders get fresher answers, quants can research across any time period, and engineers spend less time keeping pipelines running. "By unifying the storage for historical and real time, we dropped the complexity of the whole system significantly," one of the firm's data engineers said. "Before, it was a multi-day project to add one more column to this dashboard. Now an engineer can do it within a few hours, with one prompt to an agent."

For teams weighing a real-time analytics layer, a few lessons stand out:

[翻译失败，原文如下]

- Put the effort into data layout, not engine tuning.Most of the team's work went into how the summary tables are built and organized. They didn't need to tune Lakehouse//RT itself.
- Calculate on demand instead of precomputing.Dropping the precomputed cube removed a pipeline to maintain while giving users more flexibility.
- Keep one copy of the data.Serving real-time and historical work from the same tables means there's no second system to sync, and problems are easier to trace.

The team is already planning to take Lakehouse//RT to more of its workloads.

What is Lakehouse//RT?Lakehouse//RTis a real-time data warehouse that delivers low-latency, high-concurrency query performance. It runs directly on data in the lakehouse, so teams don't need to copy data into a separate serving system.

How does the trading firm use Lakehouse//RT?The firm's trading dashboards generate SQL queries when a user clicks, and Lakehouse//RT calculates the results from Delta tables at query time. Traders use the dashboards to monitor trading performance in real time, and quantitative researchers run historical queries on the same data.

What alternatives did the firm consider?A standard warehouse couldn't keep up with the number of dashboard queries running at once. The team also evaluated ClickHouse, which would have required moving data out of the firm's data lake and keeping a separate system in sync. Lakehouse//RT runs directly on the data the firm already keeps in Databricks.

Did the firm need to tune Lakehouse//RT?No. The team focused on data layout, including summary tables, liquid clustering, and file organization, and didn't need to tune anything on the Lakehouse//RT side.

What results has the firm seen?Dashboards cover 100x more data in the same amount of time, most queries return in under a second, and dashboard changes that took days now take hours. Pipeline maintenance has dropped significantly.

Customers,LakehouseandData Warehousing

### Get the latest posts in your inbox

Subscribe to our blog and get the latest posts delivered to your inbox.

---

> 本文由AI自动翻译，原文链接：[How a global trading firm runs real-time dashboards on 100x more data](https://www.databricks.com/blog/how-global-trading-firm-runs-real-time-dashboards-100x-more-data)
> 
> 翻译时间：2026-12-30 08:56
