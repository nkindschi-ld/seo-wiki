---
type: source
tags: [seo, aeo]
date_published: 2025-12-10
date_ingested: 2026-12-09
origin: raw/articles/google-intro-structured-data.md
---

# Introduction to structured data markup in Google Search (Google Search Central)

**Citation:** Google Search Central, "Introduction to structured data
markup in Google Search." Living documentation, last updated
2025-12-10.
https://developers.google.com/search/docs/appearance/structured-data/intro-structured-data

## What this source is

Google's entry-point explainer for structured data: why it exists,
supported formats, and how to measure its effect. First-party docs.

## Key takeaways

- **Two uses.** Google uses structured data to understand a page and to
  "gather information about the web and the world in general" (people,
  books, companies in the markup), and to enable rich results.
- **Google's case studies** (no dates, methods or controls given,
  chosen by Google): Rotten Tomatoes +25% CTR on 100,000 marked-up
  pages; Food Network +35% visits after enabling search features on 80%
  of pages; Rakuten 1.5× time on page; Nestlé +82% CTR for pages shown
  as rich results. These are about Google rich-result CTR, not AI
  citations.
- **Markup describes its own page.** Don't create blank pages to hold
  structured data, and "don't add structured data about information
  that is not visible to the user, even if the information is
  accurate."
- **Google docs beat schema.org** for Google Search behavior. Schema.org
  has many more types and properties that Google doesn't require; they
  may help other engines. data-vocabulary.org markup is no longer
  eligible.
- **Fewer but complete beats many but sloppy.** Required properties are
  needed for eligibility; more recommended properties make enhanced
  display more likely, "however, it is more important to supply fewer
  but complete and accurate recommended properties rather than trying
  to provide every possible recommended property with less complete,
  badly-formed, or inaccurate data."
- **`sameAs` and other schema.org.** Google "can make general use of"
  `sameAs` and other schema.org data, possibly for future features.
- **Formats.** JSON-LD (recommended, easiest to maintain at scale, can
  be injected by JavaScript), Microdata, RDFa; "all 3 formats are
  equally fine for Google" when valid.
- **Measuring.** Run a before/after test on a few stable, popular pages
  with months of Search Console data, confirm Google found the markup
  via URL Inspection, then compare a few months in the Performance
  report filtered by URL.
- **Monitor** with the Rich Results Test during development and rich
  result status reports after deploy, since templates and serving can
  break markup.

## Relationship to existing wiki claims

Agrees with the visible-content rule and the "eligibility, not a
guarantee" framing in [[structured-data-and-ai-search]]. The
"fewer but complete" line tempers the "use all 40+ Organization
properties" advice in [[brand-entity-seo-strategy]] (logged there as a
conflict). The before/after method fits the measurement framing of
[[seo-reporting]].

## Pages this updated

- [[structured-data-and-ai-search]],
  [[structured-data-implementation-checklist]],
  [[brand-entity-seo-strategy]]
