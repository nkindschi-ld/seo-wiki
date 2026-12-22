---
title: "Same Content, New Container: We Moved Hidden Content to HTML and AI Citations Grew Over 3x"
author: Denise Baginski
publication: Seer Interactive
url: https://www.seerinteractive.com/insights/hidden-content-ai-citations
date_published: 2026-12-21
date_fetched: 2026-12-22
capture: full text via curl + stdlib HTML extraction (charts/images dropped; alt text kept as [image: ...])
---

Same Content, New Container: We Moved Hidden Content to HTML and AI Citations Grew Over 3x

# Same Content, New Container: We Moved Hidden Content to HTML and AI Citations Grew Over 3x

Denise

Baginski

Dec 21, 2026  •

AI

TL;DR

-

We moved content on a client’s webpage out of a hidden pop-up and into the page's HTML to test whether it would impact the brand’s AI citations

-

13 days after launch, Perplexity cited the page in 72% of tracked answers (up from 13%.) and ChatGPT went from 14% to 44

-

A control version of the page rose just 3 points on each platform, so the lift points to the design change and not a platform-wide shift

-

Broader category questions haven't moved yet, but two weeks is likely too short to see movement here

-

The fix was only possible because UX, GEO, Technical SEO, and Analytics worked from one test plan

## Where Content Sits on the Page Matters as Much as What It Says

Most AI visibility advice is about the words on the page: write better answers, add FAQs, cover more questions.

Our latest test focused on where the content lived rather than the words themselves. We moved some content around on our client's product page - but didn't touch a word of copy. Within days, AI tools were citing the page far more often, while an unchanged control page barely moved.

This result builds on a year of research into how people use AI tools to make decisions. We introduced AI Search User Testing to watch real people prompt, follow up, and decide. With Wil Reynolds, we argued that the prompts you track should come from observed customers, not a marketer's guess. Earlier this year, Seer even launched Human + Machine Design Testing: a way to test page changes for AI visibility without hurting the user experience.

This blog post is the first pilot that takes our research all the way onto a live page.

## We Ran AI Search User Testing for a Client and Uncovered a Poor Shopping Experience

Our client, a national automotive brand, had a model page for one of its compact cars. But user testing revealed that page wasn’t being cited when shoppers asked AI tools for more information on things like standard features, trim add-ons, and engine comparisons.

We watched 8 in-market shoppers research vehicles using AI. When a shopper asked Google's AI Mode about a competitor's compact SUV, the first citations were that competitor’s own model page and a Reddit thread. In both scenarios, clicking through to more detail was easy.

When a shopper tried the same thing for our client's car model, the cited sources were an owner forum about an older version of the car, a review site, and a local dealer. The result was confusion over outdated inventory and specs. Afterward, the shopper rated their trust in evaluating our client's brand at just 4 out of 7, where 7 is complete trust.

### Two shopper questions, two very different AI experiences

When the shopper asked about a competitor’s compact SUV…

AI cited

The brand’s model page, Reddit

User experience

Finding more detail was easy for the shopper

When the shopper asked about our client’s compact car…

AI cited

Car forum, review site, local dealer

User experience

The shopper received outdated and confusing information

seerinteractive

The pattern held across the study. 6 of 8 shoppers named side-by-side comparison as the most valuable information AI gave them. Yet the brand's own model pages didn’t clearly tie features to each trim, which could explain why other sites were owning those citations.

### The Problem: The Information Was Hidden Behind a Pop-Up

Our client had all the answers on the page, but behind a "View All Features" pop-up. Analytics showed fewer than 20% of AI-referred visitors ever reached that feature content.

That pop-up was a problem for both audiences:

-

For people, it meant extra clicks and backtracking to find a simple answer.

-

For AI tools, it could mean the content didn’t exist. Most AI crawlers read only the page's initial HTML. They don't click buttons or run JavaScript, so content that loads on click is easy for them to miss.

So we wrote one hypothesis covering both: If features are presented on the page as structured, scannable sections, AI systems will crawl and cite the content more readily, and mid-session exits caused by navigation friction will drop.

## The Fix: Same Content, New Container

We moved the features out of the pop-up and onto the page as expandable sections. The content stayed the same, but the container and structure changed. We used existing components to keep development lean for our test, but made sure they included:

-

A short summary up top that names what every trim shares and what the higher trim adds.

-

Five comprehensive expandable sections: Engine and chassis, exterior, interior, amenities, and safety.

-

The same pattern inside each section: What's standard on every trim, then what each trim adds. That mirrors how shoppers compare trims, and it gives AI tools clear, quotable statements.

The technical requirements mattered as much as the layout:

-

Server-side rendered. The content had to be in the raw HTML on first load, not injected by a client-side testing tool.

-

Native HTML for the collapse. We specified <details> and <summary> elements, so the content stays in the HTML even while a section is closed.

-

A locked page. No other changes to the page during the baseline and measurement windows. Any unavoidable change was logged alongside the date it happened.

To a shopper, a JavaScript accordion and a native one look and work the same. To an AI crawler, however, a JavaScript accordion may be invisible. Our UX and Technical SEO teams specced the build together in partnership with our client’s dev team to cover both human and AI user needs.

## Why It Worked: Four Teams, One Test Plan

