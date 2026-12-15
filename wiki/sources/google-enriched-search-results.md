---
type: source
tags: [seo]
date_published: 2025-12-10
date_ingested: 2026-12-09
origin: raw/articles/google-enriched-search-results.md
---

# Enriched search results (Google Search Central)

**Citation:** Google Search Central, "Enriched search results." Living
documentation, last updated 2025-12-10.
https://developers.google.com/search/docs/appearance/enriched-search-results

## What this source is

Short Google doc on "enriched" results: the interactive subset of rich
results (filterable job, recipe and event experiences).

## Key takeaways

- **Which types.** Job Posting, Recipe and Event only. Some types exist
  only as enriched search; others can be extended with extra properties.
- **Ranked by the Search algorithm**, so normal quality guidelines
  apply on top of the structured-data rules.
- **Duplicated markup across pages is expected.** The same job posted
  for several locations has identical descriptions with different
  locations; these aren't treated as duplicates.
- **Quality rules.** Required properties or no eligibility.
  **"Completeness is one of the most important ranking signals for
  enriched search"** (stated salaries, real reviews). Data must be
  relevant to the experience. **Leaf pages only**, not listing pages
  ("10 best ideas for cooking turkey" is a listing page). Type-specific
  content policies.
- **Site-level exclusion.** If a large part of a site misses the quality
  bar, Google "can exclude the entire site from enriched search
  results."

## Relationship to existing wiki claims

New to the wiki. Not directly relevant to a SaaS site (none of the
three types fit, and Event requires a physical event per
[[google-event-structured-data]]). Its leaf-page rule matches the
single-item rules for Product and Event, and its completeness line
agrees with [[google-structured-data-policies]].

## Pages this updated

- [[structured-data-implementation-checklist]]
