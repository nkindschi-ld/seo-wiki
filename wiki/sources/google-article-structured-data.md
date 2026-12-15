---
type: source
tags: [seo, aeo]
date_published: 2026-09-08
date_ingested: 2026-12-09
origin: raw/articles/google-article-structured-data.md
---

# Article (`Article`, `NewsArticle`, `BlogPosting`) structured data (Google Search Central)

**Citation:** Google Search Central, "Article (`Article`, `NewsArticle`,
`BlogPosting`) structured data." Living documentation, last updated
2026-09-08.
https://developers.google.com/search/docs/appearance/structured-data/article

## What this source is

Google's reference for article markup on news, blog and sports pages,
including author markup best practices. First-party docs.

## Key takeaways

- **What it does.** Helps Google show better title text, images and date
  information for the article in Search, Google News and the Assistant.
  No markup is required for Top stories; `Article` just states the
  page type, author and title more explicitly.
- **No required properties.** Recommended: `author` (`author.name`,
  `author.url`), `headline` (concise; long titles truncate),
  `image` (relevant to the article, not logos or captions),
  `datePublished` and `dateModified` (ISO 8601 with a timezone).
- **Author best practices.**
  - List every author shown on the page, each in its own `author`
    entry (don't merge names into one).
  - Strongly recommended: `@type` plus `url` or `sameAs` pointing to a
    page that uniquely identifies the author (bio page, social
    profile). Internal bio pages can carry ProfilePage markup.
  - `author.name` holds only the name: no job title, publisher or
    honorific.
  - `Person` for people, `Organization` for organizations, never
    `Thing`.
- **Technical.** Multi-part articles: `rel=canonical` to each page or a
  view-all page, not page 1. Paywalled content has its own markup.

## Relationship to existing wiki claims

Google frames author markup as helping it *understand* authors across
features, not as a ranking factor. That's consistent with the wiki's
null result for author schema and AI citations
([[otterly-ai-keyword-research-2026]], noted in
[[structured-data-and-ai-search]] and
[[authority-in-generative-search]]). The `author.url` → bio-page pattern
fits the E-E-A-T author-page advice already in the wiki.

## Pages this updated

- [[structured-data-and-ai-search]],
  [[structured-data-implementation-checklist]]
