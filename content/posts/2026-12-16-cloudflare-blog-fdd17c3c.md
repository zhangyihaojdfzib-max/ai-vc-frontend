---
title: 'You can''t leak an OIDC token your Worker never sees: OIDC bindings for Workers'
title_original: 'You can''t leak an OIDC token your Worker never sees: OIDC bindings
  for Workers'
date: '2026-12-16'
source: Cloudflare Blog
source_url: https://blog.cloudflare.com/oidc-workers-bindings/
author: ''
summary: '[翻译失败，原文如下]


  Static API tokens are a liability: if one leaks, it stays valid until you notice
  and revoke it.


  OpenID Connect (OIDC)Â workload identity...'
categories:
- 未分类
tags: []
draft: false
translated_at: '2026-12-18T07:36:56.197112'
---

[翻译失败，原文如下]

Static API tokens are a liability: if one leaks, it stays valid until you notice and revoke it.

OpenID Connect (OIDC)Â workload identity narrows that window by replacing static keys with short-lived tokens. But OIDC still leaves two secrets in your application's hands â the OIDC token your platform signs, and the short-lived credential the external service returns. If either token leaks, an attacker may be able to use it before it expires.

This is the same boundary problem that teams building AI agents and sandboxes are grappling with right now. To keep secrets out of untrusted code, the industry has converged on credential-injecting egress proxies â keeping API keys outside the sandbox and injecting them only on outbound requests to allowlisted hosts. That keeps keys out of the sandbox, but most egress proxies still hold long-lived static keys (or raw OIDC tokens) in memory.

We looked at both problems and asked: how can we enforce that boundary directly in the Cloudflare Workers runtime? How can we keep both the OIDC token and the short-lived provider credential completely out of your Worker's reach, to prevent vulnerabilities?

The answer, on Cloudflare, iscapability bindings. Capability bindings already eliminate credential leaks for Cloudflare services â when you bind a Worker to a KV namespace or D1 database, your Worker never sees an API key, and you cannot leak an API key if there is no API key. But until now, that guarantee stopped the moment your Worker talked to an external cloud or inference provider.

And so today weâre makingtwo new bindings available in the Cloudflare Workers runtime, in open beta:

- Federated credential bindingsÂ (federated_credentials)Â extend capability bindings across cloud boundaries by exposing a scopedfetch()Â API, with built-in support for AWS, Google Cloud, Anthropic, and OpenAI today, and more providers coming soon.
- OIDC token bindings (oidc_tokens)Â return a raw signed OIDC JWT viagetToken()Â for custom providers and internal APIs.

## Your code calls fetch(). The Workers runtime handles auth

Withfederated_credentials, you get the security guarantees of a credential-injecting egress proxy directly in your Worker â with no sidecar container, no certificate authority to manage, and zero static keys.

Here is what it looks like in practice. For example, to connect a Worker to AWS, start by declaring afederated_credentialsÂ binding on your Worker and deploying it:

```
// cloudflare.config.ts
import { bindings, defineConfig } from "cf/config";
import * as entrypoint from "./src/index.ts" with { type: "cf-worker" };

export default defineConfig({
  worker: {
    name: "orders-worker",
    entrypoint,
    compatibilityDate: "2026-12-07",
    env: {
      ORDERS_AWS: bindings.federatedCredential({
        provider: "aws",
        roleArn: "arn:aws:iam::123456789012:role/orders-worker",
        region: "eu-west-1",
      }),
    },
  },
});
```

Cloudflare assigns your Worker a permanent<WORKER_ID>Â on its first deploy (retrievable withcf workers get <WORKER_NAME>Â or the Cloudflare API). That ID stays the same if you rename the Worker, and changes if you delete and recreate it â so deleting and recreating a Worker with the same name can never hijack an existing role.

Next, register the Cloudflare/federatedÂ issuer as an IAM OIDC identity provider in AWS and pin your IAM role trust policy to that Worker's subject:

```
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "Federated": "arn:aws:iam::123456789012:oidc-provider/oidc.cloudflare.com/accounts/<ACCOUNT_ID>/federated"
      },
      "Action": "sts:AssumeRoleWithWebIdentity",
      "Condition": {
        "Bool": { "sts:RoleAuthorizedByIdp": "true" },

        "StringEquals": {
          "oidc.cloudflare.com/accounts/<ACCOUNT_ID>/federated:aud": "sts.amazonaws.com",
          "oidc.cloudflare.com/accounts/<ACCOUNT_ID>/federated:sub": "worker:<WORKER_ID>"
        }
      }
    }
  ]
}
```

And with that, your Worker gets afetch()Â API that signs requests with AWS SigV4 automatically:

