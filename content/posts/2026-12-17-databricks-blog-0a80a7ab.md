---
title: How we upgraded thousands of databases to MySQL 8.4 at Databricks
title_original: How we upgraded thousands of databases to MySQL 8.4 at Databricks
date: '2026-12-17'
source: Databricks Blog
source_url: https://www.databricks.com/blog/how-we-upgraded-thousands-databases-mysql-84-databricks
author: ''
summary: '[翻译失败，原文如下]


  - An actionable MySQL 8.4 compatibility checklist covering application code, schemas,
  authentication, and tooling, for engineers or codin...'
categories:
- 未分类
tags: []
draft: false
translated_at: '2026-12-18T07:37:04.833883'
---

[翻译失败，原文如下]

- An actionable MySQL 8.4 compatibility checklist covering application code, schemas, authentication, and tooling, for engineers or coding agents to apply to their own codebases.
- How we handled technical challenges such as optimizing switchovers for write-heavy databases and validating reverse replication for emergency recovery.
- How coding agents changed the economics of MySQL compatibility remediation

Databricks operates thousands of database instances supporting business-critical OLTP services across 70+ regions on AWS, Azure, and GCP. Many of these instances run MySQL. When MySQL 8.0 enteredOracle Sustaining Supportin April 2026, MySQL 8.4 became the next long-term support target for this part of our fleet.

Upgrading this fleet safely required coordinating database changes and fixing compatibility issues across many dependent services and tools. At a large company, these fixes often span multiple teams and engineering organizations, adding substantial coordination overhead. For MySQL 8.4, coding agents helped two engineers resolve those issues in a matter of weeks, completing work that had required multiple teams over several quarters during previous version upgrades.

![Conceptual illustration only. The cloud icons, locations, and number of markers may not represent Databricks’ actual cloud footprint, region count, or geographic distribution.](/images/posts/681815030327.png)

## Reusing our database lifecycle control plane

A fleet-wide database upgrade entails running the same long-lived, stateful process thousands of times across our three clouds. Individual cloud operations can take hours or fail midway, so every execution needs a durable record of checkpoints: what has been completed and where to resume. Cloud provider differences add another layer of complexity: each cloud exposes different upgrade and validation primitives, different degrees of managed automation, and reports health through its own metrics and dashboards.

To operate consistently across these environments, we have invested over several years in a database lifecycle control plane built onTemporal. Each upgrade runs as an independent, durable workflow that records operations and state in a workflow history designed as a state machine, allowing it to resume safely after interruptions.

The control plane encapsulates provider-specific steps and guardrails, including eligibility checks and health gates. Alongside it, a provider-agnostic monitoring layer normalizes operational signals and gives engineers a unified view of engine versions, workflow progress, and database health across the fleet.

This allows our engineers to use a consistent high-level workflow and operational view across AWS, Azure, and GCP. During the MySQL 8.4 migration, this allowed us to focus on compatibility, replication, and recovery rather than provider-specific orchestration.

## Compressing compatibility work with coding agents

A major-version upgrade reaches beyond the database servers. SQL used by services, authentication settings, schema migration tools, CDC pipelines, and operational automation can all depend on version-specific behavior.

For MySQL 8.4, we treated the upgrade documentation and issues uncovered in testing as a checklist covering deprecated SQL, authentication changes, schema restrictions, and tooling gaps. Coding agents used this checklist to search our codebase, trace affected call sites, and prepare fixes. Rather than handing every incompatibility to the owning team for initial investigation, we used agents to implement the fixes and run them through the service’s existing tests using MySQL test containers. After the tests passed, the owning team performed the final review and domain-specific validation. This reduced compatibility remediation from a multi-quarter, multi-team effort to a project that a lean infrastructure team completed in weeks. At the database level, we also ran theMySQL Shell Upgrade Checkerbefore each upgrade to identify server-side incompatibilities.

The length of the rollout created another compatibility requirement. Across 70+ regions to upgrade, the fleet could not move to MySQL 8.4 all at once, so MySQL 8.0 and 8.4 remained in production side by side for an extended period. Shared code had to work correctly with both versions. To enforce this, we ran CI and integration suites against both versions throughout the migration, helping catch changes that would break either version before they reached production.

### A compatibility checklist for engineers and coding agents

For the full list of engine-level changes, seeWhat Is New in MySQL 8.4 since MySQL 8.0. In our multi-cloud fleet, five areas required additional attention:

