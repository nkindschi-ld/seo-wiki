---
type: source
tags: [seo, aeo]
date_published: 2026-12-09
date_ingested: 2026-12-16
origin: raw/studies/usermaven-organic-search-traffic-benchmark-2026.md
---

# Organic Search Traffic Benchmark 2024–2026 (Usermaven)

**Citation:** Essa, Imrana. "Organic search traffic fell 28% in two years,
with little gain from AI." Usermaven Research, published 2026-12-09
(modified 2026-12-16).
https://usermaven.com/research/organic-search-traffic-benchmark

## Data / method

- Anonymized daily session counts by channel from Usermaven's first-party
  analytics customers (export prepared Dec 2026). No domains, URLs,
  queries or visitor IDs.
- Same six autumn weeks each year: Oct 7–Nov 17 2024, Oct 6–Nov 16 2025,
  Oct 5–Nov 15 2026, matched by weekday. Websites needed ≥600 sessions in
  each autumn and traffic in every week. 554 websites qualified in all
  three years (514 with ≥100 organic sessions); one-year comparisons use
  648 and 883 websites.
- Each website compared only with itself; results are medians across
  websites with 95% bootstrap intervals (2,000 resamples). Sensitivity
  checks: nine weeks (−29%), visitors not sessions (−27%), search + AI
  combined (−26%), summed totals (−30%), minimum set on the later year
  (−25%).
- Organic search counts all engines together, and clicks from inside
  Google's AI Overviews/AI Mode arrive as organic search. AI = sessions
  Usermaven's AI channel recognizes from a passed source.
- Sample: mostly small and mid-sized sites (median 690 sessions/week in
  2024). 43% US, 24% Europe ex-UK, 21% APAC, 7% UK. Business type
  self-reported; 49% didn't state one.

## Rigor

**4/5.** Same-site longitudinal design, disclosed method, uncertainty
ranges, sensitivity checks and an unusually candid limitations section
(it separates what the data shows from what outside research suggests).
Weaknesses: Usermaven's customer base isn't a random sample, very large
sites are rare, and subgroups are small (B2B SaaS n=30). Usermaven sells
analytics, but the headline finding doesn't flatter a product.

## Key takeaways

- **The median website lost 28% of organic search visits** from autumn
  2024 to autumn 2026 (likely range 23%–34%): −11% the first year (648
  sites), −19% the second (883 sites). Search was below the prior year in
  all 29 weeks that could be compared.
- **The spread is wide.** 71% of sites lost search visits, 53% lost a
  quarter or more, 34% lost half or more; 29% held level or grew, 19% grew
  25%+. A good first year didn't protect a site in the second (71% of
  first-year gainers lost in year two).
- **Benchmark table (organic change):** worst tenth lost >83% over two
  years, worst quarter >62%, median −28%, best quarter +7%, best tenth
  +64%. One-year (2025→2026): worst quarter lost >47%, median −19%, best
  quarter +7%.
- **Search-dependent sites lost most:** sites with >50% of 2024 traffic
  from search lost 45%; 25–50% lost 20%; <25% lost 18%. B2B SaaS −41%
  (n=30, range 15%–73%, weak). APAC −43%, US −20%.
- **AI visits grew ninefold, then leveled off:** 7,337 → 66,352 → 61,784
  across the 554 sites (median site 1 → 14 → 16 visits in six weeks).
  Excluding a nine-day Oct 2026 ChatGPT tag outage, AI rose 1.8% in 2026
  instead of falling 6.9%. 2024 counts may be low because detection rules
  improved.
- **About 2 AI visits gained per 100 search visits lost** (median of 363
  losing sites, range 1.1–2.5; 1.2 per 100 on summed totals). Only 3% of
  losing sites recovered all of it from AI. Sites that lost half or more
  got back 0.3 per 100.
- **AI is still small:** median 2.0 AI visits per 100 search visits in
  2026 (1.1 in 2025, ~0.1 in 2024). 91% of sites got at least one AI visit,
  but only 19% got 1%+ of sessions from AI. B2B SaaS 2.3 per 100,
  ecommerce 2.8. The rising "AI share of organic" ratio is mostly organic
  shrinking.
- **Total traffic rose 9% and direct grew 45%.** Direct's median share went
  from 38% to 59%; search's from 34% to 19%. All identified channels
  combined fell 22%. Organic social −41%, referral −15%, paid search −14%.
- **Direct didn't grow most where search fell most** (+78% at sites that
  gained search, +34% at sites that lost it, +17% at sites that lost half).
  That doesn't fit a simple "search relabeled as direct" story, though the
  study can't measure relabeling.

## Limitations

- Shows change, not cause: no data on searches, rankings, SERPs or AI
  answers. Table 8 lists nine possible explanations (zero-click, AI
  Overviews/AI Mode, research moving elsewhere, AI-influenced visits
  landing as direct, lower demand, six core updates Mar 2025–Nov 2026,
  more competition, SERP layout, site changes) and labels each as
  supported by outside research or hypothesis. The Nov 10, 2026 core update
  fell inside the last week of the 2026 window.
- Survivorship: sites that shut down or dropped below the minimum are
  missing, so the true decline may be larger.
- Can't separate Google from other engines, branded from unbranded, or
  page types.

## Conflicts and agreement

- Agrees with [[ai-traffic-scale-vs-hype]] (AI is small as a direct
  channel) and extends it with a same-site loss-vs-gain ratio and evidence
  that AI referral growth stalled in 2026.
- Not a contradiction of [[aio-ctr-impact]]'s early-2026 cited-brand CTR
  rebound (Dec 2025 → Feb 2026). Different metric: CTR on AIO queries vs.
  total organic sessions. But Usermaven's sessions ran 9%–21% below the
  prior year in every week of that same window, so the CTR rebound didn't
  show up as a traffic recovery here.
- Matches [[siege-google-ai-ctr-143-sites-2026]] (median Google clicks −28%
  year over year), from a different sample and metric.
- Reads alongside [[sparktoro-dark-traffic-study-2026]]: some of the
  direct growth is known platforms (Claude, Slack, TikTok) that GA4-style
  analytics can't see.

## Pages updated

- [[seo-reporting]]
- [[ai-traffic-scale-vs-hype]]
- [[aio-ctr-impact]]
