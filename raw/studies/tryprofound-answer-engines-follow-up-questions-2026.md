---
title: "Answer Engines ask questions while they recommend"
author: Allison Huang
publication: Profound Blog
url: https://www.tryprofound.com/blog/answer-engines-ask-questions-while-they-recommend
date_published: 2026-12-17
date_fetched: 2026-12-22
capture: full text via curl + stdlib HTML extraction (charts/images dropped; alt text kept as [image: ...])
---

Answer Engines ask questions while they recommend | Profound

Skip to main content

EducationGet certified as a Marketing Engineer. New courses now live at Profound UniversityGet certified as a Marketing Engineer

Blog

17 Dec, 2026/Research

# Answer Engines ask questions while they recommend

Allison Huang, Researcher

[image: Answer Engines ask questions while they recommend]

A good salesperson might ask you a few questions to make better recommendations, and Answer Engines now do the same. Ask ChatGPT for running shoes, and it might ask what you run in now or whether you’re training for a race.

These follow-up questions let the Answer Engine tailor its recommendations, but it also means a final recommendation can come after several rounds of back-and-forth instead of after a single question and answer.

We analyzed about 50,000 ChatGPT and Gemini responses from conversations with commercial intent to see how often these questions come up, what they ask about, and what happens after them.

Key findings:

- In conversations with commercial intent, ChatGPT asks a personal question in 19% of responses, while Gemini asks in 7%.
- Nearly half of both assistants’ personal questions ask what users already own, what they’re working on, or which features they want.
- When back-to-back ChatGPT or Gemini responses both name brands or products, about 4 in 5 of the later responses add at least one the earlier response didn’t mention, and only about 1 in 5 stick to ones it already named.

### How often do ChatGPT and Gemini ask follow-up questions about the user?

In conversations with commercial intent, ChatGPT asked users personal follow-up questions in 19% of responses, while Gemini asked them in 7%. Both assistants usually answer the request first, often by naming brands or products, and ask at the end.

ChatGPT asks questions at about the same rate at every stage of the purchase funnel, from early research through after the purchase. Gemini asks most often when users are starting their research and less often as they get closer to buying.

[image: ChatGPT asks personal questions at a steady rate across the funnel, while Gemini asks most during early research]

### What do follow-up questions ask about?

Both assistants ask most about the same three things: what the user already owns or uses, what they’re working on, and which features they want. Together these make up nearly half of each assistant’s personal questions. ChatGPT also asks about budget almost as often as about features.

[image: ChatGPT asks most about what shoppers already own, while Gemini asks most about what they’re working on]

These questions show what the assistants want to know before they recommend something. When ChatGPT asks what shoes you run in now, the answer tells it whether you might want an upgrade, a similar fit, or a brand you already trust.

### Do brands and products change from one response to the next?

With or without a follow-up question, most conversations in our dataset keep going.

Say a user asks an Answer Engine for running shoes and its first answer names Brooks, Hoka, and Asics. Its next answer can stick to names it already mentioned (just Brooks and Hoka), mix in new ones (Brooks, plus Saucony and New Balance), or switch to an entirely new set (On, Altra, and Mizuno).

[image: About 4 in 5 of ChatGPT's and Gemini's next responses name a brand or product the previous response didn't]

When both responses name brands or products, about 4 in 5 of ChatGPT and Gemini’s next responses bring in at least one it hadn’t mentioned before. About half mix earlier names with new ones, and ~30% switch to an entirely new set. This means that over a conversation, users see more brands and products than any single response shows, and any of them can join or drop out on any turn.

A store can only show you what it carries, while an AI assistant can bring in any brand at any point in the conversation.

### What it means for brands

Chatting with ChatGPT or Gemini works more like talking to a salesperson than running a search. They ask about the user before they recommend, and the brands and products they mention keep changing as the conversation goes on. Unlike a salesperson, they aren’t limited to what’s on a store’s shelf and can bring in any brand or product at any turn.

For marketers:

- Answer their questions in your content. Pages that state what a product works with or replaces, what it’s for, and which features it has are likely easier to match to the answers users give.
- Track prompts that already include the answers. Add a few prompts that include what the user owns, what they're working on, or which features they want for a rough view of how ChatGPT and Gemini respond once they know those details.

Showing up in the first answer still matters, but it's one turn in a conversation that keeps going.

### Get started

Profound shows how ChatGPT, Gemini, and other Answer Engines talk about your brand. Book a demo to get started.

### Methodology

We analyzed 24,987 ChatGPT responses from 8,836 conversations and 24,994 Gemini responses from 11,653 conversations, all from October 1 to 27, 2026. All conversations were in English and had commercial intent. We used up to the first five responses from each conversation.

For each response, gpt-6-luna identified follow-up questions using the response and up to two earlier exchanges as context, and gpt-6.1-terra classified them by topic. We did not count offers to do more work, rhetorical questions, or generic prompts such as “Anything else?”

## Other articles

Sarah Mulders

Sarah Mulders

18 Dec, 2026/Product, Partnerships

## Profound is an official launch partner for OpenAI's ChatGPT for Marketing

Today, OpenAI introduced ChatGPT for Marketing, bringing a team's tools, brand guidance, templates, and past work into the place where the work already happens. Profound is a launch partner in the Research and Insights category, with the Profound plugin available in the new Marketing section of the plugin directory.

Allison Huang

Allison Huang

10 Dec, 2026/Research

## How Claude Code recommends developer tools

We ran Claude Code nearly 2,900 times to see how it chooses developer tools. It rarely went online. Instead, it reads the project and recommends from memory a product that fits, often one the project's platform or vendors point it to.

All services are online
