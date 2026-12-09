---
title: Bringing consent-aware real user monitoring to Cloudflare Zaraz
title_original: Bringing consent-aware real user monitoring to Cloudflare Zaraz
date: '2026-12-09'
source: Cloudflare Blog
source_url: https://blog.cloudflare.com/consent-aware-rum-zaraz/
author: ''
summary: '[翻译失败，原文如下]


  Your website may load quickly on your laptop, but what do your visitors experience?
  A different device or browser, a slower connection, o...'
categories:
- 未分类
tags: []
draft: false
translated_at: '2026-12-09T14:32:15.001215'
---

[翻译失败，原文如下]

Your website may load quickly on your laptop, but what do your visitors experience? A different device or browser, a slower connection, or a visitor on another continent can produce a very different result. Real User Monitoring (RUM) tools such as Cloudflare RUM answer that question with performance measurements taken from real visits.

CloudflareRUM is designed to be privacy-first:Â it sets no cookies. It does read performance information from the visitorâs browser, though, and in some jurisdictions that access alone requires consent, even when no cookies or personal data are involved. For that reason, the default setup on the Free planexcludes visitors in the European Economic AreaÂ (EEA), the United Kingdom, and Switzerland. That leaves out regions accounting for more than one in five HTTP requests observed byCloudflare Radar, including every visitor who would have agreed to be measured. If your site is slow in Frankfurt or Manchester, you canât see it, and you canât confirm that a fix worked.

To make it easier to measure performance in these regions, while leaving the choice with each visitor, we are bringing Cloudflare RUM to Zaraz, our tag manager with a built-in consent management platform (CMP). You choose the regions where Zaraz asks for consent, and in those regions RUM runs only for visitors who agree. It uses the same consent flow as the rest of your Zaraz tools and can even integrate with third-party CMPs, with no custom code to load the RUM beacon.

Turning it on takes a few clicks in theZaraz dashboard, and it costs nothing to start: Cloudflare RUM is free, and every Cloudflare account gets one million Zaraz events a month,Â meaning most Cloudflare users will be able to start using the feature free of charge.

## Understand real-world performance beyond your test environment

Cloudflare RUM collects browser performance measurements, including the Core Web Vitals: Largest Contentful Paint (LCP) for loading performance, Interaction to Next Paint (INP) for responsiveness, and Cumulative Layout Shift (CLS) for unexpected layout shifts.

Each metric can reveal a different aspect of how the same website performs across markets: localized images can affect LCP, regional integrations can affect INP, and translated content or different fonts can affect CLS. Measurements from actual visits complement controlled tests by showing how these variations affect visitors and helping you evaluate whether changes improve their experience.

## Zaraz x RUM: from custom beacon code to managed, consent-aware loading

Previously, loading RUM through Zaraz meant using a Custom HTML component and maintaining the beacon-loading code yourself. The new Cloudflare RUM managed component replaces that custom loading code with a dedicated entry in the tool catalog, alongside tools such as Google Analytics and Amplitude.

![dash-config.png](/images/posts/7c082422c4f3.jpg)

This adds an optional way to set up and manage RUM,Â without changing what it measures. The RUM beacon still runs in the visitorâs browser, where it can access browser performance measurements. You can use Zaraz to load the beacon client-side. It does not move that measurement to the server. Measurements will be visible in the sameRUM dashboardÂ as before.

Existing RUM users do not need to change their settings or move to Zaraz. However, by managing RUM through Zaraz, you can take advantage of additional features, including Zaraz consent management.

## Put those measurements to work: investigating a shifting product page

Suppose you run an online store with English and German storefronts. You add a seasonal sale banner, and it looks fine on your laptop. Then a shopper in Germany reports that the product grid jumps as the page loads. Both storefronts display the banner after the grid has rendered, without reserving space for it. On the same narrow screen, the English offer fits on one line, while the German offer adds a local shipping message and wraps to four lines. Both grids move, but the German grid moves farther.

![](/images/posts/a6aa83b7926e.gif)

