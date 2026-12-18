---
title: Context is an enterprise-wide project, not a departmental one
title_original: Context is an enterprise-wide project, not a departmental one
date: '2026-12-17'
source: Databricks Blog
source_url: https://www.databricks.com/blog/context-enterprise-wide-project-not-departmental-one
author: ''
summary: '[翻译失败，原文如下]


  - Context built project by project goes stale, while a horizontal ontology gives
  every agent a shared view.

  - Deep context and enterprise...'
categories:
- 未分类
tags: []
draft: false
translated_at: '2026-12-18T07:37:04.556951'
---

[翻译失败，原文如下]

- Context built project by project goes stale, while a horizontal ontology gives every agent a shared view.
- Deep context and enterprise guardrails are two sides of the coin that keep agentic AI reliable.
- The ontology must be governed alongside your data and has to learn on its own beyond human curation.

AtData and AI Live, Databricks introduced the next generation ofGenie, an always-on autonomous AI coworker, and made the case that context is what makes it work. Matt “Kix” Kixmoeller moderated the event and afterward, I sat down with him to step back from the demos and talk about what leaders should do about context before autonomous AI reaches their teams. His answers come back to two things leaders control: context and governance. Here’s our post-Data and AI live conversation and his thoughts on Ali Ghodsi and Greg Brokman’s conversations.

### Context built project by project goes stale, so build it once across the enterprise

Catherine Brown: What should a CIO or CDO have in place before the next generation of Genie reaches their teams?

Matt Kixmoeller:Start with the idea that ontology is a horizontal thing, not a department-by-department, project-by-project thing. I think one of the most important IT projects that IT leaders can take on to make AI successful in the enterprise is choosing a platform and building their horizontal ontology.

When people think about context for AI today, it’s often a project-by-project affair. You build an agent or do some automation in one department, and you gather the context for that process. What you end up with is a few projects peppered around your company and no shared understanding of the whole enterprise. Those projects go stale very quickly. They’re stuck in the department they’re in, and you don’t start to scale AI across the company at all. Our belief is that enterprises need to invest in a horizontal ontology, so that everywhere you deploy AI, it has a common, shared, and deep understanding of how the enterprise operates.

Catherine: Ontology can sound confusing. What’s the simplest way to think about it?

Kix:The simplest way I think about it is that it’s a map to your data. I don’t mean an old paper map. Think about how you use Google Maps. It isn’t just a map. It has context and metadata about everywhere you go. If I want to find a restaurant in New York City tonight, it can tell me how to get to a certain Italian place, but it also tells me the rating, the food, what I should order, and what people thought about it.

An ontology works the same way. If you or AI are trying to answer a question, it helps you find the most important data. More than that, it helps you understand it. It’s annotated with rich metadata about what the metrics mean, and it knows that if this is interesting, this other thing is related to it, even if it isn’t quite the search term.

### Without shared context, agents burn tokens and lose accuracy

Catherine: When agents work from different views of the data, what does that cost a company?

Kix:Think about the meeting we’ve all been in where people show up with different views of the numbers, and you spend two-thirds of the meeting arguing over whose numbers are right instead of solving the problem. Now think about that at the scale of an agent, with thousands of agents across the enterprise all trying to do work from a different view of the ground truth.

The cost is twofold. Sometimes it’s tons of tokens. If an agent doesn’t know where to find information, it loops around looking for it. The more important cost is the lack of accuracy and success in completing the task. As you push AI into core business processes and want reliable, repeatable automation, the number one worry people have is accuracy and reliability.

We think about that at Databricks as two sides of the coin. The more the AI knows about the company, the better it can understand the business and make the right choice. On the flip side, you need good enterprise guardrails to keep it from going down the wrong path. The deepest context possible with the right guardrails is how you keep AI on the rails.

### Autonomous AI raises the stakes on context

Catherine: The event introduced an always-on, autonomous version of Genie. Why does that make context more important?

Kix:We’re graduating from AI that is request-based, where the human asks for help and guides it a lot, to AI that is more autonomous. The realization is that AI can do so much more than we ask of it today, and a lot of the value is limited by human cycles to ask for help, prompt, and direct it. With the right context of the employee, their work, and the overall organization, you can flip a switch on an assistant that is proactive and meets an employee when and how they need it throughout the day.

That dramatically upticks the value AI provides every employee, but it comes right back to context. A helpful assistant that doesn’t know what it’s doing isn’t so helpful. What makes you useful is being proactive and eager to help, and knowing the business well enough to have the intuition about where to dive in and move work forward. That takes the entire enterprise context and the personal context of each person using the tool.

### Deep context lets leaders ask bigger questions

