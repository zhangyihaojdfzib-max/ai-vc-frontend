---
title: 'A year in milliseconds: 2026 Radar Year in Review'
title_original: 'A year in milliseconds: 2026 Radar Year in Review'
date: '2026-12-16'
source: Cloudflare Blog
source_url: https://blog.cloudflare.com/radar-2026-year-in-review/
author: ''
summary: '[翻译失败，原文如下]


  A lot can happen in a year, particularly when measured in milliseconds.Â At Internet
  scale, change is constant and fast, which is why eve...'
categories:
- 未分类
tags: []
draft: false
translated_at: '2026-12-18T07:36:56.948698'
---

[翻译失败，原文如下]

A lot can happen in a year, particularly when measured in milliseconds.Â At Internet scale, change is constant and fast, which is why every December, Cloudflare Radar takes a moment to step back and ask what changed. The answer is never quite simple. In 2026, the Internet was shaped by a World Cup, wars, a wave of elections, a total solar eclipse, and a fast-growing population of bots and AI agents. It became a bit more secure, a lot more automated, and, in someÂ of the most remote places on Earth, newly connected from the sky.

The full2026 Cloudflare Radar Year in ReviewÂ has the interactive charts, the country-level breakdowns, and the methodology behind each number. In this blog post, we coverÂ ourÂ key findings.

## The year at a glance

- During the FIFA World Cup final, 4% of the world's human traffic moved above ordinary-day levels across the tournamentâs 48Â participating countries.
- During a total solar eclipse, traffic dropped by as much as 47% in Iceland, 36% in Spain, and 29% in Portugal as people looked up.
- The Internet got busier. Throughout 2026, requests from bots outnumbered human requests online. About three in five HTML requests across Cloudflare's network came from bots. But human traffic for all content types still grew.
- Search crawlers tripled their share of verified bot traffic. By November, they made up approximately 19% of verified bot requests, with AI training crawlers close behind at approximately 18%.
- Google still sends the most verified bot traffic, but its share fell from 37% in January to 26% in November.
- Anthropicâs Claude took the lead among AI agents in number of requests. It overtook ChatGPT in September and ended the year with an average of 50% of AI agent requests in Q4.
- Roughly 12% of countries saw a new network rise to the topÂ in terms of traffic volume.
- SpaceXâs Starlink is now one of the five largest Internet providersÂ in 114 countries and territories and the largest in 14.
- Three in four outages in 2026 resulted from power grid failures, war, or government orders, not from the networks themselves.
- Seven in 10 IPv4 routes are now coveredÂ by a Route Origin Authorization (ROA), and Autonomous System Provider Authorization (ASPA) deployments grew roughly 50x.
- 73% of HTTPS connections to Cloudflare are now protected by post-quantum encryption, up from about 60% from the start of the year.

## The World Cup, elections, and an eclipse: the world as seen through the Web

Major events in the physical world remind us the Internet is, at its core, a reflection of human attention. When something big happens, it shows up in trafficÂ as people stop, check, share, and sometimes put their phones down entirely.

### News: a spike and a long shadow

To find 2026's biggest news moments, we compared human (non-bot) HTTP requests to news websites worldwide with the same time slot in typical previous weeks, and looked for the largest surges. A surge only counted if it was truly global, meaning no single site could driveÂ more than half of the extra traffic, and traffic had to rise even outside the two countries contributing the most. In other words, one viral article or one country's big local story wasn't enough. The world had to be reading together.

By that measure, the U.S. midterm elections drove the year's biggest surge in news reading. On November 4, as results showed Democrats winning the House and the Senate, traffic to news sites rose 95% above normal, nearly three times any other moment. But the Iran war was the story that kept coming back. Six of the 10 biggest news momentsÂ were tied to the war, starting with news regardingÂ the first U.S.-Israeli strikes on March 1, which drove a 33% surge. Readers came back for the two-week ceasefire brokered by Pakistan on April 7, Iran naming Mojtaba Khamenei as its new supreme leader on March 9,Â and the deal to end the war on June 15. U.S. President Donald TrumpâsÂ State of the Union address on February 25, the year's fourth-biggest news moment, also centered on Iran.

### Sports: the World Cup, and then everythingÂ else

![cloudflare-radar-2026-wc.png](/images/posts/2f8f86757485.jpg)

