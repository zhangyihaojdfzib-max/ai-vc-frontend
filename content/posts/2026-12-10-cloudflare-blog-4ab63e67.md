---
title: "Cloudflareâ\x80\x99s forced withdrawal of 1.1.1.1 from Belgium"
title_original: "Cloudflareâ\x80\x99s forced withdrawal of 1.1.1.1 from Belgium"
date: '2026-12-10'
source: Cloudflare Blog
source_url: https://blog.cloudflare.com/1111-withdrawal-from-belgium/
author: ''
summary: '[翻译失败，原文如下]


  On January 2, 2027, Cloudflare will stop offering its public DNS resolver1.1.1.1Â in
  Belgium, as a result of a recent court order directe...'
categories:
- 未分类
tags: []
draft: false
translated_at: '2026-12-10T16:13:43.749592'
---

[翻译失败，原文如下]

On January 2, 2027, Cloudflare will stop offering its public DNS resolver1.1.1.1Â in Belgium, as a result of a recent court order directed at online infringement. On that date, 1.1.1.1 will stop answering requests from clients with IP addresses geolocated to Belgium. That means that those organizations or individuals still relying on 1.1.1.1 in Belgium will find themselves unable to access websites or applications, without explanation. Because we know the importance of a functioning Internet, we are alerting the public now so that affected users can change their DNS resolvers and avoid interruption.

We do not take this step lightly, and we are genuinely sad for what it means for the Internet in Belgium and more broadly. In the long term, driving reliable, secure, and privacy-protecting DNS resolvers out of the market harms Internet users while doing nothing to meaningfully prevent online piracy. In the short term, shutting down a public DNS resolver in a country creates a real risk of significant disruptions.

But removing 1.1.1.1 from BelgiumÂ is our only viable option for avoiding substantial court-ordered penalties. The French-speaking Commercial Court of Brussels,Â at the request of rightsholders DAZN and The 12th Player, has directed Cloudflare, Google, and Cisco to block access to allegedly infringing websites through each companyâs public DNS resolver, and imposedÂ penaltiesÂ of â¬100,000 per day of noncompliance.Â Just as Quad9 recentlyexited France, we are forced to take the same step inÂ Belgium because blocking websites through 1.1.1.1 would require fundamental changes to our service that are both unworkable and deeply problematic.

We have appealed the underlying court order in this case and will continue to fight against these sorts of blocking efforts. But we unfortunately do not expect to be able to avoid at least temporaryÂ removal of 1.1.1.1 from Belgium while we challenge the order.

## How we got here

For several years now, rightsholders across Europe have sought blocking of infringing websites through public DNS resolvers. As a refresher,DNS resolversÂ are a fundamental and necessary component of the Internet infrastructure that translate domain names to IP addresses. Cloudflare â like Google, Cisco, Quad9, and others â offers a free global public DNS resolver designed for privacy, speed, and security.

Because of the nature of the service, trying to block websites through public DNS resolvers isboth ineffective and wildly disproportionate. While rightsholdersÂ have a legitimate interest in preventing online piracy, there are farbetter waysÂ to address the problem. The push to block through public resolvers accomplishes little to nothing in preventing piracy, does real damage to the Internet, and distracts from urgent cybersecurity issues that should be the focus of attention right now.Â  Â

Cloudflare has had success pushing back on DNS blocking requests in a number of cases: a German courtrejectedÂ efforts to require DNS blocking; a Portuguese court dismissed a request on procedural grounds; and a French court held that Cloudflare had sufficiently complied with its order through means other than 1.1.1.1. But every new lawsuit asks a court that is unfamiliar with the underlying technology and considerations to decide the issue anew.

In Belgium, rightsholders DAZN and The 12th Player found a court willing to order blocking through public DNS resolvers and impose substantial penalties for noncompliance. This began in March 2025, when a court issued anex parteÂ order without Cloudflareâs involvement, notifying us weeks later in April. For over a year, weâve challenged the mandate, presenting expert reports and other evidence to support our position that we should not be required to rearchitect a public DNS resolver like 1.1.1.1 for content blocking. We also tried talking directly to the rightsholders to seek suspension of the penalties while this matter is litigated. While we initially kept the penalties at bay, fines are now set to begin accruing in January before our appeal of the order can be heard.