```
export default {
  async fetch(_request: Request, env: Env): Promise<Response> {
    const s3Response = await env.ORDERS_AWS.fetch("https://orders-bucket.s3.eu-west-1.amazonaws.com/latest.json");

    return Response.json({ s3Status: s3Response.status });
  },
} satisfies ExportedHandler<Env>;
```

The same pattern above works for inference providers like Anthropic and OpenAI, meaning you no longer have to store long-lived API keys as secrets:

```
import Anthropic from "@anthropic-ai/sdk";

export default {
  async fetch(_request: Request, env: Env): Promise<Response> {
    const anthropic = new Anthropic({
      // The binding strips the placeholder value before forwarding.
      apiKey: "oidc-managed",
      fetch: (url, init) => env.ANTHROPIC.fetch(url, init),
    });

    const message = await anthropic.messages.create({
      model: "claude-sonnet-5-5",
      max_tokens: 256,
      messages: [{ role: "user", content: "Summarize today's order volume." }],
    });

    return Response.json(message);
  },
} satisfies ExportedHandler<Env>;
```

## Why both egress proxies and standard OIDC still leave secrets at risk

When engineering teams move away from static keys inside application code or agent sandboxes, they usually land on one of two approaches: a credential-injecting egress proxy holding static keys, or standard OIDC workload identity inside their application or proxy.

Both are steps forward, but both leave sensitive credentials in userland memory:

With standard OIDC, the code that handles the exchange holds two secrets in memory, whether it runs in your app or in an egress proxy:

1. The signed OIDC JWT returned by the identity provider (IdP)
2. The temporary credential returned by the external provider (e.g.,Â OpenAI or Google Cloud)

![](/images/posts/ddc85bc3a00d.jpg)

Even a short-lived credential can leak. Here are three ways that can happen in your application or egress proxy:

- Accidental logging: Debug logs, error traces, or observability pipelines capture an Authorization header or token payload.
- SSRF and redirect replay: An application or proxy is tricked into following a 302 redirect or mismatching a host allowlist, forwarding a live credential to an attacker-controlled domain.
- Supply chain and prompt-injection exfiltration: A compromised npm package, malicious MCP tool, or injected instruction reads the credential out of memory and sends it elsewhere.

On top of these security risks, everyone ends up reimplementing the same plumbing: fetching a JWT, posting to a provider token endpoint, caching credentials with a refresh margin, and handling retries. Youâre forced to either use heavyweight SDKs that abstract this away, or implement it yourself.

## Howfederated_credentialsÂ keeps tokens out of your Workerâs memory

Your Workerâs isolate never shares memory with the code that signs OIDC JWTs or exchanges provider credentials. Cloudflare handles OIDC signing, token exchange, caching, and request authentication outside your Worker's execution context.

![](/images/posts/47f90098393e.jpg)

The only thing your application receives is anenv.<BINDING>.fetch(request)Â binding â which it can only use to call the configured provider (such asÂ Google Cloud, OpenAI, etc.).

When your Worker calls theenv.<BINDING>.fetch(request)binding, the following steps happen:

[翻译失败，原文如下]

1. Validate the destination first.Â Before signing a token or calling a provider exchange endpoint, the binding rejects non-HTTPS URLs, custom ports, URL userinfo, and any host outside the provider's allowlist.
2. Sign and exchange on a cache miss.Â If no fresh credential exists in the OIDC binding isolate's in-memory cache, Cloudflare signs a fresh five-minute OIDC JWT and exchanges it with the provider's token endpoint.
3. Strip caller credentials and block redirects.Â The binding setsredirect: "manual"Â on every request. It stripsAuthorizationÂ and provider-specific headers such asX-Amz-Security-TokenÂ for AWS andx-api-keyÂ for Anthropic. It also removes signatures and tokens from the query string. An upstream 302 response can never trick the runtime into replaying an authorization header against an attacker's domain.
4. Authenticate and forward the request.Â For AWS, the binding signs the request with AWS Signature Version 4 (SigV4) using the temporary STS credentials and setsAuthorization,X-Amz-Date, andX-Amz-Security-Token. For Google APIs, Anthropic, and OpenAI, it puts the access token in theAuthorizationÂ header. For Cloud Run, it puts the Google-signed ID token inX-Serverless-Authorization. The runtime sends the request and returns the Response to your Worker, without the OIDC JWT or the provider credential ever entering your Worker's memory.

Each signed JWT identifies the Cloudflare account and the specific Worker making the request. For example:

