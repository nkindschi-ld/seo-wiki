---
type: source
tags: [seo]
date_published: 2026-09-08
date_ingested: 2026-12-09
origin: raw/articles/google-breadcrumb-structured-data.md
---

# Breadcrumb (`BreadcrumbList`) structured data (Google Search Central)

**Citation:** Google Search Central, "Breadcrumb (`BreadcrumbList`)
structured data." Living documentation, last updated 2026-09-08.
https://developers.google.com/search/docs/appearance/structured-data/breadcrumb

## What this source is

Google's reference for breadcrumb markup. First-party docs.

## Key takeaways

- **Desktop only.** "This feature is available on desktop in all
  regions and languages." Google's changelog dates this to 2025-01-22:
  breadcrumbs truncate badly on small screens
  ([[google-search-central-docs-changelog-2026]]).
- **How Google uses it.** Breadcrumbs in the page body categorize the
  page in results; the same page can be shown under different trails for
  different queries. Multiple trails per page are allowed.
- **Guideline.** Represent "a typical user path to a page, instead of
  mirroring the URL structure." No `ListItem` needed for the domain or
  the page itself.
- **Required.** A `BreadcrumbList` with at least two `ListItem`s, each
  with `position`, `name` and `item` (the URL, or `@id` in JSON-LD; the
  last item can omit it).
- **Monitoring.** Check rich result reports after first deploy and
  after template changes: more invalid items suggests a broken template;
  fewer valid items without more invalid ones suggests the markup
  disappeared.

## Relationship to existing wiki claims

Adds the desktop-only caveat to [[technical-seo-audit-checklist]] and
[[saas-pricing-page-checklist]], which list `BreadcrumbList` as a
low-risk addition. AirOps's observational +46.2% citation figure for
BreadcrumbList ([[airops-fan-out-effect-2026]]) remains a correlation
(see Conflicting Evidence on [[structured-data-and-ai-search]]); this doc
makes no AI claim.

## Pages this updated

- [[technical-seo-audit-checklist]],
  [[structured-data-implementation-checklist]]
