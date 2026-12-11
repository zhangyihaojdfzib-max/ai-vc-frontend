---
title: 'Introducing iceberg-js: A JavaScript Client for Apache Iceberg'
title_original: 'Introducing iceberg-js: A JavaScript Client for Apache Iceberg'
date: '2025-12-08'
source: Supabase Blog
source_url: https://supabase.com/blog/introducing-iceberg-js
author: ''
summary: '[翻译失败，原文如下]


  Today we are releasingiceberg-js, a minimal, vendor-agnostic JavaScript client for
  the Apache Iceberg REST Catalog API.


  Apache Icebergis...'
categories:
- 未分类
tags: []
draft: false
translated_at: '2026-12-11T17:27:31.815498'
---

[翻译失败，原文如下]

Today we are releasingiceberg-js, a minimal, vendor-agnostic JavaScript client for the Apache Iceberg REST Catalog API.

Apache Icebergis becoming the standard for large-scale analytics workloads. But until now, JavaScript and TypeScript developers have lacked a simple way to interact with Iceberg REST Catalogs.

## Why we built this

We recently launchedAnalytics Bucketsin the Supabase Dashboard. This feature lets you create and manage Iceberg tables directly from the Supabase UI. To power this experience, we needed a JavaScript library that could talk to Iceberg REST Catalogs.

We looked around and did not find what we needed. Most Iceberg tooling is built for JVM languages like Java and Scala. The JavaScript ecosystem had nothing lightweight and focused. So we built iceberg-js.

We care about supporting open-source tools and communities, and creating developer-friendly libraries is one of the ways we contribute.

## What it does

iceberg-jsis a thin HTTP wrapper that mirrors the official Iceberg REST API. It provides a 1:1 mapping to the API, making it easy to manage namespaces and tables from any JavaScript or TypeScript environment.

The library is designed around a few core principles:

First, it is generic. It works with any Iceberg REST Catalog implementation. It is not tied to any specific vendor.

Second, it is minimal. There is no engine-specific logic and no heavy dependencies. It uses the native fetch API with support for custom implementations.

Third, it is type-safe. It provides full TypeScript support with strongly-typed request and response models.

## What it does not do

We were deliberate about whaticeberg-jsshould not do. Keeping the scope narrow is what makes the library maintainable.

- iceberg-jsdoes not support data operations. It cannot read or write Parquet files. For that, use a query engine like DuckDB, Spark, or Trino.
- It does not support query execution. It is purely a catalog management tool.
- It does not include engine-specific integrations. No Spark, Flink, or other engine code.
- It does not support advanced features like branching, tagging, or time travel queries beyond basic metadata operations.

iceberg-jsdoes not support data operations. It cannot read or write Parquet files. For that, use a query engine like DuckDB, Spark, or Trino.

It does not support query execution. It is purely a catalog management tool.

It does not include engine-specific integrations. No Spark, Flink, or other engine code.

It does not support advanced features like branching, tagging, or time travel queries beyond basic metadata operations.

These boundaries exist on purpose. For data operations, pairiceberg-jswith a query engine that supports Iceberg.

## Quick start

Install the package:

Create a catalog client and start managing namespaces and tables:

The library supports multiple authentication methods including bearer tokens, custom headers, and custom functions for dynamic authentication.

## Compatibility

iceberg-jsworks everywhere JavaScript runs. It supports Node.js (ESM and CommonJS), TypeScript, modern browsers, Deno, and all major bundlers like Webpack, Vite, and Rollup.

All compatibility scenarios are tested in CI on Node.js 20 and 22.

## Open source

iceberg-jsis MIT licensed andavailable on GitHub. We welcome contributions that align with the library's goals. Note, as mentioned above, the library is intentionally focused. We plan to keep it that way. If you need features outside the scope of catalog management, we recommend pairingiceberg-jswith a query engine.

## Get started

You can start usingiceberg-jstoday.

- GitHub:github.com/supabase/iceberg-js
- API Documentation:supabase.github.io/iceberg-js/
- npm:npmjs.com/package/iceberg-js

GitHub:github.com/supabase/iceberg-js

API Documentation:supabase.github.io/iceberg-js/

npm:npmjs.com/package/iceberg-js

---

> 本文由AI自动翻译，原文链接：[Introducing iceberg-js: A JavaScript Client for Apache Iceberg](https://supabase.com/blog/introducing-iceberg-js)
> 
> 翻译时间：2026-12-11 17:27
