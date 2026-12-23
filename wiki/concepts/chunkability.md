---
type: concept
tags: [aeo, seo]
updated: 2026-12-22
---

# Chunkability

**Chunkability** is how well a section of content works when it is pulled
out of its page and read on its own. It matters because AI search retrieves,
reranks and cites **passages, not pages** ([[ai-search-reranking-pipeline]]).
A page can be a strong candidate and still go uncited if the passage that
holds the answer depends on context somewhere else on the page.

The term and the four-pillar rubric come from [[lumar-chunkability]], a
practitioner framework with no data. The mechanism underneath is better
supported: passage-level reranking ([[peec-ai-rerankers-geo-aeo-2026]]),
chunk-level "Fraggle" retrieval ([[ipullrank-optimize-for-sge]]), and
focus-over-comprehensiveness citation data ([[airops-fan-out-effect-2026]]).
This page brings together chunk-level guidance that used to be scattered
across [[geo-content-optimization-tactics]],
[[ai-search-reranking-pipeline]] and [[geo-diagnostic-checklist]].

## What it is, and what it isn't

A highly chunkable passage is **atomic**: one complete idea or answer inside
a clearly bounded section, readable without anything else on the page.

It is **not**:

- word count or a readability score
- formatting on its own (headings and bullets help, but don't guarantee it)
- splitting long pages into many short pages, or cutting content into tiny
  fragments

The last point matters for how this fits with Google's guidance; see
Conflicting Evidence below.

## Where it acts in the pipeline

Lumar's GEO series ([[lumar-semantic-relevance-three-jobs]]) splits
relevance into three jobs. Chunkability is about the last two:

| Stage | Question | Chunkability's role |
|---|---|---|
| Candidate selection | Is this page about the query? | Small. This is page-level topical clarity. |
| Chunk retrieval | Which passage best answers it? | Topical cohesion and answer density sharpen the match |
| Citation | Is this chunk safe and precise enough to cite? | Self-contained meaning lowers the risk of misuse |

At the citation step, a self-contained passage depends less on missing
context, which lowers the chance the model uses it wrongly. That ties
chunkability to claim fidelity, covered in
[[ai-overview-grounding-and-fidelity]]: a passage that can't be misread is
also harder to misrepresent.

**Position matters as well as cohesion.** A leaked ChatGPT retrieval
log shows about 1,000-character chunks, with each page scored by its
best chunk. On GPT-6, 92% of selected chunks started in the first 10%
of the page, and the first chunk was picked 56% of the time even when a
later one matched better ([[peec-ai-chatgpt-leak-citations-2026]]).
Put the page's single best answer passage at the top, not only a
direct-answer sentence at the top of each section.

## The four pillars

Per [[lumar-chunkability]]:

1. **Topical cohesion:** one topic or answer per chunk. Drift, several ideas
   in one paragraph, or a change of context halfway through all dilute the
   chunk's meaning.
2. **Boundary clarity:** the chunk starts with a clear premise and ends when
   the idea is fully covered, so related information stays together. Without
   clear boundaries, concepts get split across chunks and references between
   them become ambiguous.
3. **Answer density:** specific, useful information such as entities,
   units, constraints and defined steps, without filler that makes them
   harder to pick out. Compare "It costs $50" with "The Model X costs
   $50/month" ([[lumar-geo-diagnostic-checklist]]).
4. **Self-contained meaning:** no "as mentioned above," no pronouns without
   a clear referent, and the passage carries the context it needs.

These line up with the answer-first and local self-containment rules in
[[ai-search-reranking-pipeline]]: one direct-answer sentence at the top of
each targeted section, and explicit names instead of pronouns.

## What low chunkability looks like

Low chunkability isn't the same as bad writing. A page can read well top to
bottom and still lose context once its passages are separated. Common
patterns:

- long introductions that delay the main information
- several FAQ questions or topics grouped into one section
- steps or instructions split across several headings
- tables that depend on explanations elsewhere on the page

## Fixing it without rewriting the page

- Split multi-topic sections into focused passages.
- Move key facts into the passage where they're needed, even if that repeats
  something stated elsewhere.
- Build each section around one clear topic or question. A question-shaped
  heading followed by a direct answer works well.
- Replace ambiguous pronouns with the entities they refer to.
- For tables, make headers and units explicit, and add a one-line caption
  that says what the table compares.

To check a specific page, use checks 3–4 of [[geo-diagnostic-checklist]]. For
pre-publish chunk scoring tools and the Fraggle method, see the chunk-level
section of [[geo-content-optimization-tactics]].

## Evidence from quoted passages: Gemini quotes sections, not formats (2026-12-16)

Gemini's source links name the exact passage quoted, which makes it the
one engine where passage selection can be observed directly.
[[otterly-gemini-quoted-passage-position-2026]] (2,708 Gemini answers, 99
US finance/insurance prompts, Sep 2026, 17,077 located passages) found:

- **Sections repeat, sentences don't.** A page cited on 5+ days had a
  typical 10 different passages quoted over the month, but only ~21% of its
  content was ever quoted. On a Money.com ranking cited 28 of 30 days,
  nearly every passage came from the key takeaways, the short list of picks
  and the per-company sections; the guide, methodology and FAQ sections
  were never quoted.
- **Format didn't matter.** Lists got about the same share of quotes as
  their share of content; tables slightly less. Gemini-cited and
  other-engine pages had the same heading density and list use.
- **The top of the page is quoted most:** 58% of passages start in the
  first third, 10% in the last third.

This supports the self-contained-section pillar above: identify the 2–5
sections that carry the page's value, give each a descriptive heading,
and check each passage still reads correctly when quoted alone. It also
supports the "don't fragment" reconciliation below, since reformatting
into lists and tables didn't change what got quoted.

## A chunk can't be retrieved if it isn't in the HTML (2026-12-22)

Chunkability assumes the text reaches the retriever.
[[seer-hidden-content-ai-citations-2026]] (one automotive model page,
pilot with a control page) moved feature copy, word for word, out of a
click-to-open pop-up into server-rendered `<details>`/`<summary>`
sections, each built the same way: what's standard on every trim, then
what each higher trim adds, under a short summary of the trims. Model-
question citations rose from 13% to 72% on Perplexity and 14% to 44% on
ChatGPT in 13 days, and questions about content that had sat in the
pop-up went from 0% to 78–88%. The control page rose ~3 points. It's one
page and the changes were bundled, but it fits the pillar above: one
topic per section, a repeatable comparison pattern, and nothing that
depends on a click or JavaScript. Rendering checks:
[[technical-seo-audit-checklist]].

## Conflicting Evidence

- **Claim:** content should be restructured for chunk-level retrieval.
  - Supported by: [[lumar-chunkability]] (2026-08-24),
    [[ipullrank-optimize-for-sge]] (2024), and the passage-level reranking
    mechanism in [[peec-ai-rerankers-geo-aeo-2026]].
  - Apparently contradicted by: [[google-ai-optimization-guide]] (2026-06):
    "There's no requirement to break your content into tiny pieces for AI to
    better understand it," and Google systems "show the relevant piece to
    users."
- **Current best guess:** mostly terminological, and largely reconciled.
  Google is rejecting *fragmentation* (tiny pieces, pages split up for AI).
  Lumar explicitly rejects that too, and defines chunkability as passages
  that are self-contained inside a normal long-form page. Both point to the
  same practice: focused sections that make sense on their own, written for
  people. The part that is **not** reconciled is whether page-level topical
  focus matters. Google says its systems handle multiple topics on one page.
  That disagreement is a candidate-selection question, tracked in the
  Conflicting Evidence section of [[ai-search-reranking-pipeline]].

- **Claim**: putting the answer first (answer-first/BLUF) increases the
  odds a page gets cited, because AI citations concentrate at the top of
  the page.
  - Supported by: [[growth-memo-why-proprietary-data-is-your-most-defensible-asset]]
    and [[similarweb-how-to-be-the-brand-ai-recommends-2026]] (44% of
    citations from the first 30% of a page), used as the rationale on
    [[writer-checklist-blog-posts]] and [[geo-content-optimization-tactics]].
    Position concentration is independently confirmed on Gemini by
    [[otterly-gemini-quoted-passage-position-2026]] (2026-12-11, 58% of
    quoted passages start in the first third).
  - Contradicted by: [[ahrefs-how-to-get-cited-by-chatgpt-2026]]
    (2026-12-08, ~760 ChatGPT answers, GPT-6 Luna). Cited and
    found-but-skipped pages both drew just under half their matching text
    from the first 30%, and both opened 75% of sections with the answer;
    Ahrefs' separate BLUF study found early-answer pages no more likely to
    be cited. What did differ: cited pages were 2x+ as likely to contain a
    passage that fully answers the question (54% vs. 22%). Otterly's
    authors also read position as "where good pages put answers," not a
    rule favoring the top, and say they can't promise that moving content
    up gets it quoted.
- **Current best guess**: AI engines do quote the top of pages most, but
  that describes where answers sit, not a lever. Among pages already
  retrieved, *having* a clear, self-contained answer passage is what
  separates cited from skipped, not where it sits. Keep answer-first
  (it's good for readers, and Ahrefs notes it may still help pages get
  found, which it didn't test), but justify it that way, not with the 44%
  figure as a causal claim. Resoneo's July–August finding that ChatGPT
  chose using the title plus first ~200 characters may be out of date
  after the GPT-6 Luna update (per Ahrefs, untested). Flagged unresolved:
  no study yet moves an answer up a page and measures the change.

## See also

- [[ai-search-reranking-pipeline]] — the passage-level reranking mechanism,
  and the page-level candidate-selection gate that comes before it.
- [[peec-ai-chatgpt-leak-citations-2026]] — ChatGPT chunk size and
  top-of-page selection data.
- [[geo-diagnostic-checklist]] — checks 3–4 turn this page into per-page
  diagnostics.
- [[geo-content-optimization-tactics]] — chunk-level ("Fraggle")
  optimization and relevance-scoring tools.
- [[authority-in-generative-search]] — for non-YMYL and niche queries,
  chunkability is one of the levers that lets smaller sites win where
  authoritative coverage has gaps.
- [[docs-over-mcp]] — the same retrieval-granularity problem for
  documentation served to agents ("bad chunking is worse than a good page").
- [[lexical-ranking-tf-idf-bm25]] — length normalization, the lexical-side
  reason a focused passage can outscore a longer one.
- [[grounding-snippets]] — measured evidence that extraction works sentence by sentence and favours the opening; self-contained sentences survive.
- [[otterly-gemini-quoted-passage-position-2026]] — which sections Gemini quotes, and that format didn't matter.
- [[ahrefs-how-to-get-cited-by-chatgpt-2026]] — the BLUF/answer-position finding in Conflicting Evidence.
- [[seer-hidden-content-ai-citations-2026]] — hidden pop-up content moved into native HTML sections; citations up within days.