CLS measures this kind of unexpected movement. In our controlled demo, RUM reported a 75th-percentile (p75) CLS of 0.064 for the English storefront and 0.135 for the German storefront. A CLS of 0.1 or less at the 75th percentile is considered good, so only the German storefront exceeded that threshold (see the screenshot below). We then reserved space for the full banner on each storefront and repeated the test with the same copy and timing. Both grids stayed in place, and p75 CLS fell to 0.000 for both.

![](/images/posts/ff6b296ae4c6.jpg)

With the Free planâs default regional exclusion, you have the shopperâs report, but no RUM measurements from Germany to tell you how widespread the layout shift is or whether the fix helped.

## Set up consent forÂ RUM in Zaraz

To include consenting visitors in investigations like this, you can configure Zaraz to load the RUM beacon only after a visitor grants consent. To do that, assign the RUM component to a consent purpose in Zaraz CMP.

You can use the same consent workflow for all visitorsÂ or configure different handling by location. In the example below, consent is requested in the EEA, United Kingdom, and Switzerland, matching the scope of the default RUM regional exclusion option. TheÂConsent API guideÂ explains how to enable Zaraz CMP only for selected regions and countries.

If you use another CMP, you can keep using it and pass its consent choices to Zaraz through theConsent APIÂ and assign RUM to the corresponding purpose.

![](/images/posts/4ae1c0cc0277.jpg)

## Get ready to use RUM in Zaraz

You can use Zaraz to load the RUM beacon whether youâre setting it up for the first time or switching from an existing installation.Â Start by checking if and how your site already loads RUM. This determines whether youâre setting up a new installation or replacing an existing loading method.

In Zaraz History, turn on Preview & Publish Workflow, then add Cloudflare Real User Monitoring from the tool catalog. If your domain doesnât have a Web Analytics site yet, the setup wizard creates one inJS snippet installationÂ mode. If RUM is already running, use the checklist below before publishing to switch to loading the beacon with Zaraz, avoid duplicate measurements, and keep beacon loading aligned with your consent settings.

Before you publish: your Web Analytics regional exclusion doesnât carry over when you use Zaraz to load the beacon.To require consent in the regions you choose, assign RUM to a consent purpose and review where youâve configured Zaraz to ask for consent.

When youâre ready to publish, select âEnable with JS Snippet installationâ in your Web Analytics site settings and click âUpdateâ. Depending on the previous setting, this will turn off automatic injection. You donât need to paste the snippet into your site; Zaraz handles beacon loading after you publish.

To stop loading RUM through Zaraz, deactivate or delete the RUM component in Zaraz and publish that change before changing your RUM settingsÂ to avoid double injection of the beacon.

## Set up RUM through Zaraz

To investigate performance for visitors your regional exclusion currently leaves out, bring RUM into Zaraz and connect it to your consent workflow. To recap:

1. Turn on Preview & Publish Workflow in Zaraz History.
2. Add Cloudflare Real User Monitoring from theZaraz tool catalog.
3. Configure consent-aware loading by assigning RUM to a purpose in Zaraz CMP.
4. Choose your regional CMP scope using theConsent APIâs location-based configuration.
5. Publish your Zaraz configuration to make the RUM tool and its consent settings live.

Follow thesetup guide for detailed instructions, and use the checklist above if youâre replacing an existing installation.

[翻译失败，原文如下]

If youâre on Zaraz Free, you can track your event usage in Zaraz Monitoring. Weâll email you as you approach your free allowance.Â If you exceed it withoutenabling Zaraz Paid, Zaraz pauses until the next billing cycle.

Once itâs live, visitors who opt in appear in your RUM dashboard alongside everyone else, so you can catch layout shifts, slow loads, and sluggish interactions in markets that were missing from your data, and check whether your fixes worked.

Have questions or feedback? Share your experience in theCloudflare Community.

- Cloudflare
- Jonas Weichenhain

---

> 本文由AI自动翻译，原文链接：[Bringing consent-aware real user monitoring to Cloudflare Zaraz](https://blog.cloudflare.com/consent-aware-rum-zaraz/)
> 
> 翻译时间：2026-12-09 14:32
