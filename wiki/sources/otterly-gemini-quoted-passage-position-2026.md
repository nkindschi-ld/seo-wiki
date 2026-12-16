---
type: source
tags: [aeo]
date_published: 2026-12-11
date_ingested: 2026-12-16
origin: raw/studies/otterly-gemini-quoted-passage-position-2026.md
---

# Which Part of Your Page Does Gemini Actually Quote? (OtterlyAI)

**Citation:** Nakamoto, Thaylise. "Which part of your page does Gemini
actually quote?" OtterlyAI Blog, 2026-12-11.
https://otterly.ai/blog/which-part-of-your-page-does-gemini-actually-quote/
(Full text from a browser-saved copy; curl couldn't reach otterly.ai.)

## Data / method

- 99 US finance and insurance prompts run daily, Sep 1–30, 2026; 82 asked
  for recommendations. 2,708 Gemini answers with 28,222 inline source links
  to 1,951 pages; 95% of links carried a quoted passage.
- Gemini's links include a text fragment (`#:~:text=`) naming the first and
  last words of the quoted passage. Otterly crawled each page, stripped
  menus and footers, and searched the main content for those words. 70% of
  pages were readable; about 8 in 10 passages were found on them (17,077
  passages, each with a start position).
- Format comparison: 1,367 Gemini-cited pages vs. 8,147 pages cited only
  by other engines for the same questions.
- Definitions fixed before the final analysis; every number recalculated
  independently from raw files (58.0% vs. the published 58.4%).

## Rigor

**3/5.** Better than earlier Otterly studies: a passage-level method
nobody else can run on other engines, pre-set definitions, an independent
recalculation, a sensitivity check, and a dropped claim when it didn't
hold up. Still one industry, one country, one month, one engine,
observational only, and 30% of pages (big publishers, forums) unreadable.
Otterly sells AI visibility tracking.

## Key takeaways

- **58% of quoted passages start in the first third of the page**; 10%
  start in the last third. The authors read this as Gemini quoting
  whatever answers the question, which good pages put early, not a rule
  favoring the top.
- **Same sections, different sentences.** Pages cited on 5+ days had a
  typical 10 different passages quoted over the month, but only ~21% of
  the page's content was ever quoted. The most-quoted passage was ~a
  quarter of that page's citations.
- Example: a Money.com home-insurance ranking was cited 28 of 30 days.
  Nearly every passage came from its key takeaways, short list of picks
  and four company sections (the first ~40% of the page). The guide,
  exclusions, how-to-choose, methodology, news and FAQ sections were never
  quoted; the end summary table was quoted three times.
- **10 links, 3 pages.** A typical answer shows ~10 inline links to ~3
  distinct pages (each quoted passage gets its own link). Half of answers
  cite ≤3 pages; 90%+ cite ≤5. Gemini's raw link counts run ~3x other
  engines' for the same number of sources.
- **Churn:** 4 in 10 pages cited for a question appeared on only one day.
- **Format isn't the lever.** Lists were ~a quarter of cited-page content
  and got a similar share of quotes; tables got slightly less than their
  share. An early "Gemini favors lists and tables" result came from a few
  very long passages and disappeared when each passage was weighted
  equally. Gemini-cited vs. other-engine pages: ~11 headings per 1,000
  words each, 17% vs. 16% of words in lists, 1,930 vs. 1,399 words (~15%
  longer for the same page type).
- **Page type differed:** 39% of Gemini-cited pages had a "best of"/"top"
  URL vs. 23% of other-engine-only pages (per engine: Copilot 51%, ChatGPT
  19%). Company sites 54% vs. 34%; government sites 4% vs. 12%.
- **Recommendations:** check the first third of key pages for the answer;
  pick the 2–5 most valuable sections, give each a descriptive heading and
  make it read on its own; check quoted passages stay accurate without
  context; keep lists/tables only where they help readers; measure distinct
  pages cited and days cited over weeks, not link counts. The authors say
  outright they can't promise moving a paragraph up will get it quoted.

## Conflicts and agreement

- **Agrees** with the position concentration behind
  [[geo-content-optimization-tactics]]' 44%-from-the-first-30% figure, on a
  different engine and with passage-level evidence.
- **Supports** [[chunkability]]'s self-contained-section rule and its
  "don't fragment" reconciliation: Gemini quotes sections, and format
  changes didn't matter.
- Bears on the answer-first conflict logged on [[chunkability]]: the
  authors themselves frame position as where answers sit, not a lever,
  which fits [[ahrefs-how-to-get-cited-by-chatgpt-2026]]'s BLUF result.
- Adds to [[ai-answer-volatility]] (40% one-day pages) and
  [[listicles-in-ai-search]] ("best of" URLs over-represented on Gemini and
  Copilot).

## Pages updated

- [[chunkability]]
- [[geo-content-optimization-tactics]]
- [[ai-answer-volatility]]
- [[listicles-in-ai-search]]
- [[ai-visibility-measurement-methodology]]