The FIFA World Cup was, by far, the most impactful sporting event of 2026. The U.S. Open menâs final came in second, with the UEFA Champions League final in third and Game 5 of the World Series in fourth. During the July 19 World CupÂ final between Spain and Argentina, 4% of the world's human traffic moved above ordinary-day levels across its 48Â participating countriesÂ (47 in our data, which trackedÂ England and Scotland together as the United Kingdom), more than three timesÂ as much as any other event. To find this, we looked at major sporting finals of the yearÂ and observed how far human Internet traffic in the participating countries moved from what we'd normally expect at that time of day.

Lining up each country's minute-by-minute traffic afterÂ kickoff, and comparing it with the weeks before the tournament,Â also revealed something: most of the world reaches for aÂ phone the moment play stops. Looking at traffic during 93 World Cup matches, we see that in 44 of the 48Â countries participating in the tournament,Â traffic rose at halftime. Even the roughly three-minute hydration breaks caused a visible jump.Â A smaller group of countriesÂ showed the opposite pattern: traffic dropped at halftime. In other words, many people there seem to watch the match online, so their traffic falls when play stops. Read more in ourWorld Cup deep dive.

### Elections: checking results vs. stepping away

We measured the impact of elections on Internet traffic in two ways. The first was attention, measured by how often people looked up local news sites through our 1.1.1.1 public DNS resolver as results came in. Lookups in Thailand jumped 1,653%Â as people awaited the results of that country's parliamentary election on February 8, and 354% inÂ New Zealand as results came in for that countryâsÂ parliamentary electionÂ on November 7.

The second measure of election impact was disruption, which we measured by looking at how much overall traffic changedÂ in the hours after polls closed, a sign of an election pulling people out of their daily routines. Traffic rose 68% after Hungary's parliamentary election on April 12, and 54% after Israel's on October 27.

Among the 10 most impactful elections by these metrics, two ranked highly on both measures:Â parliamentary elections in Thailand and Iceland's referendum. In these countries, people checked the news far more than usual and changed how they used the Internet, which suggests these votes had broader impact on daily life.

### The eclipse: a few minutes of quiet

![cloudflare-radar-2026-eclipse (1).png](/images/posts/742dff76fd2f.jpg)

On August 12, a total solar eclipse crossed Iceland, Spain, and Portugal. Comparing human traffic in five-minute intervals with the same time on the three previous Wednesdays, we saw Internet traffic drop by as much as 47% in Iceland, 36% in Spain, and 29% in Portugal as the eclipse peaked in each location. For a few minutes, people across all three countries stopped what they were doing to look up. It's one of our favorite reminders that behind Internet behavior is human behavior. You can read more in ourÂdeep dive,Â or explore the data in thefull report.Â Â

### GTA VI: a midnight launch, one time zone at a time

![cloudflare-radar-2026-gta-rockstar.png](/images/posts/d46c2c3e3321.jpg)

On November 19, Grand Theft Auto VI unlocked, local midnight after local midnight, and for 19 hours, the Internet counted down with it. Starting in New Zealand at 11:00 UTC on November 18 and ending in Mexico at 06:00 UTC the next day, a wave of players logged in and hit play, one time zone at a time. We watched it move west across the planet through DNS lookups on our 1.1.1.1 public DNS resolver.

[翻译失败，原文如下]

We tracked lookups to two domains: Rockstar's online services and PlayStation's game-download servers. We compared each hour with the same hour in that time zone over the two weeks before the preload opened. In 13Â of the 24Â time zonesÂ we looked at, Rockstar lookups peaked in their own local midnight hour, then fell away just as fast. In the U.S., Rockstar lookups climbed from 5.1x a typical hour to 9.3x at midnight Eastern time, then dropped back to 3.4x an hour later. Australia had the biggest midnight spike of any large time zone at 11.2x, and the United KingdomÂ led Europe at 7.0x.

Lookups to PlayStation's download servers built steadilyÂ over several hours, peaking at 14.8x a typical hour in New Zealand, 13.0x in Mexico and 11.9x in the U.S. (This could be players preloading the game so it would be ready the moment it unlocked, though DNS data alone can't confirm it.)

### Trending domains: AI, BTS, and the weather

Some domains are popular all year, but others rise to the top for a day or a week at a time. When domains trend, it can tell us where people are paying attention. Using the same 1.1.1.1 DNS lookups behind our election and GTA VI findings, Radar's trending domain lists show which sites suddenly gained users in each location over a day or a week. For this year's review, we went through every 2026 list, counted how many locations each domain trended in, kept only spikes with a confirmed or likely cause in the news, and grouped domains that spiked for the same event. The more places a domain trended, the more widely shared the moment.

