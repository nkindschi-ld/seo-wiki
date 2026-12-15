---
type: source
tags: [aeo]
date_published: 2026-11-12
date_ingested: 2026-12-14
origin: raw/studies/mintlify-who-reads-developer-docs-2026.md
---

# Who reads developer docs now (Mintlify)

**Citation:** Finken, Kyle. "Who reads developer docs now." Mintlify Blog
(Mintlify Research), 2026-11-12.
https://www.mintlify.com/blog/who-reads-developer-docs

**Data / method:**
- Agent fetches of docs pages across Mintlify-hosted docs sites, August to
  November 2026 (last 90 days). The post says "hundreds of millions" of
  reads and gives no exact total.
- Requests are classified by user agent with Mintlify's open-source
  `agent-traffic` dataset.
- An "agent read" is one docs page (HTML or markdown) fetched by an AI
  product for a person. Training crawlers, search indexers, generic HTTP
  clients, search APIs that build indexes and one self-reading site are
  excluded.
- Reach counts only the 4,935 docs sites with at least 2,000 browser page
  views.
- The category analysis covers the 300 docs sites agents read most, sorted
  by hand into eight categories.
- Growth compares the first and last full week of the window.

**Rigor:** 3/5. Large first-party logs and a stated method, but no total
volume, and the classifier misses agents that fetch
through curl. **Conflict of interest:** Mintlify sells docs hosting with agent
and MCP features, so "agents are your docs audience" favors its product.

## Key takeaways

- **Three agents make 88% of agent docs reads.** Claude Code is 40%,
  ChatGPT and Codex together are 37% (they share the ChatGPT-User user
  agent) and Claude (app and API) is 10%. All other agents make 12%.
- **Reach is near-universal for the big three.** Claude read 93% of sites,
  Claude Code 92% and ChatGPT/Codex 86%. All three read 84% of active docs
  sites.
- **Reach and volume differ lower down.** OpenCode read 59% of sites but made
  under 1% of reads.
- **New coding agents grow fast.** GitHub Copilot weekly reads grew 3.9x
  (65K to 254K). OpenCode went from 3K to 249K a week, Kiro grew 13x and
  DeepSeek's harness went from almost nothing in August to 184K a week.
- **Agents search docs through MCP servers.** Weekly docs-MCP searches
  tripled, from 262K to 812K, across about 2,000 sites a week by the week of
  November 2.
- **Agents search differently from people.** The median agent search is seven
  words and reads like a spec, and nearly a quarter run past ten words. The
  median human search is one word, and 88% are one or two words.
- **AI product docs draw the most agent reads.** They get 55% of reads on the
  top 300 sites. Creative AI tools (3.4x) and payments (3.3x) grew fastest.
  Agent frameworks, the biggest category, grew slowest (2.0x).

## Limitations

- Stated: curl-based agents do not identify themselves, so Codex shell
  fetches and most Cursor traffic are undercounted.
- Stated: an agent's first appearance is when it began to identify itself,
  so jumps like DeepSeek's may partly reflect labeling, not new reading.
- Stated: reach covers only sites with 2,000+ browser views, and the category
  growth covers only sites with coding-agent traffic in both weeks.
- No total read count. The "40.2 / 37.2 / 10.4" decimals in the research
  digest are not in the post, which gives 40 / 37 / 10.
- Docs sites on one hosting platform may not represent the wider web.
- The 7-word and 1-word comparison pairs MCP search calls with human
  search-bar clicks, which are different interfaces (the post does not discuss this).

## Conflicts and agreement

- Agrees with [[docs-over-mcp]]: agents fetch and search docs directly, and
  MCP search is a growing route. The seven-word spec-like queries support
  writing docs that match task descriptions, not short keywords.
- Supports [[agent-experience-ax]]: coding agents are now the main readers of
  developer docs, so docs structure matters for them.
- Bears on [[ai-coding-agent-tool-selection]]: the agents that read your docs
  are the same ones that recommend and wire up tools.
- No conflict found with existing wiki pages.

## Pages updated

- [[docs-over-mcp]]
- [[agent-experience-ax]]
- [[ai-coding-agent-tool-selection]]
