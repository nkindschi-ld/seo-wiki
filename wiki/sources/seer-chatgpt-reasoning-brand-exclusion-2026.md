---
type: source
tags: [aeo]
date_published: 2026-11-18
date_ingested: 2026-12-14
origin: raw/studies/seer-chatgpt-reasoning-brand-exclusion-2026.md
---

# Why Doesn't Your Brand Appear in ChatGPT Responses? Check Its Reasoning (Seer Interactive)

**Citation:** Nick Haigler. "Why Doesn't Your Brand Appear in ChatGPT Responses? Check Its Reasoning." Seer Interactive Insights, 2026-11-18 (modified 2026-12-09). https://www.seerinteractive.com/insights/chatgpt-reasoning

**Data / method:**
- 20 real prompts run on 2026-11-04 through the OpenAI API on GPT-6 Luna at medium reasoning.
- Every reasoning summary and search step was logged: 367 search queries (144 in the first round, 223 in later rounds).
- The author says the API is directional, not identical to the ChatGPT app. Runs per prompt aren't stated.
- Exclusion reasons were read and grouped by hand into five types.

**Rigor:** 2/5. Small prompt set, one model setting, qualitative coding of reasoning notes, and no significance tests.
**Conflict of interest:** Seer sells SEO and AI-visibility services and offers a free tool and consulting tied to the findings.

## Key takeaways

- **Brands appear after the first broad search, not before.** Fewer than 1 in 10 brands were named before the first search. 59% showed up right after the first round of broad searches.
- **The shortlist is trimmed.** ChatGPT usually names about 8 options in the shortlist and mentions about 6 in the final answer. Five is the list size named most often.
- **Search type flips after the shortlist.** Site-specific (`site:`) queries were 13% of first-round queries and 75% of later rounds. Broad "best/review/vs" queries fell from 49% to 9%.
- **Trimming is final.** 38% of final reasoning notes gave a reason to drop an option. Of 10 brands flagged as "might trim," 9 did not appear in the answer.
- **Five exclusion reasons, ranked by fix effort.** Missing site signals (low effort), weak trust and third-party backing (medium), weakness on what the user asked (high), poor fit to the exact prompt (high, often not fixable), and being too far down the shortlist (depends on the others).
- **Missing site info is the cheapest fix.** In one case ChatGPT skipped a vendor because its "official page has limited information." For a contractor prompt it named the licences it wanted to verify. The author's quick win is to state every must-have plainly on the site.
- **Self-promotion costs the recommendation.** ChatGPT kept some self-promotional brands in the answer but did not rank them. It also noted that SEO listicles and self-published content dominate results and looked to official and review sources.

## Limitations

- API behavior may differ from the ChatGPT app. Reasoning shown in the app is shorter.
- 20 prompts and one model setting. The number of runs per prompt isn't stated.
- Reasoning summaries are the model's own account and may not explain every response.
- The exclusion typology and effort-to-fix ratings are the author's judgment, not measured.

## Conflicts and agreement

- Extends [[query-fanout]]: fan-outs run in stages (broad, then brand-specific `site:` checks), not all at once.
- Extends [[ai-shortlist-effect]]: it shows the shortlist forming (about 8) and shrinking (about 6) inside one answer. Consistent with [[tryprofound-shortlist-is-the-new-shelf]].
- Its note that ChatGPT discounts self-published listicles is consistent with the wiki's listicle caution in [[listicles-in-ai-search]]. It is a model's stated reasoning on a small sample, so treat it as a hint, not a measured effect.

## Pages updated

- [[query-fanout]]
- [[ai-shortlist-effect]]
