---
title: How we swap the Paxos quorum behind every Lakebase Postgres commit
title_original: How we swap the Paxos quorum behind every Lakebase Postgres commit
date: '2026-12-17'
source: Databricks Blog
source_url: https://www.databricks.com/blog/how-we-swap-paxos-quorum-behind-every-lakebase-postgres-commit
author: ''
summary: '[翻译失败，原文如下]


  - Every commit in Lakebase Postgres is confirmed by a Paxos quorum of safekeepers
  spread across three availability zones. Losing one node...'
categories:
- 未分类
tags: []
draft: false
translated_at: '2026-12-18T07:37:04.131669'
---

[翻译失败，原文如下]

- Every commit in Lakebase Postgres is confirmed by a Paxos quorum of safekeepers spread across three availability zones. Losing one node doesn't lose committed data, but the lost node still has to be replaced so the database doesn't stay one failure away from being unable to accept writes.
- Replacing a member of that quorum is a consensus problem. We use joint consensus with versioned membership: during the switch, every commit needs a majority of both the old and new sets. The old set retires only once the new majority has caught up on every WAL record that might already be committed.
- The Storage Controller coordinates the migration, not the Postgres compute. We can drain or rebalance safekeepers without restarting active databases or waking up ones that have scaled to zero. Idle timelines can also be detached to object storage entirely.

In Lakebase Postgres,high availability starts in storage.Every commit is written to a quorum ofsafekeepersbefore it returns to the client. Safekeepers are the storage nodes that hold Postgres's write-ahead log (WAL), and each database's safekeepers are spread across availability zones. Losing a machine, or even a whole zone, doesn't lose committed data. Together with redundant pageservers, which serve database pages, this makes storage in Lakebase Postgres zone-redundant whether or not you turn onhigh availability for compute.

With three safekeepers, a database can keep committing while one of them is down. But at that point, it can no longer tolerate another failure. To restore redundancy, we need to replace the missing safekeeper while the database is still serving writes. Failures aren't the only reason to replace one, either: hosts need patching, hardware is retired, and load has to be rebalanced.

For a stateless service, replacing a machine is routine: bring the service up somewhere else and carry on. For the machines that hold a database's write-ahead log, it's anything but routine, especially since each safekeeper holds the WAL for many databases at once.

A safekeeper can fail, a network partition can leave two writers with different views of the membership, or the entire cluster can go down halfway through the switch. The hard part isn't copying bytes. It's changing who gets a vote on each commit while transactions keep committing. Get the handover wrong and two writers can each believe they have a quorum, leaving two valid but conflicting histories of the same database.

The lakebase architecture adds another constraint. In Raft and in many Multi-Paxos systems, the membership change runs through the consensus leader and is recorded in the consensus log. In Lakebase Postgres, that leader is the Postgres compute, and many computes arescaled to zero.We didn't want to wake up or restart every database just to replace one machine.

So we took the change out of the leader's hands. Safekeeper live migration is driven by a separate service, the Storage Controller. It puts membership changes in order itself, outside the consensus log, and carries each one out directly against the safekeepers, using joint consensus. A database that has scaled to zero stays asleep while its WAL moves to a new set of safekeepers; a running one follows along without restarting. At every step, the migration keeps the promise that matters most: no committed WAL record is ever lost.

## How writes work in Lakebase Postgres

Lakebase Postgres is a serverless Postgres, availablevia Databricksand viaNeon. It's built on thelakebase architecture, which separates compute from storage and keeps long-term data in cloud object storage. The storage engine isdescribed here.

The core principle of this architecture is thatPostgres's write-ahead log (WAL) defines the database. The WAL captures every change to the database, and the database can be fully rebuilt from it. Every other part of the system relies on this, including the pageservers (the storage nodes that turn the WAL into the database pages Postgres reads) and object storage. That makes agreeing on exactly the right WAL sequence, even when failures happen, the most critical consensus problem in Lakebase Postgres.

![The Lakebase write path. Compute streams WAL to a set of safekeepers spread across availability zones, and a transaction commits once a majority has persisted it.](/images/posts/ba4f22b081c5.png)

If we follow a single write through the system, it starts in thecompute, which runs Postgres, serves queries, and produces WAL. The compute keeps no persistent local state: everything it needs to remember lives in storage. That's what lets Lakebase Postgres computes scale to zero.

