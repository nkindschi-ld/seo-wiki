---
type: concept
tags: [aeo, seo]
updated: 2026-12-14
---

# Query Fanout

**Query fanout** is the step where an AI search system rewrites one user
prompt into several single-intent sub-queries, retrieves sources for
each, and combines the results before generating an answer. It is why a
page can be retrieved for one angle of a question and be absent for
another, and why the queries that actually decide AI visibility are
mostly ones no human typed.

This page pulls together fanout material that was previously spread
across other pages. Detailed engine-level statistics stay where they
were first filed; this page summarises and links to them.

## How it works today (text fanout)

- **Prompt → sub-queries → retrieval → grounding → synthesis.** An LLM
  writes the sub-queries as text; each is embedded or searched and
  returns its own set of sources, typically 5–20 per sub-query
  ([[dejan-grounding-snippets-2026]]). Extracted snippets from those
  sources form the model's context; see [[grounding-snippets]].
- **Google confirms the mechanism** for AI Overviews/AI Mode: fanout
  runs over the existing index rather than a separate ranking system
  ([[google-ai-optimization-guide]]).
- **Volume and injected wording vary by engine** — Perplexity ~1.4
  sub-queries per prompt, ChatGPT ~2.1 (April 2026 baseline — later
  reported at 7.61, see Conflicting Evidence), Grok ~6.8; ChatGPT injects
  "best", "top", "comparison", "reviews" and the current year even when
  the user didn't. Results are merged with Reciprocal Rank Fusion, so
  content surfacing across several sub-queries wins. Full detail in
  [[ai-citation-landscape]] § Query fanout mechanics
  ([[peec-ai-chatgpt-query-fanouts-2026]]).
- **Sub-queries almost never repeat the user's words.** In a leaked
  ChatGPT retrieval log, 1 of 2,339 GPT-5.6 fan-outs matched the user's
  question verbatim, and 80% of GPT-6 searches added the current year
  ([[peec-ai-chatgpt-leak-citations-2026]]; unverifiable leak). A
  controlled bilingual audit of four search APIs (GPT-5.6 Luna, Claude
  Sonnet 5.5, Gemini 3.6 Flash, DeepSeek V4 Flash; 2,015 derived queries,
  2026-10-12) found only about 9% matched the literal query, and 0% for
  OpenAI ([[terra-cortiz-query-fanout-audit-2026]]). Optimize for the
  topic and its likely reformulations, not one exact phrase.
- **Per-engine API profiles** (same audit, one date): queries per prompt
  ran Anthropic 1.1, Google 1.9–2.0, DeepSeek 2.3–2.4 and OpenAI 4.2–4.6.
  OpenAI added a time scope to 69% of queries and a `site:` or written
  domain to 48%; Anthropic, Google and DeepSeek never targeted domains.
  The decision to search at all is selective: all 145 no-search runs
  were conceptual "what is" or "why" questions, never events, politics
  or prices.
- **Prompt language beats user location.** A Portuguese prompt raised
  the share of Portuguese queries by 65–87 points, and of `.br` sources
  by 14–43 points. Changing the simulated origin did far less. For
  multilingual GEO, publish in the language buyers prompt in
  ([[terra-cortiz-query-fanout-audit-2026]]).
- **Brands enter the shortlist from the first broad search.** In 20
  GPT-6 Luna prompts with logged reasoning, fewer than 1 in 10 brands
  were named before any search, and 59% appeared right after the first
  broad round (49% of first-round queries were "best/review" queries).
  Later rounds shifted to `site:` checks (13% of first-round queries,
  75% of later ones), and 9 of the 10 brands flagged for trimming
  didn't make the final answer
  ([[seer-chatgpt-reasoning-brand-exclusion-2026]]; small sample). See
  [[ai-shortlist-effect]].
- **Content implications are about focus, not completeness**: pages
  covering 26–50% of a query's fanout subtopics were cited more than
  pages covering all of them ([[airops-fan-out-effect-2026]]); see
  [[geo-content-optimization-tactics]].

## `site:` targeting

Some ChatGPT sub-queries are restricted to particular domains with the
`site:` operator. Its share of fan-outs rose from 0.3% to 23%
([[lilyray-chatgpt-fanout-queries-2026]], a secondary writeup with
undisclosed method; filed on [[ai-citation-landscape]]). The targeting
follows query type:

- **Legal and health** queries targeted `.gov` domains exclusively in some
  tests. This is the clearest visible hard authority gate; see
  [[authority-in-generative-search]].
- **Location changes the targets too.** In the Terra–Cortiz audit,
  OpenAI's `site:` queries for a drug's price targeted pharmacies and
  price comparators from a Brazil origin, and the manufacturer from a
  US origin. A targeted domain was cited 64% of the time when
  retrieved, against 47% for generic retrieval
  ([[terra-cortiz-query-fanout-audit-2026]]).
- **Product spec and pricing** queries targeted brand domains. So the
  brand's own pages are the source for those facts if a crawler can read
  them. ChatGPT cites the owned pricing page first 38% of the time, more
  than other engines ([[ai-pricing-visibility-audit]]).

Whether `site:` fan-outs leave a trace in Search Console is disputed; see
Conflicting Evidence.

## Optimizing for fanout

[[zyppy-fan-out-framework-2026]] gives the clearest step-by-step process
in the wiki:

1. Start from a keyword you already rank for (Google top 10–20).
2. Discover the AI engine's sub-queries for it with a fan-out tool, or
   Bing's grounding queries ([[bing-ai-performance-report]]).
