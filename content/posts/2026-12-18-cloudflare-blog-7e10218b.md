---
title: Observing BGP during an RPKI outage
title_original: Observing BGP during an RPKI outage
date: '2026-12-18'
source: Cloudflare Blog
source_url: https://blog.cloudflare.com/bgp-during-rpki-outage/
author: ''
summary: '[翻译失败，原文如下]


  This article, co-authored by Cloudflare Senior Principal Network Engineer Bryton
  Herdes andTies de KockÂ of RIPE NCC, was originallypubli...'
categories:
- 未分类
tags: []
draft: false
translated_at: '2026-12-19T07:18:42.395478'
---

[翻译失败，原文如下]

This article, co-authored by Cloudflare Senior Principal Network Engineer Bryton Herdes andTies de KockÂ of RIPE NCC, was originallypublishedÂ on the website of RIPE Labs, a publication and experimentation platform created by the RIPE NCC (RÃ©seaux IP EuropÃ©ens Network Coordination Centre).

On November 18, 2026, something went wrong with the renewal of the RIPE Network Coordination Centre (NCC)âsResource Public Key Infrastructure (RPKI)Â trust anchor (TA) certificate. RIPE NCC is the Regional Internet Registry (RIR) for Europe, the Middle East, and parts of Central Asia. In anarticle on RIPE Labs, Job Snijders and Tim Bruijnzeels explained what happened and showed how changes to the protocol, or actions taken by operators to improve the resiliency of RPKI validation, such as deploying diverse validator implementations, could help mitigate similar incidents in the future.

Although we tend to think of RPKI in terms ofrouting security, the incident highlighted just how important it has become to the stability of Internet routing too. In this article, we look at what happened in Border Gateway Protocol (BGP) during the incident.

## Propagation of RPKI information to Relying Parties (RPs)

To understand what we saw in BGP, letâs first look at the timing around the certificate renewal. The certificate was signed with a validity period starting at 14:25:43 UTC on November 18. However, it entered the publication process at 14:10:02 UTC that same day.

```
$ openssl x509 -in ripe-ncc-ta.cer -noout -text 
Certificate:
  Data:
    Version: 3 (0x2)
    Serial Number: 301 (0x12d)
    Signature Algorithm: sha256WithRSAEncryption
    Issuer: CN=ripe-ncc-ta
    Validity
      Not Before: Nov 18 14:25:43 2026 GMT
      Not After : Feb 18 14:25:43 2027 GMT
    Subject: CN=ripe-ncc-ta
```

This means that it was visible to relying parties for up to 15 minutesbeforeÂ it was valid.

The publication process has multiple steps before RPKI objects become visible to routers. Below is a diagram of these important steps in the order that they need to be executed:

![publication-stack-network-diagram-2023-source.width-1536](/images/posts/16b17c613f32.jpg)

A Relying Party starts its validation process by downloading the TA certificate for each trust anchor. The TA certificate is available at a well-known URL specified in the Trust Anchor Locator (TAL) file. In the case of the RIPE NCC, this is an HTTPS URL, with rsync as a backup.

But what happens when, as was the case on November 18, an RP downloads a certificate thatâs not yet valid? Elsewhere in the RPKI, when a manifest is invalid or incomplete, the RP should continue to use the most recent manifest that was validated, along with all objects listed on it. This is the âfailed-fetchâ behavior defined inRFC 9286. The TA certificate was the only object in RPKI for which no such behavior was defined. And since it sits at the root of the tree, if something goes wrong,everythingunder that trust anchor disappears from the validation result.

The risk posed by an invalid TA certificate has been known for some time. In the initial RPKI standards, onlyrsyncÂ was used for these URLs. But this left the door open for attackers to switch out one certificate for another. And while HTTPS was added in 2019 (RFC 8630), attackers can still force a downgrade to rsync.

For this reason, in February 2022, the risk posed by an invalid trust anchor certificate was disclosed to RP developers, together with mitigations. This led toRFC 10097, which was published on November 18 â the very day of the incident. RFC 10097 defines tiebreaking rules that mitigate the risk of a replay attack involving an old certificate, or of not-yet-valid certificates breaking RPKI validation.

