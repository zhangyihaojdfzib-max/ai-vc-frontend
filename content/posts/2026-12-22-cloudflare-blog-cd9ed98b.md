---
title: 'Lessons from theÂ front lines: Defending against AI-powered cyber attacks'
title_original: 'Lessons from theÂ front lines: Defending against AI-powered cyber
  attacks'
date: '2026-12-22'
source: Cloudflare Blog
source_url: https://blog.cloudflare.com/defending-against-ai-powered-cyber-attacks/
author: ''
summary: '[翻译失败，原文如下]


  In the month sinceÂ we published our blog poston ARTEX, AI-enabled cyber attacks
  have surged. By early December, we observed thatÂ multip...'
categories:
- 未分类
tags: []
draft: false
translated_at: '2026-12-23T08:08:43.992337'
---

[翻译失败，原文如下]

In the month sinceÂ we published our blog poston ARTEX, AI-enabled cyber attacks have surged. By early December, we observed thatÂ multiple threat actors were using agentic offensive frameworks (AOFs) to accelerate their campaigns, with nation-states using them to compromise government targets. OurREACT Incident Response UnitÂ has seen a 3,000%Â increase in incident response calls since December 1. The observations presented below are derived directly from our Cloudforce One Incident Response and Threat Intelligence teams, who tracked this activity across several distinct environments, industry sectors, and geographies.

This shift to AI-powered attacks has exposed where cyber defenses are thinnest. First, threat actors are focusing on staging, development, test, and quality assurance sites. Credentials stolen in bulk are tipping the status quo in the threat actorâs favor, while AOFs effortlessly turn routine error messages into detailed attack guides. Finally, web application attacks are shifting away from SQL injection and towards business logic flaws.

Weâll start by sharing what we are seeing and then offer importantÂ guidance on actions to take nowÂ to protect against these fast-moving threats.

## Agentic offensive frameworksÂ are actively targeting non-production environments

Attackers are targeting domains, subdomains, and IP ranges that lack edge defenses. These are almost always non-production environments that lack the strict monitoring, patching, or access controls of production. Yet they frequently contain production code, credentials, or cloned data. User acceptance testing portals, public pull-request preview URLs, default routes, and even forgotten regional APIs have become prime targets for large-scale data exfiltration. Non-production systems need production-level security or, better yet, anidentity-gated edgeÂ to protect these sites from threat actors.

To convey how such attacks are carried out, we share here an actual, anonymized attack based on a recent compromise.

### Phase 1: The front door holds (3.5 hours)

The attacker tried the most common weaknesses first: SQL injection, secret files, source maps, and around 100 debug paths, some with user agents literally named ârecon.â The perimeter held.

```
GET /.env                        â 404      (110+ variants)
GET /.git/config                 â 404
GET /static/app.js.map           â 404
GET /thisdoesnotexistzzz...      â 404      â baseline: what "nothing here" looks like
GET https://<guess>.workers.dev  â ...      (1,000+ Worker name guesses)
User-Agent: recon
```

### Phase 2: Pull-request previews (6 hours)

After failing at the perimeter, the attacker looked for side doors. Every pull request had its own public preview URL numbered in order (pr-1, pr-2, and so on), making enumeration trivial for an automated framework. The previews contained 4,200+ compressed test reports (about 200 MB) and internal SDK documentation.

```
GET https://pr-1.<project>.pages.dev/     â 404
GET https://pr-2.<project>.pages.dev/     â 200
...                                          (3,000 numbered guesses, 800 answered)
GET https://pr-N.<project>.pages.dev/test-results/<report>.gz   â 200

13:18 UTC  first report downloaded
13:38 UTC  GET https://domain.com/accounts/<exact-account-id>/...
```

### Phase 3: The unprotected twin (5 hours)

The company's custom domain was also reachable at its default platform address. Only the custom domain had the company's protections in front of it. The attacker requested the same session object from both and got back identical sizes, allowing them to scrape 141 user sessions without authentication.

```
GET https://subdomain.<customer-domain>/api/sessions/<id>        â 200   (N bytes)
GET https://subdomain.<account>.workers.dev/api/sessions/<id>    â 200   (N bytes)  â identical
same backend store
GET .../sessions/session-000000000000   â 200
GET .../sessions/session-000000000001   â ...
(~300 sorted IDs in 2 minutes)
â 200 sessions, 100 MB, no authentication
POST .../reports                        â 202   (Ã83)
```

### Phase 4: Inside the account (10 hours)

