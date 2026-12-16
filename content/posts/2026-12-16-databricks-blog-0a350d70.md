---
title: Building Databricks’ cross-cloud billing and rating engine
title_original: Building Databricks’ cross-cloud billing and rating engine
date: '2026-12-16'
source: Databricks Blog
source_url: https://www.databricks.com/blog/building-databricks-cross-cloud-billing-and-rating-engine
author: ''
summary: '[翻译失败，原文如下]


  - Databricks’ cross-cloud billing and rating engine processes billions of daily
  usage events across AWS, Azure and Google Cloud to delive...'
categories:
- 未分类
tags: []
draft: false
translated_at: '2026-12-16T13:03:32.156174'
---

[翻译失败，原文如下]

- Databricks’ cross-cloud billing and rating engine processes billions of daily usage events across AWS, Azure and Google Cloud to deliver one consistent bill.
- We replaced third-party billing with Delta Lake, Structured Streaming and a transactional store — using composable operators and append-only corrections.
- In production, the engine maintains five-nines reconciliation accuracy and has shortened monthly accounting close by 25%.

Every Databricks customer expects one bill, even when their usage spans AWS, Azure, and Google Cloud. Behind that bill are billions of usage events, priced against contracts negotiated one customer at a time. Turning that usage into dollars is called rating, and it has to be exact: a retry cannot charge twice, and a contract change after invoice time has to be traceable.

That is the billing side of Ion Stoica’sSky Computingvision: one platform, not three providers with different definitions of usage. The same usage should be measured, priced, and billed consistently no matter which cloud it ran on, which product produced it, or which deal applied.

To make that work, we built Databricks Billing and Rating (DBAR): one engine that meters, rates, and bills usage across every cloud, product, and deal, reconciling contracts and usage with 99.999% accuracy. This is how we built it.

## How usage becomes a bill

Before getting into why we built DBAR and how it works, it helps to see how a single piece of usage becomes a bill.

Suppose a customer has committed to spend $1 million this year and has a 10% negotiated discount. A rawmeteringevent arrives saying the customer used 100 units of a product with a list price of $1 per unit. Billing first turns that raw event into a normalized usage record.Ratingis the step that turns usage into money: $100 at list price, $90 after the negotiated discount.

If a $10creditapplies, the amount the customer owes becomes $80. If the customer has committed spend available, that $80 draws down thecommitmentbalance.

Sometimes the contract changes after usage has already been billed. Suppose the discount should have been 20% starting two months earlier. The old $80 record cannot simply be overwritten, because it may already be on a customer bill. Instead, the billing system records acorrection: reverse the old $80 and append the corrected $70. Theledgerkeeps the original amount, the reversal, the corrected amount, and the reason for the change together.

These rules are simple in one example. At Databricks scale and contract complexity, they exposed the limits of the third-party billing system we started with.

## Why we built billing in-house

We started with third-party billing software and eventually hit three problems it could not model cleanly:

- Custom deal terms could not be composed. Customer contracts combine commitments, credits, discounts, promotions, marketplace billing, and direct billing in different ways, and they evolve constantly. Third-party billing software couldn't be extended to express new deal structures without a workaround.
- Corrections were not traceable.When the terms behind a bill changed after the fact and a number had to be corrected, there was no deterministic way to replay what happened and explain the difference. A revenue system at Databricks scale cannot run on best effort.
- Marketplace billing fragmented the bill.Some usage was billed directly by Databricks, while other usage was collected through AWS, Azure, or Google Cloud marketplaces. The third-party system modeled those as separate billing paths, but customers still expected one consistent bill.

We needed determinism, exactly-once financial semantics, near-real-time visibility, and headroom for another 10–100x of growth—all at once and at Databricks scale. Traffic had already grown 10x in three years alongside more than 80% year-over-year growth. We stopped bending third-party billing software to fit and built an in-house billing and rating engine.

## Architecture: the path one usage record takes

![image2.png](/images/posts/be2deb23d8a6.png)

At a high level, DBAR is a set of streaming pipelines and service endpoints that turn raw metering data into invoice-ready output. It's fast enough to show usage in near-real time and strict enough to close the books on. The easiest way to understand the system is to trace a single usage record from arrival to invoice.

A metering event arrives, is deduplicated, and is persisted. From that point on, the raw facts are immutable. Per-cloud adapters normalize each cloud's metering into one canonical record, so rating treats the cloud as a field on the record rather than a separate code path. The cloud still carries meaning as data: it determines which commitment a dollar can draw from and which channel collects payment (AWS, GCP, or Azure Marketplace, or a direct Databricks invoice).

