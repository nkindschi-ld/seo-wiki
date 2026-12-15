---
type: source
tags: [seo]
date_published: 2026-11-12
date_ingested: 2026-12-14
origin: raw/studies/ipullrank-gsc-ranking-data-2026.md
---

# 13 Things Google Search Console Ranking Data Says (iPullRank)

**Citation:** Michael Tandoh. "13 Things Google Search Console Ranking Data
Says." iPullRank Blog, 2026-11-12. https://ipullrank.com/gsc-ranking-data

## Data / method

- Daily Google Search Console data from 166 brands and 272 properties,
  March 2025 to mid-July 2026. Competitor ranking data came from Semrush.
- Volume: the digest gives about 151B impressions and about 1.68B clicks in
  total. The summary capture gives about 9.5B impressions and 105M clicks a
  month. The two are roughly consistent.
- Per the digest, each claim was tested across sites and within a site over
  time. Event effects were compared with opposite-event and random-date
  controls.
- How client brands were selected is not stated.

## Rigor

**4/5.** Large first-party dataset with within-site and control tests. The
sample is the agency's own client base, so selection is unknown.
**Conflict of interest:** iPullRank sells SEO and AI search agency services.

**Capture note:** the raw file is a summary capture, not full text. The page
could not be fetched in full (curl returned a 403), and the capture is a
paraphrase. The method details above come from the 2026-11-23 research-scout
digest, and the findings from the summary. Only 8 of the 13 findings are
captured.

## Key takeaways

- Brand demand does not move unbranded rankings once authority is
  controlled for.
- Click-through rate (CTR) fell in 2026 for the top three positions.
  Position 1 dropped from about 7.1% to about 5.2%. Positions 4 and below
  barely changed.
- Moving from position 4 to 3 adds about 18 clicks per 1,000 impressions.
  Moving from 8 to 7 adds about 1.
- Higher-than-expected CTR tends to precede a ranking gain by about a week.
  The effect is stronger for unbranded queries.
- Subdomains, deep URLs and several URLs ranking for one query showed no
  penalty.
- Rankings are sticky. A top-three position held a month later 88% of the
  time and a year later 76% of the time. A top-ten position held a year
  later 95% of the time. The 88% and 1-month figure comes from the digest.
- Image search was about 15% of impressions and under 4% of clicks.
- Year-stamped queries shift to the new year in January, so refresh
  year-stamped content in December.

## Limitations

- Summary capture only: no chart data, no per-finding sample sizes.
- Observational data from the agency's own clients. The page's causal
  language (for example, CTR "precedes" rank gains) rests on timing and
  control tests, not an experiment.
- Selection of the 166 brands is not disclosed.
- Volume figures differ between the digest and the summary capture. The
  top-1 CTR figures (7.1% to 5.2%) are approximate.

## Conflicts and agreement

- Conflicts with [[traditional-seo-ranking-factors]], which cites Semrush's
  2024 correlation study ([[semrush-ranking-factors-study-2024]]) for branded
  search and user signals being meaningful. iPullRank finds brand demand does
  not move unbranded rankings once authority is controlled. Correlation
  versus controlled analysis may explain the gap. Logged as Conflicting
  Evidence there.
- Agrees with [[aio-ctr-impact]]: falling CTR at the top positions fits the
  wider organic-CTR decline. iPullRank does not separate out AI Overviews.
- Extends [[traditional-seo-ranking-factors]] with the observation that
  above-expected CTR precedes rank gains.

## Pages updated

- [[traditional-seo-ranking-factors]]
- [[aio-ctr-impact]]
