---
title: 'Ahead of the deadline: how Cloudflare is upgrading your domain''s cryptography'
title_original: 'Ahead of the deadline: how Cloudflare is upgrading your domain''s
  cryptography'
date: '2026-12-11'
source: Cloudflare Blog
source_url: https://blog.cloudflare.com/pq-your-domain/
author: ''
summary: "[翻译失败，原文如下]\n\nYouâ\x80\x99ve probably heardÂ the newsÂ about the Internetâ\x80\
  \x99s urgent need to migrate to post-quantum (PQ) cryptography. At Cloudflare, weâ\x80\
  \x99r..."
categories:
- 未分类
tags: []
draft: false
translated_at: '2026-12-11T17:27:19.191986'
---

[翻译失败，原文如下]

Youâve probably heardÂ the newsÂ about the Internetâs urgent need to migrate to post-quantum (PQ) cryptography. At Cloudflare, weâre working to accelerate the Internetâs PQ migration, so we wanted to share guidance, key actions, and new features weâre adding to protect sites proxied by Cloudflare right now. Â

Before we get into it, hereâs the most time-sensitive item: weâre reissuing the Cloudflare-managed certificates on the visitor-to-Cloudflare connection by January 15, 2027, well ahead of thebrowsersÂ andWindowsÂ deadline. If Cloudflare manages your certificate on this connection, thereâs nothing you need to do. If you upload your own certificate, you may need to replace it by February 23, 2027; read on for more details.

## Rapid changes to the Internetâs cryptography

Over the last few days, several events have created an urgent need to upgrade the Internetâs cryptography. On December 2, 2026, the US government called on organizations toexpeditiously upgradeÂ to post-quantum cryptography (PQC), in response to newly-disclosed mathematical weaknesses in classical cryptography. These weaknesses, which were discovered by AI and thendisclosedÂ to the U.S. government, can be exploited without a quantum computer. The math behind PQC does not have the same weaknesses as the math behind classical cryptography, which is why we are immediately transitioning to PQC.

Several other announcements soon followed:

- NIST urged organizations toaggressively accelerateÂ their PQ transition
- We announcedProject Quantum LeapÂ and, with eight other technology companies,signed a statementÂ in support of this transitionÂ
- Chromeâs Root ProgramÂ advised that on March 15, 2027, Chrome will reject any certificate whose chain contains a certificate authority (CA) key that uses the P-256 elliptic curve, which is not PQ Â
- Windows Trusted Root Certificate ProgramÂ advised that Windows will distrust P-256 CA certificates on February 23, 2027, and Edge will do the same on March 15, 2027.

We are ready for all of these changes. Cloudflare has beenÂ pioneering PQ cryptographysince 2017, and has been protecting the web with free TLS certificatessince 2014. This post will start by covering the features available right now to protect sites proxied by Cloudflare, along with information on what you can do to update your settings on Cloudflare to take maximum advantage of these protections. Then, weâll discuss advanced configurations and new features we are releasing, and finish with a guide to next steps you can take.

## How sites are proxied by Cloudflare

A request to a site on Cloudflare rides on two separate TLS connections: one from the visitor to Cloudflare, and another one from Cloudflare to the site's origin server.

![](/images/posts/583190cd1fa2.jpg)

When thinking about PQ migration, there are two components to consider: post-quantumencryption, and post quantumcertificates and signatures.Â Encryption protects the confidentiality of the data sent over the TLS connection. Certificates and signatures prove who is communicating at each end, and are important for preventing impersonation and unauthorized access. Both are needed for the PQ migration.

Both PQ encryption and PQ certificates useÂpublic key cryptographyÂ as part of the TLS handshake. The TLS record layer (where actual traffic is sent over TLS) usessymmetric cryptography, which is already PQ, and thus does not need to change.

Letâs walk through what you need to know about adding PQ encryption and authentication to each of the two TLS connections in the figure above.

## PQ the Cloudflare-to-origin connection

