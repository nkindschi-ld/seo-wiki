---
type: source
tags: [aeo]
date_published: 2026-12-21
date_ingested: 2026-12-22
origin: raw/studies/growth-memo-citation-churn-2026.md
---

# Citation Churn (Growth Memo, Kevin Indig)

**Citation:** Indig, Kevin. "Citation churn." Growth Memo, 2026-12-21.
https://www.growth-memo.com/p/citation-churn

## Data / method

- HubSpot AI Search Sensor export for ChatGPT, Gemini and Perplexity,
  2026-05-01 to 09-14: ~210M prompt runs, 1.7B cited URLs, 657M brand
  mentions. Same export as his earlier "DenominAItor" piece.
- Rolling 7-day vs. prior-7-day comparisons, normalized per prompt run.
  40 comparisons crossed a 30% citation-change threshold, grouped into 8
  episodes. Variability measured by coefficient of variation over 19
  full weeks.
- Page-type shares compare 2026-07-06 to 08-02 with 08-17 to 09-13, using
  HubSpot's own classification.
- Referrals are HubSpot's modeled visits across anonymized customer
  sites; the export doesn't link a citation to a visit.

## Rigor

**3/5.** Very large, but the prompt set wasn't fixed (volume grew),
HubSpot changed its citation parsing and possibly its page classification
mid-period without exact dates, and engine-level totals can't say which
URL replaced which. Indig sells a newsletter and a Citation Source
Mapper; HubSpot sells AI visibility tracking.

## Key takeaways

- **Citations swing; mentions don't.** In all 40 threshold-crossing
  comparisons, mentions moved less than citations. Citations per prompt
  had 1.9–2.3x the relative variability of mentions. None of the 8 weekly
  30%+ citation swings moved mentions more than 14%.
- **The big swings:** ChatGPT cited pages per answer +80% (Jun 16, mentions
  −5%); doubled overnight 8.2 → 16.9 (Aug 8, mentions +14%); −55% (Aug 25,
  ~9 → 4 links, mentions +4%). Gemini −47% (Jun 25). The Aug swing lines up
  with GPT-5.6 Luna becoming the Free/Go default (Aug 6) and a fan-out
  change Promptwatch logged Aug 8.
- **ChatGPT's `site:` fan-outs jumped from 0.37% to 16.8%** of fan-out
  queries on Aug 8 (Promptwatch), aimed at official brand, government and
  institutional sites (Qwairy).
- **Reddit/UGC spiked and fell back.** HubSpot's UGC category (Reddit and
  YouTube) went from ~2 brand-linked citations per 100 ChatGPT answers in
  May to 24 in late June and back to ~2 by late August. Promptwatch
  measured Reddit's share of ChatGPT Search citations falling 86% between
  Jul 18–Aug 7 and Aug 14–17 (Qwairy 95%, Otterly ≥73%).
- **Product pages gained on every engine** (share of classified
  brand-linked citations): ChatGPT 22% → 39% (now its top page type),
  Gemini 18% → 24%, Perplexity 15% → 22%. Blog posts and guides lost
  5–10 points. Listicles nearly doubled on Gemini (20% → 38%) and
  Perplexity (22% → 38%), with a possible mid-August classification
  change behind part of that.
- **AI referrals follow the work week.** Weekend referrals ran 56%
  (ChatGPT), 59% (Gemini) and 58% (Perplexity) below weekdays, while
  ChatGPT cited 14% more pages per answer on weekends. Perplexity's
  referrals fell 64% May → September.
- Recommendations: make **mentions per prompt** the monthly trend line,
  with citations as the diagnostic; keep a dated engine-update changelog
  on charts; check that product, pricing and docs pages carry prices,
  specs and comparisons in plain text; compare AI referrals weekday to
  same weekday; alert at a 30% weekly citation swing (ChatGPT crossed it
  about once every 4 weeks).

## Conflicts and agreement

- Agrees with [[detailed-ai-volatility-2026]] (answers churn, leading
  brands persist) and [[ranqo-ai-visibility-score-measurement-2026]]
  (the brand, not the day, drives most of a visibility score).
- Adds a data point to the Reddit-collapse conflict on
  [[ai-citation-landscape]]: the HubSpot series shows a spike and a return
  to baseline, which supports reading the August drop as reverting a
  temporary rise.
- Corroborates the `site:` escalation in
  [[lilyray-chatgpt-fanout-queries-2026]] (0.3% → 23%) with a dated,
  different-vendor figure.

## Pages updated

- [[ai-answer-volatility]]
- [[ai-citation-landscape]]
- [[ai-visibility-measurement-methodology]]
- [[seo-reporting]]
- [[listicles-in-ai-search]]
