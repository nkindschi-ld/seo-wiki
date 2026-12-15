---
type: source
tags: [aeo]
date_published: 2026-12-02
date_ingested: 2026-12-14
origin: raw/studies/terra-cortiz-query-fanout-audit-2026.md
---

# An Approach to the External Auditing of Query Fan-Out (PUC-SP)

**Citation:** Terra, Kizzy; Cortiz, Diogo. "An Approach to the External
Auditing of Query Fan-Out: Derived Queries, Sources, and Observability in
Web-Search-Enabled LLM APIs." arXiv 2612.03698v1 (cs.IR), Pontifical Catholic
University of São Paulo (PUC-SP), 2026-12-02. Preprint from the first author's
ongoing doctoral research, not peer-reviewed.
https://arxiv.org/abs/2612.03698

**Data / method:** a paired audit of four web-search-enabled APIs.
- Systems: GPT-5.6 Luna (OpenAI), Claude Sonnet 5.5 (Anthropic), Gemini 3.6
  Flash (Google) and DeepSeek V4 Flash.
- 12 topics from Google's 2025 Year in Search for Brazil. Each prompt was sent
  in Brazilian Portuguese and English, with simulated user origin in Brazil and
  the US, and run five times per combination.
- 960 API calls over 192 combinations, producing 2,015 derived queries.
  Main collection on 2026-10-12. Total cost was US$22.61.
- Design: a noise floor from identical repeats, self-comparison per system, a
  negative control and a pre-specified decision rule. Language was labeled by
  three LLM judges.
- Origin was simulated with a location parameter plus VPN (OpenAI, Anthropic)
  or VPN only (Google, DeepSeek).

**Rigor:** 4/5. Careful design with repeats and a negative control, but one
date, 12 topics and API access only. **Conflict of interest:** none apparent
(academic).

## Key takeaways

- **Systems rarely search for what the user typed.** Only 9% of 2,015 derived
  queries match the literal query, and none do in OpenAI's system. Added terms
  appear in 77% to 95% of queries. Temporal scoping runs from 17% of queries
  (Google) to 69% (OpenAI). OpenAI adds a site: or domain target to 48% of its
  queries, and no other system does.
- **Query count belongs to the system.** Queries per collection: Anthropic
  1.1, Google 1.9, DeepSeek 2.3 and OpenAI 4.2 (Portuguese) to 4.6 (English).
- **Repeating a prompt gives different queries.** Only 13% of queries reappear
  verbatim in another identical run, from 7% in OpenAI to 48% in Anthropic.
  The fifth run still adds 11% new query groups. The decision to search at all
  flipped in 18 of 192 combinations.
- **The search decision follows question type.** All 145 runs without search
  were conceptual ("What is" or "Why"). No event, politics or price question
  went without search.
- **Each engine has its own source repertoire.** Reddit is over 10% of
  OpenAI's retrieved sources in every language and origin cell, and 21% on the
  Mounjaro price question. YouTube is 11% of Google's sources (206 of 1,839),
  and at least one video appears in 51% of Google collections. English
  Wikipedia is 29% of Anthropic's sources on definitions. About 11% of
  DeepSeek's sources are Chinese domains, mostly state media.
- **Retrieved is not cited.** OpenAI cited 7% of the sources it retrieved
  (610 of 8,831). Anthropic cited 62% (1,118 of 1,799).
- **Prompt language matters more than user origin.** Language shifted queries
  and sources far more than origin. The origin hypothesis stayed inconclusive
  because the negative control (DeepSeek) also shifted sources by 8 points.
- **Observability is low.** The APIs expose 3 to 9 of 13 process dimensions
  (Anthropic 9, OpenAI 7, DeepSeek 6, Google 3). No provider documents how
  sources are selected.

## Limitations

- Stated: one collection date, 12 topics, two languages, two origins, and API
  access only. In ChatGPT, API sources recover only about a quarter of the
  URLs the web interface cites (Jiang et al., 2026, cited by the authors).
- Stated: with five runs per combination and at most 12 pairs for origin,
  results are descriptive.
- Stated: stability and added-term measures are upper bounds. The interference
  typology, observability map and state-media rule were defined after
  collection and are exploratory.
- Stated: language labels come from LLM judges that belong to three of the
  audited providers, and their revalidation is pending.
- Stated: Google's documentation changed after collection, so an audit is
  re-applicable but not replicable.
- Google requested Gemini 3.5 Flash and served 3.6 Flash for every request
  without notice. The authors noticed only because they logged the served
  model.
- Code and data are not yet released. They will follow the doctoral thesis and
  are available on request.
- Topics come from Brazil's 2025 Year in Search, and the authors do not compare
  source volume across systems because result-page size differs.

## Conflicts and agreement

- **Extends** [[query-fanout]] with multi-engine, bilingual evidence that
  derived queries rarely match the user's wording. Related
  sources: [[peec-ai-chatgpt-query-fanouts-2026]] and
  [[airops-fan-out-effect-2026]]. The 1.1 vs 4.2 to 4.6 gap shows fan-out
  depth is system-specific, so one engine's behavior should not be assumed for
  another.
- **Supports** [[ai-answer-volatility]]: 13% verbatim query repeat and 18 of
  192 search-decision flips show instability starts at the query step.
- **Open discrepancy with** [[video-seo]]: Otterly's YouTube study reports
  Gemini citing YouTube at about 0.2%, while this audit finds YouTube about 11%
  of Gemini API sources. The measures differ (cited URLs in a tracked panel vs.
  grounding sources from the API), and the discrepancy is unresolved.
- **Consistent with** [[ai-citation-landscape]]'s engine-specific source
  profiles, including OpenAI's Reddit reliance.

## Pages updated

- [[query-fanout]]
- [[ai-answer-volatility]]
- [[video-seo]]
