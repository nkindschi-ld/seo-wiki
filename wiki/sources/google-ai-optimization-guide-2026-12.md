---
type: source
tags: [seo, aeo]
date_published: 2026-12-01
date_ingested: 2026-12-01
origin: raw/articles/google-ai-optimization-guide-2026-12-01.md
---

# Google's AI Optimization Guide — 2026-12-01 revision

**Citation:** Google Search Central. "Optimizing your website for
generative AI features on Google Search." Last updated 2026-12-01 UTC.
https://developers.google.com/search/docs/fundamentals/ai-optimization-guide

This is a later version of the page summarized in
[[google-ai-optimization-guide]] (that snapshot was dated 2026-06-29 and
fetched 2026-07-07). Per [[google-search-central-docs-changelog-2026]],
the guide was **first published 2026-05-15**, got an llms.txt note on
2026-06-15, and got the Search Console section on 2026-12-01. The raw
file here is the full page text; the July raw file was a summary.
Official first-party guidance, but Google describing its own systems: it
says what Google wants site owners to do, not what independent tests
measure.

## Key takeaways

**Unchanged from the July snapshot:** SEO is still the foundation; AI
Overviews and AI Mode use RAG (grounding) and query fan-out over the
normal Search index; llms.txt, chunking, rewriting for AI, inauthentic
mentions and extra schema don't help in Google Search.

**New or sharper in this revision:**

1. **Measure visibility in Search Console (new section, 2026-12-01).**
   - The Generative AI performance report now has **clicks and CTR**,
     not just impressions.
   - The **Insights report** has **AI query groups**: what people
     searched for that led to the site appearing in AI Overviews or AI
     Mode. Google suggests using "trending up" groups to decide what to
     write next.
   - **Impression share**: "how often generative AI responses for a
     query group included a link to your site." If it's low for a topic
     core to the business, review freshness or create content.
   - **Platform properties** (YouTube, Instagram, TikTok, X) show how
     social and video content performs in AI features; **property
     groups** combine a brand's web and platform properties.
   - Method: study high-CTR pages for lessons, use Compare mode to
     separate steady pages from spike-and-fade ones, and check wider
     traffic patterns before reading a change as your own.
   Turned into a step list in [[search-console-ai-visibility-analysis]].
2. **A Search Console eligibility setting.** On top of the normal
   technical requirements (indexed, eligible for a snippet), "a site
   must be included in Search generative AI features in Search Console"
   to appear in them. The guide links the Help Center article but
   doesn't explain the setting; Google's separate gen-AI controls page
   (2026-11-24) isn't ingested yet.
3. **Commodity vs. non-commodity content is the central idea.**
   Commodity content is common knowledge anyone could write (example:
   "7 Tips for First-Time Homebuyers"); non-commodity content is a
   first-hand or expert take that goes past it. Google says this will
   likely matter more over time than anything else in the guide.
4. **AEO and GEO are named directly.** "From Google Search's
   perspective, optimizing for generative AI search is optimizing for
   the search experience, and thus still SEO." Readers weighing AEO/GEO
   services are pointed to Google's guidance on evaluating third-party
   SEO advice.
5. **Fan-out pages can be spam.** Creating separate content for every
   query variation, including fan-out queries, "primarily to manipulate
   rankings or generative AI responses" violates the scaled content
   abuse policy. See [[query-fanout]].
6. **llms.txt is neutral, not harmful.** Keeping one for other systems
   "will neither harm nor help" Google visibility, because Google Search
   ignores it (added 2026-06-15).
7. **Semantic HTML:** not required ("the web in general is not valid
   HTML"), but helpful for screen readers and browser agents.
8. **Commerce and agents:** Merchant Center feeds and Business Profiles
   for product and local answers; a mention of **Business Agent** (a
   conversational brand experience on Search); browser agents read
   screenshots, the DOM and the accessibility tree; protocols like UCP
   are emerging. See [[agentic-web-optimization]].
9. **No ideal page length.** Shorter or longer pages can both work
   depending on the audience.

## What this updated in the wiki

- New playbook [[search-console-ai-visibility-analysis]].
- [[ai-visibility-measurement-methodology]]: clicks/CTR confirmed; AI
  query groups and impression share added; Google impression share vs.
  Bing citation share distinguished.
- [[google-generative-ai-performance-report]]: resolved the open
  "click/CTR unconfirmed" question.
- [[controlling-ai-feature-inclusion]]: the Search Console inclusion
  setting and the new measurement options.
- [[query-fanout]]: Google's own scaled-content warning on fan-out pages.
- [[llms-txt]]: "neither harm nor help" wording.
- [[generative-engine-optimization]]: the AEO/GEO "still SEO" position
  and the measurement update.
- No conflicts with existing claims. The revision confirms and extends
  the July version.