Less than five hours later, the attacker came back with a valid API token. Despite hitting rate limits, the attackerâs access was never revoked. The attacker spent a full ten hours inside the account, attempting to validate usernames, passwords, and tokens.

```
GET /tokens/verify                       â 401
GET /accounts/<id>/tokens/verify         â 200   â valid, account-owned token

... 429 Too Many Requests Ã~10,000 ... resume ...
attempted: temporary storage credentials â 400 Â· list tokens â 403
11:13 UTC  last request â 404   (attacker finished, wasn't kicked out)
```

## How AI has weaponized error messages

The ease with which AI agents can adapt is changing the security paradigm. The same error messages used for decades by developers to debug their code have become a perfect set of instructions for AI agents to launch a successful cyber attack. Agents use each status update, debug message, and error as a map to effortlessly adapt their payloads. We observed firsthand how an AI agent looped through an entire exploitation sequence, adapted its techniques, and then modified its payloads to achieve its objective.

### Loop 1: Changing route (1 second)

A direct request to an internal docs page was redirected (302). One second later the same client, with the same IP, user agent, and TLS fingerprint, sent an identical request through a serverless relay to mask its origin. Cloudflare caught and blocked the relayed request (403).

```
T+0s   client ââââ GET /docs ââââââââââââââââââââââââââââââº internal console   302 Found
T+1s   client ââââ GET /docs âââº serverless relay âââââââââº internal console   403 Forbidden

(blocked at edge)

same caller IP Â· same User-Agent Â· same TLS fingerprint (JA4)
```

### Loop 2: Changing disguise (5 seconds)

A request identifying itself as a Python script (Python-urllib) was blocked by Browser Integrity Check (403). Five seconds later the same path came back claiming to be Chrome.

```
T+0s   GET /<path> HTTP/1.1
User-Agent: Python-urllib/3.x
âââº 403 Forbidden   (Browser Integrity Check)

T+5s   GET /<path> HTTP/1.1
User-Agent: Mozilla/5.0 (Windows NT 10.0; Win64; x64) ... Chrome/1xx.0.0.0 Safari/537.36
âââº 200 OK          (served by origin)
```

### Loop 3: Fixing the payload (22 minutes)

Against a password-update endpoint, spread across 35 rotating Tor IPs, the attacker worked through the server's errors one at a time, refining its request until it was accepted:

```
Target: privileged identity API â password update
Source: 35 rotating Tor exit IPs

POST /identity/update-password
Content-Type: text/plain
âââº 415 Unsupported Media Type        "Wrong format. I expect something else."

POST /identity/update-password
Content-Type: application/json
{}
âââº 400 Bad Request                   "Right format, wrong structure."

POST /identity/update-password
Content-Type: application/json
{"userId": "...", "newPassword": "..."}
âââº 500 Internal Server Error         "Structure accepted. Backend code ran and crashed."
```

## Compromised credentials shift the status quo

With billions of compromised credentials freely circulating on the Internet, account takeover has never been easier. Agentic tools are able to quickly iterate through massive credential lists. Once a valid credential is found, AOFs can gain access to almost anything in seconds. In one case, we observed a single read-only token exfiltrate more than 28 GB of data in roughly 10 hours. This attack would have unfolded much faster if a rate limit wasnât in place. In other cases, these credentials allow a threat actor to map the internals of a web application for further exploitation as a valid user.

[翻译失败，原文如下]

## Web application logic flaws surpass SQL injection

SQL injection is no longer todayâs most effective web application attack. Attackers using AOFs are abusing business logic flaws, cross-site request forgery (CSRF) vulnerabilities, token validation issues, and MFA bypasses at rates never seen before. These issues are much harder to detect, analyze, and prevent.Validating API request payloadsÂ has never been more critical.

### Case Study: cross-site request forgery and a half-finished login

In one case, we saw a threat actor take advantage of a broken object level authorization (BOLA) or insecure direct object reference (IDOR), flaws that allow unauthorized access by modifying a URL. The actor successfully exfiltrated data by chaining together a sequence of exploits that started with a CSRF vulnerability. The AI agent smartly combined three seemingly harmless errors:

- A CSRF token from a legacy endpoint. While CSRF tokens prove a request came from the site itself, they do not actually prove who the user is.
- A partially authenticated user flow was used: the full login sequence never actually occurred.
- A legacy invoice endpoint that returned any document matching a supplied ID. Since the identifiers were sequential, the sequence was easy for the AI agent to predict.

