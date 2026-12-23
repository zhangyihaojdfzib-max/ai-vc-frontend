---
title: How we built UDP flood protection for Cloudflare Realtime
title_original: How we built UDP flood protection for Cloudflare Realtime
date: '2026-12-22'
source: Cloudflare Blog
source_url: https://blog.cloudflare.com/dos-protection-stun-turn/
author: ''
summary: '[翻译失败，原文如下]


  Cloudflare RealtimeÂ is a toolkit that lets developers build highly performant,
  worldwide real-time products. This post is related to two...'
categories:
- 未分类
tags: []
draft: false
translated_at: '2026-12-23T08:08:43.834182'
---

[翻译失败，原文如下]

Cloudflare RealtimeÂ is a toolkit that lets developers build highly performant, worldwide real-time products. This post is related to two of the underlying services:Â The first isÂstun.cloudflare.com,Â which is open to anyone on the Internet, andÂ tells you the source IP address and port observed by the STUN server. If another peer canât reach it, we provide a second service,turn.cloudflare.com, that relays data from one peer to the other. TURN isÂ alsoreachable worldwide, but requires authentication.

Both servicesare the most performant on the market, but they need to be resilient, not just fast. To protect them, we built a network filter that drops traffic from very high-rate sources without adding any latency to other users relying on these services. Building a protection suitable for real-time products is challenging, since it must not introduce any latency for users.Â

Hereâs how we built UDP protection for Realtime.

## Are UDP floods still a thing?

DoS attacks can be nasty. The first time I suffered from one was when I was 15 years old, playing Call of Duty. For some reason, someone from the opposite team held a grudge against me. The guy managed to find my IP address and flood it with tens of thousands of packets per second, which was more than enough to bring my poor Wi-Fi down, my router overwhelmed by all this incoming traffic.Â FastÂ forward a few years, real-time products like multiplayer games or media servers are often targeted by such attacks because, contrary to classic HTTP traffic, real-time streaming involves ingesting and forwarding a really high throughput of traffic with as little latency as possible and most often uses UDP as itsÂ first-class citizen transport protocol. (See this article for more details aboutUDP-based DoS attacks.)Our edge network is a natural fit for distributed media, which led us to introduce Cloudflare Realtime. Commonuses for itÂ are video conferencing, video game networking, or cloud gaming (my favorite demo isour cloud gaming one).Â Users connect to the nearest point of presence from amongÂ Cloudflareâs data centers inmore than 335 citiesÂ around the world. Then, media segments travel between them over Cloudflare's backbone, not the public Internet. Our network is built for fast node-to-node data exchange, so traffic relayed between peers moves with very little added latency. At the time of writing, Cloudflare Realtime's average time to first byte is 4.2 ms between two peers, according toiceperf.com.

CloudflareâsÂ TURN service reached general availability in 2024 andÂ has been battle-tested in production for a few years now.Â Today, this service relays traffic for many millions of concurrent gaming, video conferencing, and telephony users.Â Our STUN server can be used by anyone, without authentication, as a public service like our 1.1.1.1 DNS resolver.

This article will break down how we managed to make Cloudflare Realtime even stronger against UDP DoS attacks by using eBPF, a powerful Linux technology. We'll also cover the engineering challenges of building low-level protection at the edge.

## STUN/TURN isÂ not like HTTP

Before going deeper into the DoS protection itself, we need to introduce a family of network and media protocols called WebRTC. Feel free to skip this section if you are already familiar with these protocols.

WebRTC is a Web API in your browser and a setÂ of protocols enabling browsers to send/receive audio, video, and any form of data in real time without aÂ plugin. This standard relies on peer-to-peer connections for low-latency interactions. This is where two protocols, STUN and TURN, come into play.STUNÂ stands for Session Traversal Utilities for NAT, and is a protocol that helps people discover their own IP address, similar to a mirror. A STUN client sends a request to a STUN server called a "binding request" and the server answers with a "binding response," which contains the IP and port from where the binding request was sent.

![](/images/posts/00ab75d0881b.jpg)

A computer doesn't necessarily know its "public IP address" because it often sits behind a "NAT" (Network Address Translation).Â There are 3.7 billion public IPv4 addresses available in the world, which is not enough for every device connected to the Internet, so, to solve this issue, network engineers built NATs, which are devices that translate local IP addresses to public IP addresses. This way, multiple devices can share a few public IP addresses to access the Internet.Â STUN just returns the IP address where you can be reached by other people on the Internet, possibly to establish a peer-to-peer connection.

