---
type: source
tags: [aeo]
date_published: 2026-12-13
date_ingested: 2026-12-22
origin: raw/studies/ranqo-ai-visibility-score-measurement-2026.md
---

# What Does an AI Visibility Score Measure? (Ranqo Labs, arXiv)

**Citation:** Kumar, Pratyush, and Nisha Kumari (Ranqo Labs). "What Does
an AI Visibility Score Measure? Separating the Brand from the Noise in
GEO." arXiv:2612.20318v1 [cs.IR], 2026-12-13. Preprint, not
peer-reviewed. https://arxiv.org/html/2612.20318v1

## Data / method

- Ranqo's own tracker on Claude: claude-sonnet-5-5 (and claude-sonnet-5 in
  one arm). Seven setups varying the tracker's instruction (none vs. its
  own, which points to community and review sites), web search (on/off)
  and model, plus two placebo reruns.
- 96 unbranded buyer questions in 12 categories (CRM, project management,
  email marketing, accounting, VPN, language learning, budgeting, running
  shoes, headphones, skincare, hotels, online brokers): 4 from Google's
  People Also Ask and 4 from Ranqo's generator per category. Each answer
  checked for a frozen 30-brand roster per category.
- 2,016 answers, 60,480 brand checks, 2026-11-30 to 12-02, seeded
  interleaved order. Analysis plan and scripts SHA-256-hashed before
  collection. Generalizability theory to split variance; minimum
  detectable change (MDC95) per brand level. Brand stature measured
  outside the answers (Wikipedia pageviews, branded search volume, Tranco
  rank).
- 350 answers labeled by four AI coders (Opus 5.5 and Fable 5.2) with 65
  rulings by the first author.

## Rigor

**4/5.** The strongest measurement-design study in the wiki on visibility
scores: pre-hashed plan, placebos, outside stature measure, every test
reported whichever way it came out. Limits: one engine (Claude), English,
three days, chosen categories. The authors co-founded Ranqo and test their
own tool; answer text and code aren't shared (data on request).

## Key takeaways

- **A score is mostly the brand.** 51.4% of the variance in whether an
  answer names a brand comes from the brand, 29.6% from how the brand fits
  the particular questions, 13% answer-to-answer noise, and only 1.4–3.0%
  from the day of the run.
- **Minimum detectable change at 20 questions** (instruction and search
  on): about 6.1 points for a rarely named brand (<20% band, mean ~2.5%),
  **18.1 points for a brand named in 20–40% of answers**, 19.2 at 40–60%.
  If the question list changed, 30.6 and 33.2. Two rivals in the 20–40%
  band must differ by ~23.5 points before one can be said to lead.
  Example: 35% → 27% on 20 questions is noise.
- **Ask more questions, not the same ones again.** The best number of asks
  per question is below one (0.63–0.67). 50 questions asked once: MDC 13.6
  (same list) / 20.8 (new list); 20 questions asked three times: 13.9 /
  28.4.
- **A stable score isn't an accurate one.** Rerunning the same list hides
  the list's own bias, so two tools with different lists can disagree by
  more than either's noise band.
- **Tracker settings are trend breaks.** Sonnet 5 → 5.5 reordered brands
  more than a rerun (Kendall τb 0.78 vs. 0.90, p = 0.007); search on vs.
  off reordered them about as much (0.77, descriptive). The instruction
  made Claude search for Reddit in 91.0% of answers, but its search never
  returned a Reddit page, so none was cited.
- **No evidence search helps little-known brands more** (p = 0.137; slope
  positive). Reading stature off the same answers manufactures that effect
  (their Proposition P3), a warning for other studies.
- **Name matching undercounts.** Plain alias matching found 44% of mentions
  for brands whose names are everyday words (production parser F1 0.998).
  Parser sentiment leaned neutral (ordinal α 0.40).
- **Reporting minimum for trackers:** question count, asks per question,
  fixed vs. changing list, MDC for the brand's level, parser accuracy and
  answers, the share-of-voice denominator, engine/model/date, search
  setting, and whether an instruction is sent.

## Conflicts and agreement

- Agrees with [[detailed-ai-volatility-2026]] and
  [[growth-memo-citation-churn-2026]]: the day adds little to whether a
  brand is named, while specific answers and citations churn.
- Gives numbers behind the "presence over a window" rule on
  [[ai-answer-volatility]]: a two-week window is a time rule, but the
  number of distinct questions sets precision.
- Its earlier study (Kumar 2026, not ingested) found 2.9% of 149,912
  citations pointed to a brand's own site, in line with the small owned
  share on [[ai-citation-landscape]].

## Pages updated

- [[ai-visibility-measurement-methodology]]
- [[ai-answer-volatility]]
- [[seo-reporting]]
