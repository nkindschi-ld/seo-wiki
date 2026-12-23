---
title: "ChatGPT Suddenly Started Citing PDFs Far More Often [Research]"
author: Henry Burke
publication: Omniscient Digital Blog
url: https://beomniscient.com/blog/chatgpt-pdf-citations/
date_published: 2026-12-21
date_fetched: 2026-12-22
capture: full text via curl + stdlib HTML extraction (charts/images dropped; alt text kept as [image: ...])
---

ChatGPT Suddenly Started Citing PDFs Far More Often [Research] - Omniscient Digital

Close Search

AI SearchResearch

# ChatGPT Suddenly Started Citing PDFs Far More Often [Research]

By Henry BurkeDecember 21, 2026No Comments1 min read

Across 1,873 consistent B2B prompts, the share of sourced ChatGPT answers citing a PDF rose from 9.3% to 30.3% in nine weeks. PDFs’ share of all citations increased from 2.2% to 11.1%, while the other AI engines we analyzed remained largely flat.

PDFs are not exactly the hot new content format.

They’re where companies put annual reports, white papers, old product sheets, research studies, technical documentation, regulatory guidance, and the occasional gated ebook.

But over the last few months, we kept noticing more of them showing up in ChatGPT citations.

So we wanted to know whether that was actually happening.

Previous studies have produced wildly different estimates of how often AI systems cite PDFs. Parse reported that PDFs supplied just 0.30% of ChatGPT citations (and 0.41% across engines) in a summer 2026 study. Suff Digital reported 5.7% in September. Neither tells us much about how the behavior changes over time.

Our data suggests something changed over the past several weeks.

Across a fixed panel of B2B prompts, ChatGPT’s PDF citation share increased roughly fivefold in nine weeks.

The shift appeared across every project we analyzed, while the other AI engines stayed largely flat.

The change also extended beyond the number of PDFs cited. Beginning December 1, more than half of the PDF citation events recorded in Peec included a URL anchor pointing to a specific page inside the document.

# Summarized Methodology

We analyzed 16,734 ChatGPT answers across 1,873 prompts from 19 projects tracked in Peec between October 12 and December 13, 2026.

To minimize composition effects, we created a fixed cohort of prompts that ran consistently throughout the period their project was active. Our main comparison uses the first two weeks, October 12–25, against the final two weeks, November 30–December 13.

We measured several things separately:

- PDF share of citations: PDF citations divided by all citations, weighted using Peec’s citation_count field
- Answers citing PDFs: The percentage of sourced answers—answers containing at least one citation—that cited at least one PDF.
- PDF citations per 100 answers: To distinguish a change in citation composition from a change in how often ChatGPT cites sources at all.
- Prompt intent: Whether the underlying question was informational, commercial, or a list/comparison prompt.
- Page-specific citation URLs: Whether the PDF source URL recorded in Peec contained a page anchor such as #page=17, and which page the anchor identified.
- Document age: When cited PDFs were published, where we could establish a date.

We also compared the trend with Google AI Overviews, Google AI Mode, Gemini, and Claude Haiku.

Peec’s citation_count field changed abruptly across every project around October 30, while the number of distinct cited sources per answer remained stable. We therefore tested the result several ways. Weighted PDF citation share rose from 2.2% to 11.1%. Counting each distinct cited source once produced a similar increase, from 2.5% to 11.6%. The share of sourced answers citing a PDF rose from 9.3% to 30.3%. After the discontinuity, weekly PDF citation share continued rising from 6.3% in the week of November 2 to 11.4% in the week of December 7.

The weighted increase was 8.9 percentage points, with a 95% prompt-cluster bootstrap interval of 8.1 to 9.8 points.

Full methodology, validation procedures, exclusions, PDF-detection rules, coding process, and limitations are at the end.

# Key Takeaways

