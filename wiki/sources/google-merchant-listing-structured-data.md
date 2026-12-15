---
type: source
tags: [seo]
date_published: 2026-09-08
date_ingested: 2026-12-09
origin: raw/articles/google-merchant-listing-structured-data.md
---

# Merchant listing (`Product`, `Offer`) structured data (Google Search Central)

**Citation:** Google Search Central, "Merchant listing (`Product`,
`Offer`) structured data." Living documentation, last updated
2026-09-08.
https://developers.google.com/search/docs/appearance/structured-data/merchant-listing

## What this source is

Google's longest product reference: markup for pages where shoppers buy
from you, feeding the shopping knowledge panel, Google Images, popular
products and product snippets. First-party docs.

## Key takeaways

- **Purchase pages only.** "Only pages where a shopper can purchase a
  product are eligible," not pages linking to other sellers. Google
  "may attempt to verify merchant listing product data" before showing
  it. Single product (or variants) per page; separate URL per currency.
- **Required:** `Product.name`, `image`, and `offers` as an `Offer` (not
  `AggregateOffer`: the merchant must be the seller), with `price` and
  `priceCurrency`.
- **Three price kinds.** Active price (no `priceType` or
  `validForMemberTier`); strikethrough price (`priceType:
  StrikethroughPrice`, `ListPrice` allowed during a transition); member
  price (`validForMemberTier`). A price specification with both
  properties is ignored. Sale windows use `validFrom` and
  `validThrough`/`priceValidUntil`, with time and timezone.
- **Other supported detail.** Unit pricing (`UnitPriceSpecification`
  with reference quantities), shipping details, free shipping, returns,
  certifications, 3D models, sizing, audience.
- **Shipping/return precedence** when defined in several places,
  strongest to weakest: product-level Merchant Center feeds → Content
  API settings → Merchant Center or Search Console settings →
  product-level markup → **organization-level markup**. Search Console
  can hold account-level shipping and return policies.
- **JavaScript.** Same caveat as product snippets: initial HTML is best.

## Relationship to existing wiki claims

Mostly ecommerce. For SaaS, the useful points are the
`UnitPriceSpecification` pattern (already used for usage-based plans in
[[saas-pricing-page-checklist]]) and the rule that a page has to sell
the product to qualify. It also connects to the agentic-commerce
checkout requirements in [[technical-seo-audit-checklist]].

## Pages this updated

- [[saas-pricing-page-checklist]],
  [[structured-data-implementation-checklist]]
