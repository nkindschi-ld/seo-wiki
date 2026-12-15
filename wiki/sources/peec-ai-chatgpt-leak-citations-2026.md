---
type: source
tags: [seo, aeo]
date_published: 2026-11-20
date_ingested: 2026-12-14
origin: raw/studies/peec-ai-chatgpt-leak-citations-2026.md
---

# How to get cited by ChatGPT (based on a ChatGPT leak) (Peec AI)

**Citation:** Tomek Rudzki. "How to get cited by ChatGPT (based on a ChatGPT leak)." Peec AI Blog, 2026-11-20. https://peec.ai/blog/how-to-get-cited-by-chatgpt

**Data / method:**
- A leaked ChatGPT retrieval log. It covers 718 GPT-5.6 conversations (September 2026) and 147 GPT-6 conversations (October 2026), with 2,339 GPT-5.6 fan-outs and 1,640 pages used by GPT-6.
- The log shows the system prompt, the fan-out searches, every retrieved page, per-page and per-chunk scores, and the text passed to the model.
- Replay experiments reuse the leaked system prompt and pages, then change one variable (a fact, a domain, a date, a page position). Most variants have 20 to 60 answers.
- One real-world test: Peec rewrote the descriptions of its own YouTube videos.

**Rigor:** 3/5. The leak gives real mechanics and the replays change one variable at a time, but the leak's provenance can't be verified and no significance tests are reported. The author says the system is probabilistic, runs A/B tests, and changed between GPT-5.6 and GPT-6.
**Conflict of interest:** Peec AI sells GEO and AI visibility tools, and the post promotes its own agent and fan-out reporting.

## Key takeaways

- **A page is scored by its best chunk.** The page's final score (@rrf) comes straight from its best ~1,000-character chunk's reranker score. About 14 pages with the top scores reach the model.
- **Fan-outs almost never copy the prompt.** Only 1 of 2,339 GPT-5.6 fan-outs matched the user's question. On GPT-6, 80% of searches included the current year (37% on GPT-5.6). About a quarter are a brand name plus "official" (30% on GPT-5.6, 24% on GPT-6).
- **Consensus decides trust.** A page that got a brand's positioning wrong lost 44% to 95% of its citations. A wrong price wiped out citations (100% drop) for a brand known for low price and changed nothing for a brand not known for price. A well-argued contrarian verdict lost 44% to 77%.
- **Domain matters for close calls.** The same text was cited in 20 of 20 answers under the Search Engine Land domain and 0 of 20 under a Blogspot address. There is no domain authority score in the leak, and deleting the system prompt changed nothing. A page with exactly the needed fact was still cited on Blogspot.
- **Date shown to the model changes citation rate.** No date: 52%. "5 days ago": 45%. "2 years ago": 22%. A future date: 0%. On "latest" queries, a 5-day-old page rose from 16 to 37 citations and a 5-month-old page fell from 26 to 9.
- **The model won't recommend a brand it doesn't know.** An invented brand, placed first on all 9 pages, was recommended in 0 of 240 answers. Adding an "answer only from sources" instruction changed that to 20 of 20.
- **Pages decide the order for known brands.** Changing one opening sentence on a comparison page made the named brand the top pick in 119 of 120 answers. A role claim matching the question ("Perplexity specialist") got a known brand named in 100% of answers, always first. First-person anecdote dropped naming from 40% to 10%.
- **The top of the page wins.** On GPT-6, 92% of selected chunks start in the first 10% of the page (75% on GPT-5.6). The first chunk was picked 56% of the time even when a later chunk matched better.
- **YouTube is read as title plus description.** Popularity is about 10% of a video's score. Rewriting descriptions raised daily AI retrievals of Peec's videos by 359%, against 25% for YouTube overall.
- **ChatGPT uses its own index.** All 2,604 GPT-6 web results came from the Labrador index, so Bing or Google visibility is not a proxy.

## Limitations

- The leak's provenance can't be verified, and the raw file gives no significance tests.
- Results are from GPT-5.6 and GPT-6 only. The author notes some findings already changed between the two models.
- Replay experiments use modified copies of pages, not live web conditions.
- The YouTube description test is one brand's own channel, with no stated controls.
- The author warns that ChatGPT runs several A/B tests at once, so users may see different system versions.

## Conflicts and agreement

- Bears on the open content-age conflict in [[ai-citation-landscape]]. Here undated pages (52%) beat recent ones (45%) and old ones (22%), while other sources favor freshness. The finding is that freshness depends on the search. Logged as Conflicting Evidence there.
- Agrees with the multi-stage retrieval picture in [[ai-search-reranking-pipeline]] and extends it with specific scores and the best-chunk rule.
- Extends [[query-fanout]] with GPT-5.6 and GPT-6 fan-out statistics (year added, brand plus "official").
- Agrees with [[chunkability]] and [[grounding-snippets]]: one strong early chunk carries a page.
- Related earlier work: [[konitzny-chatgpt-retrieval-leak-engine-list-2026]], [[peec-ai-rerankers-geo-aeo-2026]], [[peec-ai-chatgpt-query-fanouts-2026]].

## Pages updated

- [[ai-citation-landscape]]
- [[ai-search-reranking-pipeline]]
- [[query-fanout]]
- [[chunkability]]
- [[grounding-snippets]]
