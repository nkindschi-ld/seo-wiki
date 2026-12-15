---
type: source
tags: [seo]
date_published: 2026-09-08
date_ingested: 2026-12-09
origin: raw/articles/google-carousel-structured-data.md
---

# Carousel (`ItemList`) structured data (Google Search Central)

**Citation:** Google Search Central, "Carousel (`ItemList`) structured
data." Living documentation, last updated 2026-09-08.
https://developers.google.com/search/docs/appearance/structured-data/carousel

## What this source is

Google's reference for "host carousels": swipeable mobile lists of
cards from one site. First-party docs.

## Key takeaways

- **Only four content types.** `ItemList` earns a host carousel only
  combined with Course list, Movie, Recipe or Restaurant markup. Other
  carousels (Top stories, multi-site carousels) can't be controlled with
  this markup.
- **Two page patterns.**
  - *Summary page + detail pages*: each `ListItem` carries only
    `@type`, `position` and `url`; URLs must be unique, on the same
    domain, and each detail page carries the full type markup.
  - *All-in-one page*: each `ListItem` has an `item` with `name`, a
    `url` that's an anchor on the current page, and all properties of
    the type.
- **Guidelines.** At least two items; all items the same type; the list
  must contain every item shown on the page; visible text must match
  the markup; display order follows `position`.

## Relationship to existing wiki claims

Extends [[glossary-pages-for-seo]] and [[glossary-page-build-checklist]],
which suggest `ItemList` for a glossary index: a glossary isn't one of
the four supported types, so that `ItemList` earns no Google rich result.
It may still describe the page structure; just don't expect a carousel.

## Pages this updated

- [[glossary-pages-for-seo]], [[glossary-page-build-checklist]],
  [[structured-data-implementation-checklist]]
