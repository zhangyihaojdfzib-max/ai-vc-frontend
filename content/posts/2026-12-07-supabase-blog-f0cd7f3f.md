---
title: 'Supabase Storage: Versioning'
title_original: 'Supabase Storage: Versioning'
date: '2026-12-07'
source: Supabase Blog
source_url: https://supabase.com/blog/storage-versioning
author: ''
summary: '[翻译失败，原文如下]


  Supabase Storage now has an undo.


  When a file in your bucket is deleted or overwritten by mistake, you want it back.
  The mistake can com...'
categories:
- 未分类
tags: []
draft: false
translated_at: '2026-12-08T13:01:20.936701'
---

[翻译失败，原文如下]

Supabase Storage now has an undo.

When a file in your bucket is deleted or overwritten by mistake, you want it back. The mistake can come from you, from a script, or from an agent working for you.

Until now, a delete or an overwrite in Supabase Storage was final. Database backups hold the list of your files but not the files themselves, so they can't restore one. To guard against that, some teams downloaded copies of their files. Others built their own version tracking, with renamed paths and a mapping table in Postgres. You shouldn't have to do either.

Supabase Storage: Versioning is that undo. You turn it on for a bucket, and Storage keeps the earlier version of a file that gets deleted or overwritten. You see every version of a file in the dashboard and restore one yourself, or do the same withsupabase-js. Your upload, download, and delete calls stay the same.

## What versioning does

Versioning is a setting on a bucket. With the setting on:

- Overwrite a file:Storage keeps the earlier version, and your app reads the new one.
- Delete a file:Storage hides the file. Your app gets "not found," and you restore the file from the dashboard or with supabase-js.

## How it works

The four steps below follow one mistake. With versioning on, a migration script overwrites a user's profile photo, and you restore the earlier photo. See the versioningdocs.

### 1. Turn on versioning for a bucket

In the dashboard, open Storage, edit a bucket, and turn on Object versioning.

With supabase-js, setversioningStatuson the bucket:

updateBucketrequirespublic, so pass the bucket's current value.

### 2. Upload and delete as you do today

When you upload to an existing path withupsert: true, Storage keeps the earlier version. When you callremove, Storage hides the file and keeps every version.

### 3. List the versions of a file

Each entry has aversionfield, which holds the version ID.noncurrentVersionsreturns earlier versions, anddeleteMarkersreturns the marker a delete leaves behind. In the dashboard, the file preview panel shows the same history under Versions.

### 4. Restore the earlier version

To restore a version, move the file onto the same path and pass the version ID assourceVersionId:

The restored file becomes the current version and gets a new version ID. Storage deletes the version you restored from, so list the versions again for the new ID. The same call brings back a deleted file. In the dashboard, open the menu on a version and choose "Restore as current."

## How long earlier versions stay

Versioning has no price of its own. Earlier versions count toward your storage size, so a bucket with versioning on can use more storage and raise your bill. Without a rule, every earlier version stays in the bucket.

A lifecycle policy holds the rules for how long earlier versions stay. A rule sets a number of days, and a rule can also keep a set number of the most recent earlier versions whatever their age. Set a rule in the bucket's settings or with supabase-js:

This rule keeps the two most recent earlier versions of each file. Storage deletes the others for good 30 days after they stop being the current version.

Read thelifecycle policy docsfor every rule option.

## Limits

- Versioning is in public alpha. While versioning is in alpha, keep your own copy of any file you can't afford to lose.
- You can pause versioning on a bucket, but you can never turn versioning off.
- Emptying a bucket deletes every version for good.
- A user who can read a file can also read its earlier versions. Theobject versioning docsshow how to limit reads to the current version.
- On self-hosted Supabase, versioning is off by default, and the dashboard doesn't support versioning there yet.

Theobject versioning docslist the other limits.

## Getting started

- Pick one bucket and turn on Object versioning in the bucket's settings. Then overwrite a test file and restore the earlier version from the file preview panel.
- Check out thecomplete docs.
- To follow along in code, update supabase-js to 2.116.0 or later.

---

> 本文由AI自动翻译，原文链接：[Supabase Storage: Versioning](https://supabase.com/blog/storage-versioning)
> 
> 翻译时间：2026-12-08 13:01