- PDFs appeared in a much larger share of sourced ChatGPT answers. The share rose from 9.3% in the opening period to 30.3% in the closing period.
- PDFs’ share of all citations increased roughly fivefold. The weighted share rose from 2.2% to 11.1%.
- The shift was broad and across all tracked projects. PDF citation share increased across all 19 projects analyzed. Removing the largest PDF-heavy project still produced an increase from 1.9% to 8.9%.
- ChatGPT did not simply start citing more sources; the composition changed. The average answer cited 3.5 distinct sources at the start of the study and 3.6 at the end. The composition of those sources changed.
- The trend appears specific to ChatGPT. AI Overviews, AI Mode, Gemini, and Claude Haiku each remained below roughly 1.3% PDF citation share in both comparison periods.
- PDFs are much more common on informational questions. Informational prompts generated about 55 PDF citations per 100 answers versus 21 for commercial prompts.
- Page-specific PDF citation URLs became common in December. Since December 1, 56.7% of weighted PDF citation events recorded in Peec included a page anchor. The median linked page was page 9.
- Older documents remained part of the information environment. We identified a publication year for 90.2% of PDF citation weight in the closing period. Among those dated citations, 50.8% pointed to documents published before 2025.

# ChatGPT’s PDF citation share increased roughly 5x in nine weeks

PDFs represented roughly 2% of ChatGPT citations in mid-October. Then the share started climbing: about 4% in the week of October 26, 6% in early November, 8% the following week, and just over 10% by mid-November.

By the week of December 7, PDF share reached 11.4%. Since late November, the weekly increase has been less than half a percentage point.

For our main comparison, PDF citation share went from 2.2% across the first two weeks to 11.1% across the final two.

Figure 1: ChatGPT’s PDF citation share rose from roughly 2% in mid-October to 11.4% by December 7. Most of the increase occurred between late October and mid-November, before growth began to level off.

We are not claiming that PDF use will continue increasing at the same rate. This observational study shows that ChatGPT’s citation behavior differed substantially between October and December within the same underlying prompt panel.

# The increase in PDF citations showed up universally across every project

Aggregates can often hide variance, especially if one or two accounts have extreme values.

In this case, the direction of the aggregate trend was consistent across every project.

PDF citation share increased from the opening period to the closing period across all 19 projects in the analysis.

There was meaningful variation. One enterprise project was particularly PDF-heavy and accounted for roughly a third of PDF citations in early December.

But removing that project barely changes the story: PDF citation share still rose from 1.9% to 8.9%.

Figure 2: PDF citation share increased across all 19 projects between the opening and closing periods, showing that the overall result was not driven by one unusually PDF-heavy account.

We also looked at the result from the answer level rather than the citation level.

Among ChatGPT answers that cited at least one source, 9.3% cited a PDF in the opening period. By the final period, that had increased to 30.3%.

That may be the easiest way to understand the magnitude:

In October, roughly one in eleven sourced ChatGPT answers cited a PDF. By December, it was nearly one in three.

# ChatGPT isn’t simply citing more sources. More of the sources are PDFs.

One possible explanation would be that ChatGPT simply started attaching more citations to every answer.

We did not see that.

The average number of distinct cited sources per answer was 3.5 at the beginning of the study and 3.6 at the end.

So the change is primarily compositional.

PDFs are taking up a much larger share of roughly the same number of citations.

This is also where we had to be careful with the underlying Peec data. Peec’s citation-count field changed abruptly around October 30, reducing the weighted number of citations attached to individual sources.

The PDF finding survives that measurement change.

Counting each cited source only once produces almost the same increase. The answer-level measure rises sharply. And PDF share continues increasing after the instrumentation change itself.

Figure 3: The share of sourced ChatGPT answers citing a PDF rose from 9.3% to 30.3%, while the average number of distinct sources per answer barely changed, from 3.5 to 3.6. The source mix changed; the source count did not.

# We did not see the same shift on other AI engines

This does not appear to be a general move toward PDFs across every AI search product.