But sometimes, this connection fails. Some NATs don't allow inbound traffic from IP addresses thatÂ don't have an established connection with a device sitting behind the NAT,Â have other complex behaviors that NAT manufacturers introduced, or simply have firewalls that block the connection.

Therefore, the IETF designed a new protocol called TURN (Traversal Using Relays around NAT), which extends STUN. TURN requires clients to authenticate, but its main purpose is to make communication possible when a direct connection between peers fails. TURN servers act as relays, so peers do not need to connect to each other directly. Instead, they send traffic to a reachable TURN server, which forwards the packets to the other peer.

To use a TURN server, a client sends an Allocate request. If the request succeeds, the server reserves an allocation: a relayed transport address (a public IP address and port) on the server that is leased to the client for a limited time. When this relayed path is used, all traffic between the two peers, including media packets, goes through the TURN server, which forwards it to the other peer. TURN servers must also be publicly reachable, which is why Cloudflare provides the public endpointturn.cloudflare.com.

![](/images/posts/a7a564d37449.jpg)

TURN servers, especially with the kind of traffic we are dealing with, are very I/O intensive and need to be able to relay traffic as fast as possible to have the best quality of transmission possible. Just like 1.1.1.1,turn.cloudflare.comÂuses anycastÂ so users connect to the closest data center among the 335+ available and send packets from one peer to the other through our network.

## Last time a shared rate limit hurt everyone

Their public nature can make TURN servers targets for attack, and Cloudflare experienced one such UDP flood burst in 2025. In that case, we detected an issue and raised an incident after video communication using TURN was being throttled. On our side we could see that there were a lot of packets being dropped, as if the connections of our customers were hitting a network throughput threshold. Our own DoS protection resulted in packet loss as if our service was under a DoS attack.

The root cause was not from our media services themselves, but the architecture of our edge servers. Every Cloudflare edge service sits under aDoS protection called denial of service daemon (DoSD). UDP services such as our STUN and TURN servers are protected by a generic protection that defines a maximum number of packets per second that the service can answer. Without such protection, malicious hackers could attempt to use our infrastructure to attack other servers. These types of attacks are called "amplification attacks." Our STUN server amplification factor is a ratio of 1.5, meaning that a binding answer issued bystun.cloudflare.comÂ is 50% bigger than the request. If an attacker spoofs the IP of a victim, they can flood this target with massive traffic coming from Cloudflare's infrastructure. To mitigate this, the DoS team built a threshold, dropping egress packets if the limit is crossed.

However, this simple protection has a major flaw: the rate limit budget is shared by every source, meaning that a single end userÂ with enough power can hit this limit, affecting every other person using Cloudflare Realtime.

[翻译失败，原文如下]

![screenshot-2.png](/images/posts/cc5866397450.jpg)

We increased the generic UDPÂ limit to leave more headroom for legitimate traffic, but this incident made us realize that we needed a better fix for UDP floods.Â Realtime needed a smarter, protocol-specific protection against DoS attacks.

## Blocking noise

STUN and TURN mainly run over UDP, although both also support TCP, and TLS over TCP, as fallbacks. The default port for STUN and TURN is 3478 (5349 for TLS), and restrictive firewalls often block these ports. To get around this, TURN servers are often also reachable on port 443, the HTTPS port, because firewalls almost never block it. In practice, Cloudflare's public TURN server,turn.cloudflare.com, listens on both port 3478 and port 443. Internet scanners quickly find these open ports and send large amounts of traffic to our servers that is neither valid STUN nor valid TURN. Attackers can also try to flood these servers with random UDP packets, since both ports accept UDP. To defend against this, we first built a custom packet filter.

The goal of this filter was to separate real user traffic from random packets that people send to fuzz publicly available Internet services or to run basic DoS attacks. The basic way to do so is to check that a packet follows the structure of a STUN/TURN message.

![](/images/posts/4c7c72ee2836.jpg)

If incoming packets don't fit the structure above, the traffic from this source is most likely not STUN/TURN, so the packets can just be dropped. However,Â we still had a problem. Our goal was to make sure that packets get dropped as soon as possible in the Cloudflare infrastructure, in order to minimize resource consumption.

## We filter packets really fast

Cloudflare really likes eBPF. Extended Berkeley Packet Filter is a Linux kernel technology thatÂ lets you run sandboxed hooks straight from the kernel. For example, you can filter traffic as soon as it goes through the network interface of our servers with eXpress data path, orÂXDP. Our edge infrastructure uses it extensively: we load balance traffic between servers in the same data center withUnimog, we built a super socket calledtubularÂ with it, and we already filter DNS traffic at the resolver level thanks to eBPF.