For the Cloudflare-to-origin protection, weâve fully supported PQ encryption and certificates since JuneÂ 2026.

However, our measurements indicate that the majority of origin-bound traffic does not currently support PQ encryption, with fewer still supporting PQ signatures and certificates. In some situations, remedying this just requires asimple upgrade of your origin serverto support PQ. If your origin server is PQ ready, make sure Cloudflare can connect to it over TLS 1.3 and you have thepost-quantum hybrid compliance modeenabled; Cloudflare will then force PQ encryption for all connections to your origin.

And if your origin server does not yet support PQ? Read on to learn how to protect legacy origin servers with a post-quantumCloudflare Tunnel.

## PQ the visitor-to-Cloudflare connection

The visitor-to-Cloudflare connection has had PQ encryption on by default for years. In fact, over70% of the browser-generated trafficÂ that hits our network uses PQ encryption. Because PQ encryption is only possible with TLS 1.3, itâs worth checking that you havenât disabledTLS 1.3Â for any of your sites.

What about the PQ certificates on the visitor to Cloudflare connection? Today, no operating system or browser supports public PQ certificates, and weâre working with browser vendors to launch apost-quantum certificate systemÂ for the public webÂ in early 2027.

But early 2027 is not today, andChrome, ÂAppleÂ andEdgeÂ have advised that they will start rejecting any certificate issued by a CA using a P-256 elliptic curve on March 15, 2027, withWindowsÂ doing the same on February 23, 2027.

As we wait for the browsers to be ready to trustpost-quantum certificates, the interim guidance is to replace certificate authority (CA) certificates that use P-256 elliptic curves with P-384. Â We should be clear that P-384 elliptic curves are not post-quantum. Â However, these P-384Â elliptic curves have longer key lengths, which provides an additional security margin until post-quantum CAs are ready to be trusted by the browsers.

While all this is great for security, sites that miss the upgrade deadline will be blocked by the browsers. That is not good for site owners that are unprepared for the upgrade. And thatâs why we are taking immediate action to update all sites proxied by Cloudflare as follows:

- Every certificate we manage on the visitor-to-Cloudflare connection that uses a P-256 CA key in the certificate chain will be reissued. We will move it to a chain that uses only P-384 CA keys. This is what the browsers require.
- Each certificate's own key will be moved from P-256 to P-384. The browsers only require this for CA keys, not for leaf certificates, but weâre doing it anyway.
- We are not waiting for renewals. Every P-256 certificateÂ is being reissued early, and we plan to finish byJanuary 15, 2027, a full two months ahead of the browser deadline.
- Weâre renewing over a hundred million certificates. This is just an interim step until thepost-quantum certificate systemÂ for the public web becomes available in early 2027.

These steps will protect sites that use certificates managed by Cloudflare.For the minority of customers that manage their own certificates: you will need toreissueÂ any certificate chains that use P-256 CAs yourself (or move to aCloudflare-managed certificate) before February 23, 2027.Today is a good day to get started on thataction.

Now that weâve covered the basics, weâll get into details, advanced use cases and upcoming features. Â You can also skip all this technical detail, and instead justjump to the end of the blogÂ postfor a checklist of actions you could take next.

### Speeding up the Internet with updates to BoringSSL

[翻译失败，原文如下]

Moving from P-256 to P-384 makes ECDSA signing substantially more expensive, increasing CPU use and potentially connection setup latency. And we need to do this for over a hundred million certificates. Rather than accept that cost at face value, we developed new x86-64 and Arm64 assembly optimizations for BoringSSL, including faster field arithmetic and constant-time inversion. In BoringSSLâs benchmarks, the optimized implementation made P-384 signing 14 times faster than its generic implementation. We have submitted this workupstreamÂ where it is under review, so that we can help reduce the cost of P-384 for other organizations and projects that use BoringSSL.

## Downgrade attacks and minimum TLS versions