```
{
  "iss": "https://oidc.cloudflare.com/accounts/<ACCOUNT_ID>/federated",
  "sub": "worker:<WORKER_ID>",
  "aud": "sts.amazonaws.com",
  "https://aws.amazon.com/roles": ["arn:aws:iam::123456789012:role/orders-worker"],
  "https://aws.amazon.com/role_session_name": "worker-<WORKER_ID>",
  "https://aws.amazon.com/session_duration": 900,
  "iat": 1796500000,
  "exp": 1796500300,
  "jti": "9b1deb4d-3b7d-4bad-9bdd-2b0d7b3dcb6d"
}
```

## Build your own binding to any provider, usingoidc_tokensÂ and Workers RPC

Today,federated_credentialsÂ supports AWS, Google Cloud, Anthropic, and OpenAI. What if you need to call another provider, or an internal API?Â What if youâre building your own egress proxy for sandboxes and untrusted code?

Weâve built aseparateÂ binding for this âÂoidc_tokens. Rather thanfetch(),oidc_tokensÂ provides agetToken()Â method, which signs and returns a fresh JWT.

BecausegetToken()Â puts a raw JWT in Worker memory, you should avoid addingoidc_tokensÂ bindings to every application Worker. Instead, create a separate Worker with theoidc_tokensÂ binding, and have other Workers call it via aService binding. From the perspective of your application Workers, you get the same non-extractable security boundary as afederated_credentialsÂ binding, for any provider. Only your gateway Worker handles the JWT and the access token.

For example, letâs say your teams need to read invoice JSON files from Azure Blob Storage without storing Azure client secrets or exposing tokens to calling Workers.

First, configure the gateway Worker:

```
// cloudflare.config.ts
import { bindings, defineConfig } from "cf/config";
import * as entrypoint from "./src/index.ts" with { type: "cf-worker" };

export default defineConfig({
  worker: {
    name: "azure-storage-gateway",
    entrypoint,
    compatibilityDate: "2026-12-07",
    workersDev: false,
    env: {
      AZURE_TENANT_ID: bindings.text("00000000-0000-0000-0000-000000000000"),
      AZURE_CLIENT_ID: bindings.text("11111111-1111-1111-1111-111111111111"),
      AZURE_STORAGE_ACCOUNT: bindings.text("acmeinvoices"),
      AZURE_OIDC: bindings.oidcToken({
        audience: "api://AzureADTokenExchange",
        alg: "RS256",
      }),
    },
  },
});
```

Note two settings in that config:alg: "RS256"Â (because Microsoft Entra ID requires RSA signatures, whereasoidc_tokensÂ defaults toES256) andworkersDev: falseÂ (so the gateway has no public URL and can only be reached by Workers in your account via a Service binding).

When you deploy this Worker withcf deployÂ (orwrangler deploy), the CLI prints its issuer (https://oidc.cloudflare.com/accounts/<ACCOUNT_ID>) and subject (worker:<WORKER_ID>). Register those values in a federated identity credential on your Microsoft Entra ID app registration, and grant that app read access to your storage container.

Next, write the gateway Worker:

```
// src/index.ts
interface CachedToken {
  accessToken: string;
  fetchedAtMs: number;
  refreshAtMs: number;
}

let cachedToken: CachedToken | undefined;

async function getAzureStorageToken(env: Env): Promise<string> {
  const now = Date.now();
  if (cachedToken && now < cachedToken.refreshAtMs) {
    return cachedToken.accessToken;
  }

  const assertion = await env.AZURE_OIDC.getToken();
  const tokenUrl = `https://login.microsoftonline.com/${env.AZURE_TENANT_ID}/oauth2/v2.0/token`;

  const response = await fetch(tokenUrl, {
    method: "POST",
    body: new URLSearchParams({
      client_id: env.AZURE_CLIENT_ID,
      scope: "https://storage.azure.com/.default",
      grant_type: "client_credentials",
      client_assertion_type:
        "urn:ietf:params:oauth:client-assertion-type:jwt-bearer",
      client_assertion: assertion,
    }),
    redirect: "manual",
  });

  if (!response.ok) {
    cachedToken = undefined;
    throw new Error(
      `Microsoft Entra ID token exchange failed (${response.status})`,
    );
  }

  const data = (await response.json()) as {
    access_token?: unknown;
    expires_in?: unknown;
  };
  if (
    typeof data.access_token !== "string" ||
    !data.access_token ||
    typeof data.expires_in !== "number" ||
    !Number.isFinite(data.expires_in) ||
    data.expires_in <= 0
  ) {
    cachedToken = undefined;
    throw new Error("Invalid Microsoft Entra ID token response");
  }

  const lifetimeMs = data.expires_in * 1000;
  const refreshMarginMs = Math.min(5 * 60_000, Math.max(0, lifetimeMs / 3));

  cachedToken = {
    accessToken: data.access_token,
    fetchedAtMs: now,
    refreshAtMs: now + lifetimeMs - refreshMarginMs,
  };
  return cachedToken.accessToken;
}

