---
type: source
tags: [seo, aeo]
date_published: 2026-12-14
date_ingested: 2026-12-22
origin: raw/reports/sistrix-ai-search-2026.md
---

# AI Search in 2026: More Answers, Less Traffic (SISTRIX)

**Citation:** Weissbach, Julia. "AI Search in 2026: More answers, less
traffic." SISTRIX Blog, 2026-12-14.
https://www.sistrix.com/blog/ai-search-2026/

## Data / method

Several SISTRIX datasets in one report:

- **AIO prevalence:** SISTRIX mobile SERP data, share of keywords with an
  AI Overview; Germany Nov 2025–Nov 2026, search-type split Dec 2025 vs.
  Nov 2026, country snapshot 2026-12-16 (UK) / 12-14.
- **Click effect:** anonymized Search Console data from 4,550 sites joined
  to SISTRIX rankings. Same page, same keyword, same position (1–3,
  mobile), autumn 2024 (no AIOs in Germany) vs. autumn 2026. 95% CI for
  the effect −41% to −51%.
- **Citation effect:** the same keyword cited one week and not the next,
  over eight weeks (2026-08-24 to 10-18), ~3,900 sites, 7M+ clicks.
- **Chatbot traffic:** SISTRIX data for German sites, median site,
  2026-10-16 to 11-12; trend May 2025–Oct 2026.
- **Brand mentions:** 280 random brands, ~71,000 AIO, AI Mode and ChatGPT
  answers in Germany, ~15,500 mentions, brand not in the question; funnel
  phase labeled by an LLM (86% agreement with manual checks).
- **Citation worthiness:** SISTRIX's own Citation Worthiness Study 2026,
  96,418 DACH URLs (not separately published here).

## Rigor

**4/5.** Large, mostly first-party data, and the click and citation
analyses use within-page and within-keyword designs that control a lot of
confounding. Mostly Germany/DACH; some sub-studies are summarized rather
than fully described; SISTRIX sells SEO and AI visibility tools, and the
"brand channel, not traffic channel" framing supports them.

## Key takeaways

- **AIO prevalence jumped in late 2026:** UK 89.7% of mobile keywords
  (Dec 16, from 18% in March 2025 and ~60% three months earlier), US
  92.86%, FR 92.39%, NL 72.23%, ES 76.00%, IT 74.32%. Germany, Netherlands
  and Spain at 63–69%. France went from no AIOs (end of July 2026) to 84%
  in three and a half months.
- **Germany by search type, Dec 2025 → Nov 2026:** informational 40% →
  86%, local 0% → 84%, brand 6% → 83%, shopping 0% → 8% (shopping is ~90%
  in UK/FR/US).
- **An AIO costs the same page in the same position 46% of its clicks**
  (52.6 vs. 97.5 clicks per 100, keywords without AIOs lost 2.5%), at
  position 1 as at 4–10 and on desktop. UK shops at position 1 haven't
  lost measurable clicks so far, and brand searches don't lose clicks.
- **Being cited in the AIO brings back ~1% more clicks** (4% at most).
  Position 1 gets ~6x the clicks of an AIO link.
- **AI Mode:** 1B monthly users (Google, May 2026); queries 3x longer;
  doesn't send much traffic (Reddit's CEO said the same; reddit.com US
  visibility −27% since May 2026). As a brand source it relies on the
  brand's own site (22–31% of mentions) and Reddit; 28–32% of mentions
  have no source.
- **ChatGPT is 96% of chatbot visits to German sites** (80% in May 2025)
  but sends **2.2 visits per 100 Google visits** (median), 2.6x a year
  earlier. Perplexity's visits −64% since May 2025, now behind Gemini.
  ChatGPT search-intent messages ≈ 6–13% of Google queries (SISTRIX
  projection).
- **Brand mentions are mostly informational:** 39% (AIO), 44% (AI Mode),
  54% (ChatGPT) in the information phase; 5–13% in the purchase phase.
- **Third parties carry brand mentions:** the brand's own site is the
  largest single source but appears in only 5–31% of mentions; third
  parties appear 2–3x as often. For 54% of sourced mentions (66% on
  purchase questions) the brand's site isn't cited. ChatGPT gives no
  source for about two thirds of mentions (54–89% by phase); AIO leans on
  retailers and YouTube (30–48% unsourced).
- **Citation worthiness (DACH, correlational):** well-optimized pages cited
  2.1x as often; table of contents 1.7x; Article schema and 5+ H2s 1.6x
  each; FAQ schema and tables with a header row 1.5x each. **`llms.txt`
  showed no measurable effect.**

## Conflicts and agreement

- **Conflict** with [[seerinteractive-aio-ctr-impact-2026-update]] on the
  citation premium (+120% vs. ~1%); logged on [[aio-ctr-impact]].
- Updates the AIO-prevalence and local-query conflicts on
  [[aio-ctr-impact]]: the 13–16% consensus was right for 2025, but by
  December 2026 SISTRIX measures 90%+ in the US and UK.
- Agrees with [[usermaven-organic-search-traffic-benchmark-2026]] and
  [[ai-traffic-scale-vs-hype]] that AI referrals don't replace lost search
  clicks.
- The schema correlations sit on the observational side of the JSON-LD
  conflict on [[structured-data-and-ai-search]], with the same confound
  (well-built sites); the `llms.txt` null agrees with [[llms-txt]].

## Pages updated

- [[aio-ctr-impact]]
- [[ai-traffic-scale-vs-hype]]
- [[ai-citation-landscape]]
- [[structured-data-and-ai-search]]
- [[llms-txt]]
