---
type: concept
tags: [aeo]
updated: 2026-12-16
---

# AI Answer Volatility

How much AI answers for the same prompt change from run to run and day
to day, and what that means for measuring AI visibility. Primary
source: [[detailed-ai-volatility-2026]] (28 days, 1,300+ commercial
prompts, ChatGPT and Google AI Overviews, 70k+ responses).

## Current best understanding

- **The answer is volatile; the leaders are not.** Identical brand
  lists across two random days are near-zero (0.3% ChatGPT, 1.1% AIO),
  yet the most-named brand per prompt shows up on 82–89% of days.
- **Core vs. tail.** Think of each prompt's answer as a small stable
  core (brands present ≥80% of days, churning ~11–13% day to day) plus
  a large rotating tail (65–78% churn). Many prompts have no core at
  all — about half in ChatGPT.
- **Presence > position.** Being named or cited is far more stable than
  being named or cited *first*. The leading domain appears on most days
  but leads the citation list on under half of them (43% ChatGPT, 28%
  AIO).
- **Leadership is contestable.** The gap between #1 and #2 is usually
  ~2 days in 28, and the leader flips between fortnights on about half
  of prompts — small changes could plausibly swap them.
- **Engines differ.** AI Overviews are more stable than ChatGPT on most
  brand measures and on URL re-citation (~50% vs ~25% next day), but
  less stable on exact cited-domain sets (0.3% vs 2.4%).
- **Content-type mix is stable even when URLs churn.** Articles ≈60% of
  citations on both engines; a specific URL being cited is a weak signal,
  the *type* of page cited is a strong one. Ties into
  [[listicles-in-ai-search]] and the source-type mix on
  [[ai-citation-landscape]].
- **Mixes still drift over weeks.** AIO video citations fell from ~14%
  to ~8% within the 28 days, so a source-mix snapshot can go stale fast.
- **Volatility starts upstream, in the queries.** In a controlled audit
  of four search APIs (five identical runs per condition, 2026-10-12),
  only about 13% of derived fan-out queries reappeared verbatim across
  runs, and 11% of query groups were still new in the fifth run. The
  decision to search at all flipped in 18 of 192 combinations
  ([[terra-cortiz-query-fanout-audit-2026]]). These are upper bounds on
  instability, because synonyms count as changes. Different queries
  retrieve different sources, which is one plausible driver of the
  answer churn above.
- **The served model can change under you.** The same audit requested
  Gemini 3.5 Flash and got 3.6 Flash. Log the served model version
  with every run.

- **Daily citation churn on ChatGPT is high but self-correcting.** 59% of
  ChatGPT citations were gone the next day; about half returned within
  three days and three quarters within 20 days
  ([[ahrefs-how-to-get-cited-by-chatgpt-2026]], Ahrefs citation stability
  study, not separately ingested).
- **Gemini changes the sentence, not the section.** Pages cited on 5+ days
  had a typical 10 different passages quoted over a month, mostly from the
  same few sections; 4 in 10 pages cited for a question appeared on only
  one day ([[otterly-gemini-quoted-passage-position-2026]], Sep 2026).
- **Cited YouTube videos are stickier.** On AI Overviews, 44.5% of B2B
  question–video pairs (61.0% weighted by citations) were still cited two
  weeks later; AI Mode 43.8% (56.7%)
  ([[airops-youtube-ai-search-b2b-2026]], lower bounds because of a
  late-October format change).

## Measurement implications

- Don't report single-run screenshots or exact-match rank as AI
  visibility.
- Track **presence rate** and **share of voice** over a rolling window
  (weeks, not a day), per engine. This complements the presence /
  portability / concentration split on [[ai-citation-landscape]].
- Classify brands per prompt as core / tail / absent; moving from tail
  to core is the meaningful win.
- Treat position-1 changes as noise unless they persist.
- On Gemini, count distinct pages and days cited, not inline links: one
  answer shows ~10 links to ~3 pages
  ([[otterly-gemini-quoted-passage-position-2026]]).
- A 14-day window predicted the next 14 days' leader reasonably well
  (79–85% presence), which suggests two weeks as a usable minimum
  baseline. This is an inference from one study, not a tested rule.

Applied in [[ai-visibility-content-gap-audit]] and [[seo-reporting]].
Related: [[generative-engine-optimization]],
[[ai-coding-agent-tool-selection]] (category-level stability of agent
picks).

See [[ai-visibility-measurement-methodology]] for the native GSC/Bing reports and traffic-based estimates this volatility data should be read against.

## Conflicting Evidence

- **Claim**: a weekly single-run tracking prompt is enough to watch
  citation *position* move on targeted queries.
  - Supported by: [[competitor-citation-displacement]] (step 7 and its
    checklist; DerivateX vendor framework, no data, page updated
    2026-08-03).
  - Contradicted by: [[detailed-ai-volatility-2026]] (2026-09-23) —
    position is noisier than presence: even the leading domain was
    cited first on only 43% (ChatGPT) / 28% (AIO) of days, and leaders
    flip between fortnights on about half of prompts.
  - **Current best guess**: follow Detailed — track **presence rate over
    at least ~14 days of daily runs**, and treat week-to-week position
    changes as noise unless they persist. The 14-day window is itself an
    inference from a 28-day study. Flagged **unresolved**. (Filed during
    the 2026-11-06 wiki merge.)
- **Size of citation churn** vs. the older 40-60%-per-month figure: see
  Conflicting Evidence on [[ai-citation-landscape]].

Not a conflict: the video share figure (~8–14% of AIO citations) is a
different metric and period from the single-video-platform 10.6% on
[[ai-citation-landscape]].
