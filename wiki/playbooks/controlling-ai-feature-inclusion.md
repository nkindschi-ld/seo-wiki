---
type: playbook
tags: [seo]
updated: 2026-12-01
---

# Controlling AI Feature Inclusion (Google Search)

**Why/when to use this:** Use this when you want to *limit or exclude*
your content from Google's AI Overviews/AI Mode — the opposite goal of
[[geo-content-optimization-tactics]], which is about maximizing
inclusion. Relevant if you have content you don't want summarized/quoted
directly in an AI-generated answer (e.g. to preserve click-through, or
for licensing/legal reasons).

Per [[google-ai-features-appearance-guide]] (and the earlier
[[google-succeeding-in-ai-search-2025-05]], which states the same
guidance), these are the available controls:

**Site-level setting in Search Console (added 2026-12-01).** Per
[[google-ai-optimization-guide-2026-12]], a site "must be included in
Search generative AI features in Search Console" to be eligible for AI
features at all. Google's "control what you share" page lists this
"Search generative AI control" alongside the directives below
([[google-search-central-docs-changelog-2026]], 2026-10-21). The wiki
hasn't ingested Google's page describing how the setting works
("Control how your content is used for generative AI at Google,"
2026-11-24), so check it before relying on the setting. If you *want*
inclusion, confirm the setting hasn't been turned off.

## Options, from most to least aggressive

1. **`noindex`** — removes the page from Google Search entirely,
   including AI features. Use only if you don't want the page in Search
   at all, not just excluded from AI summaries.
2. **`robots.txt` disallow** — blocks Googlebot from crawling the page
   entirely, so Google can't use its content in regular Search results or
   AI features. It does **not** remove the page from the index: a
   disallowed URL can still be indexed (shown without a snippet) if other
   pages link to it, and Google can't see a `noindex` on a page it can't
   crawl. To keep a page out of Search, use `noindex` and leave it
   crawlable. _Corrected 2026-11-12: an earlier version said a disallow
   removes the page from regular Search results; robots.txt controls
   crawling, not indexing. See [[robots-txt-strategy]]._
3. **`nosnippet`** — prevents Google from showing any text/video snippet
   for the page anywhere in Search, including AI features, while the page
   can still be indexed and linked to.
4. **`data-nosnippet`** — HTML attribute for excluding specific sections
   of a page from snippets, without affecting the rest of the page.
5. **`max-snippet:[number]`** — caps the snippet length Google can show,
   including within AI features, without fully disabling snippets.

## Checklist

- [ ] Do you want the page out of Search entirely, or just out of
      AI-generated summaries? (`noindex` vs. `nosnippet`; a `robots.txt`
      disallow stops crawling but doesn't guarantee de-indexing)
- [ ] Is it the whole page or just specific sections that shouldn't be
      quoted? (`nosnippet` vs. `data-nosnippet`)
- [ ] Would capping snippet length (`max-snippet`) meet your goal instead
      of a full block, preserving more visibility?

## Measuring the effect

Per [[google-ai-features-appearance-guide]], AI-feature traffic shows up
in Search Console's Performance report under the **"Web"** search type —
use this to check whether your control directives are having the
intended effect, and to see baseline AI-feature click volume before
applying any restriction.

**Preferred tool as of [[google-generative-ai-performance-report]]**:
Search Console's dedicated **Generative AI Performance Report** tracks
AI Overviews/AI Mode impressions specifically (by page, country, date,
device), giving a cleaner before/after read on a control directive's
effect than filtering the general Performance report. Availability is
gradual and gated on sufficient AI-feature impressions. As of
2026-12-01 it also shows **clicks and CTR**, and the Insights report
shows AI query groups and impression share, so you can see which topics
lose AI visibility after a restriction. Method:
[[search-console-ai-visibility-analysis]].

## See also

- [[technical-seo-audit-checklist]] — the opposite goal: verifying AI
  crawlers (GPTBot, ChatGPT-User, Claude-SearchBot, Claude-User, etc.) *aren't
  accidentally* blocked in robots.txt, for sites that want inclusion
  rather than exclusion.
- [[generative-engine-optimization]] — the parent concept, and the
  opposite strategic default: most of this wiki is about *getting*
  included in generative answers, whereas this playbook covers the
  cases where you deliberately don't want to be.
- [[robots-txt-strategy]] — the crawl-control-vs-indexing-control
  distinction that determines which directive actually achieves your
  goal here.
