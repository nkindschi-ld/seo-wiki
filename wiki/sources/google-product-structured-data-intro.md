---
type: source
tags: [seo, aeo]
date_published: 2025-12-10
date_ingested: 2026-12-09
origin: raw/articles/google-product-structured-data-intro.md
---

# Introduction to `Product` structured data (Google Search Central)

**Citation:** Google Search Central, "Introduction to `Product`
structured data." Living documentation, last updated 2025-12-10.
https://developers.google.com/search/docs/appearance/structured-data/product

## What this source is

Google's overview of product markup: which of the two product features
to implement, how shopping results can look, and how markup relates to
Merchant Center feeds. First-party docs.

## Key takeaways

- **Pick by whether the page sells.**
  - **Product snippets** ([[google-product-snippet-structured-data]]):
    pages where people *can't* buy directly, such as editorial reviews.
    More review options (pros and cons).
  - **Merchant listings** ([[google-merchant-listing-structured-data]]):
    pages where customers *can* buy from you. More product detail
    (sizing, shipping, returns).
  - Meeting merchant listing requirements generally also qualifies a
    page for product snippets.
- **Business policies under Organization.** Return policy and loyalty
  program markup nests under `Organization`
  ([[google-organization-structured-data]]).
- **Surfaces.** Product snippet (text result with ratings, price,
  availability), popular products, shopping knowledge panel, Google
  Images. Enhancements (ratings, pros/cons, shipping, availability,
  price drop, returns) are shown "at the discretion of each experience."
  Google computes price drops itself.
- **Markup + Merchant Center.** Using both "maximizes your eligibility"
  and helps Google verify data; some experiences combine the two (a
  snippet may take price from the feed if the page markup lacks it).

## Relationship to existing wiki claims

Context for [[saas-pricing-page-checklist]], which models SaaS plans as
`SoftwareApplication` offers. Google's product features assume a
physical or purchasable product with a price; a SaaS pricing page is
not a merchant listing in Google's sense unless the plan can be bought
on the page. The Merchant Center feed channel parallels the "shopping
feeds are a separate channel" note in [[structured-data-and-ai-search]].

## Pages this updated

- [[saas-pricing-page-checklist]],
  [[structured-data-implementation-checklist]]