export default {
  async fetch(request: Request, env: Env): Promise<Response> {
    const url = new URL(request.url);
    const allowedHost = `${env.AZURE_STORAGE_ACCOUNT}.blob.core.windows.net`;

    if (
      url.protocol !== "https:" ||
      url.hostname !== allowedHost ||
      url.port !== "" ||
      url.username !== "" ||
      url.password !== ""
    ) {
      return new Response("Destination host not allowed", { status: 403 });
    }

    const accessToken = await getAzureStorageToken(env);
    const headers = new Headers(request.headers);
    headers.set("Authorization", `Bearer ${accessToken}`);
    headers.set("x-ms-version", "2024-11-04");

    const response = await fetch(url, {
      method: request.method,
      headers,
      body:
        request.method === "GET" || request.method === "HEAD"
          ? undefined
          : request.body,
      redirect: "manual",
    });

    if (
      response.status === 401 &&
      cachedToken &&
      Date.now() - cachedToken.fetchedAtMs >= 60_000
    ) {
      cachedToken = undefined;
    }

    return response;
  },
} satisfies ExportedHandler<Env>;
```

The gateway enforces the Blob Storage host allowlist, overwrites any caller-suppliedAuthorizationÂ header, blocks redirects withredirect: "manual", and evicts cached tokens on401Â responses. It never returns theenv.AZURE_OIDCÂ binding or a raw token back to the caller.

Now configure a separate Worker, and bind it to the gateway:

```
// cloudflare.config.ts
import { bindings, defineConfig } from "cf/config";
import * as entrypoint from "./src/index.ts" with { type: "cf-worker" };

export default defineConfig({
  worker: {
    name: "billing-app",
    entrypoint,
    compatibilityDate: "2026-12-07",
    env: {
      AZURE_STORAGE: bindings.worker({
        worker: "azure-storage-gateway",
      }),
    },
  },
});

```

[翻译失败，原文如下]

You can then callenv.AZURE_STORAGE.fetch()Â from that application Worker â the same way you call a built-infederated_credentialsÂ binding:

```
// src/index.ts
export default {
  async fetch(request: Request, env: Env): Promise<Response> {
    const invoiceId = new URL(request.url).searchParams.get("id");
    if (!invoiceId || !/^[a-z0-9_-]{1,64}$/i.test(invoiceId)) {
      return new Response("Invalid id parameter", { status: 400 });
    }

    const blobResponse = await env.AZURE_STORAGE.fetch(
      `https://acmeinvoices.blob.core.windows.net/invoices/${invoiceId}.json`,
    );

    return new Response(blobResponse.body, {
      status: blobResponse.status,
      headers: { "Content-Type": blobResponse.headers.get("Content-Type") ?? "application/octet-stream" },
    });
  },
} satisfies ExportedHandler<Env>;

```

Application teams get a drop-infetch()Â binding with zero network overhead between Workers. Neither the OIDC JWT nor the exchanged Azure access token ever enters the applicationâs Worker, and your platform team enforces the host allowlist, token exchange, and audit logging in one place. You can even restrict callers to specific domain operations instead of HTTP requests, by exposing methods overWorkers RPC. And you can restrict who can view or edit the gateway Worker that handles the OIDC exchange, usingWorker-level access controls.

### Whyfederated_credentialsÂ andoidc_tokensÂ are separate bindings with separate issuers

Cloudflare Workers implements two separate OIDC bindings on purpose:

- federated_credentialsÂ exposesfetch(), and signs tokens withhttps://oidc.cloudflare.com/accounts/<ACCOUNT_ID>/federated.
- oidc_tokensÂ exposesgetToken(), and signs tokens withhttps://oidc.cloudflare.com/accounts/<ACCOUNT_ID>.

Both issuers publish their own/.well-known/openid-configurationÂ document pointingjwks_uriÂ to your account's JWKS.

This might sound like a boring implementation detail, but it is what allows your cloud trust policy to enforce non-extractability. For example, on the AWS side, youâd register only the/federatedÂ issuer as an IAM OIDC identity provider and reference it in your IAM role trust policy. This has the effect of requiring thatfederated_credentialsÂ must be used, and blocks the use of the rawoidc_tokensÂ API, when calling AWS from your Worker. Whether that policy grants access to a specific Worker (by matching the sub claim) or to every Worker in your Cloudflare account, application developers deploying to that account can never see or accidentally leak the OIDC token or the short-lived STS credentials.

Consider what could happen if this werenât the case, and your AWS IAM role trusted a single shared issuer for both bindings. Even if your production Worker usedfederated_credentials, if an attacker compromised a deploy token, they could add anoidc_tokensÂ binding to the Worker, callenv.MY_TOKEN.getToken(), exchange the JWT for raw STS credentials, and exfiltrate them outside Cloudflare â bypassing host allowlists, redirect blocks, and role-chaining restrictions.

### Test in Worker Previews without risking using production credentials

When you're iterating on a branch, you don't want preview code accidentally assuming production IAM roles.Worker PreviewsÂ give each branch an isolated, production-like deployment under the same Worker â andfederated_credentialsÂ andoidc_tokensÂ preserve that boundary at the identity layer.

First, Previews do not inherit productionfederated_credentialsÂ oroidc_tokensÂ bindings. If you usewrangler.jsonc, configure Preview bindings underpreviews.federated_credentialsÂ orpreviews.oidc_tokens. Incloudflare.config.ts, useisPreviewÂ to select the staging role for Previews and the production role otherwise:

```
// cloudflare.config.ts
import { bindings, defineConfig } from "cf/config";
import * as entrypoint from "./src/index.ts" with { type: "cf-worker" };

