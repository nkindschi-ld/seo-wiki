---
type: concept
tags: [seo]
updated: 2026-12-14
---

# Traditional SEO Ranking Factors

Empirical correlation data for **classic organic SERP ranking**
(pre-AI-answer, links-and-positions search) — distinct from
[[ai-citation-landscape]] and [[ai-visibility-correlation-factors]],
which cover AI-answer citation/mention visibility specifically. Based on
[[semrush-ranking-factors-study-2024]]: 16,298 keywords, 300,000 organic
positions, US mobile SERPs, Spearman correlation — explicitly excluding
SGE/AI features.

## Strongest correlates with ranking

- **Text relevance** (topical coverage of the query and related
  subtopics): the single strongest correlate, ~90.6% average for top-10.
  For the *scoring mechanics* beneath this finding — how term frequency,
  rarity (IDF), saturation, and length normalization actually turn words
  into a relevance score — see [[lexical-ranking-tf-idf-bm25]].
- **Domain/Page Authority Score** (backlink-derived): correlates at 0.21
  / 0.19 — meaningful but far from dominant, with an acknowledged
  chicken-or-egg confound (ranking higher can itself generate more
  backlinks).
- **Reviews/star ratings**: correlate meaningfully with rankings,
  explicitly tied by the study to E-E-A-T Trust (see
  [[e-e-a-t-and-page-quality]]).
- **User signals** (direct traffic share ~31%, branded search traffic
  share ~24%): support a brand-building takeaway, similar in spirit to
  [[ai-visibility-correlation-factors]]'s branded-search-volume finding
  for AI visibility.

## What barely correlates

- **Keyword-in-title/meta-description**: minimal correlation — semantic
  (embedding-based) similarity to the topic correlates better than
  literal keyword presence.
- **Content length/word count**: no correlation — content *quality*
  correlates, volume does not. Independently confirms
  [[ai-visibility-correlation-factors]]'s near-zero content-volume
  finding and aligns with [[e-e-a-t-and-page-quality]]'s Scaled Content
  Abuse framing, this time from a classic-SERP dataset rather than an
  AI-citation one.
- **Schema.org markup**: very little correlation — "don't go overboard
  with Schema... it can bring on a penalty if you're seen as using it to
  manipulate rankings."
- **Core Web Vitals / HTTPS / technical UX factors**: weak correlation,
  framed as a likely tie-breaker rather than a primary ranking lever.
- **Author/Person schema markup specifically**: weak correlation on its
  own, though the study notes author experience/expertise is still
  explicitly named as a rating factor in the Search Quality Evaluator
  Guidelines regardless of whether it's marked up with schema.

## Classic SERP correlates vs. AI-citation correlates: a comparison

| Factor | Classic SERP ranking | AI-mention visibility ([[ai-visibility-correlation-factors]]) |
|---|---|---|
| Topical/content relevance | Strongest correlate (~0.91) | Not directly measured by that source |
| Backlinks/Domain authority | Moderate (0.19–0.21) | Weakest correlates measured (0.19–0.33) |
| Branded search/traffic | Meaningful (direct/branded traffic share) | Meaningful (0.35–0.47 branded search volume) |
| Content volume | No correlation | Near-zero correlation |
| Video presence (e.g. YouTube) | Excluded from dataset entirely | Strongest correlate (~0.737) |

The video-presence row is the most striking contrast: classic SERP
methodology in this study *excluded* YouTube positions entirely to avoid
skew, while YouTube mentions are the single strongest predictor of
AI-mention visibility. This suggests video/YouTube presence may be a
distinctly AI-era signal rather than a carryover from classic SEO.

## Other findings

- URLs ranking #1 for a given term tend to also rank for ~4x as many
  other terms as position-20 pages do — breadth of topical coverage
  compounds rather than being purely query-specific.
- Moving from position 2 to position 1 is associated with roughly +50%
  more organic traffic.

## What first-party Search Console data adds (2026-12-14)

[[ipullrank-gsc-ranking-data-2026]] used daily GSC data from 166 brands
(272 properties, March 2025 to mid-July 2026), with competitor rankings
from Semrush. Each claim was tested both across sites and within a site
over time, against random-date controls. It is observational, but it
uses real clicks rather than third-party rank estimates.

- **Position gains pay off only near the top.** Moving from position 4
  to 3 adds about 18 clicks per 1,000 impressions; 8 to 7 adds about 1.
- **Top-of-page CTR is falling.** Position-1 unbranded CTR fell from
  about 7% to about 5% in 2026, while positions 4 and below barely
  changed. See [[aio-ctr-impact]].
- **CTR above what a position predicts tends to precede a rank gain**
  within about a week, more so for unbranded queries. That pattern
  would fit Google using click behavior. It is a timing correlation,
  not proof of a mechanism.
- **Rankings are sticky.** A top-3 ranking held about 88% of the time
  after a month and 76% after a year; a top-10 ranking held 95% after a
  year.
- **No penalty for subdomains, deep URLs, or multiple URLs from one site
  ranking for the same query.**
- **Image search** was about 15% of impressions but under 4% of clicks.
- **Year-stamped queries** roll to the new year in January, so refresh
  year-stamped content in December.

## Conflicting Evidence

- **Claim**: Brand signals (branded search traffic, direct traffic)
  help classic rankings.
  - Supported by: [[semrush-ranking-factors-study-2024]] (2024). Direct
    traffic share (~31%) and branded search traffic share (~24%)
    correlate with ranking, read as a brand-building takeaway.
  - Contradicted by: [[ipullrank-gsc-ranking-data-2026]] (2026-11-12).
    Once authority is controlled for, brand demand does not move
    *unbranded* rankings.
- **Current best guess**: lean toward iPullRank for unbranded rankings.
  It controls for authority and uses first-party clicks, while the
  Semrush figure is an uncontrolled correlation in which strong brands
  also tend to have strong link profiles. Brand demand still drives
  branded queries and AI-mention visibility (see
  [[ai-visibility-correlation-factors]]). So build brand for those
  reasons, not to lift unbranded rankings. The iPullRank raw capture is a
  summary, so its exact controls are unverified. Flagged unresolved.

## Caveats

Correlation, not causation, per the study itself: "It would be a
mistake to interpret these findings as 'do this and you'll rank.'"
US-mobile-only data; excludes navigational and branded queries;
excludes SGE/AI features entirely (collected before AI Overviews were
widely live).

## See also

- [[classic-seo-ranking-factors]] — the actionable playbook version of
  this data.
- [[ai-visibility-correlation-factors]] — the AI-citation-era equivalent
  study, useful for the classic-vs-AI comparison above.
- [[e-e-a-t-and-page-quality]] — the qualitative framework this study's
  reviews/trust findings independently confirm.
- [[bardas-white-hat-seo-llm-2025]] — a research-stage technique
  targeting the same kind of classic ad hoc retrieval ranking functions
  (LambdaMART, embedding cosine similarity) this page covers, using an
  LLM as the document-editing tool rather than manual optimization.
- [[lexical-ranking-tf-idf-bm25]] — the TF-IDF/BM25 scoring mechanics
  underlying the text-relevance correlate.
- [[ipullrank-gsc-ranking-data-2026]] — 166-brand Search Console study
  (CTR by position, rank persistence, brand demand).