- Authentication.Upstream MySQL 8.4 disablesmysql_native_passwordby default, but managed services preserve compatibility differently.GCPallows existing accounts using the plugin to continue connecting after an upgrade but rejects newly created accounts that request it.AzureandAWSretain legacy support under their own policies while defaulting new accounts tocaching_sha2_password.
- SQL and schema.MySQL 8.4 adds reserved words such asQUALIFYandTABLESAMPLE, removesAUTO_INCREMENTsupport forFLOATandDOUBLE, and addsrestrict_fk_on_non_standard_keyto reject new or recreated foreign keys that reference non-unique or partial keys. Foreign keys deserve special attention: existing nonstandard constraints may survive an in-place upgrade, while the same schema can fail when recreated on MySQL 8.4. Before upgrading, verify that every foreign key references a complete unique key.
- Changed InnoDB defaults.MySQL 8.4 introduces changes to several system variables, including new variables, deprecated or renamed variables, and changes to default values. One notable change was the default value forinnodb_change_buffering, which was changed fromalltonone. To prevent performance regressions on workloads relying on change buffering, we retained change buffering by explicitly setting the variable’s value toallin our instance configurations.
- Schema-change tooling.Percona Toolkit 3.7.0added MySQL 8.4 support. As we use Percona Toolkit for schema changes, before rollout, we tested ourpt-online-schema-changeversion against our schemas, permissions, and replication topologies.
- CDC consumers.Consumers that parse GTID sets or raw binlog events required explicit testing against MySQL 8.4 replication streams. This testing exposed compatibility gaps in our internal CDC tooling, which we upgraded before the rollout. For example, we updated our CDC tooling to use replacement replication commands, such asSHOW BINARY LOG STATUSandCHANGE REPLICATION SOURCE TO, as MySQL 8.4 removed support for their previously deprecated counterparts.

This checklist can also serve as a concrete scan plan for a coding agent:

“Using the checklist above and the linked MySQL 8.4documentation, scan this repository for MySQL 8.4 compatibility issues. For each finding, identify the file and line, explain the incompatibility, propose the smallest safe fix, and run the relevant tests.

Compatibility work reduced the risk of issues before rollout, but it was only one part of the upgrade. We also tuned replication to minimize Blue/Green downtime for write-heavy databases and validated a failback path for serious problems discovered after promotion. The next two sections cover both.

## Optimizing Blue/Green upgrades for write-heavy databases

[翻译失败，原文如下]

We used Blue/Green upgrades selectively, depending on the capabilities available from each cloud provider. For these upgrades, the existing MySQL 8.0 source (Blue) continued serving production traffic while a separate MySQL 8.4 instance (Green) was provisioned and kept in sync with replication. This allowed us to validate the upgraded target before exposing it to production. During switchover, writes were paused while the target applied the remaining binlog events and production traffic was redirected to the new instance. The resulting downtime was usually minimal, but write-heavy databases were the exception: any residual replication lag lengthened the write-unavailability window. To remedy this, we tuned replication to keep the target nearly caught up before switchover.

For most of our databases, two changes were enough. We enabledbinlog_transaction_dependency_tracking=WRITESETon the MySQL 8.0 source and raisedreplica_parallel_workerson the MySQL 8.4 target. WRITESET recorded which transactions were independent, allowing replica workers to apply them concurrently. It only helped binlog events created after it was enabled, so we applied it before a large backlog formed. This kept lag low enough for a short switchover.

A few of our most write-heavy databases still accumulated lag after this tuning. On those Green instances, we temporarily setinnodb_flush_log_at_trx_commit=2andsync_binlog=0to reduce synchronous I/O, trading crash durability for faster replication catch-up. Where commit ordering limited throughput, we also setreplica_preserve_commit_order=OFF, allowing transactions to commit out of source order at the cost of possibly invalid states on the replica, which had no readers. Before switchover, we restored the original settings:innodb_flush_log_at_trx_commitfrom2to1,sync_binlogfrom0to1, andreplica_preserve_commit_orderfromOFFtoON. This restored durable log flushing and source-order replication commits before the Green instance began serving production traffic. On several write-heavy databases, tuning these variables helped us reduce write unavailability during cutover from over 8 minutes to under 60 seconds.

