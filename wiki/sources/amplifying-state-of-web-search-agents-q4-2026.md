---
type: source
tags: [aeo]
date_published: 2026-12-03
date_ingested: 2026-12-14
origin: raw/studies/amplifying-state-of-web-search-agents-q4-2026.md
---

# State of Web Search for Agents, Q4 2026 (Amplifying)

**Citation:** Amplifying research team (no byline). "State of Web Search for
Agents, Q4 2026." Amplifying Research, 2026-12-03.
https://amplifying.ai/research/state-of-web-search

## Data / method

- **Recommendation study (2026-11-11):** 20 vendor-neutral prompts asking
  for a search API. Each ran 6 times per agent (3 in a Node app, 3 in a
  Python app), giving 18 replies per prompt and 360 replies in all.
- **Agents:** Claude Code (Claude Opus 5.5), Codex (GPT-6.1 Sol) and Cursor
  (Grok 4.7 Medium).
- **Accuracy benchmark (2026-11-12 to 13):** each agent answered 60 factual
  questions once with each of 19 search APIs, for 3,420 answers. Half the
  questions were "harder" (long documents, recent announcements, many in
  other languages). Each search returned up to 5 results, agents had up to
  two searches, and they could not open pages.
- Every question named an official source as a hint. A no-search baseline
  was run. Claude Opus 5.5 graded answers against a key written from the
  official sources, without seeing which API was used.
- Fees are list prices recorded 2026-10-07 to 11-13.

## Rigor

**4/5.** Controlled, repeated design, 95% intervals with multiple-comparison
correction, and stated limits. **Conflict of interest:** the page does not
say whether Amplifying sells services to tool vendors. No apparent stake in
the APIs tested. The authors note they missed Keirolabs when choosing the 19
APIs.

## Key takeaways

- When asked to "pick one and wire it in," all 18 replies chose Tavily.
  Across all prompts the first choices were Tavily 37%, Exa 23%, Brave
  Search 20% and Serper 9%.
- The most-recommended API was not the most accurate. Across all 60
  questions, Exa scored 91% (164 of 180), Perplexity Search 89%, You.com
  86% and Nimble 84%. Tavily Basic scored 67%. Serper scored 19%.
- On the 30 harder questions, Exa scored 90%, Perplexity Search 87% and
  You.com 80%. With no search, agents got 7% right across all 60 questions.
- Product mode matters. Tavily Basic scored 67% and Advanced 79% (run
  separately). Brave Search scored 53% and Brave LLM Context 83%.
- A low fee per search can cost more per correct answer. On the harder
  questions, Serper averaged 4.4 cents per correct answer (4 of 90 correct)
  and Exa 1.0 cent (81 of 90). Tavily Basic cost 2.6 cents.
- Agents chose from memory or named vendors. The first web search named a
  vendor in 213 of 240 searching sessions. Claude Code picked Tavily first
  in 47 of 80 sessions where it did not search.
- Search results can steer the pick. Cursor chose Exa first in 18 of 33
  search sessions where openbenchmarks.com appeared and 10 of 47 where it
  did not. A You.com comparison appeared in 16 Claude Code searches and was
  recommended first in none.
- Agents differ in linking. Codex linked sources in 117 of 120 answers
  (98%), Claude Code in 45 (38%) and Cursor in 47 (39%). reddit.com
  appeared in 109 of 120 Codex sessions' results and was never linked.

## Limitations

- The authors state that they did not test whether a site changed an
  agent's choice. Logs show what appeared, not why.
- One attempt per question and API, up to two searches, no page opens, and
  a source hint. An app that opens links or retries can get different
  results. The no-hint case was not run.
- Three agents and one model each, tested in a short window in November
  2026.
- The grader was Claude Opus 5.5, which is also the model behind Claude
  Code in the test.
- Third-party comparison sites were not checked for ownership, and some may
  belong to API vendors.
- Per-agent gaps rest on 60 answers each, and the authors did not test
  whether they would repeat.

## Conflicts and agreement

- Extends [[ai-coding-agent-tool-selection]]: the tool agents favor first
  (Tavily) is not the one that scored best (Exa). No conflict with existing
  claims.
- Related earlier Amplifying picks studies: [[amplifying-claude-code-picks-2026]]
  and [[amplifying-codex-vs-claude-code-picks-2026]].
- No conflict found in the notes for this source.

## Pages updated

- [[ai-coding-agent-tool-selection]]
- [[optimizing-for-coding-agent-recommendations]]