How RPs responded on November 18 therefore depended on whether they had implemented these safeguards.

To evaluate how many RPs were impacted, we turned to the access logs of the trust anchor certificate. In these logs we see that the number of relying parties that retrieved the new, not-yet-valid certificate rises over time. We can also see when those RPs returned to download the certificate again, giving us an indication of when they would have recovered the RIPE NCCâs Validated ROA (Route Origin Authorization) Payloads (VRPs).

![](/images/posts/5894e1b86a93.jpg)

When you compare this to the output of validators that we were monitoring for other projects (RPKI flutterÂ andÂReRPKI - ROA change response time measurements at TU Dresden), we see that the affected periods fit the window we see in the web server logs.

Even though other relying party implementations may have been impacted, we will focus onRoutinator. Routinator has the biggest market share and, at the time of the incident, had not yet implementedÂ RFC 10097. The second most widely implemented,rpki-client, had been patched since version 9.1, released in June 2024.

As a result, when Routinator failed to retrieve a valid RIPE TA certificate on November 18, RPKI validation was broken for many networks using the software.

## The impact on BGP

Letâs turn to the BGP data to analyze how the Internet was affected. For this we used route collector data.

The BGP data analysis was done on data from allRouting Information Service (RIS)Â collectors. In order to reconstruct the currently active peers, you need to know what BGP sessions are active. We did this by parsing all BGP messages from all peers, including notification and state-change messages. Those message types are not present in RouteViews update files, so we opted to use only RIPE RIS data feeds for this analysis. This analysis only uses data for BGP sessions that were stable throughout the day to reduce noise in the dataset.

We used one snapshot of the VRPs from before the incident to determine the RPKI Route Origin Validation (RPKI-ROV) state of prefixes throughout the day.

In analyzing the BGP data, and considering the nature of the incident itself, we expect a couple of things to happen for prefixes covered by ROAs under the RIPE CA (Certificate Authority):

1. Previously RPKIInvalidÂ routes will move to aNotFoundÂ state.
2. Previously RPKIValidÂ routes will move to aNotFoundÂ state.

Letâs begin by taking a look at both.

### RPKI Invalid prefixes becoming visible

For the duration of the incident, some previouslyInvalidÂ routes would have become visible to networks relying on validators that had yet to implement RFC 10097.

To understand the overall impact and activity during this incident, we looked at the BGP data, first for the increased visibility ofInvalidprefixes.

![](/images/posts/166460fafd68.jpg)

Above, we show the number of invalid announcements (prefix+origin pairs) and the number of paths RIS sees towards those announcements. We see thousands of additionalInvalidÂ prefixes suddenly become visible to RIS route collectors.

We also looked into the reason why the prefixes were RPKIInvalidÂ in terms of origin AS (Autonomous System) or maxLength of the ROAs.

![](/images/posts/945e9594b8da.jpg)

Many of these prefixes are originated with thecorrectÂBGP origin AS, but anincorrectÂ maxLength.

Some of these announcements may be an attempt attraffic engineering between networks. Normally, they would propagate no further, but in the absence of the relevant VRPs, they were able to do so. Others may simply be accidental announcements that the covering ROA would normally renderInvalid. Either way,InvalidÂ processing was broken during this incident and many more prefixes became visible that would normally be hidden from BGP, which is an expected side effect of failing open with RPKI-ROV.

### Loss of visibility and churn for RPKI Valid prefixes

[翻译失败，原文如下]

Next, we wanted to understand the changes that came fromValidÂ prefixes transitioning to theNotFoundRPKI status. With a move fromValidtoNotFound, one may assume that there should not be a change in routing at all â the prefixes should already be reachable in both theValidÂ andNotFoundÂstatus, as RPKI-ROV is perpetually in a state of partial deployment. However, we wanted to explore two questions to verify this assumption:

1. Did any previouslyValidprefixes become unreachable when they entered theNotFoundÂ state? This would suggest some providers rejectNotFoundprefixes in their filters facing customers, instead of accepting bothValid and NotFound.
2. Was there increased BGP churn involving the previouslyValidÂ prefixes during the incident? UPDATE churn can be caused when a network tags the RPKI status into External BGP (eBGP) announcements with path attributes (e.g., communities), and the prefixes change between RPKI states. This practice is discouraged for the reasons outlined inÂRFC 10102.

