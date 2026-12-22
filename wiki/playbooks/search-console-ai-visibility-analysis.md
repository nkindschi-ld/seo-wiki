---
type: playbook
tags: [seo, aeo]
updated: 2026-12-22
---

# Analyzing AI Visibility in Google Search Console

**Why/when to use this:** Use this to see how a site performs in
Google's AI Overviews and AI Mode with Google's own data, and to decide
what to fix or write next. It covers Google's AI surfaces only. For
ChatGPT, Claude, Perplexity and standalone Gemini, use the
reverse-engineering methods in [[ai-visibility-measurement-methodology]];
for Copilot, use [[bing-ai-performance-report]].

Source: [[google-ai-optimization-guide-2026-12]] (Google, 2026-12-01),
with report details from [[google-generative-ai-performance-report]].
Google suggests the steps; no independent study tests them yet.

## What's available (as of 2026-12-01)

| Report | What it shows |
|---|---|
| Generative AI performance report | Impressions, **clicks and CTR** from AI Overviews and AI Mode, by page, country, date and device. Access is gradual and needs enough AI-feature impressions. |
| Insights report: AI query groups | Groups of searches that led to your site appearing in AI Overviews and AI Mode, including groups trending up. |
| Insights report: impression share | How often AI responses for a query group included a link to your site. |
| Platform properties | The same AI reporting for your YouTube, Instagram, TikTok and X content. |
| Property groups | Web and platform properties of one brand combined into one view of clicks and impressions. |

**Don't compare across engines.** Google's impression share is the share
of AI *responses* that link to you. Bing's Citation Share is your share of
all *citations* for a grounding query. The two measure different things.

**Benchmarks to compare against (2026-12-14).** The first multi-site
read of the AI click data ([[siege-google-ai-ctr-143-sites-2026]], 143
sites, Sep–Nov 2026) gives medians to sanity-check your own report:

| Metric | Median (143 sites) |
|---|---|
| AI CTR vs. regular web CTR | 1.07% vs. 1.46% (0.83x) |
| AI share of Google clicks | 13.6% |
| B2B SaaS AI-to-regular CTR ratio | 0.51x (49 sites, weakest of 7 industries) |
| Blog and guide AI CTR, B2B SaaS | 0.63% (1.24x regular) |
| AI-referred conversion rate vs. Google organic | 1.96x (50-site GA4 subset) |

Compare page type to page type. Homepages drag the site-wide AI CTR
down (SaaS homepages got 0.06x their regular CTR), while blog and guide
pages often beat theirs. Flag Nov 9–11, 2026: Google confirmed a
logging error that undercounted AI impressions on those days.

## Steps

1. **Check eligibility.** The site must be included in Search generative
   AI features in Search Console, and pages must be indexed and eligible
   for a snippet. If you limit AI features on purpose, see
   [[controlling-ai-feature-inclusion]].
2. **Add platform properties** for the brand's YouTube, Instagram,
   TikTok or X accounts, and build a **property group** with the main
   site so you see the brand's total AI-feature footprint. Most useful
   where video is a real channel (see [[video-seo]]).
3. **Find high-CTR pages and learn from them.** In the Generative AI
   performance report, sort pages by CTR. Look at what the top pages do
   differently, for example how they answer the related questions a
   reader would ask next. Plot CTR against impressions and position to
   spot patterns (Google's bubble-chart method).
   **Benchmark (2026-12-22):** across 101 B2B sites, average AI citation
   CTR was ~1%: commercial pages 1.2%, articles 0.76%; specific service
   pages, manuals and support docs ~2.5%; definitions and how-tos ~0.3%
   ([[orbitmedia-ai-citation-ctr-2026]]). Pages cited often but rarely
   clicked are "billboards": add specificity, details and a point of view,
   or accept them as brand exposure. Read alongside Siege's per-page-type
   medians in [[aio-ctr-impact]].
4. **Separate steady pages from spikes.** Use Compare mode on a recent
   period against an earlier one. In the Pages table, note which pages
   keep earning impressions and clicks and which spike and fade (news,
   seasonal). Check whether a drop follows a site-wide or seasonal trend
   before treating it as a page problem.
5. **Mine trending-up query groups for topics.** In Insights, read the
   AI query groups trending up. They show where audience interest is
   growing. Feed them into [[keyword-research]] and
   [[topic-cluster-strategy]] as candidate topics, not as one page per
   phrase (see step 7).
   **Also mine long queries for buyer needs (2026-12-22):** in Performance
   → Search results (12 months), filter Query by custom regex
   `^(\S+\s){7,}\S+` (8+ words) and Page by URLs not containing your blog
   path. Export (1,000 rows max) and have an LLM group the queries by need,
   with impressions and average position, and list the details buyers keep
   asking for that your service or product pages lack. Many of these are AI
   tools searching Google on a buyer's behalf
   ([[orbitmedia-ai-citation-ctr-2026]]).
6. **Check impression share on core topics.** List the query groups that
   matter most to the business. Where share is low, check whether the
   content is current, whether it's commodity content anyone could write,
   and whether a page exists for the need at all. Then update or create.
7. **Don't build a page for every query or fan-out variant.** Google
   says doing that mainly to influence AI responses breaks the scaled
   content abuse policy ([[query-fanout]], [[e-e-a-t-and-page-quality]]).
   Cover a topic well on one strong page.
8. **Report it.** Add AI clicks, CTR and impression share for core query
   groups to regular reporting ([[seo-reporting]]), next to the
   third-party AI-visibility metrics.

## Attribution in analytics

Search Console data stays inside Search Console. To spot AI-feature
visits in web analytics, Google has documented Referer-header
identification (2026-11-12) and a `googsrc=ai-uk` URL parameter for UK
clicks from AI features (2026-12-01), per
[[google-search-central-docs-changelog-2026]]. Those pages aren't
ingested yet, so check Google's current docs before building on them.

## See also

- [[ai-visibility-measurement-methodology]] — the parent concept: the
  measurement gap, native tools, and third-party tracking.
- [[generative-engine-optimization]] — what you're measuring the
  results of.
- [[seo-reporting]] — where these numbers go.
- [[siege-google-ai-ctr-143-sites-2026]] — 143-site benchmark for
  the AI click and CTR data.
- [[orbitmedia-ai-citation-ctr-2026]] — 101-site AI citation CTR benchmark and the long-query regex method.
