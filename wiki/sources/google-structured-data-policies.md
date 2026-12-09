---
type: source
tags: [seo, aeo]
date_published: 2026-07-10
date_ingested: 2026-12-09
origin: raw/articles/google-structured-data-policies.md
---

# General structured data guidelines (Google Search Central)

**Citation:** Google Search Central, "General structured data
guidelines." Living documentation, last updated 2026-07-10.
https://developers.google.com/search/docs/appearance/structured-data/sd-policies

## What this source is

The rules that apply to every structured-data type in Google Search:
technical, quality, placement and multi-item guidance. First-party
policy.

## Key takeaways

- **Manual actions hit rich results, not rankings.** A structured-data
  manual action "means that a page loses eligibility for appearance as
  a rich result; it doesn't affect how the page ranks in Google web
  search."
- **No guarantee.** Markup _enables_ a feature; Google may still show a
  plain text result. Other reasons for no rich result: markup not
  representative of the main content, misleading, wrong in ways the
  Rich Results Test can't catch, describing hidden content, or breaking
  feature-specific rules, Search Essentials or content policies.
- **Technical.** JSON-LD (recommended), Microdata or RDFa. Don't block
  marked-up pages with robots.txt, `noindex` or other access controls.
- **Quality (not testable by tools).** Up-to-date (no rich result for
  stale time-sensitive content); original; **don't mark up content not
  visible to readers**; nothing irrelevant or misleading (fake
  reviews); no impersonation or misrepresenting ownership, affiliation
  or purpose.
- **Relevance.** Markup must truly represent the page (a woodworking
  site labelling instructions as recipes is the example of what not to
  do).
- **Completeness.** All required properties, or no eligibility. More
  recommended properties → higher-quality result; "rich result ranking
  takes extra information into consideration." Reviews not by actual
  users can draw a manual action.
- **Location.** Put markup on the page it describes, unless a feature's
  docs say otherwise. **For duplicate pages, put the same structured
  data on every duplicate, not just the canonical.**
- **Specificity.** Use the most specific schema.org type and property.
- **Images** in markup must be relevant to the page and crawlable and
  indexable.
- **Multiple items.** Nest under one main item, or list separate items.
  When separate items belong together (a recipe and its video), link
  them with `@id`; otherwise "Google Search may not know" they're
  related. Include the type that reflects the page's main focus, and
  mark up all of a visible set (all reviews shown, not some).

## Relationship to existing wiki claims

Primary source for the visible-content rule already stated (second-hand)
across [[structured-data-and-ai-search]] and
[[technical-seo-audit-checklist]]. The manual-action scope and the
duplicate-page rule are new to the wiki. The `@id` guidance is the only
official `@id` use; the permanent sitewide `@id` in
[[brand-entity-seo-strategy]] is practitioner practice built on it.

## Pages this updated

- [[structured-data-and-ai-search]],
  [[structured-data-implementation-checklist]],
  [[brand-entity-seo-strategy]]