XDP would be the perfect hook for the job because our hardware infrastructure supports it and it has the best performance of all the packet filtering techniques available with eBPF.Â Check our previous post onbenchmarking the different packet filtersÂ that eBPF provides. But in our case, XDP is not the best option.

To understand why, letâs look atÂ the life of a request in Cloudflare's edge servers. A packet sent toturn.cloudflare.comÂ isÂ routed to the closest Cloudflare data center usinganycast, then isÂ load balanced thanks to Unimog, then isÂ routed to the correct socket thanks to the Linux routing mechanism, and finallyÂ reaches our media servers through atubularÂ socket.

We cannot use XDP to filter STUN/TURN packets since this would involve filtering the packet before the Linux routingÂ mechanism. Thus, it would callÂ our packet filter onevery single packetÂ going through the network interface, which is fairly dangerous.Â Any processing ahead of routing sits on the critical path for every packet, so it adds latency to all traffic bound for Cloudflare's edge: on the order of nanoseconds, but nanoseconds matter at this level. TheÂ only choice we have at this point is to use a hook that is called after Linux routing at the socket level. This is why we used thesocket filter BPF hook. This hook is called right after Linux routes a packet to a socket, just before the packet reaches userspace. There, the eBPF program can decide to drop the packet or let it go as described before.

Making sure that packets are well formatted in STUN is pretty straightforward since it is a stateless protocol. You just have to make sure that the structure of the packet followsRFC 8489. However, TURN is a bit trickier since it is stateful. As described before, with TURN you are leasing a port and address on a server: an allocation. So, to make sure that packets are correct, you need to make sure that data is sent to an existing allocation and thus you need to keep track of them. The state of these allocations isÂ stored in the memory of the userspace TURN server, so we needed to find a way to let the eBPF program access this data.

![](/images/posts/82e4f15f424a.jpg)

In eBPF, you have data structures that let you exchange and persist data between the eBPF program and the userspace process that loads it. These data structures are calledmaps. Each time an allocation is created, updated, or deleted, the userspace replicates the state of the allocation in an eBPF map. This way, each time a media packet is sent through the TURN server, the eBPF packet filter can look up this map and make sure that the targeted allocation exists; otherwise, it drops the packet.

## Deploying the packet filter in production

Cool, we now have a packet filter that is ready to be deployed to all of our edge servers.Â But could an incident like the one in 2025 still occur after we rolled out this new packet filter? Recall that the incident was caused by a shared DoS-protection limit on the egress path. During a traffic spike, the shared limit was exceeded, and packets were dropped. We added a per-end user rate limiter on every STUN/TURN request and dropped the noise from the traffic, which should reduce the load on the egress path.

Our public STUN server,stun.cloudflare.com, received hundreds of thousands of invalid packets over a 72-hour period betweenÂ November 18 and 21, 2026. The usual is around 20,000Â invalid packetsÂ per second, so something strange was happening theseÂ days. Most likely someone trying to hammer the public STUN server with invalidÂ requests.

![screenshot-7.png](/images/posts/161f10cf2151.jpg)

I checked our Grafana dashboards for our top detections of UDP DoS attacks to see if it was comparable to the chart earlier in this post from the 2025 incident. Â Here are the results:

![screenshot-8.png](/images/posts/b56d3cb1e3a1.jpg)

As you can see, there are still some spikes showing UDP bursts, but nothing comparable to what happened during the 2025 incident. This shows that the eBPF DoS protection we implemented truly relieves some pressure on the egress path of bothÂ STUN and TURN services.

## eBPF for the win

Most of the technical ideas applied during this project came from our 2019 blog postÂ âCloudflare architecture and how BPF eats the worldâ (this is a hidden gem of our blog, I highly recommend reading it). Marek Majkowski concluded his article with this:Some say "software is eating the world," I would say that: "BPF is eating the software."Â This project shows once again that this sentence is true. If you have to build some sort of DoS protection, itâs worth divinginto the rabbit hole that is eBPF.

To learn more about Cloudflare Realtime, see theRealtime developer documentation. If you run STUN/TURN servers or other real-time UDP services, share the DoS mitigations that have worked for you in theCloudflare CommunityÂ or on theCloudflare Developers Discord.

- Cloudflare

---

> 本文由AI自动翻译，原文链接：[How we built UDP flood protection for Cloudflare Realtime](https://blog.cloudflare.com/dos-protection-stun-turn/)
> 
> 翻译时间：2026-12-23 08:08