Contract Managementresolves the contract terms that apply to that usage: the customer’s plan, negotiated rates, discounts, credits, and any active commitment. TheRating Engineuses those terms to calculate price times quantity. It multiplies the applicable rate by the metered quantity, applies discounts and credits, and draws down commitments to produce the amount the customer owes.Invoice aggregationcombines rated usage and contract schedules into draft invoices, which finalize and push to payment. When something changes after the fact, theCorrection Pipelineis the single governed path that retracts and restates it.

That flow runs on two substrates. The high-volume rating path—metering, rating, and invoice aggregation—runs on the Lakehouse. These stages touch every usage record and process billions of append-only records a day, making the workload columnar and scan-heavy. The Lakehouse fits that pattern: Delta provides ACID writes and replayable history, while Structured Streaming drives continuous updates.

Contract and invoice state have the opposite shape. The volume is smaller, but the data is frequently mutated and read by key—for example, when amending a contract or atomically drawing down a commitment. An online RPC layer backed by a transactional store serves this path. The Lakehouse is optimized for append-only scans rather than high-rate point updates, while drawing down a commitment is a read-modify-write operation that must be atomic. Two concurrent draws cannot both spend past the same balance. Row-level transactions in the transactional store provide that guarantee.

That streaming substrate is also why visibility is near-real-time: each stage is a Structured Streaming query reading the prior stage's Delta table on a roughly one-minute trigger, so usage flows through continuously and rated spend is visible within minutes of accruing — well before it lands on a monthly invoice.

Two properties support another 10–100x of growth. Metering volume is the part that grows, and it is append-only and partitioned by the billing key, so it scales horizontally. Adding cluster capacity allows Structured Streaming to absorb more load, micro-batch by micro-batch. Writes that mutate shared state cannot scale in the same way, so we aggregate on the high-volume side and touch transactional state only with the aggregate.

This design makes one deliberate tradeoff. We keep versioned history and replay rather than mutate state in place, spending extra storage and compute in exchange for being able to reproduce any number we have ever produced.

## Rating as a pipeline of composable operations

DBAR’s rating engine is not a single pricing function. It is a sequence of small operators, each responsible for one step and testable on its own. That structure allows us to add a new deal rule without changing the engine itself.

The operators run in sequence, and the sequence itself is configurable: depending on the context, operators can be reordered, inserted, or removed. A representative run follows the economics of a bill from top to bottom:

[翻译失败，原文如下]

1. Calculate list-priced cost
2. Apply discounts
3. Apply credits
4. Draw down commitments
5. Produce finalized rated usage

Every operator has the same shape. It takes a group of usage records that share a billing key, and returns those same records, each marked as a success or an error. The engine applies the operators as a fold. It walks the operator list and feeds each operator's successful output into the next, while errored records are set aside so that one invalid record does not block the rest of the batch.

This structure is what gives us both maintainability and launch velocity. Landing a new promo type, an add-on, or a contract mechanic, usually means adding one operator to the sequence or resequencing/modifying an existing one, instead of threading a new branch through a thousand-line function. Because each operator is a pure transform over its input, we can test it in isolation by seeding one record, running the operator, and checking what it emits.

## How retries avoid double-billing

A retry is normal in distributed systems. In billing, a retry cannot create a second charge. DBAR uses two idempotency layers: one for usage records and one for money-moving service requests.

Every metering event receives a unique ID upstream. Each pipeline stage enforces deduplication when writing to its Delta table, using that ID as the immutable key. If the ID already exists, the stage writes nothing. Replaying an event therefore cannot count the same usage twice.

Service operations such as issuing an invoice or drawing down a commitment carry an idempotency token. The transactional store saves the token and the computed update in one transaction. If the request is retried with the same token, the service returns the stored result instead of running the operation again.

Together, these two layers ensure that each unit of usage is counted once, no matter how many times a stage or request is retried. They also make the result deterministic: run the same immutable inputs through the same operator sequence and the rated amount does not change.

## Corrections: changing the past without a second source of truth

Some billing changes occur after the invoice has already been issued: a contract amended so that the new terms apply starting two months earlier, a negotiated rate corrected, or a deal reclassified. The amount already produced is now wrong, but updating the rated row would create a worse problem. The customer was billed using the original amount. Overwriting it would make the database disagree with the invoice and destroy the history needed to explain what changed.

A correction is instead a governed, automatic operation. When someone makes a backdated edit, such as moving usage to the corrected contract, adjusting a commitment, or changing a negotiated price, the system records a correction scoped to exactly what changed: the affected customer, time window, and products. It does not re-rate everything blindly.

![image1.png](/images/posts/c78989c02a0a.png)

The correction pipeline then selects the usage in scope and generates retract-and-restate events. It does not bill them itself. Those events flow back through the same path as everyday usage: the rating engine restores the credits and commitment the original consumed, re-rates on the new terms, and draws down again on the restated amount, and invoicing reverses the original charge and bills the restated one before payment follows. Corrections run through the same pipeline as everything else, which means there is only one engine and one answer.