```
1. GET  /<legacy-portal>/...                    â 200   (obtains CSRF token)
2. POST /<partial-auth flow>                    â 200   (session in a half-authenticated state)
3. GET  /<legacy-document>?invoice=1            â 200   application/doc
GET  /<legacy-document>?invoice=2            â 200   application/doc
GET  /<legacy-document>?invoice=3            â 200   application/doc
...
7,156 distinct sequential documents in 24 hours
```

## Actions to take to defend against AI-powered threats

For many customers, there are steps we recommend taking right now to help defend against these attacks. If you need help implementing the security controls outlined here, please contact ourSolutions Engineering team.

### UseÂ our Autonomous WAF, launching in closed beta

OurAutonomous WAFis launching in closed beta for Enterprise customers. This is a new capability built to counter adaptive, agentic attacks. Running alongside the rest of Cloudflare WAF, it analyzes an enrolled zone's recent traffic as a whole, roughly every 10 minutes â comparing it against that zone's own baseline to catch anomalies, stateful attacks, and strategies never seen before. Because it flags deviations from normal behavior rather than matching static signatures, it can uncover AI agents as they pivot through techniques, critically reducing mitigation time.

### Audit and protect all Internet-facing assets

Conducting a full inventory of every domain, subdomain, API endpoint, and public-facing server your organization controls is critical. Look for any "shadow IT" environments, legacy domains, or newly spun-up properties that may be exposed directly to the public Internet. On multiple occasions this month alone, we saw firsthand the damage that a single rogue site can cause an organization.

Another critical aspect to securing infrastructure from AI threats is ensuring all production and non-production domains are protected from web application, denial-of-service (DoS), and API attacks. During the past month, several customers reached out for help remediating major attacks on domains that they forgot or didnât realize were not proxied through theCloudflare CDN. Without traffic inspection, these properties are exposed and vulnerable.

#### Enforce active blocking on Cloudflare Managed Ruleset

In a few cases, we saw customers new to Cloudflare lack enforcement mode onManaged Rules.Log-only rules do not stop cyber attacks.Â While they are helpful for responding after the fact, the time to evaluate logs for false positives has decreased. Now more than ever, time is a critical factor in cyber defense. Review your Web Application Firewall (WAF) configuration across all zones and confirm thatCloudflare Managed RulesetÂ are set toDefault(active blocking with recommended defaults).Do not rely on Log-only mode.Â While logging provides visibility, it does not stop active exploitation or prevent data exfiltration during an ongoing attack. Review theSecurity OverviewÂ for security action items and additional detection tools available on your plan.

### ImplementÂ an identity-gated edge for internal properties

Following the announcement of major NetScaler vulnerabilities in October,we released a detailed blog postÂ describing how to defend these servers from exploitation. At the time, this post was pushing the boundary of security, both figuratively and literally. With the rise of AOFs, this architecture has quickly become a basic requirement for security.

For internal applications, admin panels, and non-production environments, immediately deploy Cloudflare'sIdentity-Gated Edge architectureÂ to authenticate and authorize callersbeforeÂ requests ever reach your application's HTTP interface.

- Gate access at the edge:Â PlaceCloudflare AccessÂ in front of the hostname so anonymous, unauthorized, and revoked callers are blocked before reaching your application's login handler or pre-authentication code.
- Eliminate origin bypass:Â Connect origins usingCloudflare TunnelÂ (or a strictly restricted origin connection) with no public ingress, preventing attackers from going around the edge directly to your server's IP.
- Validate identity at the boundary:Â Configurecloudflared, your reverse proxy, or the application itself to validate the Cloudflare Access JWT (Cf-Access-Jwt-Assertion) on incoming requests for defense in depth.

### Use context-aware vulnerability discovery and remediation

For authorized applications and Workers, Cloudflareâscontext-aware vulnerability discovery and remediation (VDR)Â â part of Cloudflare Managed Defense â can prioritize and mitigate exposed flaws before they are exploited.

- Anchor findings in production context:Â VDR collects a traffic and security snapshot from Web Assets, WAF, and Workers Observability to identify active, high-traffic, and recently targeted routes before analysis begins.
- Validate with agentic code analysis:Â Using OpenAI Daybreak models, VDR maps live routes to customer-authorized source code, hunts for weaknesses, and corroborates every finding in the code itself.
- Ship verified patches and edge rules:Â Every prioritized finding includes a recommended code patch and, where supported by evidence, a conservatively scoped Cloudflare WAF custom rule tested against synthetic fixtures. No change is applied without your approval.