The onlyrecommended algorithmÂ for PQ encryption with TLS 1.3 is a key agreement called X25519MLKEM768. Hereâs how to check that this webpage (or any webpage) is using X25519MLKEM768 with Chrome. Right click â Inspect â Security and look for the below.

![](/images/posts/e6e7424f6ca5.jpg)

You can only get PQ encryption when TLS 1.3 is used; TLS 1.2 and below does not support it.

We just want to flag something that many people may understandably miss. If you have TLS 1.3activatedÂ on the visitor to Cloudflare connection, Cloudflare will connect with PQ encryption to any clients that also support PQ encryption.AndÂ this connection will be secure against downgrade attacks, because TLS 1.3 prevents an attacker from forcing a connection to downgrade to a weaker algorithm (i.e. a non-PQ algorithm) during theClientHelloÂ message.This protection, which has been built into TLS 1.3 from the very beginning, means that modern clients are protected by PQ encryption, while legacy clients (that donât support TLS 1.3 and/or PQ encryption) can still connect to the site.

Nevertheless, you may decide that this moment demands setting aminimum TLS versionÂ to TLS 1.3. Because this setting means that certain legacy clients may not be able to connect to your website, it makes sense to check who you might be excluding before flipping the âminimum TLS 1.3â switch. If you use Logpush, check theClientSSLProtocolÂ field to measure how many requests still arrive over TLS 1.2 or earlier. You can pair this withClientRequestUserAgentÂ to identify the clients that may be affected before changing the minimum version.

### Whatâs coming next

Over the last few days, weâve heard from organizations that want an even stricter rule: if a client cannot negotiate TLS 1.3 with PQ encryption, it cannot connect to the site. This request is mostly coming from enterprises and financial institutions that are comfortable requiring their end users to run modern browsers, and are comfortable disconnecting older legacy clients.

This strategy may not make sense for every site; for example, a retailer might prefer to accept older clients rather than turn away visitors. Because every site has its own compatibility requirements, weâre making this rule option available to everyone, even for free accounts. Watch the CloudflareChangelogÂ for a release of this feature before the end of December.

### What else to expect

Weâre also adding more fine-grained tooling that can be used to coaxÂ clients towards PQ. This way you can present an HTML page, rather than outright blocking them by setting minimum TLS requirements. Specifically, weâre working on adding the negotiated TLS key exchange group toRulesetsÂ and CloudflareWorkers, so you can apply your own TLS policyÂ to a sensitive path like /login without changing the TLS settings for the rest of your site. Â This feature will become available during the week of December 13, 2026. Watch theChangelogÂ for updates.

With this new feature, you could start by logging requests that use a known classical key exchange, then challenge those requests with a WAF custom rule. If you want a stricter policy, you could block HTTP requests to /login unless the client negotiated an approved post-quantum group.

![](/images/posts/805cce210ddd.jpg)

You could also use a Worker to show a banner asking visitors to update their browser or client, or pass the negotiated group in a request header so your origin can decide how to respond.

These options run after the TLS handshake, when Cloudflare can see the request path. This is in contrast to a minimum TLS setting, which applies to the whole hostname because the path isnât available during the handshake. Â

## Cloudflare Tunnel to protect your origin

Letâs move on to the origin connection. Today,more than 30%of traffic from Cloudflare to customer origins is protected by post-quantum encryption. If yours isnotÂ one of them yet (checkhere), here's another option: put it behindCloudflare Tunnel. Cloudflare Tunnel could be a good solution for those wishing to protect origin servers that cannot easily be updated.

Hereâs what it looks like:

![](/images/posts/24ebb4a308b2.jpg)

The connection fromcloudflaredÂ to Cloudflare already uses X25519MLKEM768, protecting that connection with PQ encryption without requiring changes to your origin server. As you can see, with this configuration, everything is PQ encrypted except the communication from the cloudflared software agent to the origin server itself. But the cloudflared can be installed âclose toâ or even on the origin server itself, which minimizes this exposure.

We are also working to add PQ authentication to Tunnel using PQ certificates.

