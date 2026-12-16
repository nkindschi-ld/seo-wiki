---
type: source
tags: [aeo]
date_published: 2026-12-08
date_ingested: 2026-12-16
origin: raw/articles/ahrefs-how-to-get-cited-by-chatgpt-2026.md
---

# How to Get Cited by ChatGPT, Based on Our Data (Ahrefs)

**Citation:** Linehan, Louise. "How to Get Cited by ChatGPT (Based on Our
Data)." Ahrefs Blog, 2026-12-08 (modified 2026-12-09).
https://ahrefs.com/blog/how-to-get-cited-by-chatgpt/

## Data / method

A guide that pulls together several Ahrefs studies, most of them not
ingested in this wiki. The core new analysis: ~760 ChatGPT answers (GPT-6
Luna, free tier) from Brand Radar, Oct–Nov 2026, covering ~3K pages that
ChatGPT either cited or found but skipped. Pages were scored with BM25,
OpenAI embeddings and an AI model rating each section against the
question (as a reranker stand-in). Two AI models graded whether each page
answered the question and where the answer sat. Other figures come from
separate Ahrefs datasets named inline (below).

## Rigor

**3/5.** Large vendor datasets, but the core comparison is ~760 answers
with AI-model grading, and most supporting studies are summarized in a
sentence. Ahrefs sells Brand Radar, Bot Analytics and Site Audit, and the
article ends each tactic with a product walkthrough. The author is
careful about correlation vs. causation and flags where her data
contradicts other studies.

## Key takeaways

**Getting found**

- ChatGPT cites about half the URLs it retrieves in Ahrefs' data; other
  studies put it at 3%–7%.
- OpenAI confirmed its own index in October 2026 (a pilot with
  Cloudflare). Across ~770 sites (Apr–Oct 2026), Googlebot made ~10x the
  requests of OAI-SearchBot (862M vs. 83M), ~2.9x all three OpenAI bots
  combined. Requests, not unique pages.
- Free-tier ChatGPT pulls most results from OpenAI's own index (citing
  Resoneo); only 50M of 900M weekly users paid as of February.
- Index checks: look for OAI-SearchBot visits in logs, run a `site:` +
  exact-title prompt telling ChatGPT not to open pages, or use an API
  script with live web access off (Jérôme Salomon).
- **5.54% of ~140M sites block OAI-SearchBot** in robots.txt. CDN and
  firewall bot rules (e.g. Cloudflare's AI crawler settings) can block it
  before robots.txt.
- Fan-out: in 7.5K answers (Aug 2026), only 0.2% of searches copied the
  user's question word for word. ChatGPT adds evidence words by question
  type, e.g. "comparison" (20% of comparison answers), "price" (16%),
  "policy", "evidence"/"FDA" for health, "meaning"/"definition" for
  definitions.
- **llms.txt: 97% of files got zero requests in a month** (137,210 sites).

**Getting cited**

- Most AI crawlers don't render JavaScript; keep the answer in the HTML.
  Some evidence (one test) that OAI-SearchBot fetches more JS since late
  September 2026 and its cached copy can show JS content. Unconfirmed by
  OpenAI.
- **Cited pages were 2x+ as likely to contain a clear answer passage**
  (54% vs. 22% of skipped pages). 45% of cited pages covered the topic
  without answering exactly. Pages scored as the best answer in a list
  were cited 71% of the time vs. 48% for the average page.
- Titles closer in meaning to the question (and its fan-outs) were cited
  more (from the 1.4M-prompt study, [[ahrefs-why-chatgpt-cites-pages-2026]]).
- **BLUF didn't predict citation.** In Ahrefs' BLUF study, pages that
  answered early weren't more likely to be cited. In this sample, cited
  and skipped pages both drew just under half their matching text from the
  first 30% of the page, and both opened 75% of sections with the answer.
  This contradicts Resoneo's July–August finding that ChatGPT chose using
  the title plus first ~200 characters; the author suspects the GPT-6 Luna
  update. Every page tested was already found, so BLUF may still help
  discovery. She still recommends answering early, for readers.
- **Freshness:** of pages showing a date, 64% of cited pages were
  published or updated in the last 12 months vs. 50% of skipped. With a
  year in the title (~1 in 6 pages), 86% of cited showed "2026" vs. 70%.
  Across ~17M citations, ChatGPT cited URLs 458 days newer than Google's.
- **New pages are slow to get cited:** of ~220K English pages published in
  early 2026 and tracked 220 days, ChatGPT cited 0.87% (median 76 days to
  first citation); 6.26% reached Google's top 100 (median 28 days).
- **Brand questions cite the brand's site:** in 4,000 prompts (Oct 2026),
  83% of answers about a brand cited its own site, 70% as the first
  source.
- **Schema:** 1,885 pages that added schema saw ChatGPT citations rise
  2.2%, not significant (already on [[structured-data-and-ai-search]]).
  Cites Google Search Central Live Zürich (Dec 2026) slides saying Google
  turns schema into index entities that AI Mode/AIO answers draw on.
- **Citation stability:** 59% of ChatGPT citations were gone the next day;
  about half returned within three days and three quarters within 20.
- OpenAI's Business Hub shows up to 28 days of site-level "mentions"
  (really citations), not per page or per prompt.

## Limitations

- AI-graded "answers the question" labels; no human validation reported.
- Free-tier ChatGPT only for the core analysis.
- The freshness and BLUF comparisons are correlations among already-found
  pages.

## Conflicts and agreement

- **BLUF/answer-first** — conflicts with the citation rationale on
  [[writer-checklist-blog-posts]] and [[geo-content-optimization-tactics]]
  (44% of citations from the first 30% → answer first). Position
  concentration itself agrees; the effect of moving the answer up is what's
  disputed. Logged on [[chunkability]]'s Conflicting Evidence.
- **Content age** — leans toward freshness on ChatGPT, extending the
  content-age conflict on [[ai-citation-landscape]].
- **Agrees** with [[llms-txt]] (crawlers rarely request it),
  [[ai-answer-volatility]] (daily churn) and [[robots-txt-strategy]].

## Pages updated

- [[chunkability]]
- [[geo-content-optimization-tactics]]
- [[writer-checklist-blog-posts]]
- [[ai-citation-landscape]]
- [[ai-answer-volatility]]
- [[llms-txt]]
- [[robots-txt-strategy]]