The year's biggest spike was pure fun. On February 8, chatgpt.com trended in 210Â locations, possibly related to a viral trend to prompt the chatbot to create a caricature of the user. Five months later, the same company drove the runner-up for the opposite reason: when OpenAI went down on July 25, its status page trended in 192 locations as people across the Internet checked whether it was just them. In other cases, rushes were on the calendar weeks ahead. Ticket sales trended 31 times over the year, and BTS was behind eight of them, more than any other act. Its world tour presale alone sent ticketing sites trending in 30 locations at once.

Other spikesÂ showed how people looked for information as world events unfolded. The Iran war resulted inÂ 13 trending events acrossÂ seven weeks:Â people turned first to Al Jazeera and Flightradar24, then to oil-price trackers and gold dealers, and finally to Booking.com and Wego as Gulf airspace reopened. WeatherÂ was a steadier presence. We counted 40 weatherÂ and climate events in 2026, more than a quarter of them from Europe's summer of record heat and the hailstorms that ended it. When a storm hit hard enough, the sites people relied on topped the country's trending list. In Taiwan, that was dgpa.gov.tw, which announces work and school closures, ahead of Typhoon Bavi. AndÂ as Cyclone Vaianu hit NewÂ Zealand, the trending siteÂ wassurf-forecast.com.

Check out thereportÂ for the full list of events, domains, and locations.Â

## The agentic Internet: bots are the majority now

Throughout 2026, 60% of requests for HTML content on Cloudflareâs network came from bots. But that doesn't mean people are using the Internet less. On sites with steady traffic, human requests for all content types grew 27%, while automated requests grew 94%. In other words, bots became the majority because their ranks grew faster, not because people went away.

But what are all these new bots and what are they doing? To answer this, we looked at verified bot traffic broken down by operator and purpose. Verified bots are crawlers and agents that identify themselves on Cloudflareâs network. When observing operators, we can see that Google still sends the most verified bot traffic, but its share fell from 37% in January to 26% in November, as request volume rose from operators such as Meta and Anthropic.

The most striking shift shows up when we group crawlers by purpose, such as search indexing, AI training, or AI agents fetching pages when a user asks. Search crawlers tripled their share of verified bot traffic over the year, and by November they made up 19% of verified bot requests, with AI training crawlers close behind at 18%. AI training crawlers began out-crawling Googlebot in February, but in November search crawlers moved ahead. For decades, search crawling was the main way automated traffic and the open Web fed each other. In 2026, crawling for AI training became a close rival.

Within requests from AI agents, which are counted as automated traffic but act on behalf of people, the lead changed hands this year. Claude overtook ChatGPT in September, and by the fourth quarter it averaged 50% of AI agent requests.

Check out thereportÂ for the full list of operators, declared purposes, and AI agents.

## OpenAI provided the most popular AI models on AI Gateway, while jev and gpt-6-luna trended quickly

So far, we've looked at AI from the website's side, which isÂ the crawlers and agents that arrive as traffic on Cloudflare's network. But behind every AI assistant, chatbot, and agent is a model doing the actual work, and theÂ developer who chose it. To see which models developers chose, we looked at requests toÂ Cloudflare AI Gateway, which developers use to route, monitor, and manage the requests their applications send to AI models from providers such as OpenAI and Google.

Throughout 2026, OpenAI provided the most popular AI models on AI Gateway, with 41% of requests, followed closely by Google at 29%. When broken down by model, GPT-4o mini led at 7.0%with Gemini 2.5 Flash-Lite and GPT-6 Luna close behind at 6.7% each. Those totals show which models were popular over the full year. But the AI landscape moves fast, and new models often surge in popularity as developers find uses for them, then settle into a place in the rankings. Three models, jev, gpt-6-lunaÂ and deepseek-v4-flash, each reached 1 million requests through AI Gateway within two days of launch, and two of them, gpt-6-lunaÂ and jev, climbed into the weekly top five within five weeks.

## Roughly 12% of countries saw a new network rise to the top

It's tempting to think of the Internet's infrastructure as largely built out, with the open questions now about speed and capacity rather than reach. But access is still unevenly distributed, and in many places, the networks that connect people are still arriving, changing hands, or being replaced.

To see where networks are growing, we compared each access network's share of human HTTP requests in its country in mid-January and late November. We included every Internet service provider withÂ at least 1% of the country's users, according to the Asia-Pacific Network Information Centre's estimates. We also measured every country against the same fixed set of websites, so that changes in Cloudflare's own customer base don't move the numbers. One caveat: this is shareÂ of traffic, not market share. A fiber-connected home full of devices sends far more traffic than a single mobile user, so a network's share of traffic can differ from its share of customers.