You might wonder how this is possible, given that as of December 2026, no public root store on any browser or OS can trustanyPQ certificates. To get around this, we are using aprivateÂ ML-DSA CA, which signs certificates using the post-quantum ML-DSA algorithm. Our internal CA already supports issuing ML-DSA certificates, and will package the corresponding ML-DSA trust anchor in the cloudflared software agent; this allows us to verify ML-DSA certificates directly without depending on support from any root stores. Â

Customers will be able to enable PQ certificates in Cloudflare Tunnel via a configurationÂ flagÂ in January 2027, with this setting becoming generally available by default in February; again, watch ourChangelogÂ for updates.

## A direct PQ origin connection

If you don't want to use Cloudflare Tunnel, you can still PQ encrypt the direct connection to your origin today. Here, the configuration changes a little bit: on this connection Cloudflare is the client, the origin server is the server. This means that the origin server determines whether or not we can negotiate PQ encryption. If your server does not support TLS 1.3 PQ encryption and certificates, we can't upgrade it for you, and the connection will not be PQ.

But we can notice if your origin server is PQ ready, and if so start negotiating PQ with it.

### PQ encryption is (usually) one software update away

Automatic key exchangeÂ is on for every zone, on every plan (and if itâs not for whatever reason, itâs available to beconfigured).Â About once a monthÂ it scans your origin server to learn which key agreements it supports. When it finds X25519MLKEM768, Cloudflare sends that key share in the initial ClientHello of every new connection, establishing PQ encryption with no extra round trip and no setting to change. This already protectsmore than 45 billion connectionsÂ to origins a day.

For PQ encryption to be negotiated, your origin's TLS software has to support TLS 1.3 with X25519MLKEM768. OpenSSL 3.5 and later turn it on by default, and in our docs you can find a more completelist of the other librariesÂ that support PQ. But just turning it on for the origin may not mean itâs actually enabled end-to-end. Check everything that terminates TLS in front of the origin as well: load balancers, WAF appliances and other middleboxes. Then test it from any machine with (for example) OpenSSL 3.5:

```
openssl s_client -connect origin.example.com:443 -groups X25519MLKEM768 -brief
```

[翻译失败，原文如下]

If the output includesNegotiated TLS1.3 group: X25519MLKEM768, your origin is ready and the next Automatic key exchange scan will find it. We are currently working on an on-demand scanner to allow you to help tell Cloudflare when youâve updated your origin and will announce availability by March 2027. Follow theChangelogÂ for more updates.

![](/images/posts/b5246cfe04ab.jpg)

If you want a guarantee and not a preference, go toSSL/TLS > OverviewÂ in the dashboard. Select âconfigureâ and underOrigin connection & post-quantum encryption, choose thePost-quantum hybridÂ compliance requirement. On TLS 1.3 connections, Cloudflare will then offer your origin nothing but PQ encryption. A TLS 1.3 origin that doesnât support it gets a525 errorÂ rather than a classical connection, and so does anyfetch()Â from a Worker on that zone. To avoid 525 errors, you should first run the test above before you selectpost-quantum hybridÂ compliance.

### PQ certificates: possible today with your own CA

Encryption keeps the traffic private. Certificates prove who is communicating at each end.

First, itâs important that you adjust your settings to specify how Cloudflare should validate your origin certificate. For example, in Cloudflareâsencryption modes, selectingÂFull modeÂ means that Cloudflare encrypts the connection but accepts any certificate your origin presents.Full (strict)Â verifies the certificate is unexpired and is issued by a publicly trusted CA, by Cloudflare Origin CA, or by a CA in your Custom Origin Trust Store.

As we mentioned earlier, there are no browser or OS root stores that trust a public PQ certificate authority (CA), so we again rely onprivateML-DSA certificates (for now). That works here because you control both ends: you can configure the CA that Cloudflare trusts for your zone, and also the certificate served by your origin server. In fact, on the origin side we have two features that haveaccepted ML-DSA certificatesÂ since June 2026:

