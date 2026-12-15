---
title: Introducing Seven New Email Templates for Supabase Auth
title_original: Introducing Seven New Email Templates for Supabase Auth
date: '2025-12-03'
source: Supabase Blog
source_url: https://supabase.com/blog/introducing-seven-new-email-templates-for-auth
author: ''
summary: '[翻译失败，原文如下]


  Today we''re releasing 7 new email notification templates forSupabase Auth. These
  security-related emails can be used to notify users when...'
categories:
- 未分类
tags: []
draft: false
translated_at: '2026-12-15T21:05:15.689344'
---

[翻译失败，原文如下]

Today we're releasing 7 new email notification templates forSupabase Auth. These security-related emails can be used to notify users when sensitive actions happen on their account to help surface any suspicious activity.

For example, a user may receive an email that their password was changed, or that their email address was updated tosuspicious@example.com.

## What's included

To start, we're introducing the following security notification email templates:

- Password changed- Notify users when their password has changed
- Email address changed- Notify users when their email address has changed
- Phone number changed- Notify users when their phone number has changed
- Identity linked- Notify users when a new identity (e.g.: GitHub) has been linked to their account
- Identity unlinked- Notify users when an identity (e.g.: GitHub) has been unlinked from their account
- Multi-factor authentication (MFA) method added- Notify users when a new multi-factor authentication method has been added to their account
- Multi-factor authentication (MFA) method removed- Notify users when a multi-factor authentication method has been removed from their account

Each notification includes relevant context depending on the event. For example, the old email when an address changes, the provider name when an identity is linked or unlinked, or the specific MFA method that was modified. This helps users quickly identify whether the action was legitimate.

## Configuring notifications

### Dashboard

As part of this release, we've also taken some time to give the Emails section in the Dashboard a refresh and a dedicated section in the sidebar. Each security notification can be enabled or disabled individually, and the content can be customized to match your brand and tone.

You can edit and preview the email templates directly from the Dashboard and use template variables to customize the content.

You can also manage the new security notification templates through theSupabase CLIby updating yoursupabase/config.tomlfile:

wherecontent_pathis a relative path to the HTML file for the email template. The notification types can be any of the following:

- password_changed
- email_changed
- phone_changed
- identity_linked
- identity_unlinked
- mfa_factor_enrolled
- mfa_factor_unenrolled

For more details, see theLocal Dev / CLI Configuration Reference.

### Management API

For programmatic management of the new security notification templates, you can use the Supabase Management API to fetch and update the email templates. For example, to enable the MFA factor enrolled notification and customize its content, you can make a PATCH request to the Auth service configuration endpoint:

Once enabled, users will receive an email notifying them when their MFA factors have modified on their account.

You can find the complete list of available fields in theManagement API reference.

## Auth email send hook support

Security notifications are also supported through theAuth email send hook, with newemail_action_typevalues for each notification:

- password_changed_notification
- email_changed_notification
- phone_changed_notification
- identity_linked_notification/identity_unlinked_notification
- mfa_factor_enrolled_notification/mfa_factor_unenrolled_notification

The hook payload includes contextual data likeold_email,provider, andfactor_type, enabling custom email providers and internationalization for security notifications.

For example, you can configure the Auth email send hook to send a password changed notification usingResend's brand new email templates featurevia a Supabase Edge Function:

Check out the guide for a complete example onhow to send Custom Auth Emails with Resend.

## What's next

We're planning on adding more security-related email notifications in the future, such as notifying a user when a new device has been used to log into their account or when suspicious activity is detected.

We'd love to hear your feedback on which notifications would be most useful for your application and how we can improve the existing templates.

## Get started

Here are some resources to help you get started:

- Email Templates Documentation- Complete guide to customizing all email templates
- Auth Configuration Reference- CLI configuration options for templates
- Management API- Programmatic template management

Have questions or feedback? Join ourDiscord communityor open aGitHub issue.

---

> 本文由AI自动翻译，原文链接：[Introducing Seven New Email Templates for Supabase Auth](https://supabase.com/blog/introducing-seven-new-email-templates-for-auth)
> 
> 翻译时间：2026-12-15 21:05