We first looked at the total volume of BGP UPDATEs during the incident, and it was far beyond the surrounding hoursâ load, and far beyond the usual volume on the 10 days before and after.

![](/images/posts/c608e8198509.jpg)

These UPDATEs includeInvalid,Valid, andNotFoundÂ prefixes. This would include, for example, the routing convergence around RPKIInvalidÂ prefixes moving to theNotFoundÂ state and becoming visible and the subsequentpath huntingÂ for the newly visible routes as networks updated their VRPs.

We wanted to drill into theValidÂ prefixes only for this part of the investigation. When we did so, we found that some previouslyValidÂ prefixes had become invisible, meaning they were filtered out by an upstream network that rejects routes in theNotFoundÂ state.

![](/images/posts/e72a16a7ca5b.jpg)

To find RPKIValidÂ routes that went invisible, we looked for routes that were visible one hour prior to the incident and disappeared during the incident. At most, 85Validprefixes became invisible when they entered theNotFoundstate.

Rejecting routes in theNotFoundstate is risky and not recommended, since an RPKI failure, or something as simple as your RTR (RPKI-to-Router) sessions going down on routers, takes down traffic for customers. Most operators are not willing to accept that risk, and failing open with RPKI and acceptingNotFoundÂ prefixes is the most common practice.Â

Looking specifically at BGP UPDATEs involving changes to RPKI state community tags on previouslyValidÂ prefixes, we see a surprisingly high level of churn.

![](/images/posts/0c81ce451b16.jpg)

In the first wave (red), there are prefixes losing their BGP community that some networks are tagging to represent aValidÂ state of RPKI. In the second wave (blue), prefixes regain the BGP communities when they becomeValidagain.

We were able to attribute some of these updates to the networks that are setting them, shown below by AS number and the timing of their UPDATEs.

![image1_F78ARga.width-1536](/images/posts/1904428e23b2.jpg)

This is the perfect example of some networks storing the RPKI validation state in BGP, which creates unnecessary churn in BGP as a result.

## Lessons learned

Weâve already looked at how implementingRFC 10097Â and deploying diverse validator implementations could help mitigate the effects of similar incidents. But there are also lessons to be learned about BGP route filtering during an RPKI outage.

The RPKIInvalidÂ prefixes that were covered by the RIPE CA and poked their heads out show the true value of RPKI-ROV. We are protected by RPKI, and misorigination mistakes or malicious hijack attempts are concealed from networks that validate routes. In this incident, theÂ InvalidsÂ became more widely visible asNotFoundprefixes that most networks accept, as designed when there is an RPKI outage.

Regarding the BGP prefixes that became fully invisible during the incident, failing open is still the safest way to go about implementing RPKI-based validation. IfNotFoundÂ is the validation result for a prefix, the prefix should be accepted and not rejected. This prevents a complete outage for the prefixes that enter theNotFoundÂ state. To avoid this type of complete outage for prefixes, networks should fail open when running RPKI-ROV by acceptingbothÂ RPKIValidÂ andNotFoundprefixes.

Additionally, storing RPKI validation states in transitive BGP attributesÂ such as communities is harmful to Internet routing. During this incident, prefixes previously in aValidÂ state that moved toNotFoundshould have caused zero churn. Instead, because of some networks tagging validation state into BGP and propagating the routes externally, there was a lot of unnecessary churn for paths on the Internet. We recommend that networks follow the guidance ofRFC 10102 (BCP 250)Â and stop storing RPKI state in routes propagated to eBGP neighbors.

## Related tags

Follow on Social Media

- Cloudflare
- Bryton Herdes

## Subscribe to receive notifications of new posts

Weâll never share your email address.

Thanks for subscribing! You're all set to receive our newest blog posts.

---

> 本文由AI自动翻译，原文链接：[Observing BGP during an RPKI outage](https://blog.cloudflare.com/bgp-during-rpki-outage/)
> 
> 翻译时间：2026-12-19 07:18