3. Merge the resulting subtopics into one prioritized list.
4. Optimize existing pages or create new ones for those subtopics.
5. Measure with webmaster tools and AI-visibility trackers
   ([[ai-visibility-measurement-methodology]]).

Two cautions from the same source. Sub-queries are probabilistic and
vary across models and even within a session, so treat any discovered
list as a sample. And don't create a thin page for every subtopic:
that's the scaled-content pattern Google demotes
([[e-e-a-t-and-page-quality]]). It agrees with the focus-over-completeness
finding above.

**Google says the same, as policy.** The 2026-12 revision of Google's AI
guide ([[google-ai-optimization-guide-2026-12]]) names fan-out queries
directly: creating separate content for every variation of how people
search, "for example, by focusing on other queries that people have
asked, or fan-out queries," mainly to manipulate rankings or AI
responses violates the **scaled content abuse** spam policy. Google
adds that its systems understand relevance without an exact match
between query and page. So step 4 means covering subtopics inside
strong pages, not a page per sub-query.

## Fanout is invisible in your analytics

- Sub-queries are written by the assistant and **never reach Search
  Console** as such (Bing exposes a generalized view — see Conflicting
  Evidence), so the vocabulary that decides retrieval is missing from
  analytics as well as from the page ([[dejan-new-tail-keyword-research]]).
- **Implicit queries** — searches formed from on-device context such as a
  photo, screenshot, or open page — have no typed wording at all.
- Practical response: cover the angles and attribute vocabulary a
  question splits into (human surveys plus repeated model sampling for
  the same prompt), rather than one literal phrasing. See
  [[keyword-research]].

## Textless fanout (research, not production)

Google Research's R4T-Diffusion paper (Jiang et al., arXiv 2603.06397,
March 2026) skips the text step: the query is encoded once and a 53.9M-
parameter diffusion model generates the sub-query **vectors** directly —
about 20× faster than a 4B LLM writing text sub-queries (0.07 s vs.
1.46 s per batch of 8), at a small diversity cost
([[dejan-textless-query-fanout-explainer-2026]]). DEJAN reproduced it
without the RL step and published a model trained on Google's e-commerce
taxonomy ([[dejan-fanout-vectors-2026]]).

- **Scope**: tested on fashion outfits and music playlists, not web
  search. Nothing says Google uses it in Search, AI Overviews, or AI
  Mode.
- **If it ever ships**: there would be no readable sub-queries to track
  or reverse-engineer; matching would be vector-to-vector, so broad
  topical and entity coverage would matter more than exact phrasing.
  Fanout-tracking tools that rely on observed sub-query text would lose
  their input.
- **Status**: speculative — a direction to watch, not a reason to change
  tactics now.

## Conflicting Evidence

- **Claim**: ChatGPT issues ~2.1 sub-queries per prompt.
  - Supported by: [[peec-ai-chatgpt-query-fanouts-2026]] (published
    2026-07-07, April 2026 data).
  - Contradicted by: [[lilyray-chatgpt-fanout-queries-2026]]
    (2026-08-17) — average fan-out queries per prompt rose from 2.17 to
    7.61, alongside `site:` use rising from 0.3% to 23% (also on
    [[ai-citation-landscape]]).
  - **Current best guess**: a change over time, not incompatible
    measurements. Read 2.1 as the April 2026 baseline and 7.61 as the
    later, **directional** figure (secondary writeup, undisclosed
    method). Flagged **unresolved** until a primary dataset confirms it.
    A 2026-12-14 data point sits in between: GPT-5.6 Luna averaged
    4.2–4.6 queries per search-triggering prompt via the API on
    2026-10-12 ([[terra-cortiz-query-fanout-audit-2026]]). It's a
    different route (the API, not the chat product), which supports
    reading the count as configuration-specific.
- **Claim**: fan-out sub-queries are invisible in your analytics.
  - Supported by: [[dejan-new-tail-keyword-research]] (2026-07-27) —
    they "never reach Search Console".
  - Contradicted by: [[bing-ai-performance-report]] (first-party
    Microsoft help page, undated) — exposes generalized "grounding
    queries" behind Copilot citations; and the `site:`-impressions
    monitoring tactic in [[geo-content-optimization-tactics]]
    ([[lilyray-chatgpt-fanout-queries-2026]], 2026-08-17).
  - **Current best guess**: **mostly invisible** — Google Search Console
    doesn't show fan-out queries as such; Bing's grounding queries are a
    partial, generalized view (the first-party source is the strongest
    evidence here). The Search Console `site:` tactic is an untested
    hypothesis. Flagged **unresolved**. (Both filed during the
    2026-11-06 wiki merge.)

## See also

- [[grounding-snippets]] — what gets extracted once fanout has retrieved
  a page.
- [[parametric-memory-vs-grounding]] — where retrieval sits next to the
  model's own recall.
- [[listicles-in-ai-search]] — why "best of" fanout injection favours
  listicles.
- [[generative-engine-optimization]] — the broader discipline.
- [[ai-search-reranking-pipeline]] — the staged pipeline fanout feeds (engine selection → hybrid retrieval → rerank → generation).
- [[chatgpt-vertical-retrieval-engines]] — where ChatGPT's sub-queries go: ~69 engines, each with a query rewriter.
- [[terra-cortiz-query-fanout-audit-2026]] — four-API bilingual fan-out audit (literal match, stability, language vs. location).
- [[peec-ai-chatgpt-leak-citations-2026]] — leaked ChatGPT retrieval log plus replay experiments.
- [[seer-chatgpt-reasoning-brand-exclusion-2026]] — how ChatGPT's reasoning adds and cuts brands across search rounds.