Because every stage only appends, the billing ledger retains the whole chain of original, reversal, and restatement, each entry tagged with who changed it and why. The ledger is the append-only record of every amount we have rated and billed. And because the pipeline runs continuously, a backdated edit turns into a corrected number within minutes through a governed, auditable pipeline, rather than waiting for a manual month-end adjustment.

## How we verified every number — before and after launch

Before moving live billing to DBAR, we ran it in parallel with the existing system for three months. Both systems received the same inputs, and we compared rated usage, invoices, commitment drawdowns, and the other numbers that mattered. We cut over each part of billing only after DBAR matched the source of truth or after we understood exactly why it did not. We moved live billing onto DBAR with no customer-impacting incident.

After the cutover, there was no legacy system left to compare against, so we replaced that check with diff replay. Every code change runs the pipeline over a fixed set of inputs and compares the output with a known-good baseline. An unexpected difference fails the build. An intended difference, such as a new product or pricing change, is reviewed before the baseline is updated. No billing number changes without someone seeing the diff.

## Results

Since cutting over, DBAR has run in production with zero customer-impacting incidents. Cross-cloud consumption now runs through one rating system, and monthly accounting close has shortened by 25%.

The engineering metrics:

- Billions of metering events ingested per day
- Tens of millions of aggregated billable-usage records rated daily
- P90 rating latency measured in minutes
- Five-nines reconciliation accuracy, validated against the legacy system before cutover
- Four-nines internal availability SLO

Day to day, the work has moved away from manual reconciliation and reactive firefighting toward automated validation, observability, and governed corrections. The system also no longer depends on tribal knowledge to operate.

## Takeaways

A few principles held across every part of DBAR:

- Compose the system from small operators rather than one large function. The same pattern repeats at every level of DBAR: the pipeline is a sequence of decoupled streaming stages, and rating within it is a sequence of single-purpose operators.
- Keep the service stateless and let the database enforce consistency. Any DBAR replica can handle requests and retries. Durable state lives in a transactional store, with row-level transactions preventing concurrent draws from exceeding the available commitment.
- Never change a financial fact in place — append and replay. Exactly-once writes and retract-and-restate corrections both come from this discipline, and it is what lets us reproduce and explain any number.
- Keep the variation in the data, not the code. Cloud, deal type, and commercial program ride on the record, and the engine reads them instead of branching.

DBAR turned billing from cloud-specific logic into a shared rating fabric. That is what makes One Dollar, Spend Anywhere real.

We're building the next generation of these systems, and we're hiring. If financial-grade infrastructure at this scale sounds like your kind of problem, come build it with usdatabricks.com/careers.

### How does Databricks produce one consistent bill across AWS, Azure and Google Cloud?

Per-cloud adapters normalize raw metering from AWS, Azure and Google Cloud into one canonical record, so Databricks’ rating engine treats cloud as data rather than separate code paths. The cloud field still determines which commitment a dollar draws from and whether a cloud marketplace or direct Databricks invoice collects payment.

### Why did Databricks build a billing and rating engine in-house?

Databricks built billing in-house because third-party software could not compose custom deal terms, trace corrections deterministically or unify marketplace and direct billing into one bill. With traffic already up 10x in three years alongside more than 80% year-over-year growth, the team needed exactly-once financial semantics, near-real-time visibility and headroom for another 10–100x of growth.

### Why can’t one database handle both usage rating and contract state?

[翻译失败，原文如下]

Metering and rating are append-only and scan-heavy, while contract edits and commitment drawdowns require atomic point updates. Databricks runs billions of daily usage records on Delta Lake and Structured Streaming for horizontal scale, and relies on row-level database transactions to keep concurrent draws from overspending a balance.

### How does idempotency prevent retries from double-billing?

Combining event-level deduplication with transactional idempotency tokens ensures every usage event and money-moving request is applied once, regardless of retries. In Databricks’ engine, each pipeline stage deduplicates metering events by upstream ID when writing to Delta tables. Service calls like invoicing and commitment drawdowns save an idempotency token with the update in one transaction, returning the stored result on retry.

### How do retract-and-restate corrections handle backdated contract changes?

Retract-and-restate corrections reverse the original billed amount and re-rate under the new terms through the same rating pipeline as everyday usage, rather than editing past records in place. Each correction is scoped strictly to the affected customer, time window and products so nothing is re-rated blindly. Because every stage is append-only, the ledger preserves the original charge, reversal and restatement along with who changed it and why.

Best Practices

### Get the latest posts in your inbox

Subscribe to our blog and get the latest posts delivered to your inbox.

---

> 本文由AI自动翻译，原文链接：[Building Databricks’ cross-cloud billing and rating engine](https://www.databricks.com/blog/building-databricks-cross-cloud-billing-and-rating-engine)
> 
> 翻译时间：2026-12-16 13:03
