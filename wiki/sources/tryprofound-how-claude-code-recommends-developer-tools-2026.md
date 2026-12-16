---
type: source
tags: [aeo]
date_published: 2026-12-10
date_ingested: 2026-12-16
origin: raw/studies/tryprofound-how-claude-code-recommends-developer-tools-2026.md
---

# How Claude Code Recommends Developer Tools (Profound)

**Citation:** Huang, Allison. "How Claude Code recommends developer
tools." Profound Blog, 2026-12-10.
https://www.tryprofound.com/blog/how-claude-code-recommends-developer-tools

## Data / method

2,877 runs of Claude Code (Opus 5.5, default effort) in **plan mode**,
Nov 23–28, 2026. Four software projects built from open-source references,
40 prompts per project, each run 18 times, covering 25 developer-tool
categories (databases to payments). Reasons for each pick were classified
from the thinking steps and final plan.

## Rigor

**3/5.** Many reruns per prompt (good for consistency claims) and
tool-call-level traces. But it's one agent in plan mode only, four
projects, and the prompts and reason classification aren't published.
Published the same day Profound launched "Coding Agent Experience", a
product for tracking these recommendations.

## Key takeaways

- **Claude Code mostly reads the project.** Runs used 2–23 tool calls
  (average 5); over 70% read, list or search files. It typically reads 9–14
  files, and in runs that recommended a product, 85% of file reads happened
  before it first named that product.
- **It doesn't always recommend.** Sometimes it builds the feature or leaves
  the vendor choice to the user. 88% of no-recommendation runs came from
  prompts that never produced a recommendation. Prompts that do lead to a
  pick ask for a choice outright, name a product type, or need something
  code can't do alone (running a service, connecting to an outside
  business).
- **When it recommends, it's consistent.** Rerunning the same prompt in the
  same project, 98% of runs that recommended a product included that
  prompt's usual top pick. A plan typically mentions 2 products and
  recommends 1 (5 and 2 counting languages, frameworks and test runners).
- **The web plays a small role.** The agent went online in 3% of runs,
  mostly to pricing and docs pages for a product it had already named.
- **Picks come from memory plus the project.** In 69% of recommending runs
  it gave a reason, usually features or simplicity, and most reasons were
  tied to the project's existing stack.
- **Partnerships steer picks.** In a Vercel-hosted app it often chose a
  Vercel Marketplace vector database (Neon, Upstash), citing automatic
  connection. Needing an embedding model, it chose Voyage AI in several
  runs because Anthropic recommends it.
- **For brands:** ask the agent what it recalls about your product
  (changing that memory is slow); the faster route is partnerships with the
  platforms, templates and vendors already in a project.

## Conflicts and agreement

- **Agrees** with [[ai-coding-agent-tool-selection]]'s theme that the
  default pick comes from model memory, and with
  [[amplifying-codex-vs-claude-code-december-2026]] (Claude Code linked
  external pages in 27 of 555 answers) and
  [[amplifying-state-of-web-search-agents-q4-2026]] (Claude Code picked
  Tavily without searching in 47 of 80 sessions).
- **Not a conflict** with "stability varies sharply by category" on the
  same page: Profound measures reruns of one prompt in one project;
  Amplifying measures agreement across phrasings and projects.
- Extends [[amplifying-claude-code-hardcoded-vendors-2026]]'s platform
  integration layer: marketplace listings and partner recommendations act
  as soft integrations.

## Pages updated

- [[ai-coding-agent-tool-selection]]
- [[optimizing-for-coding-agent-recommendations]]
- [[parametric-memory-vs-grounding]]
- [[launchdarkly-ai-visibility-devrel-brief]]