Facing â¬100,000Â penalties per day of noncompliance, Cloudflare has no choice but to shut down 1.1.1.1 in Belgium. While withdrawing a global resolver from a country requires technical changes that are not simple, those changes are nowhere near as complex, onerous, or problematic as rearchitecting an unfiltered resolver to allow for country-specific blocks of lists of individual websites.

## What this means

Starting on January 2, 2027, Cloudflare will take steps to stop serving 1.1.1.1 to users in Belgium. If a user with an IP address geolocated to Belgium attempts to use 1.1.1.1, Cloudflare will respond with a DNS error instead of a valid answer. Most users will never see that error; websites and apps will simply fail to load.

We are concerned that shutting down 1.1.1.1 in Belgium will causesignificant disruption. 1.1.1.1 is built to not know who its users are, so we have no way to notify them of this change directly. What we can see is which networks send queries to 1.1.1.1. That data shows 1.1.1.1 is used across Belgium: by home users on every major Internet provider, and on the networks of government bodies, hospitals, universities, rail and energy operators, banks, and EU institutions.

For any organization or individual still relying solely on 1.1.1.1 on January 2, websites and apps will stop loading, most likely without any explanation. While switching DNS resolvers should be relatively straightforward and quick in most cases, these organizations likely will not even know what the problem is at first.

Even more troubling, some devices can't easily be switched. Routers, thermostats, sensors, and similar equipment are sometimes shipped with a public DNS resolver like 1.1.1.1 hardcoded, and the owner may have no way to change it. In other cases, someone set the device up years ago and nobody remembers how. Aswe sawÂ when Quad9 pulled out of France, these devices simply stop resolving domain names, and it isn't obvious why. If the manufacturer doesn't offer an update, we're concerned some of them won't work again until they're replaced.

## Check whether you areÂ affected

If you are unsure whether you are using 1.1.1.1, openone.one.one.one/helpÂ on the device and network you want to check, and look at "Connected to 1.1.1.1". If it answers âYesâ, your DNS queries currently go to 1.1.1.1. Even if you never set up 1.1.1.1 yourself, this can be true if your router, company network, or Internet provider forwards queries to us. If it answers âNoâ, your browser does not use 1.1.1.1, but it is still possible that other devices (routers, smart TVs, sensors, servers) may behave differently. Network administrators should check DNS forwarders, DHCP settings, and devices.

If you are in Belgium and your queries currently go through 1.1.1.1, unless you are an organization using Cloudflareâs Zero Trust service or you are connecting through Cloudflareâs WARP, you should take steps now to modify your DNS resolver in order to avoid interruptions on January 2. Because Cloudflare Zero Trust and WARP are distinct from our public DNS resolver, those services will not be affected by this change and will keep working.

It is important to note that 1.1.1.1 will stop working for any user with an IP address geolocated to Belgium, even if they are in fact outside of Belgium. Geolocation of IP addresses is not perfectly accurate, and 1.1.1.1 users in northern France or the southern Netherlands, for example, might see interruptions. This is another unfortunate consequence of a court-ordered action that is fundamentally inconsistent with how public DNS resolvers and the Internet function.

## What you can do

[翻译失败，原文如下]

Get the word out. If youâre aware of anyone in Belgium who may be using 1.1.1.1 as their resolver, share this blog post with them. The best way to mitigate short-term disruption from this action is to notify as many affected people as possible, so that they can prepare.Â With that in mind, in addition to this blog post, we have already contacted the Belgian cybersecurity authority, the Centre for Cybersecurity Belgium (CCB), so that they can help disseminate this information. We will also continue updating the public as this develops.

Longer term, this case illustrates the cost of pursuing content blocking across every layer of the Internet, regardless of the technical details. We urge policymakers and rightsholders to reconsider the approach to this issue and focus on collaborative efforts that are consistent with the architecture of the Internet.

## Related tags

Follow on Social Media

- Cloudflare

## Subscribe to receive notifications of new posts

Weâll never share your email address.

Thanks for subscribing! You're all set to receive our newest blog posts.

---

> 本文由AI自动翻译，原文链接：[Cloudflareâs forced withdrawal of 1.1.1.1 from Belgium](https://blog.cloudflare.com/1111-withdrawal-from-belgium/)
> 
> 翻译时间：2026-12-10 16:13
