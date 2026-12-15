---
title: Introducing Supabase for Platforms
title_original: Introducing Supabase for Platforms
date: '2025-12-05'
source: Supabase Blog
source_url: https://supabase.com/blog/introducing-supabase-for-platforms
author: ''
summary: '[翻译失败，原文如下]


  Today, we''re launchingSupabase for Platforms—a white-label offering that lets platforms
  provision and manage fully managed backends on be...'
categories:
- 未分类
tags: []
draft: false
translated_at: '2026-12-15T21:05:14.130226'
---

[翻译失败，原文如下]

Today, we're launchingSupabase for Platforms—a white-label offering that lets platforms provision and manage fully managed backends on behalf of their users.

AI builders and agentic coding have fundamentally changed how software gets built in 2025. Supabase has become the default backend for this shift, withLovable,Bolt.new, Vercel'sv0,Figma Make, and many others building on top of Supabase projects owned by their users to develop full-stack applications. The growth has been staggering:

- Lovable has nearly 8 million users. The company hit $100 million in ARR just eight months after launch, then doubled to $200 million four months later. Users create more than 100,000 new apps on the platform every day.
- Bolt.new has about 5 million users. The company reached $4 million in ARR just 30 days after launch, $20 million in two months, and $40 million in five months.

But as these platforms scaled, we heard consistent feedback: they wanted a more seamless flow so their users don't have to think at all about provisioning and configuring their backends. That's whenSupabase for Platformswas born.

Leading AI builders like Lovable, Bolt.new, and Baidu'sMeDohave already started usingSupabase for Platformsto create millions of Supabase projects in the last few months alone, making full-stack development more accessible and easier than ever.

And while AI builders are leading the way,Supabase for Platformsis built for any platform or tool that wants to offer managed backends.

## What is Supabase for Platforms?

Supabase for Platformslets you white-label Supabase and provision backends for your users—all managed through ourManagement APIorremote MCP Server.

Your users get the full Supabase stack:

- Database (Postgres)
- Auth
- Edge Functions
- Storage
- Realtime

You control the entire experience. Your users get the full power of Supabase.

WithSupabase for Platforms, you can:

- Offer a complete white-label backend to your users entirely powered by Supabase
- Pay only for compute hours consumed with Nano instances that scale to zero
- Access features purpose-built for managing backends on behalf of your users
- Embed a lightweight Supabase Dashboard directly in your app through Platform Kit, so your users never leave your tooling
- Let your users "claim" (transfer) their projects to their own Supabase orgs whenever they're ready, while you maintain access to those projects through OAuth integration

Supabase for Platformsand the full feature set is available to select AI Builders.Contact usif you'd like to get started.

## How does it work?

Some AI builders want to manage infrastructure on behalf of their users. With a central organization, you create and own projects in your Supabase org. Users can claim those projects into their own Supabase org later if they want full control.

This model works well when your users don't know or care about infrastructure. You handle the complexity—they focus on features.

Want users to bring their own Supabase accounts instead?

WithOAuth integrations, users connect their existing Supabase org to your tool. They own and manage their projects directly, and you get API access to help them build.

This model works well when your users are developers who already use Supabase or want more control from the start.

Contact usto enable central organization management.

## Features available today

These features are available through theManagement APIorremote MCP Serverright now.

## Launch projects

Create projects programmatically. We highly recommend using smart region selection to ensure capacity.

## Manage configuration

Update settings forAuth, Data API (PostgREST),Edge Functions,Storage, andRealtimethrough theManagement API. Every setting in the Supabase Dashboard is available for configuration programmatically.

## Deploy Edge Functions

Deploy functions directly through the API. No CLI required.

## Change compute sizes

Upgrade or downgrade compute as your users' needs change.

## Run security checks

Use the security advisor API to check projects before deploying to production. Catch issues before your users, and their users, do.

## API keys

Get and manage API keys for each project. We recommend using thepublishableandsecretAPI keys instead of the legacyanonandservice_rolekeys.

For more information, read the announcementhere.

## Development Environments

Create ephemeral development environments for each project using branching. Your users can make changes safely on a branch, then merge to production. If something goes wrong, destroy the branch and start fresh based off production.

## Platform Kit

We builtPlatform Kit, a collection of UI components for the Management API. Embed a lightweight version of the Supabase Dashboard directly in your app. Your users can manage their backend without leaving your product.

## Features available to select AI Builders

These features are available to a subset of our AI Builder customers.Contact usto get access.

## Compute that scales to zero

We offer Nano instances that scale to zero when not in use. This is ideal for platforms with many projects that have variable usage. You only pay for what your users actually use.

## Restore points

Once you have development environments, create restore points after every backend change. Roll back if something goes wrong. This gives your users confidence as they’re developing.

## Database migrations

Run schema migrations through the API. Changes are tracked automatically. If a migration fails, it rolls back.

## Claim flow

Let users transfer projects from your organization to their own. You retain API access to continue helping them build. They get full ownership and control.

This is useful when users want to eventually manage their own infrastructure and billing.

## Recommended development flow

Supabase stores data. You cannot simply roll back production changes without risking data loss. Check out thedocsfor our recommended dev/production workflow.

## Get started

- Read the documentation
- Contact usif you're building an AI platform or coding tool

---

> 本文由AI自动翻译，原文链接：[Introducing Supabase for Platforms](https://supabase.com/blog/introducing-supabase-for-platforms)
> 
> 翻译时间：2026-12-15 21:05