Inside the compute, a component called theWAL proposerstreams each new WAL record to a set of safekeepers, which persist the WAL and agree on which records are committed. Postgres reports a transaction as committed once a majority of them has persisted it. With the default set of three, that's two.

We call the WAL history of a database branch atimeline(Lakebase can branch a database instantly; for this post, think of a timeline as one database's WAL), and each timeline gets its own set of safekeepers, spread across availability zones. The timeline is also the unit that moves when that set changes. TheStorage Controller, the scheduler for storage, decides which safekeepers host each timeline and coordinates any change to that set.

The majority quorum is what makes the write path durable. This is the D in ACID (durability): once Postgres confirms a transaction to the client, that transaction survives a node failure. The quorum also lets the database keep running while a minority of its safekeepers is unavailable, for example after a hardware failure or while a new safekeeper version rolls out.

Agreeing on the WAL also means agreeing on who writes it. Normally one compute writes to a timeline, but two can be alive at once: a new compute may start while the old one, cut off by a network partition, is still running. Each may believe it is the writer; what must never happen is that they commit conflicting WAL. Safekeepers rule that out with a Paxos protocol that elects one WAL proposer for a term, a leadership epoch that only increases. A proposer has to collect votes from a majority before it can append and commit WAL. A safekeeper refuses messages from an older term, and moves to a newer term when it sees one. Once a newer proposer is elected, anything the old one may ever regard as committed is already part of the new one's history. Any two majorities of a fixed membership overlap, so at least one safekeeper always carries what it learned from one election or commit into the next.

Importantly, we run the Paxos election once per term, not on every transaction commit. Once elected, the proposer streams WAL to the safekeepers, and each commit only has to wait for a majority to persist its WAL. There's no additional election round on the commit path.

Safekeepers are built to get WAL onto disk as fast as possible, which is normally all a commit waits for. Once the WAL is durable, pageservers take over, asynchronously and off the commit path. They ingest the WAL, build an index that makes database pages quick to read, and store the long-term history in object storage. That lets them rebuild any database page at any requested log sequence number (LSN), Postgres's byte position in the WAL stream. Safekeepers hold only the tail of the WAL that hasn't reached object storage yet. That keeps the fleet needed for consensus cheap to run, and migrations fast.

## You can't just swap a member of a Paxos quorum

Suppose a timeline lives on safekeepers A, B, and C, and we want to replace A with D.

It's unsafe to simply update a service-discovery list from {A, B, C} to {B, C, D}. A proposer still using the old list could commit through A and B, while another proposer using the new list commits through C and D. Those two majorities don't overlap, so both writers could believe they had a quorum.

[翻译失败，原文如下]

![Two non-overlapping quorums can independently confirm conflicting transactions. In this example, a bank confirms $1,500 in transfers from an account that only holds $1,000.](/images/posts/c610b9d23ffe.png)

Here's why that's bad. Suppose a customer has $1,000 in their bank account. A stale compute that hasn't noticed the membership change processes a transfer of $750 to Bob and commits it at LSN 42 through A and B. At the same moment, the new compute processes a transfer of $750 from the same account to Alice and commits it at LSN 42 through C and D.

Both computes see a balance of $1,000, so both transfers pass the balance check. Both have a quorum, and both report success to the application. The bank has now confirmed $1,500 in transfers from an account that only held $1,000.

Each WAL history is internally consistent, but the two contradict each other. Whichever history the system chooses to keep, one transaction that was already confirmed as committed disappears.

Stopping writes during the swap would avoid most of the race, but it would turn routine storage maintenance into downtime for users, and in some failures it isn't even possible. Additionally, the migration must be resilient to failuresduring the migration itself. A process restart, a network outage, a stale compute cut off by a network partition, or another safekeeper going down can all happen halfway through. At every point, the system must be able to answer two questions: which membership is the current one, and when is it safe to switch to a new one?

The challenge is to hand over authority without ever letting the old and new memberships make independent decisions.

## Doing it right, part 1: versioning configurations

Compared with, say, fusion power, membership change is a solved problem. Solved multiple times, in fact, and described in the literature from both the theoretical and the engineering side. Still, it takes a while to get your head around.

Start with the first question: which membership is the current one? Every component must be able to tell, including components that are stale, cut off by a network partition, just restarted, or racing each other. The current membership is always the latest one, so memberships need an order.

We get that order by making the membership an explicit configuration and versioning it with a counter, the generation, which goes up with every change. Distributed systems call such a counter a logical clock: machines can't trust each other's wall clocks, so they number events and ask which number is higher. The idea dates back toLamport's 1978 paper. Paxos terms, which we met earlier, are another logical clock.

The Storage Controller decides the order, in its own database, but no component has to look the configuration up there. Instead, a newer configuration spreads: each member that receives one moves to it, and safekeepers refuse to work with any other.

Every timeline has a membership configuration with three fields:

1. Generation: a number that only increases
2. Current set: the safekeepers that currently hold the timeline
3. New set: the safekeepers it's moving to. This field is only present during a migration

Generations fence off old configurations.The generation works as a fencing token. A newer generation supersedes every older one, and two different configurations never share a generation. Safekeepers persist the configuration and refuse vote requests and WAL from any generation other than their own.

Generations come before terms.They add a second dimension to terms: the term answers "who is the current writer?", and the generation "who are the current members?". The members elect the writer, so they have to be settled first. On every received message, a safekeeper checks the generation first, and only then the term.

Compare-and-swap gives every change a single order.The Storage Controller keeps the authoritative configuration in a strongly consistent database. It changes the configuration with an atomic compare-and-swap (CAS): write the next value only if the previous value is still the one we expect. Two concurrent migration attempts can't both create the next generation, so configuration changes have a single durable order even if several controller instances race.

So versioning settles which configuration wins whenever components disagree: the newer one. It can't make them all switch at the same moment, though. Each learns about a new configuration in its own time, so for a while some of them still act on the old one. That leaves the second question: when is it safe to switch to a new one?

## Doing it right, part 2: the switch barrier

If the Storage Controller jumped straight from a generation with {A, B, C} to one with {B, C, D}, we'd be back to the naive swap. For a moment, a proposer that has seen the new generation and one that hasn't yet could each commit through majorities that don't overlap.

So a safe switch has two phases: the new configuration is announced first, and the switch completes only once two conditions hold, in this order. Together they form a barrier:

1. The old configuration is fenced.A majority of the old set learns about the switch, so that nothing can be committed through the old configuration alone. Without this, a stale proposer keeps committing through {A, B}: the bank example all over again.
2. Then the new majority catches up.Once the old configuration is fenced, we can tell how far it could have committed. Before the switch completes, a majority of the new configuration must have all of that WAL. Without it, a confirmed transfer can quietly disappear. Say it was committed on A and B only. {C, D} is a majority of the new set, but if D has no copy yet and C lags behind, a writer elected through C and D never sees the transfer.

Here's how live migration meets both conditions. The step "Fence the old configuration" below establishes condition 1, and the generation check keeps it: fenced safekeepers never go back to the old generation. Meanwhile,joint consensusapplies for a short period: every election and every commit needs a majority of the old set and a majority of the new one. That keeps writes going during the migration, and it means anything committed from then on is already on a majority of the new set. What's left for condition 2 is the WAL the old configuration committed alone, before the fence, and the step "Wait for the new quorum to catch up" makes sure the new set has it.

![Joint consensus. During the joint stage, a commit needs a majority of the old set and a majority of the new set. B and C belong to both.](/images/posts/56c6dceaac3b.png)

## The migration algorithm

Take a migration from {A, B, C} to {B, C, D}: Phase 1 enters the joint configuration, and Phase 2 finalizes the new one.

![The migration in seven steps. Writes keep flowing throughout, pausing only briefly when the WAL proposer switches configuration.](/images/posts/8d36adb8461e.png)

### Phase 1: establish joint consensus

1. Create the joint configuration.The Storage Controller uses CAS to write a new generation whose current set is {A, B, C} and whose new set is {B, C, D}.

2. Fence the old configuration.The controller sends the joint configuration to a majority of the old set. Once that succeeds, a proposer using only the old generation can no longer collect an old-set majority: every possible old majority intersects the majority that has moved forward to the next generation. From the safekeeper responses, the controller records a sync position, a conservative upper bound on how far the old configuration could have committed WAL.

[翻译失败，原文如下]

3. Seed the new member.Safekeeper D pulls a copy of the timeline from the old set. Writes may still be arriving at this point, so D can be slightly behind by the time the copy finishes. We don't need to copy the whole WAL history, though: pageservers continuously ingest WAL and store the result in object storage such as Amazon S3, Azure Blob Storage, or Google Cloud Storage, and WAL that has made it there isn't needed anymore. So only the most recent records, which pageservers haven't uploaded yet, have to be copied to the new safekeeper. This usually takes well under a second.

4. Make D reachable.Once D has its copy, the controller gives the compute-management service the addresses for {A, B, C, D}, so compute can connect to every member of either set. Its timing affects only how soon writes can use D, not safety: votes count only from members of the configuration, whatever addresses compute has.

5. Wait for the new quorum to catch up.The controller does not finalize until a majority of {B, C, D} has reached the sync position. Copying the timeline starts the transfer; proving that the new majority has caught up is the safety condition. The controller also raises the new set's term to the highest one the old majority reported, so that two writers can never be elected with the same term, one in each configuration.

![The sync position. The old set can only be retired once a majority of the new set has caught up to it.](/images/posts/d1a7815b278d.png)

Once the WAL proposer has learned the joint configuration, every new election and commit needs both an old-set majority and a new-set majority. In this example, B and C form a majority of both sets, so WAL can continue flowing during the joint period even if A is unavailable.

The switch itself has a small cost: commits pause briefly while the WAL proposer moves to the new configuration. That's not a Postgres or compute restart: client sessions stay connected. Avoiding a compute restart is what makes live migration suitable for planned maintenance and rebalancing without downtime.

### Phase 2: make the new set authoritative

6. Commit the final configuration.Once the sync condition holds, the Storage Controller does another CAS. It writes the next generation with {B, C, D} as the current set and no new set.

7. Publish and reconcile.The controller sends the final configuration to a majority of the new set and tells the compute-management service that compute no longer needs A. A background reconciler loop removes the timeline from A if it becomes reachable.

Cleanup is generation-aware. A delayed request from the past can't delete a timeline that has since migrated back to the same safekeeper. The same fencing rule protects every delayed copy or removal request.

## What happens when a migration is interrupted?

The protocol is designed to stop safely at every step. Safety doesn't mean every migration can always make progress: finalizing still needs a reachable majority of both the old and new sets. It means a timeout, a restart, or an unavailable destination never loses committed WAL, and never lets it split into two conflicting histories.

![From the joint stage, a migration either finishes or aborts. Both paths move the generation forward.](/images/posts/2f111d6dd116.png)

Several properties make recovery practical:

- The durable configuration shows the exact stage.A populated new set means the timeline is in joint consensus. The controller also records which generation each downstream service has seen, so a retry knows exactly which notifications are still pending.
- Operations are idempotent.The controller can safely retry publishing a configuration, pulling a timeline, checking the sync position, or notifying the compute-management service.
- CAS resolves races.If two controllers try to migrate the same timeline, only one can create the next generation. The other sees the conflict and either stops or continues the migration that's already recorded.
- Abort is safe before finalization.During joint consensus, every commit still needs a majority of the original set, so that set still holds all committed WAL. If D becomes unavailable mid-migration, or the wrong target was chosen, the controller can write a higher generation that drops the new set and returns to {A, B, C}. Generations only move forward; an abort never rewinds them.
- Cleanup is asynchronous and fenced.A migration doesn't wait forever to remove data from an unreachable old member, and a stale cleanup request can't override a newer membership.

For readers who want the gory details, the full protocol, including the corner cases this post skips, is in ourdesign RFC, and its core is model-checked inTLA+.

## How other systems do it

Membership change has been solved many times, in different ways. Underneath, every solution does the same two things we do: put configurations in order, and hold the switch at a barrier until it's safe.

- Raft(Ongaro's thesis, §4.1–4.3) keeps configurations as entries in its replicated log, the counterpart of our WAL, so the log orders them and needs no separate number. To switch, it can use the same joint consensus, or change one server at a time, which the thesis recommends.
- MongoDBtakes that route (Schultz et al., OPODIS 2021). Like us, it keeps configurations outside its log, but its primary, the counterpart of our compute, issues each one, numbered by term and version. With one node changing at a time, old and new majorities always overlap, so it needs no joint consensus. Its barrier stands between changes instead: the next change starts only once the current one has fully taken hold. The paper's TLA+ specification,logless-reconfig, inspired parts ofour own TLA+ model.
- Amazon Aurorashows how far joint quorums can stretch (Verbitski et al., SIGMOD 2018, §4.1). It numbers memberships with epochs and lets a second change start before the first has finished. Writes then need a quorum in every member set the two changes can produce, four in the paper's example. We run one change at a time.

That brings us back to where we started: replacing a machine without waking up or restarting its databases. Joint consensus lets us move a timeline to any configuration in one change, as in Raft; MongoDB needs two changes to replace A with D. Generations let us do it without a live compute. In Raft and MongoDB, the leader drives the change. InVertical Paxos, an external master orders configurations, but each one belongs to a leader term, whose leader carries out the change. Ours belong to no term, so the Storage Controller carries out the change itself.

## From one timeline to draining a node

Each migration moves a single timeline. The operational goal is bigger: draining an entire safekeeper when it fails or is scheduled for retirement.

![Draining a safekeeper. Its timelines move in parallel to replacements that keep the same spread across availability zones.](/images/posts/cdd40930d5d7.png)

To drain a node, the Storage Controller stops assigning new timelines to it, picks replacement safekeepers that preserve the intended spread across failure domains, and migrates the affected timelines, many at a time. Because each timeline's migration stage is durable, an interrupted drain picks up where it left off: finished timelines stay finished, and half-done ones are resumed or safely aborted.

This turns replacing a safekeeper into a controller operation instead of a coordinated database outage. The same mechanism is the building block for failure recovery, maintenance, hardware rotation, and capacity rebalancing.

## Bonus: detaching idle timelines completely

Live migration can also detach a timeline from safekeepers entirely. This is useful when a customer's database has scaled to zero and its timeline is idle for a long time. Keeping local files and in-memory bookkeeping on several safekeepers still uses resources, and it makes future node drains take longer.

[翻译失败，原文如下]

![Detaching an idle timeline to object storage and attaching it to a fresh safekeeper set when the database wakes up.](/images/posts/3794c0c723cc.png)

Detaching is a special case of the same membership-change protocol. The timeline first enters a joint configuration whose destination is object storage instead of another safekeeper set. Compute can't speak the safekeeper consensus protocol to object storage, so it can't reach the destination quorum, and writes are effectively frozen. For an idle, scaled-to-zero timeline, no compute is expected to exist anyway. The freeze also protects against a stale compute, hidden behind a network partition, that is still trying to write WAL.

The most up-to-date source safekeeper uploads the remaining WAL to object storage, along with the metadata needed to restore the timeline later. An atomic final configuration makes the uploaded state in object storage authoritative. Generation-fenced cleanup then removes the timeline's local and in-memory state from every safekeeper. From then on, object storage is the only source of truth until the timeline is reattached.

When the customer's database starts again, the inverse operation picks a fresh safekeeper set, restores the WAL and metadata from object storage, and only then enables writes. The same generation and CAS safeguards make detach and attach retryable across failures, and safe even if several computes exist at once.

The result is that idle databases leave no timeline state on safekeeper nodes. That shrinks the safekeepers' steady-state footprint and the amount of work needed when one of them is drained or replaced.

## Changing the membership without changing the contract

Dynamic membership is easy to describe as "replace A with D." The real operation is a carefully ordered transfer of authority. Versioning puts the configurations in a single order and fences off stale ones. The switch barrier makes it safe to move from one to the next, and joint consensus keeps writes going while it waits.

First, the old quorum learns that the new quorum is required. Then the new quorum proves it contains every WAL record that might already be committed. Only then can the system retire the old membership. At no point can a committed WAL record be lost.

That ordering is what makes Lakebase Postgres storage durable and highly available. Safekeepers become replaceable infrastructure. They can be swapped out for failures, patching, hardware retirement, or rebalancing without restarting or waking up the databases that live on them, and without treating any of those databases as disposable.

Nodes can come and go; the meaning of a committed transaction does not change.

Lakebase

---

> 本文由AI自动翻译，原文链接：[How we swap the Paxos quorum behind every Lakebase Postgres commit](https://www.databricks.com/blog/how-we-swap-paxos-quorum-behind-every-lakebase-postgres-commit)
> 
> 翻译时间：2026-12-18 07:37