For most of the world, there wasnât much change. In half of the countries, none of the top networks moved more than about threeÂ percentage points over the year. That stability is a sign of mature markets, where the major networks were built long ago and change happens slowly.

But in other places, the changes were dramatic.Â In 29 of 234 countries and territories, a new networkÂ took the top spot this year, and 28 networks climbed into a country's top five. Those big moves weren't spread evenly. They were concentrated in small, remote, or likely underserved markets: islands in the Pacific, the Caribbean and the South Atlantic, France's overseas territories and parts of sub-Saharan Africa. These are the places where laying cable is challengingÂ and where, until recently, people often had the fewest choices.

[翻译失败，原文如下]

Some of the year's biggest shifts came from competition, as long-dominant incumbents and state operators lost share to challengers. In Guyana, GTT still carries the most Internet traffic, but its share fell from 58% to 45%, and its main challenger, ENet, now carries 33%. In Namibia, state-controlled MTC started the year clearly in the lead with about 40% of traffic, but by November it was level with two rivals: Telecom Namibia (its two networks counted together), which is also state-controlled, and private challenger Paratus. By November, each of the three carried about a third of the countryâs traffic. And in Pakistan, private fiber provider Cybernet now carries more traffic than the home broadband network of PTCL, the state-controlled telecom company. The whole PTCL group, mobile included, is still bigger, but Cybernet has cut the gap from about 13 points to about seven.

## Starlink: from barely there to number one

We canât talk about network growth without talking about satellite. Over half of the yearâs biggest shifts were satellite Internet arriving or growing,Â driven mostly by Starlink. ItÂ isÂ now one of the five biggest Internet providers in 114 countries and territories, up from 84 at the start of the year, and the biggest in 14. In some of those places, it barely registered in our data in January. Now it's the largest provider in the Falkland Islands (70% of traffic), St. Helena (52%)Â and the Central African Republic (46%), and carries a large share in Wallis and Futuna (nearly 50%), Eritrea (43%), and Tokelau (34%).

Starlink grew most where local Internet is slowest, and that's where it tends to outperform. When comparingÂ Cloudflare Speed Test results from September to November with those of each country's other networks, we saw that in the third of countries with the slowest local networks, Starlink had faster downloadsÂ in 21 of 25. In the third with the fastest, it was slower in all 26, on both download speed and latency. The Internet Quality Index, which covers 166 countries, shows the same pattern: Starlink had more bandwidth in 45 of the 55 slowest countries, but in only five of the 56 fastest. What does this tell us? Satellite Internet is filling gaps, not taking over. It's growing fastest in places with less wired network availability.

## Network traffic is highly concentrated

![cloudflare-radar-2026-ipv4.png](/images/posts/d36c13df1acb.jpg)

In the above sections, we looked at shifts within human HTTP requests, that is, shifts about people and which networks they use to get online. But people aren't the only ones sending traffic. Bots, cloud services, and apps send requests too. To see where all of it comes from, we looked one level down, at the IP addresses behind each request.

IPv4 has about 4.3 billion addresses, and the unallocated pool ran out in 2011, so today the space is divided among networks. Looking at how that space is distributed tells us how the Internet's traffic is actually organized. Which parts of the address space are active? How much traffic does each part send? And who holds the busiest blocks? To find out, we grouped the IPv4 addresses that sent HTTP requests to Cloudflare this year into /20 blocks of 4,096 addresses each. There are just over a million /20 blocks in the entire IPv4 space.

What we found is that 96 networks carry halfÂ of all requests, spread across roughly 20,000 blocks. In other words, a small number of networks, out of the tens of thousands on the Internet, send a disproportionate share of its traffic.

We also looked at which address space is new. Compared with 2025, the networks bringing the most new blocks into use, meaning blocks that were silent last year and active for at least four weeks this year, were led byÂ Microsoft, Google, Alibaba and Amazon.

## Three out of four outages in 2026 came from power grid failures, war, or government orders

![cloudflare-radar-2026-disruptions (1).png](/images/posts/d043575a8959.jpg)

Outages to critical services such as Microsoft 365, banking systems, and more dominated the headlines this year. But even when these systems are unreachable, the Internet, in terms of the networks we use to reach these services, is often online. Cloudflare Radar tracks when this is not the case. Notably, in 2026, power failures, geopolitical conflicts and government-directed shutdowns together accounted for 102 of the year's 137 outages, far more than problems with the networks themselves.

