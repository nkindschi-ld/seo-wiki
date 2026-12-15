---
type: source
tags: [seo, aeo]
date_published: 2026-12-01
date_ingested: 2026-12-01
origin: raw/articles/google-search-central-docs-changelog-2026-12-01.md
---

# Google Search Central — Latest Documentation Updates (changelog)

**Citation:** Google Search Central. "Latest documentation updates."
Last updated 2026-12-01 UTC. https://developers.google.com/search/updates
(RSS: https://developers.google.com/search/updates/search_docs_updates.rss)

Google's own log of major changes to its Search documentation, each with
a "What" and a "Why." The raw file holds the full page, back through
earlier years; this page covers the 2026 entries that matter for this
wiki. Official and dated, so it's the best source for *when* Google
changed its guidance. It records documentation changes, which sometimes
trail or lead the change in Search itself.

## Key 2026 entries

**AI features and measurement**
- **2026-05-15** — Google publishes the
  [[google-ai-optimization-guide]] (first version; the wiki previously
  dated it to its 2026-06-29 last-updated date). Same day: spam policies
  clarified to **apply to generative AI responses** too.
- **2026-06-15** — llms.txt note added to the guide: not needed for
  Google Search, neither helps nor hurts, fine to keep for other systems.
- **2026-06-05** — New guidance on evaluating third-party SEO tools,
  services and advice; the AI guide later points AEO/GEO buyers to it.
- **2026-07-29** — New guide to analyzing social and video platform
  content in Search Console.
- **2026-10-21** — The "control what you share" page now lists the
  Search generative AI control alongside robots meta, `data-nosnippet`
  and X-Robots-Tag.
- **2026-11-12** — New page on identifying Google Search traffic from
  HTTP Referer headers.
- **2026-11-24** — New pages: "Control how your content is used for
  generative AI at Google" and "Attribution and factuality in Search
  generative AI features" (not ingested yet). Also a new ranking
  section (principles for ranking, staying informed on updates,
  submitting feedback).
- **2026-12-01** — The AI guide and the social/video guide get Search
  Console tips: clicks and CTR in the Generative AI performance report,
  AI query groups and impression share in Insights, AI reporting for
  platform properties, and property groups. See
  [[google-ai-optimization-guide-2026-12]].
- **2026-12-01** — A `googsrc=ai-uk` URL parameter identifies UK users
  who clicked to the site from Google's AI features.

**Preferred sources → favorites**
- 2026-01-30 preferred sources docs added; 2026-04-30 all languages;
  2026-05-27 rolling out to AI Overviews and AI Mode; 2026-08-20 custom
  interactive button; 2026-12-01 renamed **favorites**, unified across
  Search, Search profiles and Discover. Lets a user pick sites they want
  to see more of, including in AI features. No wiki page yet.

**Structured data and rich results**
- **2026-05-07** — FAQ rich results stop appearing in Google Search
  (deprecation notice 05-08; docs removed 06-15). Before this they had
  been limited to government and health sites since 2023-08. See
  [[structured-data-and-ai-search]].
- 2026-01-06 practice problem docs removed; 2026-03-24 more Discussion
  Forum and QA Page properties; 2026-05-20 `hasAdultConsideration`;
  2026-07-07 Product `category` and sale-price dates; 2026-07-24 review
  snippet rule against fake and undisclosed incentivized reviews;
  2026-09-24 VideoObject `creator` and `interactionStatistic` (see
  [[google-video-structured-data]]).

**Spam and policy**
- 2026-04-13 new "back button hijacking" spam policy (FAQ added
  11-23); 2026-04-14 and 04-23 spam reports may now be used for manual
  actions; 2026-08-28 site reputation abuse enforcement adjusted in the
  EEA.

**Crawling, indexing and display**
- 2026-02-03 Googlebot file size limits moved and clarified;
  2026-03-02 Google uses both schema.org markup and `og:image` for
  preferred thumbnails (see [[open-graph-protocol]]); 2026-03-04
  outdated JavaScript-accessibility section removed ("using JavaScript
  to load content is not 'making it harder for Google Search'");
  2026-03-24 robots meta tags outside `<head>` documented; 2026-04-20
  "read more" deep links; 2026-07-01 AMP pages now open on the
  publisher's own host, no AMP cache or signed exchange needed;
  2026-07-10 canonicalization re-evaluation time; 2026-10-23 hyphens
  vs. underscores in URLs (see [[url-structure-best-practices]]);
  2026-11-27 404 handling guidance (don't block 404s in robots.txt or
  redirect them to the home page) and sitemap rules from 2005 posts
  (nested sitemap index files aren't supported; HTML sitemaps can't be
  submitted).

## What this updated in the wiki

- Corrected the publish date of [[google-ai-optimization-guide]] in
  `timeline.md` (2026-05-15, not 2026-06-29) and logged the correction.
- [[structured-data-and-ai-search]]: FAQ rich results fully retired
  2026-05-07, not just restricted.
- Timeline entries for the dated 2026 AI and rich-result events.
- Not followed up: the gen-AI controls and attribution/factuality pages
  (2026-11-24), the Referer-header traffic page (2026-11-12) and
  favorites. Each is a candidate source.