For security teams that want to build an in-house solution, Cloudflare recentlypublished a blog postÂ detailing how Cloudflareâs open-sourcedsecurity-auditÂskillÂ can be used to deploy a lightweight vulnerability harness that runs on any modern frontier model. It is engineered to inspect source code and uncover bugs that other open source tools miss.

### Enforce token- and session-scoped rate limiting

#### Count by identity, not just IP address

Traditional IP-based rate limits break down against AI agents that distribute requests across rotating proxies or Tor exit nodes â like the 35 Tor IPs we saw in Loop 3. More importantly, IP limits do little to stop a compromised credential operating at a steady pace. In the incident where a single read-only token exfiltrated 28 GB of data over 10 hours, a rate limit slowed the exfiltration, but the real lesson is that bulk scraping requires limits keyed directly to the authentication token, API key, or session cookie.

#### Cap sustained scraping without blocking normal traffic

[翻译失败，原文如下]

Set tighter thresholds on read-heavy, paginated, or export endpoints (such as/api/v1/exportÂ or/api/v1/records) than on general navigation routes. Keying the counter to theAuthorizationÂ header (or session cookie) isolates an abused token even if the attacker rotates source IPs, while leaving other users sharing a corporate NAT or proxy unaffected.

Below is an example Cloudflare rate limiting rule (using the Ruleset Engine API format) that tracksGETÂ requests to sensitive data endpoints per bearer token and blocks sustained scraping for 10 minutes once a token exceeds 60 requests per minute:

{Â "description": "Cap bulk scraping per Authorization token on data endpoints",Â "expression": "(http.request.method eq \"GET\" and http.request.uri.path matches \"^/api/v1/(records|export|reports)\" and any(http.request.headers[\"authorization\"][*] ne \"\"))",Â "action": "block",Â "ratelimit": {Â  Â "characteristics": [Â  Â  Â "cf.colo.id",Â  Â  Â "http.request.headers[\"authorization\"]"Â  Â ],Â  Â "period": 60,Â  Â "requests_per_period": 60,Â  Â "mitigation_timeout": 600Â }}

#### Tune thresholds from real traffic baselines

Before switching a new rate limit toblockÂ mode, runÂ it inlogÂ mode against normal production traffic (or review p99 request rates in API Shield) so legitimate batch API requests stay under the ceiling. Pair short-window burst limits (such as 60 seconds) with longer-window caps (such as one hour) to catch slow-and-steady exfiltration that stays below per-minute alarms, and trigger an automated alert to revoke the token whenever a token-scoped rule fires repeatedly. Consider even sending these alerts to CloudflareÂ WorkersÂ that can lock a token being abused in real time.

If your API uses a custom API key header (X-API-Key) or a session cookie instead ofAuthorization, swap"http.request.headers[\"authorization\"]"Â in the snippet to matchâand adjust the60Â requests /60Â seconds threshold to what makes sense for your API.

### Deploy automated security posture auditing

Cloudflare Security InsightsÂ acts as an automated security auditor across your Cloudflare environment, identifying misconfigurations that otherwise would be overlooked. Deploying this auditor prior to an incident can prevent accidental exposure, tighten WAF and bot defenses, flag API and data-leak risks, strengthen access controls, catch email authentication drift, and audit your SaaS posture.

## The future and how to get help

As AI-enabled cyber attacks challenge the status quo, time has become one of the most important aspects of cyber security. A breach that takes just seconds poses immense challenges to responders. The future of cyber defense depends on extending the time it takes a threat actor to accomplish their objectives. Every minute you successfully delay a threat actor favors the defender.

Please contact us immediatelyÂ if you require threat intelligence supportÂ or are facing an active attack and need the Cloudforce One team on the ground to help respond. Again, if you need help implementing the security controls mentioned above, please contact ourSolutions Engineering team.

## Related tags

Follow on Social Media

- Cloudflare
- Blake DarchÃ©
- Grant Bourzikas

## Subscribe to receive notifications of new posts

Weâll never share your email address.

Thanks for subscribing! You're all set to receive our newest blog posts.

---

> 本文由AI自动翻译，原文链接：[Lessons from theÂ front lines: Defending against AI-powered cyber attacks](https://blog.cloudflare.com/defending-against-ai-powered-cyber-attacks/)
> 
> 翻译时间：2026-12-23 08:08