AI search cuts across every team that touches your site, so the way you work has to cut across them too. How well AI answers a single shopper question depends on search visibility, content, page design, and site code. Knowing whether a fix worked depends on measurement.

Getting it right means a cross-functional process: UX, GEO, Technical SEO, and Analytics working from one test plan and acting on the same strategies together. For our client’s test, every team played a part in the planning and execution:

### How four teams split ownership of the work

UX

Ran AI search user testing, spotted the opportunity, designed the module and its content structure

GEO

Prompt data, content and GEO strategy

Technical SEO

Technical specs for rendering and crawlability

Analytics

Measurement plan, baseline and pre/post analysis, including guardrail metrics

seerinteractive

The measurement plan, in short:

-

Questions: 35 shopper questions, asked of ChatGPT, Perplexity, and Google AI Overviews several times a week since August. 18 name the model. 17 are broader category questions that don't name the brand.

-

The metric: The share of AI answers that cite the model page as a source, tracked in Scrunch.

-

Windows: A 4-week baseline, with a pre-read the first two weeks after launch.

-

A control: A sister model page that didn't change, tracked over the same window.

## Early Results Showed Citations Jumping Within Days

Thirteen days after launch, Perplexity cited the model page in 72% of answers to model questions, up from 13% in the 4-week baseline. ChatGPT roughly tripled, from 14% to 44%.

### Model-question citation rates jumped after the new module launched

PerplexityChatGPTCategory questions

Scrunch AI visibility tracking, Seer analysis · weekly, Aug 17 to Nov 22, 2026 · ChatGPT and Perplexity.

seerinteractive

The initial results were promising:

-

All 18 model questions have cited the page at least once since launch, up from 10 of 18 in the baseline

-

The biggest gains came on features that used to sit inside the pop-up: questions about interior materials went from 0% to 88%, and questions about the transmission went from 0% to 78%

-

The unchanged sister model page rose just 3 points on each platform over the same weeks, from 2.0% to 4.7% on Perplexity and 1.0% to 4.3% on ChatGPT

-

Both model-question lifts are well beyond normal variation (p < 0.001)

A quick note on Google AI Overviews: AIOs never cited the model page before or after. It does cite the model’s dedicated specs and features pages, which rose from 48% to 65% on model questions. Our client is winning there, just through a different page.

## What We Learned, and What We're Still Watching

The container is part of the content. The feature copy didn't change. Moving it from a pop-up into the page's HTML, in a structure shoppers and AI tools can both follow, is what moved citations.

Live-search platforms move first. Perplexity's jump began the day after launch. ChatGPT followed two days later. If you test on a platform that searches the web live, expect to see a change in days, not months.

Category questions are the long game. Questions that shop the whole category without naming a brand are where the most room to grow is. Two weeks is likely too short to see it.

The human side isn't in yet. Our testing approach monitors these changes through both human and AI lenses. Engagement, scroll depth, exit rate, and other guardrail metrics come with the one-month read.

###

## Why Hidden Content Will Stop Counting

Over the next 12 to 24 months, we expect AI tools to become a primary way shoppers compare products before they ever reach a brand's site.

When that happens, content that only appears after a click will effectively not exist. Brands that keep their key specs behind tabs, pop-ups, and JavaScript will hand their own story to forums, review sites, and resellers, and those sources will shape the shortlist.

## The Takeaway: Research, Test, Then Change the Page

This was a pilot, and it gave us a path we can repeat:

-

AI search user testing shows what people ask and where they get stuck

-

GEO testing shows what AI tools cite

-

Human + Machine Design Testing turns both into a real on-site change and measures it through both human and machine lenses

If the result holds at the one-month mark, the other model pages are already lined up for the same treatment, with longer-term UX changes on the roadmap to lean further into this approach.

## How to Optimize Your Site for Human and AI Users

-

Find your hidden content. Look for pop-ups, tabs, and "view all" links on your highest-value pages. View the page source: if the content isn't in the raw HTML, Chat with our teamassume AI crawlers can't see it.

-

Watch real customers ask AI about your products. Their questions tell you which hidden content matters most.

-

Lock a baseline before you change anything. Pick the questions, the page, and the windows up front, and track a control page that won't change.

-

Spec the build, not just the design. Get UX, Technical SEO, and Development to agree on how content renders before implementation starts.

-

Test with both human and machine lenses in mind. A citation isn’t a win if it costs you conversions. Track guardrail metrics for your human users from day one.

Want to see how your brand is showing up in AI search? We work with dozens of clients on AI search and GEO strategies. Find out how Seer can help your brand by chatting with our team.

About the Author

[image: Denise Baginski]

###  Denise Baginski

Sr. Lead, UX, Creative

## We love helping marketers like you.

Sign up for our newsletter for forward-thinking digital marketers.

###

AI UX/UI

## Related Posts

[image: Same Content, New Container: We Moved Hidden Content to HTML and AI Citations Grew Over 3x]

AI

Same Content, New Container: We Moved Hidden Content to HTML and AI ...

Denise Baginski

Dec 21, 2026

[image: Save tokens: freeze your tools into CLIs with the new Google Search Console API]

AI

Save tokens: freeze your tools into CLIs with the new Google Search ...

Wil Reynolds, Jordan Strauss

Dec 21, 2026