- Your origin proves itself to Cloudflare.Â Upload your ML-DSA CA toCustom Origin Trust Store, and Cloudflare accepts only origin certificates that chain to it. This is part ofAdvanced Certificate ManagerÂ and needs Full (strict).
- Cloudflare proves itself to your origin.Â Upload an ML-DSA client certificate toAuthenticated Origin Pulls, for a zone or for a hostname, and Cloudflare presents it on every connection. This is free on every plan.

On your side, configure the origin to require the ML-DSA client certificate and reject anything else. OurguideÂ has the OpenSSL commands and the NGINX configuration, and thelaunch postÂ explains how it works under the hood.

So if your origin negotiates X25519MLKEM768, presents an ML-DSA certificate that chains to your Custom Origin Trust Store, and requires our ML-DSA client certificate, you are all set. The connection from Cloudflare to your origin is post-quantum today: encrypted, and authenticated in both directions. Â

### Coming soon, PQ Origin CA

This setup we just described requires you to run your own private ML-DSA CA. Customers who do not want to operate their own CA can useCloudflare Origin CA.With Origin CA, Cloudflare issues a certificate for the origin hostname, the customer installs it on the origin server, and Cloudflare verifies it when connecting in Full (strict) mode. Today, Origin CA issues classical certificates. In January 2027, customers will also be able to issue private ML-DSA certificates from Origin CA, making PQ authentication available without having to operate their own private CA.

## Your to-do list, and the dates

Hereâs a summary of everything we covered in this post.

If you...

Do this

Want PQ encryption for your visitors

Nothing, if TLS 1.3 is on. It is by default.

TLS 1.3

Want to turn away visitors who can't do PQ encryption

As a first step, set the minimum TLS version to 1.3 today. It turns away TLS 1.2 and older, but not TLS 1.3 clients without PQ encryption. The setting that requires PQ encryption arrives before the end of December.

Minimum TLS version,Changelog

Use the certificates that Cloudflare manages

Nothing. We are reissuing them on P-384 by January 15, 2027.

Universal SSL

Upload your own certificates

Check each chain for a CA with a P-256 key, and replace the certificate before February 23, 2027.

Custom certificates

Can't change your origin's TLS software

Put the origin behind Cloudflare Tunnel.

Cloudflare Tunnel

Can change your origin

Turn on Full (strict). Move to TLS 1.3 with X25519MLKEM768, then test it.

Full (strict),PQ to your origin

Want PQ certificates to your origin now

Use Custom Origin Trust Store and Authenticated Origin Pulls with your own private ML-DSA CA.

Step-by-step guide

Use Origin CA certificates

Plan to install an ML-DSA certificate when we release them.

Origin CAWatch ourChangelog

Check how much of your traffic is PQ already

Check the dashboard or logpush

PQ visibility

Test any hostname for PQ readiness

Use Cloudflare radar

Cloudflare Radar

Here are the important dates to keep in mind:

- January 15, 2027: every visitor-to-Cloudflare certificate Cloudflare manages will be on P-384.
- February 23, 2027:Windows stops trusting P-256 roots. Â If you manage your own certificates on Cloudflare that rely on P-256 CAs, make sure to move to a Cloudflare-managed certificate, or reissue your own certificate, by this date!
- March 15, 2027:Chrome, Apple, and Microsoft Edge reject certificate chains that contain a P-256 CA key.

You can follow every product's PQ status on ourpost-quantum product documentation, and watch ourChangelogÂ for the forthcoming features discussed in this blog. Â Many more updates are coming as we continue onwards withProject Quantum Leap.

- Cloudflare
- Sharon Goldberg
- Alex Krivit

---

> 本文由AI自动翻译，原文链接：[Ahead of the deadline: how Cloudflare is upgrading your domain's cryptography](https://blog.cloudflare.com/pq-your-domain/)
> 
> 翻译时间：2026-12-11 17:27
