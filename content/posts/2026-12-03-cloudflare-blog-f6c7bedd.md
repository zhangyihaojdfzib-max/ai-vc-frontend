---
title: Cloudflare will be fully post-quantum in 2027
title_original: Cloudflare will be fully post-quantum in 2027
date: '2026-12-03'
source: Cloudflare Blog
source_url: https://blog.cloudflare.com/project-quantum-leap/
author: ''
summary: '[翻译失败，原文如下]


  Ten years ago, and just two years after having dramatically improved security on
  the Internet byrolling out Universal SSL, Cloudflare dec...'
categories:
- 未分类
tags: []
draft: false
translated_at: '2026-12-04T03:02:44.396024'
---

[翻译失败，原文如下]

Ten years ago, and just two years after having dramatically improved security on the Internet byrolling out Universal SSL, Cloudflare decided that the future was post-quantum and that, given our scale, we had a responsibility to be part of leading the process of helping build a post-quantum Internet. Our first blog post on post-quantum encryption,announcing open-source post-quantum code, dates to 2017. Seven years ago we wrote aboutour experiments with Google on post-quantum TLS. Four years ago,we allowed our customers to enable post-quantum encrypted TLSÂ on their domains andupgraded Cloudflare Tunnel to support post-quantum encryption. Three years ago we madepost-quantum encryption available to all customers, for free. You can read the full ten-year history of Cloudflareâs leadership, research and industry experimentation viaour many blog posts on the subject.

Weâve also played a large role in standardizing post-quantum cryptography throughMerkle Tree CertificatesÂ which are vital to the coming full post-quantum transition. You can read more aboutour work on them hereÂ and our push tobuild a post-quantum certificate authority.

Part of Cloudflareâs promise to our customers and to the Internet at large is that we believe our motto: helping build a better Internet. Our promise is to always be ahead of whatâs coming next. Thatâs one reason we started our post-quantum efforts so long ago and why73% of browser-generated connectionsÂ to Cloudflare are post-quantum encrypted today.

Earlier this year we announced we planned to be fully post-quantum by 2029. We are accelerating that plan to complete the work next year, 2027.

When we started upgrading to post-quantum cryptography in 2016, the reason was quantum computers. AI-accelerated research has given us a second reason, and a reason to move faster. Our own analysis of the risk over recent months, and yesterdayâsjoint statementÂ from the National Security Agency, the Cybersecurity and Infrastructure Security Agency, and the Office of the National Cyber Director, have led us to bring the date forward.

The joint statement says that new discoveries âimpact the security of some cryptography currently in use.â Its current assessment is that recent advances âdo not present an immediate and widespread threat to that cryptography.â It also says the government has further accelerated the move to post-quantum cryptography, and that industry and government need to âexpeditiously upgrade our digital infrastructure.â For us, that means moving every system that depends on RSA or elliptic curve cryptography (together, sometimes called classical cryptography) to post-quantum cryptography, two years sooner than weâd planned. But weâre ready to do it.

In 2019, we began the migration of TLS topost-quantum encryption, upgrading the protocol that secures connections to websites. In 2022, we started collaborating on redesigning the WebPKI, the system of certificates browsers use to check a siteâs identity, aroundpost-quantum certificates. Today,73% of human connectionsÂ to Cloudflareâs network use post-quantum encryption. But those connections still use classical certificates to prove whoâs on the other end. Weâve also been working on fixing that.

Encryption protectswhatÂ you send. Authentication proveswhoÂ youâre talking to. We upgraded encryption first, and that was deliberate. Someone can record encrypted traffic today and store it until they find a way to break it, so traffic that has to stay private for years needs post-quantum encryption now. Authentication is different. Breaking it in the future doesnât expose conversations that have already happened. So authentication could come second, as long as it was done before anyone could break it. AI-accelerated research changed that, and replacing all systems across the Internet could take years. So weâre hitting the gas on post-quantum authentication.

But we canât do this alone.