Catherine: What changes for a leader when visibility into their own organization is no longer a constraint?

Kix:One of the biggest superpowers today’s AI brings is indulgent access to data. No one understands how a whole business works, not even the CEO, yet executives all the way down to first-line managers make consequential decisions every day, usually without enough data. With the right context, AI gives you a superhuman ability to understand a business like never before.

It shows up in two ways. People accomplish more, because they spend their time acting instead of gathering evidence. And you can ask much bigger questions. People really underestimate what they can ask today’s AI tools when they’re grounded in the knowledge of the business. As leaders, we ask point questions, like why the pipeline is low in a region. You can open up longer-range questions, like scenario planning.

Great leaders bounce between levels of detail. They think long term, and they also dive into the details on the ground floor. Genie lets a curious leader do that without being intrusive. When you ask questions five levels down, it creates an exhaust of effort and ripples through the organization, when you’re just trying to learn.

In many people’s thinking today, you start with individual work and very quickly get to automating existing business processes. The real unlock is the leap to asking how I rethink this process and do things that weren’t possible before. That closed-loop optimization becomes much more possible when AI actually understands how the existing business works. Otherwise, it’s just guessing.

### Spend and the ontology both need governing

Catherine: Why does AI spend need to be managed through governance and not just a budget?

Kix:We realized very quickly that we needed to graduate from encouraging people to use AI to encouraging them to use it for work that delivers ROI. Token costs are now a line item for every organization, so you want to apply them to the highest-value work while people keep experimenting. A few easy things make this a shared understanding.

First, give people visibility. When you ask someone to manage a budget, they need to know where they are and what they’re spending it on. That was the biggest hurdle for most organizations. They had no way to track it and show it to people.

Second, give them guidelines on what a reasonable spend is. Most organizations set soft limits, and if you have a great idea and need more tokens, you raise your hand and ask. It still makes people more mindful of the value.

[翻译失败，原文如下]

Third, make it easy. Without visibility and expectations, people choose the most expensive model for everything. That’s overkill, and it takes longer, so it’s not a good trade even for their own time. With smart routing, you learn which questions need which models and set more rational defaults.

All of it keeps changing as models get better and prices move. You need observability so you can optimize on an ongoing basis. It’s a constant process that we have to build discipline around.

Catherine: What does governing an ontology look like?

Kix:Creating the ontology is the first part of the problem. You also have to think of it as something that needs to be governed. Organizations have understood the need to govern data for a long time. Not everybody has access to the same data. It depends on your role, your scope, and your permissions. The ontology is the same, and it needs to be governed right alongside your data. In Unity Ontology, if you and I both searched, we would find very different things, because we have different access.

It also has to be accurate. If someone updates the ontology incorrectly, you’re injecting context right into an agentic workflow and giving that agent instructions that lead it to do the wrong thing. In some situations that’s inconvenient. In others it could be catastrophic. So we have capabilities to create the ontology, verify it, and govern it, and to understand its accuracy and how it changes over time. The processes we’ve learned for governing data are just as important, or more, for governing the entire ontology.

### Treat context as an enterprise-wide project

Catherine: What do you want an executive to take into their next staff meeting or board meeting?

Kix:First, start to think about context as a true enterprise-wide project, and be purposeful about it. I think it’s the most important project you can take on to make AI successful across the company, and for most people right now it’s happening on a piecemeal basis. There isn’t purposeful intent around investing in enterprise-wide context as a strategy.

Second, to attack that problem you have to get beyond human curation. For years in data and business intelligence, the focus has been on humans writing down business semantics and defining the most important metrics. That’s all great, but it only scratches the surface of how an organization works. To teach AI how to understand the enterprise at scale, you need a technology that can learn on its own. That’s what we’ve tried to build with Unity Ontology, a tool that combines both approaches so they reinforce each other.

You take advantage of the people who know the core operations and all the documentation, process, and runbooks. It will never be enough. On top of that, you need a technology that observes how people interact with data and learns the tribal knowledge of the organization. The right platform is key to succeeding.

Without an understanding of how the existing business works, companies are just guessing. Organizations that build it project by project end up with stale, siloed AI. Companies that build one horizontal ontology, let automation cover what manual curation can’t, and govern it alongside their data give every agent the same view of the business. That is what moves AI from automating existing work to rethinking it.

Watch the full Data and AI Live sessionhere.

Executive Lens

### Get the latest posts in your inbox

Subscribe to our blog and get the latest posts delivered to your inbox.

---

> 本文由AI自动翻译，原文链接：[Context is an enterprise-wide project, not a departmental one](https://www.databricks.com/blog/context-enterprise-wide-project-not-departmental-one)
> 
> 翻译时间：2026-12-18 07:37