Another consideration is client error handling during switchover. Services should generally be designed to recover from failures encountered during normal database operations, such as dropped connections or temporary unavailability. A Blue/Green switchover can expose a less common failure mode: an existing connection remains open but begins rejecting writes because the database has entered read-only mode. Before the upgrade rollout, consider using coding agents to scan client code for read-only error handling and verify that these errors trigger the appropriate reconnection and safe-retry behavior.

## Validating an emergency downgrade path

Compatibility testing and a well-tuned Blue/Green deployment reduce the likelihood and impact of upgrade issues. Critical systems still need a rollback contingency for problems that surface after cutover. Because MySQL cannot downgrade an 8.4 instance in place, we validated a custom emergency failback path before the production rollout.

Our custom procedure had four stages:

1. Prepare a MySQL 8.0 rollback target by restoring a pre-upgrade snapshot or reusing the retained Blue instance.
2. Configure reverse replication from the MySQL 8.4 primary to the 8.0 target.
3. Stop writes on the 8.4 primary and confirm that the 8.0 replica has fully caught up: replication lag is zero, and its executed GTID set, source binlog file, and binlog position match the primary’s.
4. Promote the 8.0 replica and redirect client traffic. Verify that connections have moved to the new primary before enabling writes.

The difficult step was reverse replication from 8.4 to 8.0. All three cloud providers exposed replication primitives that we could use, but none offered the resulting MySQL 8.4-to-8.0 topology as a supported downgrade path. The replication mechanism also differed by provider:

We treated reverse replication as a workload-specific contingency, not a generally supported downgrade mechanism. From MySQL Manual19.5.2: Replication Compatibility Between MySQL Versions:

“Replication from newer sources to older replicas might be possible, but is generally not supported.”

If an 8.0 replica receives SQL that is new to 8.4 via replication, it cannot apply these transactions and replication will fail. Internally, we could guarantee our workloads stayed backward compatible. For our most critical databases across AWS, Azure, and GCP, we validated the reverse replication path end-to-end using a daisy-chain topology: a MySQL 8.4 replica of the production database served as the source for a downstream MySQL 8.0 replica.

Pre-production validation and early compatibility fixes have helped reduce rollout risk. Fortunately, we have not needed to invoke this rollback procedure in production. Even so, we recommend validating an emergency failback path end to end before upgrading any mission-critical database.

## An N+1 mindset: start the next upgrade in CI

At Databricks, tens of thousands of unit tests exercise code paths backed by MySQL. Historically, service teams owned both their test cases and the configuration of their MySQL test containers. This meant introducing a new major version across the codebase required updates in many repositories. During this migration, we separated those responsibilities: service teams continue to own their test cases, while the storage infra team centrally manages the MySQL test infrastructure, versions, and shared settings. We can now add a new target version in one place and run all existing suites against both the current and target versions. During the migration, this shared configuration extended dual-version coverage to thousands of test suites.

We are using this centralized model to introduce the next MySQL long-term support (LTS) release as a non-blocking N+1 CI target. Initially, failures will serve as early warnings rather than release blockers, giving engineers and coding agents concrete starting points for locating affected code and preparing fixes for service-owner review. As we understand and close the known gaps, high-confidence compatibility checks can become blocking. By the time the fleet migration to that LTS release begins, many incompatibilities should already be identified and resolved. With an N+1 mindset, the next upgrade starts in CI, and we expect that early work to make the migration faster and more predictable.

![MySQL long-term support](/images/posts/3cb3061372cb.png)

## Conclusion

Durable workflows, replication tuning, and a tested rollback path have supported a smooth MySQL 8.4 rollout across three clouds without major production issues. Coding agents have reduced coordination overhead and shortened compatibility work from quarters to weeks. These investments give us a repeatable process for future LTS upgrades, with centralized testing to identify and resolve incompatibilities earlier.

If leveraging AI agents at scale and operating critical OLTP workloads across multiple clouds and an expansive global footprint sounds like something you’d enjoy,we are hiring.

## Related Databricks Blogs

How we debug thousands of databases using AI

Open Source

### Get the latest posts in your inbox

Subscribe to our blog and get the latest posts delivered to your inbox.

---

> 本文由AI自动翻译，原文链接：[How we upgraded thousands of databases to MySQL 8.4 at Databricks](https://www.databricks.com/blog/how-we-upgraded-thousands-databases-mysql-84-databricks)
> 
> 翻译时间：2026-12-18 07:37
