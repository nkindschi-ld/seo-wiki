---
type: source
tags: [seo, aeo]
date_published: 2026-12-03
date_ingested: 2026-12-14
origin: raw/studies/siege-google-ai-ctr-143-sites-2026.md
---

# Google AI CTR Benchmarks [143-Site Study] (Siege Media)

**Citation:** Marianna Mankle. "Google AI CTR Benchmarks [143-Site Study]."
Siege Media Research, 2026-12-03 (modified 2026-12-11).
https://www.siegemedia.com/research/google-ai-ctr

## Data / method

- 143 properties from Siege's client and partner portfolio. Each had at
  least 20,000 AI impressions since 2026-05-18.
- Source: the Search Console Generative AI report (AI clicks and CTR added
  2026-12-01) and the standard Performance report, pulled 2026-12-01.
  Non-AI CTR is total minus AI.
- Periods: 2026-06-01 to 08-31 against 2026-09-01 to 11-29. Year-over-year
  web figures compare August to November 2025 with 2026. Volumes are
  per-day rates.
- Per-site medians throughout. Ratios are the median of each site's own
  ratio.
- Page types come from URL paths (top 1,000 pages per site). Industries were
  assigned by Siege, and groups under 9 sites are excluded.
- Conversions: GA4, 2026-09-01 to 11-30, for 50 sites with enough AI
  sessions (chatgpt.com, perplexity.ai, gemini.google.com,
  copilot.microsoft.com, claude.ai).

## Rigor

**4/5.** Multi-site first-party data with a stated method and a published
anomaly addendum. **Conflict of interest:** Siege sells SEO and GEO content
services, the page ends with a GEO services pitch, and the "blog content
still earns AI clicks" finding favors that offer. The sample is its own
client portfolio.

## Key takeaways

- AI clicks held while web clicks fell. From summer to fall the median
  site's AI clicks rose 1% and regular Google clicks fell 14%. AI features
  sent 15.9 million clicks to the 143 sites from September through
  November.
- AI features gave 13.6% of the median site's Google search clicks and
  17.9% of its impressions. 32 of 143 sites get at least 20% of Google
  clicks from AI, and 11 get at least 30%.
- Median Google clicks fell 28% year over year, and only 21% of sites grew.
  31% of sites gained AI clicks while losing web clicks.
- Median AI CTR was 1.07% against 1.46% for non-AI results. The median
  per-site ratio was 0.83x, and AI CTR was higher at 43% of sites.
- Industry matters. AI CTR beat regular CTR in finance, home services, real
  estate/travel and e-commerce. It was lower in education, B2B SaaS and
  health. B2B SaaS (49 sites) had the weakest ratio, 0.51x, at 0.97% AI CTR
  against 1.78% regular. AI clicks grew 18% for SaaS and 15% for e-commerce.
- On the same pages, AI CTR beat regular CTR on 9 of 10 page types. The
  exception is homepages, where branded searches click straight through.
  SaaS homepages ran at 0.06x.
- Blog and comparison pages drew 61% of AI impressions but had the lowest
  AI CTR (0.86% and 0.54%). B2B SaaS blog/guide pages had 0.63% AI CTR
  (1.24x regular) and comparison pages 0.30% (1.00x).
- AI-referred visitors converted at a median 1.96x the rate of Google
  organic: 6.85 against 4.37 key events per 100 sessions. 43 of 50 sites
  saw a higher rate. AI tools sent under 3 sessions per 100 from Google
  organic.

## Limitations

- Stated by Siege: industry samples are small and the conversion findings
  are directional. AI volume is small, and AI visitors arrive with high
  intent, so part of the conversion lift reflects who they are.
- GA4 counts clicks from AI Overviews and AI Mode as Google organic, so the
  conversion comparison covers only external AI tools, not Google's AI
  features. A site's AI CTR does not predict its conversion lift.
- Google confirmed a logging error that undercounted Generative AI report
  impressions on 2026-11-09 to 11-11. Siege's spot check found median-site
  impressions about 5% low on those days. Fall AI CTR may be slightly
  overstated. Siege added this addendum after publication (page modified
  2026-12-11).
- Sample is Siege's own client and partner sites. Siege has no AI baseline
  before May 2026, so AI clicks have no year-over-year view.
- The digest's 0.33x all-industry homepage ratio does not appear in the page
  text and is left out. Only the SaaS homepage 0.06x is confirmed.

## Conflicts and agreement

- Extends [[aio-ctr-impact]] with the first multi-site read of Search
  Console's AI click data. It does not contradict the cited-versus-uncited
  "citation premium" there, which is a different comparison. It adds an AI
  versus regular CTR baseline.
- The 2026-12-14 digest flags a StudioHawk study (30 sites) where blog pages
  had the lowest AI CTR (0.98%), against Siege's finding that blog pages
  beat regular CTR on the same pages (1.4x). The metrics differ (page-type
  medians versus AI-to-regular ratio), and Siege also reports blog AI CTR as
  among the lowest in absolute terms.
- Bears on [[ai-visibility-measurement-methodology]]: report AI clicks as a
  separate line, and expect the Nov 9 to 11 logging error in the data. See
  also [[google-generative-ai-performance-report]].

## Pages updated

- [[aio-ctr-impact]]
- [[ai-visibility-measurement-methodology]]