When the grid goes down, the Internet goes with it, and 2026 showed that over and over. Grid and power-plant failures caused 30 outages across 23 countries, more countries than any other cause, and 24 of them were nationwide. Another 11 power-related outages were caused by storms, typhoons, earthquakes, and flooding.

Geopolitical conflict brought Internet infrastructure to the forefront throughout the year. In the Russia-Ukraine war, the causes were mostly indirect. Strikes on power grids in Ukraine and occupied territories cut electricity, and connectivity went down with it, usually for hours rather than days. But data centers and network buildings were also direct targets. Drone strikes hit data centers in Russia and network facilities in occupied Donetsk and Luhansk, and some of those outages lasted much longer. The same pattern showed up in the Gulf, where Iranian strikes on Amazon Web Services data centers disrupted its United Arab Emirates cloud region for 31 days.

Finally, and perhaps most notably, government-directed shutdowns were the cause of 40 shutdowns, meaning many of the yearâs most significant Internet disruptions were intentional. Exam shutdowns were the most common, taking place regularly in Iraq and Sudan. However, that duration paled in comparison to the 110 days that people in Iran spent offline between the 23-day shutdown amid protests in January, then for 87 days amid military action from February 28.

Follow along on Cloudflare Radar forregular outage reportingÂ and the Cloudflare Blog for ourquarterly disruption reports.

## Security: a safer Internet, one protocol at a time

Some of the most important changes to the Internet happen below the surface, in the systems that decide where traffic goes and who can read it along the way. 2026 was a big year for both: routing security and post-quantum encryption.

### Seven out of 10 routesÂ are protected from route hijacks

Border Gateway Protocol (BGP), the protocol networks use to tell each other how to reach IP addresses, was built on trust. That means a network can announce routes it shouldn't, whether by passing along routes beyond where they were meant to go (a route leak) or by claiming addresses it doesn't hold (a hijack). Resource Public Key Infrastructure (RPKI) helps by letting address holders publish signed records, called Route Origin Authorizations (ROAs), that say which networks may announce their addresses.

That protection is spreading quickly. When we checked the routes seen by public BGP route collectorsÂ against published RPKI data, we found that seven in 10 IPv4 routes are now covered by a ROA, up from under six in 10 at the start of the year.

ROAs confirm who can announce a route, but not how it got there. Autonomous System Provider Authorization (ASPA) builds on RPKI so networks, also known as autonomous systems, can publish who their upstream providers are, which makes leaked or manipulated paths easier to spot. Adoption is still early, but it's moving fast: the number of ASPA deploymentsÂ published worldwide grew from under 100 to about 4,500 between October 2025 and October 2026, roughly a 50x increase.

### 73% of human HTTPS connections are protected by post-quantum encryption

[翻译失败，原文如下]

If routing security protects where traffic goes, encryption protects what's inside it. The problem is, encryption that's strong today may not stay that way. Traffic encrypted now can be recorded and decrypted later, once a sufficiently powerful quantum computer exists, an approach known as "harvest now, decrypt later." Post-quantum key agreement is what closesÂ that gap.

Over 2026, post-quantum encryption went from protecting about 60% of human HTTPS connections to Cloudflare to nearly 73%.Â Those connections use a hybrid key agreement, X25519MLKEM768, during the Transport Layer Security (TLS) handshake. It pairs a proven classical algorithm with a new post-quantum one, so the connection stays secure as long as either holds.

That protectswhatÂ people send. The next step is protectingwhoÂ they're talking to. Post-quantum connections still rely on classical certificates to prove a site's identity, and AI-accelerated research has made upgrading that authentication more urgent. Cloudflarerecently moved its goalÂ of being fully post-quantum, including authentication, forward from 2029 to 2027.

## Looking back, and looking ahead

This post only scratches the surface. Explore thefull 2026 Year in ReviewÂ to see how your country compares, or ask your own questions in plain language withRadar Researcher. And followCloudflare RadarÂ throughout 2027. We can't wait to see what the Internet does next.

Company and product names and logos are trademarks of their respective owners and are used only to identify them and events described. Their appearance does not imply any affiliation with, or endorsement by or of, Cloudflare.

- Cloudflare

---

> 本文由AI自动翻译，原文链接：[A year in milliseconds: 2026 Radar Year in Review](https://blog.cloudflare.com/radar-2026-year-in-review/)
> 
> 翻译时间：2026-12-18 07:36
