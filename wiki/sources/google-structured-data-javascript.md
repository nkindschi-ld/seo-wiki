---
type: source
tags: [seo, aeo]
date_published: 2025-12-10
date_ingested: 2026-12-09
origin: raw/articles/google-structured-data-javascript.md
---

# Generate structured data with JavaScript (Google Search Central)

**Citation:** Google Search Central, "Generate structured data with
JavaScript." Living documentation, last updated 2025-12-10.
https://developers.google.com/search/docs/appearance/structured-data/generate-structured-data-with-javascript

## What this source is

Google's guide to injecting JSON-LD with Google Tag Manager or custom
JavaScript, and to testing it. First-party docs about Google's own
renderer only.

## Key takeaways

- **Google reads JS-injected markup.** "Google Search can understand and
  process structured data that's available in the DOM when it renders
  the page." Server-side rendering is also fine.
- **Google Tag Manager.** Paste a JSON-LD block into a Custom HTML tag.
  Use GTM **variables** to pull values from the page (e.g.
  `document.title`) instead of retyping them, because duplicating
  information in GTM "increases the risk of having a mismatch between
  page content and the structured data."
- **Product caveat.** Dynamically generated `Product` markup "can make
  Shopping crawls less frequent and less reliable," a problem for
  fast-changing price and availability; merchants need server capacity
  for extra Google traffic. (The product docs add: put `Product` in the
  initial HTML for best results.)
- **Testing.** Use the Rich Results Test with the **URL** input, not
  pasted code (code input has JavaScript limits such as CORS). For types
  the tool doesn't support, check the rendered HTML: if the markup is
  there, Google can process it.

## Relationship to existing wiki claims

Primary source for the "JS-injected markup is processed by Google"
rule in [[structured-data-and-ai-search]]. It says nothing about AI
crawlers. The wiki's crawler evidence ([[vercel-rise-of-the-ai-crawler]],
in [[technical-seo-audit-checklist]]) shows ChatGPT's and Claude's
crawlers fetch but don't execute JavaScript, so JS-injected markup
likely reaches Google (and Gemini/AppleBot) but not most AI crawlers.
That's a wiki synthesis, not something this doc states. The GTM
variables advice is the same single-source-of-truth rule
[[coreaex-saas-pricing-schema-2026]] argues for.

## Pages this updated

- [[structured-data-and-ai-search]],
  [[structured-data-implementation-checklist]],
  [[technical-seo-audit-checklist]]
