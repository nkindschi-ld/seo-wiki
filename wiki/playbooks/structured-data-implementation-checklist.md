---
type: playbook
tags: [seo, aeo]
updated: 2026-12-09
---

# Structured Data Implementation Checklist

**Why/when to use this:** use it when adding, auditing or templating
schema markup on a site, especially a SaaS site, to decide which types
are worth adding, where each goes, and what rules keep it eligible.
Built from Google's own structured-data docs (ingested 2026-12-09), so
it describes what Google uses and requires, not measured outcomes. For
whether schema helps AI search (mostly: not directly), see
[[structured-data-and-ai-search]]. For the pricing-page schema model,
see [[saas-pricing-page-checklist]]; for brand-entity markup, see
[[brand-entity-seo-strategy]].

## 1. Set expectations first

- Markup **enables** a rich result; it never guarantees one
  ([[google-structured-data-policies]]).
- No markup is needed for AI Overviews or AI Mode, and the wiki has no
  matched evidence of an AI-citation lift from schema
  ([[structured-data-and-ai-search]]). The reasons to do it: rich-result
  eligibility, entity identity, and a machine-readable copy of facts that
  match the page.
- Google's published wins (Rotten Tomatoes +25% CTR, Nestlé +82% CTR on
  rich results) are its own chosen case studies about Google CTR
  ([[google-intro-structured-data]]). Measure your own with a
  before/after test (§6).

## 2. Which types are worth it on a SaaS site

| Type | Google feature? | Where it goes | Notes |
|---|---|---|---|
| `Organization` (most specific subtype) | Logo and knowledge-panel details; disambiguation | Home page or About page **only**; not every page | No required properties; `name` must match your site name ([[google-organization-structured-data]]) |
| `Article` / `BlogPosting` | Better title, image and date display | Each post | No required properties; every visible author, each with `url`/`sameAs` ([[google-article-structured-data]]) |
| `BreadcrumbList` | Breadcrumb trail, **desktop only** since 2025-01-22 | Pages with breadcrumbs | Typical user path, not the URL structure ([[google-breadcrumb-structured-data]]) |
| `VideoObject` (+ `Clip`/`SeekToAction`) | Video results, key moments | Watch pages only | See [[video-seo-checklist]] |
| `SoftwareApplication` | Software App rich result only with on-page ratings/reviews | Product and pricing pages | See [[saas-pricing-page-checklist]] |
| `Product` + `Review` (pros/cons) | Product snippet | **Editorial** review pages (one product per page) | Pros/cons only on editorial reviews; `Offer` needs a price ([[google-product-snippet-structured-data]]) |
| `Product` merchant listing | Shopping panels, popular products | Pages where the product can be bought | Usually not a SaaS fit ([[google-merchant-listing-structured-data]]) |
| `ImageObject` license fields / IPTC | Licensable badge, creator credit | Original images you license | See [[image-seo-checklist]] |
| `Event` | Event experience | One page per event | **Physical, publicly bookable events only**; webinars don't qualify ([[google-event-structured-data]]) |
| `ItemList` carousel | Host carousel | Lists of courses, movies, recipes, restaurants only | A glossary or "best tools" `ItemList` earns no carousel ([[google-carousel-structured-data]]) |
| `FAQPage` | **None** (retired for all sites 2026-05-07) | Only as a mirror of visible Q&A | [[structured-data-and-ai-search]] |
| `ClaimReview` | Being phased out (announced 2025-06-12) | n/a for SaaS | [[google-factcheck-structured-data]] |

## 3. Rules every type must follow

From [[google-structured-data-policies]] and
[[google-intro-structured-data]]:

- [ ] Mark up only what readers can see on that page: "don't add
      structured data about information that is not visible to the
      user, even if the information is accurate."
- [ ] Put markup on the page it describes. Don't create empty pages to
      hold it.
- [ ] Include every **required** property for the feature, or the item
      isn't eligible.
- [ ] Add recommended properties only when they're complete and
      accurate: Google prefers "fewer but complete and accurate" over
      every property, badly filled.
- [ ] Use the most specific schema.org type and property.
- [ ] Keep it current: stale time-sensitive markup gets no rich result.
- [ ] No fake or self-written reviews, no misrepresenting who you are.
- [ ] Don't block marked-up pages with robots.txt, `noindex` or login.
- [ ] Image URLs in markup must be relevant, crawlable and indexable.
- [ ] Duplicate pages (e.g. parameter variants) get the **same** markup
      as the canonical.
- [ ] Mark up a whole visible set (all reviews shown, all list items),
      not a flattering subset.
- [ ] Follow Google's docs over schema.org's for Google behavior.

## 4. Structure the markup

- [ ] JSON-LD unless your stack makes Microdata/RDFa easier (all three
      are "equally fine for Google").
- [ ] Include the type that reflects the page's main focus, plus
      secondary items (breadcrumbs, video).
- [ ] Link related items on one page with `@id` (e.g. a video and the
      article it belongs to), or nest them under the main item.
      Unlinked, Google "may not know" they're related.
- [ ] Define the full `Organization` node once (home or About page) with
      a stable `@id`, and point to it from other pages'
      `publisher`/`author` by that `@id` rather than repeating the full
      block. _The `@id`-reference pattern is practitioner practice built
      on Google's `@id` linking rule; Google's Organization doc says only
      that the markup isn't needed on every page._

## 5. Generate it so it can't drift

- [ ] Produce visible facts and markup from one source (CMS field,
      pricing model). In Tag Manager, use variables that read the page,
      not retyped values ([[google-structured-data-javascript]]).
- [ ] Prefer server-rendered JSON-LD. Google reads JS-injected markup,
      but `Product` markup in JavaScript makes Shopping crawls less
      reliable, and most AI crawlers (ChatGPT, Claude) don't execute
      JavaScript at all ([[technical-seo-audit-checklist]]). _The AI
      point is a wiki synthesis; Google's doc covers only Google._

## 6. Validate, deploy, monitor, measure

- [ ] Rich Results Test with the **URL** input (code input breaks on
      JavaScript), then URL Inspection on a few live pages.
- [ ] For types the tool doesn't support, check the rendered HTML
      contains the markup.
- [ ] Submit or refresh the sitemap.
- [ ] Watch rich result status reports after first deploy and after
      every template change: more invalid items = broken template;
      fewer valid items with no rise in invalid ones = markup dropped.
- [ ] Check the Manual Actions report if rich results vanish. A
      structured-data manual action removes rich-result eligibility but
      **doesn't affect ranking**.
- [ ] Measure with a before/after test: stable pages with months of
      Search Console data, add markup, confirm Google found it, compare
      a few months of Performance data by URL and search appearance.
      Report validity, appearance and clicks separately; don't report
      validity as impact ([[structured-data-and-ai-search]]'s "six
      questions").

## Related

- [[structured-data-and-ai-search]] — evidence on schema and AI search.
- [[saas-pricing-page-checklist]] — pricing-page schema model.
- [[brand-entity-seo-strategy]] — Organization/`sameAs` entity work.
- [[entity-based-seo-implementation]] — `about`/`mentions` and entity
  `sameAs`.
- [[technical-seo-audit-checklist]] — where schema sits in a full audit.
- [[video-seo-checklist]], [[image-seo-checklist]],
  [[glossary-page-build-checklist]] — type-specific checklists.