Across the same prompt cohort, Google AI Overviews, Google AI Mode, Gemini, and Claude Haiku all remained at roughly 1.3% PDF citation share or lower in both comparison periods.

None showed anything resembling ChatGPT’s increase from 2.2% to 11.1%.

Figure 4: ChatGPT’s PDF citation share increased from 2.2% to 11.1%. Google AI Overviews, AI Mode, Gemini, and Claude Haiku remained below roughly 1.3% in both periods.

This distinction also helps reconcile some of the conflicting PDF studies already in the market.

Different studies sample different engines, prompt sets, industries, and points in time.

A single global number like “X% of AI citations are PDFs” can conceal large platform differences, and, based on our results, potentially large changes within one platform over a matter of weeks.

# PDFs appear much more often on informational questions

PDF usage also depends heavily on what the buyer is asking.

Across all nine weeks, informational prompts generated approximately 55 PDF citations per 100 ChatGPT answers.

Commercial prompts generated roughly 21.

That makes intuitive sense.

Research reports, standards, regulations, benchmarks, technical papers, white papers, and long-form reference documents are commonly distributed as PDFs. Those formats map naturally to questions asking for evidence, definitions, benchmarks, or detailed explanations.

The gap became even larger for prompts explicitly tagged as lists or comparisons.

Across the five projects where we had reliable list/comparison tags, those prompts generated about 10 PDF citations per 100 answers, compared with 32 for the remaining prompts.

Figure 5: Informational prompts generated about 55 PDF citations per 100 ChatGPT answers, compared with 21 for commercial prompts. In the tagged subset, list and comparison prompts generated 10 per 100 answers versus 32 for other prompts.

Our data does not suggest PDFs are suddenly the dominant format for “best CRM,” “top project management tools,” or every other commercial query.

Their use appears concentrated in questions where a document is a natural source of evidence.

# ChatGPT is increasingly linking directly to pages inside PDFs

Starting December 1, ChatGPT began regularly attaching page anchors to PDF citations using URLs such as report.pdf#page=17.

More than half of recent PDF citation events linked to a specific page: 56.7% since December 1.

And these were not simply links to page one.

Among page-specific citations, the median linked page was page 9. About 59% pointed beyond page 5, while only about 12% pointed to page 1.

Figure 6: Since December 1, 56.7% of ChatGPT’s PDF citation events linked to a specific page. The median linked page was page 9, and 59% of page-specific citations pointed beyond page 5.

This is more interesting than the simple observation that LLMs can parse PDFs.

It suggests the document itself may function as a collection of retrievable evidence, not merely one URL.

That gives us a hypothesis worth testing around document structure, page-level clarity, headings, tables, and self-contained evidence. This study does not test which of those characteristics improve retrieval.

# Old PDFs are still shaping current answers

PDFs also create an information-governance problem.

Among early-December citations where we could establish a publication date, about half pointed to PDFs published before 2025.

That is not automatically a bad thing.

An older standard, research paper, historical case study, or technical reference can remain perfectly valid.

The problem is that the user often cannot tell how old the information is from the answer, and, in practice, old PDFs often showcase outdated information related to company positioning or messaging. Unchecked, this could be contributing to misaligned claims or product facts.

We reviewed 2,227 checkable answer–PDF pairs from the 19 client projects. The audit was deliberately concentrated on PDFs dated before 2025, so its raw percentage should not be interpreted as the rate across all PDF citations.

In the first review, 749 of the 2,227 pairs (34%) were classified as containing a specific claim from the PDF without communicating the document’s date.

A blind second review confirmed 668 of those cases and suggests the underlying rate may be closer to 42%. Most of the flagged examples involved product, vendor, or case-study claims.

Figure 7: About half of dated PDF citations in early December pointed to documents published before 2025. Of 2,227 older answer–PDF pairs reviewed, 749 were initially flagged for repeating a specific claim without the document’s date, and 668 of those flags were confirmed in a blind second review.

