---
title: Surface and govern cloud secrets with Unity Catalog
title_original: Surface and govern cloud secrets with Unity Catalog
date: '2026-12-10'
source: Databricks Blog
source_url: https://www.databricks.com/blog/surface-and-govern-cloud-secrets-unity-catalog
author: ''
summary: '[翻译失败，原文如下]


  - Unity Catalog now supports AWS Secrets Manager, Azure Key Vault and Google Cloud
  Secret Manager, so you no longer need to hard-copy sec...'
categories:
- 未分类
tags: []
draft: false
translated_at: '2026-12-12T16:19:54.845037'
---

[翻译失败，原文如下]

- Unity Catalog now supports AWS Secrets Manager, Azure Key Vault and Google Cloud Secret Manager, so you no longer need to hard-copy secrets across Databricks
- Govern secrets in one place and reference them by name in Lakeflow Connect, Lakehouse Federation, Unity Gateway and functions across workspaces
- Secret values are only read from your cloud secret manager at runtime, so you can rotate secrets once without breaking workloads

![image2.png](/images/posts/9b5acdd9932a.png)

Most teams manage secrets across applications and services in a cloud secret manager. Until now, using them in Databricks meant hard-copying secrets across workspaces and updating each copy on every rotation.

Today,Unity Catalogsupport forAWS Secrets Manager,Azure Key VaultandGoogle Cloud Secret Manageris generally available. You can now keep secrets in your cloud secret manager and govern how they are used across Databricks via Unity Catalog.

## Your cloud secret manager stays the one source of truth

Data pipelines and agents use secrets to reach systems outside Databricks. Before this, secrets lived in one workspace, with no UI and no way to grant access per secret. Teams either hard-coded them or kept copies in every workspace, with no view of who had access and no central governance.

WithUnity Catalog, you can now govern secrets from your cloud secret manager the same way as your data and AI assets.

Govern secrets in one place and use them across Databricks.Reference secrets from your cloud secret manager in:

- Passwords, tokens or client secrets in connections forLakeflow Connect,Lakehouse Federationand more
- API keys inUnity Gatewaymodel providers, MCPs and external service policies
- Encryption keys and salts in masking functions

Control who can access each secret. The secret and its permissions work in every workspace attached to your metastore.

Rotate secrets without breaking workloads.Values stay in your cloud secret manager, and Databricks reads the current value at runtime. No more copies to update.

## How it works

![image1.png](/images/posts/de8a5941c450.png)

1. Enable cloud secret manager on a Unity Catalog schema.Set up a connection to your cloud secret manager to make secrets available in a Unity Catalog schema. You can filter secrets based on scopes (Azure), tags (AWS) or labels (GCP).

![image3.gif](/images/posts/165b3530cbf0.gif)

2. Govern access to secrets with Unity Catalog privileges.Grant READ SECRET privilege to users, groups or service principals per schema (all secrets) or per individual secret. Unity Catalog audit logs record who read which secret, and your cloud provider logs each request.

3. Access the secret by name.Workloads reference a secret's name (e.g.,dbutils.secrets.get(catalog=”catalog”, schema=”schema”, key=”secret_name”)), and Databricks fetches the value at runtime. For example, specify a MySQL connection password as Unity Catalog secret:

For the full list of features that support secret references (e.g., Kafka connection, User-Defined Functions, etc.), seedocumentation.

## Get started

Unity Catalog support for cloud secret managers is generally available today on AWS, Azure and Google Cloud, at no extra cost from Databricks. To try it, open Catalog Explorer, pick a schema and enable your cloud secret manager. It works in serverless notebooks, jobs and on Databricks Runtime 17.3 LTS or above.

SeeSecrets in Unity Catalogand thebest practicesfor setup, permissions and limits, or contact your Databricks account team for help with adoption.

## Frequently Asked Questions

### How does Databricks manage secrets?

You can store a secret in Unity Catalog, or reference one from AWS Secrets Manager, Azure Key Vault or Google Cloud Secret Manager. Either way, you grant access with Unity Catalog privileges and reference the secret by name across workspaces.

### How do I use AWS Secrets Manager, Azure Key Vault or Google Cloud Secret Manager with Databricks?

Set up a Unity Catalog connection to your cloud secret manager with service credential, and enable it on a Unity Catalog schema. Your secrets then appear in that schema, and workloads reference them ascatalog.schema.secret_name. Databricks reads the current value from your cloud secret manager at runtime.

### Does Databricks store secret values from my cloud secret manager?

No. For secrets in AWS Secrets Manager, Azure Key Vault or Google Cloud Secret Manager, Unity Catalog stores only each secret's name and metadata. The value stays in your cloud secret manager, and Databricks reads the value at runtime via secret references.

### What happens to Databricks jobs when I rotate a secret?

They keep working. Databricks reads the secret's current value at runtime, so the next read after a rotation returns the new value. There's no copy to update and nothing to redeploy.

### Should I use Unity Catalog secrets or workspace secret scopes?

Use Unity Catalog secrets wherever they're supported, as they are available across workspaces on the same metastore. A secret scope belongs to one workspace, and you can only grant access to the whole scope. SeeSecrets management.

Announcements,Unity Catalog,Security and Trust,Infrastructure,Best Practices,News,InteroperabilityandDeveloper Tools

---

> 本文由AI自动翻译，原文链接：[Surface and govern cloud secrets with Unity Catalog](https://www.databricks.com/blog/surface-and-govern-cloud-secrets-unity-catalog)
> 
> 翻译时间：2026-12-12 16:19
