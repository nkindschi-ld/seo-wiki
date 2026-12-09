---
type: source
tags: [seo]
date_published: 2026-09-08
date_ingested: 2026-12-09
origin: raw/articles/google-product-snippet-structured-data.md
---

# Product snippet (`Product`, `Review`, `Offer`) structured data (Google Search Central)

**Citation:** Google Search Central, "Product snippet (`Product`,
`Review`, `Offer`) structured data." Living documentation, last updated
2026-09-08.
https://developers.google.com/search/docs/appearance/structured-data/product-snippet

## What this source is

Google's reference for product snippets: text results with ratings,
reviews, price and availability. First-party docs.

## Key takeaways

- **Single-product pages only** (or variants of one product). Not
  category or listing pages ("shoes in our shop" isn't a product).
  Separate URL per currency.
- **Required:** `name` plus one of `review`, `aggregateRating` or
  `offers`. Offers alone trigger a Rich Results Test warning about
  missing ratings.
- **Offers.** `Offer` or `AggregateOffer`; **`price` (or
  `priceSpecification.price`) is required in an `Offer`**. Use `Offer`,
  not `AggregateOffer`, for the price-drop enhancement. A past
  `priceValidUntil` can suppress the snippet.
- **Reviews.** Follow review snippet guidelines; the reviewer must be a
  real `Person` or `Team` name ("CNET Reviewers" yes, "50% off on Black
  Friday" no).
- **Pros and cons.** `positiveNotes` / `negativeNotes` (`ItemList`, at
  least two statements). **Only editorial product review pages are
  eligible**, not merchant pages or customer reviews.
- **JavaScript.** Put `Product` in the initial HTML for best results;
  JS-generated markup makes Shopping crawls less frequent and reliable.
- **Content policy.** No firearms, recreational drugs, tobacco/vaping or
  gambling products.

## Relationship to existing wiki claims

Relevant to SaaS in two places. An editorial "X vs. Y" or "best tools"
review page can carry `Product` + `Review` with pros and cons (marking
up products you review, honestly). And a priceless enterprise `Offer`
(recommended in [[saas-pricing-page-checklist]]) fails Google's `Offer`
requirement, so it's a schema.org comprehension aid only, never a
rich-result input. That matches what the checklist already says about
eligibility.

## Pages this updated

- [[saas-pricing-page-checklist]],
  [[structured-data-implementation-checklist]]