This doesn’t mean those older claims are wrong, but it does show that ChatGPT can surface claims from older documents while stripping away the temporal context a buyer might need to judge whether they are still current.

That matters most for information that ages quickly: pricing, product capabilities, plan limitations, market statistics, company positioning, implementation details, and old case study results presented as if they describe the current product.

For enterprise brands with years of PDFs spread across their domain, that creates a clear audit problem.

# What this means for marketers

This observational study examined a fixed B2B prompt panel across 19 Peec projects.

In isolation, we recommend not getting too tilted on citation patterns, as they change often and often revert back (see the Reddit rollercoaster).

The pattern is still operationally important. Many brands have years of PDFs spread across websites and subdomains: old campaigns, research reports, product sheets, case studies, and technical materials that are still publicly accessible but rarely governed as current marketing assets. If those files are appearing more frequently in AI answers, they can continue shaping how the brand and its products are represented.

Here are some takeaways we see for marketers:

## 1. Audit the PDFs that are currently cited or accessible

While a citation increase often provokes the question, “should we do more of this thing?”, we believe the best first action is to audit your existing PDF library.

Inventory indexed PDFs across your website and subdomains. Prioritize files containing pricing, feature claims, positioning, market statistics, old product names, and outdated case studies.

If a document is wrong, update it, redirect it, remove it, or clearly version it.

You quite easily run a messaging audit by uploading up-to-date documents on your positioning, messaging, product facts, and personas that check against a full site crawl (and you can filter by PDF URLs).

If you need help running something like this, reach out to us.

The more durable the file is in search and AI retrieval, the more important information hygiene becomes.

## 2. Don’t turn every blog post into a PDF

Remember: this study is observational.

We know ChatGPT is citing PDFs far more frequently, but we do not know whether converting the exact same content from HTML to PDF causes it to earn more citations.

There is an obvious confound: the material commonly published as PDFs may simply be more useful to models.

Research reports, government guidance, standards, benchmark data, technical documentation, and detailed primary evidence are exactly the types of sources an answer engine should want.

So “make PDFs” is not yet the recommendation.

A better operating principle is: test PDFs.

Take content naturally suited to the format like original research, benchmark reports, detailed reference guides and compare HTML, PDF, and combined versions while keeping the substance as constant as possible.

Or, if in the course of an AEO audit you find there are clear content gaps where competitor PDFs are being cited, and the informational content is quite different from your approach, it may warrant another look at your content strategy.

## 3. Treat a PDF like a retrievable knowledge asset

The page-level citation behavior points toward another hypothesis.

If ChatGPT is routinely retrieving evidence from page 9, page 17, or page 30, then the internal structure of the document may matter.

We would design important PDFs so that individual pages and sections can stand on their own:

- Clear section headings
- Explicit claims
- Dates and version numbers
- Tables with labeled units
- Sources near the underlying claim
- Product names and terminology written plainly

Again, that is a design hypothesis, not a conclusion from this dataset.

But it is one we would test.

## 4. Think about citations as influence, not referral traffic

This study does not measure whether a PDF citation generates a click.

And that may not be the most important outcome anyway.

A buyer can read a benchmark, product claim, standard, or recommendation inside the AI answer without opening the source.

The value of being cited may therefore be partly about shaping the answer rather than earning the session.

That also raises the stakes of getting the underlying information right.

A document can influence a buyer whether or not they ever visit the website.

Brands should know which documents are representing them there.

Future experiments could explore whether it is possible to deliberately influence which ones get chosen.

# Full Methodology

## Panel

The raw export contained 27,100 ChatGPT answers from 20 projects with data in at least eight of the nine study weeks. We excluded Omniscient’s own project from the public analysis. Within each of the remaining projects, we retained only prompts that received a ChatGPT answer in every week that project was active. This produced a fixed cohort of 1,873 prompts, 16,734 answers, and 19 anonymized client projects.

