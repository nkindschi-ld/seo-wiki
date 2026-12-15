---
type: source
tags: [aeo]
date_published: 2026-12-01
date_ingested: 2026-12-14
origin: raw/studies/dejan-gemini-blind-ranked-page-edits-2026.md
---

# Four edit types won 31 of 32 rounds across 441 blind-ranked page edits (DEJAN)

**Citation:** Dan Petrovic. "Four edit types won 31 of 32 rounds across 441 blind-ranked page edits." DEJAN AI Blog, 2026-12-01. https://dejan.ai/blog/what-gemini-rewards-and-rejects-in-441-blind-ranked-page-edits/

**Data / method:**
- 11 independent optimization tournaments in DEJAN's Solo mode, all starting from the same 349-word Amazon Cyber Monday page, each with a different target query (for example blenders, robot vacuums, shoe racks).
- Each round: 10 to 16 patch edits, each drafted with web search enabled, were shuffled with the unmodified champion and blind-ranked five times by gemini-4-hydrogen. A challenger replaced the champion only if it placed first more often.
- Totals: 32 completed rounds, 441 scored edits, 160 ranking passes, 1,337 model calls. All runs were halted in round 4 (round 3 for one query) after an accidental batch launch. Run dates aren't stated.
- Edit categories (13) were assigned by deterministic keyword rules.

**Rigor:** 2/5. Controlled and transparent about setup, but one thin retail page, one LLM judge, keyword-rule categories, and no real citation outcomes.
**Conflict of interest:** DEJAN sells the optimization app used in the experiment.

## Key takeaways

- **Four evaluative edit types won 31 of 32 rounds** and 146 of 160 first-place votes (91.3%): pros/cons/who-it's-for (win rate 35.3%, mean rank 3.62), how-to-choose guides (21.4%, 4.84), named top-picks lists (17.8%, 5.85) and category grids (17.6%, 4.96).
- **The unmodified page got 0 of 160 first-place votes** (mean rank 14.54).
- **FAQ sections won 0 of 17 rounds** with 0 first-place votes and mean rank 8.40. They also added the most text (+536.4 words on average), so the loss was not about length.
- **Comparison tables won no rounds but ranked well**: mean rank 4.52, 2 first-place votes.
- **Zero wins for schema and metadata, internal links, H1 or title reframes, deal and promo framing, and trust or shipping policy text.** These averaged rank 8.40 to 11.41.
- **Size helped up to a point.** Edits adding 100 words or fewer won 1 of 124 attempts (0.8%). Edits adding more than 100 words won 31 of 317 (9.8%).
- **The winning sequence repeated across queries.** Round 1 added product structure (top picks or a category grid), round 2 added selection criteria, round 3 added per-product pros, cons and fit. Final pages grew from 349 to between 468 and 912 words.

## Limitations

- A single starting page (thin retail promo), commercial retail queries, and one judge model. The result measures a Gemini judge's preference, not citations in live answers.
- All runs stopped early (round 3 or 4), and dates aren't stated.
- The FAQ edits averaged +536 words, so they were long additions, not the short FAQ blocks usually advised. The result doesn't test short FAQs.
- Category assignment by keyword rules may misclassify some edits.

## Conflicts and agreement

- Conflicts weakly with the FAQ advice in [[writer-checklist-blog-posts]] and [[geo-content-optimization-tactics]] (add an FAQ section for AI visibility). 0 of 17 FAQ wins, but the evidence is an LLM judge on one page type with long FAQs, so it is logged as Conflicting Evidence and not treated as a reversal.
- Agrees in direction with the evaluative-content emphasis in [[geo-content-optimization-tactics]] (pros, cons, buying criteria, named picks).
- Related DEJAN work: [[dejan-content-optimization-engine-2026]].

## Pages updated

- [[geo-content-optimization-tactics]]
- [[writer-checklist-blog-posts]]
