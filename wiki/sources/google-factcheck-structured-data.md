---
type: source
tags: [seo]
date_published: 2026-09-08
date_ingested: 2026-12-09
origin: raw/articles/google-factcheck-structured-data.md
---

# Fact check (`ClaimReview`) structured data (Google Search Central)

**Citation:** Google Search Central, "Fact check (`ClaimReview`)
structured data." Living documentation, last updated 2026-09-08.
https://developers.google.com/search/docs/appearance/structured-data/factcheck

## What this source is

Google's reference for fact-check markup, now carrying a phase-out
banner. First-party docs.

## Key takeaways

- **Being retired from Search.** "We're phasing out support for
  `ClaimReview` markup in Google Search," though Google's Fact Check
  Explorer still uses it. The banner went up on 2025-06-12 as part of
  Google's results-page simplification, alongside book actions, course
  info, estimated salary, learning video, special announcement and
  vehicle listing; Google later removed the banner from book actions
  because a feature still uses it
  ([[google-search-central-docs-changelog-2026]]).
- **Eligibility (while it lasts).** Several `ClaimReview` pages on the
  site; markup and page verdict must match; Google News transparency
  standards; a corrections policy; no political-entity sites; the claim
  attributed to a distinct, traceable origin; sources and methods cited.
- **Technical.** One `ClaimReview` per page for the single fact-check
  result; each fact check on only one page (mobile/desktop variants
  excepted). Required: `claimReviewed` (under 75 characters),
  `reviewRating` (with `alternateName`, the displayed verdict), `url`.

## Relationship to existing wiki claims

Another data point in the pattern [[structured-data-and-ai-search]]
already records with FAQ: Google is retiring niche rich results. Not
relevant to SaaS content directly.

## Pages this updated

- [[structured-data-and-ai-search]],
  [[structured-data-implementation-checklist]]