export default defineConfig(({ isPreview }) => ({
  worker: {
    name: "orders-worker",
    entrypoint,
    compatibilityDate: "2026-12-07",
    env: {
      ORDERS_AWS: bindings.federatedCredential({
        provider: "aws",
        roleArn: isPreview
          ? "arn:aws:iam::123456789012:role/orders-worker-staging"
          : "arn:aws:iam::123456789012:role/orders-worker",
        region: "eu-west-1",
      }),
    },
  },
}));
```

Second, Preview deployments receive a distinct cryptographic identity in every signed JWT:subÂ becomesworker:<WORKER_ID>:preview:<PREVIEW_ID>,executionÂ is set to"preview", andpreview_idÂ identifies the Preview. In your production roleâs trust policy, useStringEqualsÂ to matchsubÂ toworker:<WORKER_ID>Â exactly. That excludes Preview tokens.

Weâre also adding support for local development, viaremote bindings. Once youâve deployed your Worker at least once, youâll be able to run your code locally while Cloudflare signs tokens with a distinct subject:worker:<WORKER_ID>:dev.

Point the binding at a test role that trusts that exact subject, then setdev: { remote: true }Â on the binding incloudflare.config.tsÂ orremote: trueÂ inwrangler.jsonc. Both your Preview and production policies will reject these tokens âÂ only your test policy will accept them. This lets you make requests to services that support OIDC from local development machines or agent sandboxes.

## Built for the post-quantum transition

We recently accelerated our timeline to make Cloudflare fully post-quantum by the end of 2027 underProject Quantum Leap, including post-quantum JWT support across our interfaces by the end of Q2 2027.

Today, OIDC bindings sign and advertise tokens with classicalES256Â orRS256Â signatures. If a quantum computer or cryptographic advance were to compromise those algorithms, an attacker could forge valid tokens and assume cloud roles. Defending against that risk means moving to post-quantum signature algorithms likeML-DSAÂ (RFC 9964).

Upgrading workload identity across a fleet of services usually means updating signing code, key management, and auth libraries in every repository. With federated credential bindings, Cloudflare manages token signing, key rotation, JWKS publication, and provider token exchange for you. Cloudflare still needs to add post-quantum issuance and key discovery to Workers OIDC, and major cloud and AI providers do not yet verify ML-DSA OIDC tokens. As we and those providers ship support, Cloudflare can roll out post-quantum signing without you rewriting application code or updating auth libraries.

## Get started

Thefederated_credentialsÂ andoidc_tokensbindings are in open beta. The Cloudflare developer docs include step-by-step guides for configuring each provider â AWS IAM, Google Cloud, Anthropic, and OpenAI â with trust policy examples and SDK setup. Start with thefederated credentials documentationÂ  to beginÂ connecting to external services without static credentials.

Weâd love to hear which providers you want us to add built-in support for next. Tell us on X, and follow@cloudflaredev. We want to do everything possible to let developers building on Cloudflare replace the need for static API keys.

- Cloudflare
- AndrÃ© Cruz
- Brendan Irvine-Broque

---

> 本文由AI自动翻译，原文链接：[You can't leak an OIDC token your Worker never sees: OIDC bindings for Workers](https://blog.cloudflare.com/oidc-workers-bindings/)
> 
> 翻译时间：2026-12-18 07:36