Our fixed cohort contained 1,873 prompts that ran consistently throughout the period their project was active. This produced 16,734 ChatGPT answers across the nine-week period.

## Comparison periods

The primary comparison was October 12–25, 2026 versus November 30–December 13, 2026. Weekly results are also shown for all nine weeks.

## PDF detection

A source counted as a PDF when the server returned application/pdf or the downloaded file began with the %PDF signature. If the server blocked the check, a URL ending in .pdf was counted as a PDF. As a validation check, URL-extension detection alone produced a similar result: 2.1% to 10.9%, versus 2.2% to 11.1% using the full file-type procedure. A live recheck found no false positives among 33 checkable PDFs, although blocked or removed files imply that the measured PDF share may slightly undercount the true rate.

## Primary metrics

We report: PDF citations divided by all ChatGPT citations; share of sourced answers containing at least one PDF citation; PDF citations per 100 answers; and distinct cited sources per answer.

The answer-level and distinct-source metrics serve as robustness checks against changes in Peec’s citation-count field.

## Frozen prompt cohort

The headline analysis excludes prompts added or removed during the study window by restricting results to the consistent prompt cohort.

For each project, the fixed cohort included only prompts with a ChatGPT answer in every week that project was active. Projects were eligible when they had data in at least eight of the nine study weeks. Seventeen client projects contributed all nine weeks; two contributed eight. Omniscient’s own project was excluded from the published client analysis.

## Other engines

We ran the same cohort-level PDF-share analysis for Google AI Overviews, Google AI Mode, Gemini, and Claude Haiku. These comparisons are intended to determine whether the shift was ChatGPT-specific, not to establish universal engine benchmarks.

## Intent and prompt type

Existing prompt tags were mapped into informational and commercial intent using the study’s prespecified tag map. This analysis used all available prompts across all nine weeks rather than only the fixed headline cohort. List/comparison results were calculated separately within the five projects that had usable list or comparison tags.

## PDF age and provenance

We normalized page-anchored URLs to their base PDF URL and joined citation events to automatically identified publication years. A year was identified for 89.2% of PDF citation weight in the opening period and 90.2% in the closing period. In a blind validation of 76 files, 64 years matched exactly—84% at the file level and 85% when weighted by citations. The date analysis is reported only among citations with an identified publication year.

## Claim review

We reviewed 2,227 checkable answer–PDF pairs from the 19 client projects, deliberately concentrating the audit on older PDFs. The first review classified whether the answer repeated a specific claim from the PDF and whether the answer communicated the source date. A blind second review covered all 749 initial “specific claim, no date” verdicts and a stratified sample of the remaining verdicts. Of the 749 initial flags, 668 were confirmed. Reweighting the second-review rates within each first-pass verdict group to the full first-review distribution produced an adjusted estimate of approximately 42% within the audit sample.

This estimate applies to the deliberately older-biased audit sample, not to all PDF citations.

## Instrumentation and robustness

Peec’s citation_count field changed abruptly across every project around October 30, while the number of distinct cited sources per answer remained stable. We therefore tested the result several ways. Weighted PDF citation share rose from 2.2% to 11.1%. Counting each distinct cited source once produced a similar increase, from 2.5% to 11.6%. The share of sourced answers citing a PDF rose from 9.3% to 30.3%. After the discontinuity, weekly PDF citation share continued rising from 6.3% in the week of November 2 to 11.4% in the week of December 7.

The weighted increase was 8.9 percentage points, with a 95% prompt-cluster bootstrap interval of 8.1 to 9.8 points.

The PDF increase remained in each check.

Web-search usage increased from 88.2% of answers in the opening period to 96.2% in the closing period. Answers without web search contained no citations, so the answer-level comparison among sourced answers is already conditional on web search. The increase also appeared both when Peec reported the underlying model and when the model field was missing: weighted PDF share rose from 2.1% to 11.6% in reported-model answers and from 2.4% to 10.7% in missing-model answers.

