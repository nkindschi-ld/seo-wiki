---
type: source
tags: [seo, aeo]
date_published: 2026-09-08
date_ingested: 2026-12-09
origin: raw/articles/google-organization-structured-data.md
---

# Organization (`Organization`) structured data (Google Search Central)

**Citation:** Google Search Central, "Organization (`Organization`)
structured data." Living documentation, last updated 2026-09-08.
https://developers.google.com/search/docs/appearance/structured-data/organization

## What this source is

Google's official reference for `Organization` markup: what it does,
where it goes, and the properties Google recognizes. First-party
documentation, so it says what Google uses, not what it measurably
changes. A living doc; re-check before relying on the property list.

## Key takeaways

- **What it does.** Helps Google understand an organization's
  administrative details and **disambiguate** it from other
  organizations. Some properties work only behind the scenes
  (`iso6523Code`, `naics`); others can change what's shown, such as
  which `logo` appears in results and the knowledge panel. Merchants can
  also influence the merchant knowledge panel and brand profile (return
  policy, address, contact details).
- **Placement.** "We recommend placing this information on your home
  page, or a single page that describes your organization, for example
  the _about us_ page. You don't need to include it on every page of
  your site."
- **No required properties.** Google recommends adding as many
  properties as apply, and focusing on ones useful to users: `name` /
  `alternateName`, real-world presence (`address`, `telephone`) and
  online presence (`url`, `logo`).
- **Name must match the site name.** Use the same `name` and
  `alternateName` you use for your site name in Search.
- **`url`** "helps Google uniquely identify your organization."
- **`logo`**: at least 112×112 px, crawlable and indexable, a format
  Google Images supports, and it should look right on a white
  background.
- **`sameAs`**: profile pages on other sites (social, review sites);
  multiple URLs allowed.
- **Identifiers.** `iso6523Code` is preferred over `duns` (prefix
  `0060:`) and `leiCode` (prefix `0199:`). Also recognized: `vatID`
  (called "an important trust signal for users"), `taxID` (must match
  the `address` country), `naics`, `globalLocationNumber`,
  `legalName` (only if different from `name`), `foundingDate`,
  `numberOfEmployees`, `description`, `email`, `contactPoint`.
- **Most specific subtype.** E.g. `OnlineStore` rather than
  `OnlineBusiness` for ecommerce; a `LocalBusiness` subtype (plus the
  Local business requirements) for a physical business.
- **Merchant policies live here.** `hasMerchantReturnPolicy`,
  `hasShippingService` and `hasMemberProgram` nest under
  `Organization`. In Google's precedence order for shipping and return
  settings, organization-level markup is the **weakest** source (see
  [[google-merchant-listing-structured-data]]).
- **Policy.** Violations can draw a manual action; standard
  troubleshooting (Rich Results Test, URL Inspection, sitemap).

## Relationship to existing wiki claims

- **Confirms** the About-page "entity home" placement in
  [[brand-entity-seo-strategy]] / [[sel-brand-entity-seo-5-step-framework]],
  and settles the 2026-12-09 query on whether Organization markup
  belongs on every page: it doesn't.
- **Conflicts** with the playbook's "required = `url` + `logo`"
  (from [[sel-brand-entity-seo-5-step-framework]]): Google lists no
  required properties. Logged as a conflict on
  [[brand-entity-seo-strategy]].
- Doesn't mention `@id`. Google's general guidelines use `@id` only to
  link items on one page ([[google-structured-data-policies]]), so the
  playbook's permanent-`@id` advice is practitioner practice, not a
  Google requirement.

## Pages this updated

- [[brand-entity-seo-strategy]], [[structured-data-and-ai-search]],
  [[structured-data-implementation-checklist]], [[footer-optimization]]