Most cryptographic connections involve more than one party. Thatâs why weÂ will be working with the broader ecosystem of standards bodies, third-party vendors, and open-source software to upgrade with us and help protect the Internet.

This is our new timeline:

Done by end ofâ¦

Milestone

All key system components (like our internal certificate authority) support post-quantum cryptography, unblocking the migration for the rest of the company.

Q1 2027

Cloudflare is ready to issue post-quantum MTC certificates, to support the WebPKI and our future Certificate Authority.

Q2 2027

Internal and customer-facing interfaces all support post-quantum JWT tokens and post-quantum encrypted and authenticated TLS and SSH.

All Cloudflare products and their internal infrastructure are fully post-quantum. Cloudflare will mandate that critical vendors use post-quantum cryptography to protect our data.

## How you can use Cloudflare to make the post-quantum transition

If you use Cloudflare there are a lot of options that help get you post-quantum ready. We invested in post-quantum cryptography early, so your traffic can be protected today, even if you haven't started migrating yourself. Cloudflare acts as a protective layer in front of your traffic. Connections between your visitors and Cloudflare use post-quantum encryption now, before your own servers support it. Â

Connections to sites that use Cloudflare:Weâve deployed post-quantum encryption on the visitor-to-Cloudflare connection by default since 2022. You can also see how much traffic to your domain is post-quantum encrypted on theCloudflare dashboard.

Connections between Cloudflare and origin servers:The connection from Cloudflare to origins already supportspost-quantum encryptionÂ andpost-quantum authentication with private CA. For origin servers that are not yet ready to move to post-quantum cryptography, you can instead put your origin server behindCloudflare Tunnel,Â which tunnels your connection over post-quantum encryption today, and with post-quantum authentication soon.

Enterprise networking:Cloudflare One, our SASE platform, supportspost-quantum key agreementÂ on every on-ramp and off-ramp, includingIPsec. We are in the process of adding support for post-quantum certificates in Cloudflare One.

Infrastructure access:For administrative access to servers using post-quantum encryption, you can useAccessÂ for Infrastructure SSH. This product is also being upgraded to support post-quantum client certificates.

## How weâre accelerating

The migration for TLS certificates is well underway with a PKI redesign withMerkle Tree CertificatesÂ (MTCs)Â â we ran and concluded a successfulpilot with ChromeÂ earlier this year. Â

The next step is to have MTCs available to the whole Internet. To meet this goal, CloudflareÂ is accelerating our MTC project, and shifting our internal deadlines to be ready as early as possible, both from a technical and compliance standpoint. We plan toissue our first MTCsÂ in early 2027, which,as allpost-quantumupgrades, will be free. Traffic for hostnames proxied through Cloudflare will be protected with post-quantum certificates.

Upgrading all our systems to post-quantum cryptography is an effort of massive size and scope. To ensure that our work is deep and thorough, weâre proceeding in an orderly fashion but with great urgency. As weâve done in thepastÂ (e.g. when Cloudflare has had an outage) every team in the company will be part of the effort to ensure that all our systems are upgraded to post-quantum cryptography.

## Cloudflare is here for you

[翻译失败，原文如下]

Our commitment to post-quantum security remains the same as it has been since we began this journey in 2016: your traffic behind Cloudflare will be protected from evolving threats.Â Because we believe that everyone deserves to be protectedÂ with the safest cryptography, our implementation of post-quantum cryptography has always been provided atno additional cost. Post-quantum encryption is already widely deployed throughout our network, weâre actively deploying post-quantum authentication (certificates and tokens) across our platform, and we will launch our post-quantum certificate authority early next year.

## Related tags

Follow on Social Media

- Cloudflare
- JP Aumasson
- Mari Galicer
- Sharon Goldberg

## Subscribe to receive notifications of new posts

Weâll never share your email address.

Thanks for subscribing! You're all set to receive our newest blog posts.

---

> 本文由AI自动翻译，原文链接：[Cloudflare will be fully post-quantum in 2027](https://blog.cloudflare.com/project-quantum-leap/)
> 
> 翻译时间：2026-12-04 03:02