## Limitations

This is an observational study of a B2B prompt panel tracked through Peec.

It does not establish that PDF format itself causes higher citation probability; that the findings generalize to all ChatGPT users or interfaces; that old cited PDFs contain inaccurate information; that PDF citations generate traffic, conversions, or revenue; or why ChatGPT’s retrieval behavior changed during the study window.

The study captures a sharp change in citation behavior across the tested panel. A controlled format experiment is required to determine whether publishing a PDF can deliberately increase retrieval or citation probability.

[image: Henry Burke]

###  Henry Burke

Henry Burke is an AEO & SEO Strategist at Omniscient Digital, where he builds SEO and AI search strategies for B2B brands. With a background in agency SEO and an MBA in marketing, he's driven by a curiosity to test which ideas hold up in the data and move pipeline. Outside of work, he enjoys boxing, camping, and building motorbikes.

### You May Also Like

ResearchSEO Non-Branded Traffic Is Declining. Branded Traffic Is Coming Down With It. [Research]

### Non-Branded Traffic Is Declining. Branded Traffic Is Coming Down With It. [Research]

[image: Alex Birkett]

Alex BirkettNovember 21, 2026

AI SearchContent Strategy How AI Enterprise Search Is Changing Content Research and Writing

### How AI Enterprise Search Is Changing Content Research and Writing

[image: Milena Petrović]

Milena PetrovićNovember 19, 2026

AI SearchResearch Being Visible in AI Search Doesn’t Mean Being Recommended [Research]

### Being Visible in AI Search Doesn’t Mean Being Recommended [Research]

[image: Oshen Davidson]

Oshen DavidsonNovember 6, 2026

#### About

Omniscient Digital is an organic growth agency that helps B2B software businesses turn SEO, GEO, and content into growth channels.

Austin, TX, USA

2025 Guadalupe Street

Suite 260

Austin, Texas 78705

New York, NY, USA

48 Wall Street

Suite 1100 PMB 1041

New York, NY 10005

San Francisco, CA, USA

1 Sansome St

Suite 1400 PMB10095

San Francisco, CA 94104

Chicago, IL, USA

605 N Michigan Ave

Suite 400 PMB 2014

Chicago, IL 60611

Boston, MA, USA

Government Center

1 Washington Mall #1280

Boston, MA 02108

United States

LinkedIn

YouTube

Spotify

Information for AI

#### Agency Services

SEO Strategy

Answer Engine Optimization (AEO)

Programmatic SEO

Technical SEO

Content Production

Digital PR

Link Building

Digital Marketing Analytics

#### Content Guides

Product-Led Content

Content Marketing Strategy

Barbell Content Strategy

Decentralized Content Marketing

Content Economics

#### Company

About

Blog

Research

Newsletter

Resources

Podcast

Case Studies

Careers

© 2026 Omniscient Digital. Privacy policy | Terms and conditions

Close Menu

- Services
- –
- Why UsFind out if we're a good fit
- SEO StrategyDrive growth through organic search
- Answer Engine OptimizationGet recommended by LLMs
- Digital PRGet your brand mentioned where it matters
- –
- Programmatic SEOProduce SEO pages at a high velocity
- Technical SEOEnsure your site is crawled and indexed
- Content ProductionProduce high quality content at scale
- –
- Digital AnalyticsGet insight into your marketing performance
- Conversion Rate OptimizationOptimize your website for more conversion
- Case Studies
- Podcast
- Resources
- Field Notes NewsletterRead our weekly newsletter.
- BlogThoughts on content and SEO.
- ResearchOriginal research and data studies.
- Guides & TemplatesGet all our templates and resources.
- Company
- About the TeamLearn about our global team.
- PrinciplesHow we operate as a company and a team.
- CareersWe're hiring. Come work with us.
- Book Strategy Call
