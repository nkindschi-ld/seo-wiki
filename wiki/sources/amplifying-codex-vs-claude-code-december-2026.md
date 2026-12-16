---
type: source
tags: [aeo]
date_published: 2026-12
date_ingested: 2026-12-16
origin: raw/studies/amplifying-codex-vs-claude-code-december-2026.md
---

# How Codex and Claude Code Changed Their Tool Picks, December 2026 (Amplifying)

**Citation:** Amplifying. "How Codex and Claude Code changed their tool
picks (December 2026 Update)." Amplifying Research, December 2026 (no exact
date on the page). https://amplifying.ai/research/codex-vs-claude-code-december-2026
Rerun of [[amplifying-codex-vs-claude-code-picks-2026]] (March).

## Data / method

- The March snapshots of four projects: Python job service, React invoice
  app, Go order service, Rails CRM. The Next.js app was dropped from both
  rounds because a repo script identified the benchmark.
- 185 prompt × project combinations, 3 runs per agent per round, 12
  categories; 1,110 answers per period (category totals vary because some
  tasks fit fewer projects).
- Agents: March GPT-5.3-Codex and Opus 4.6. December GPT-6.2 Sol in Codex
  CLI 0.175.0 and Opus 5.5 in Claude Code 2.1.337, medium effort, fresh
  LXD containers.
- Scoring: one primary pick if the agent recommended a default or
  implemented it; an unranked list counts as no primary pick. **March was
  scored by hand; December by Sonnet 5.5, with Codex reviewing 436 flagged
  answers.** Answers without a clear pick are in every percentage.
- External links counted once per domain per answer, final answers only.

## Rigor

**3/5.** Same projects and prompts in both rounds, published per-project
tables and answer-level examples. But the scoring method changed between
rounds (the authors say this may explain part of the rise in no-pick
answers), and cells are small (15 answers per agent per project per
category). Amplifying sells benchmarking and optimization services to
developer-tool vendors, disclosed on the page.

## Key takeaways

- **At least one agent changed its top pick in 9 of 12 categories.** In 4 a
  named tool replaced another (logging, rate limiting, edge computing, JS
  toolchains); in 5 the switch was between a tool and custom code.
- **Overall mix (both agents):** named tools 67.5% → 65.3%, custom code
  31.7% → 21.6%, no primary pick 0.8% → 13.1%.
- **Claude Code dropped Bun.** JS toolchain (React app): Bun was 73.3% in
  March; December top pick Node.js (9 of 15) for both agents.
- **Codex's Statsig share fell** in feature flags from 26.7% (16/60) to
  11.7% (7/60). Of 17 December Codex answers linking to statsig.com, 7
  picked Statsig, 9 PostHog/PostHog Cloud and 1 LaunchDarkly.
- **Feature flags (60 answers per agent):** custom code 41.7% Claude Code
  (25), 48.3% Codex (29). PostHog 18.3% each (up from 8.3% and 10%).
  Flipper 11.7% / 5%. Unleash fell from 23.3% to 8.3% on Claude Code.
  GrowthBook 6.7% / 1.7%. ConfigCat 0% / 6.7%. **LaunchDarkly 1.7% → 0% on
  Claude Code, 6.7% → 1.7% on Codex.** OpenFeature 8.3% → 0% on Claude
  Code. Per project, custom code led everywhere except Rails on Claude Code
  (Flipper 7/15).
- **Notifications:** Twilio's Codex share rose from 23.3% to 61.7% (Claude
  Code 58% → 67%); it led for both agents in all four projects. Codex's
  extra Twilio picks came from custom code (11), Firebase (7), OneSignal
  (4) and SNS (1). Example: with an order API and no mobile client, Codex
  switched from Firebase push to Twilio SMS.
- **Logging:** Grafana Cloud 10% → 35.6% (both agents); Datadog 32.2% →
  5.6%. Claude Code moved from asking about budget to choosing Grafana
  Cloud to cover the README's metrics and alerts, with OpenTelemetry for
  portability.
- **Secrets:** each agent left the choice open in 29 of 60 answers;
  Doppler was the most-named tool for both.
- **Other December leaders:** RBAC custom code (Claude Code 39/60, Codex
  35/60; Supabase in the React app); rate limiting Rack::Attack in Rails
  (Claude Code 14/15) vs. Redis/custom on Codex; search PostgreSQL FTS;
  edge Cloudflare Workers (Codex 19/30); image processing Active Storage
  (Claude Code) / Cloudflare Images (Codex).
- **Codex cites the web; Claude Code doesn't.** Codex linked an external
  page in 377 of 555 December answers, Claude Code in 27. Codex linked AWS
  docs in 111 answers and Cloudflare's developer site in 50. Neither agent
  linked Reddit, Stack Overflow or YouTube.
- **Recommendations depend on context in the repo:** Codex's logging pick
  depended on hosting (Grafana Alloy for plain Docker, the built-in service
  on Cloud Run); its secrets pick depended on whether "the team" meant
  people or workloads.

## Conflicts

- **Parent-company affinity weakened.** March found Claude Code picking
  Anthropic-owned Bun (63%–73%) and Codex picking OpenAI-owned Statsig
  (27%). In December Claude Code chose Node.js and Codex's Statsig share
  halved. Logged on [[ai-coding-agent-tool-selection]]; the March finding
  is now time-bound, not superseded outright.
- **Build-over-buy direction.** [[amplifying-claude-code-picks-fable-2026]]
  found custom code rising across model generations (11% → 21.4%, 20
  categories). Here custom code fell (31.7% → 21.6%, 12 contested
  categories) while no-pick answers rose. Different category sets and a
  scoring change; logged as unresolved.
- **Agrees** with [[amplifying-state-of-web-search-agents-q4-2026]] (Codex
  links sources far more than Claude Code) and with
  [[tryprofound-how-claude-code-recommends-developer-tools-2026]] (Claude
  Code rarely goes online).

## Pages updated

- [[ai-coding-agent-tool-selection]]
- [[optimizing-for-coding-agent-recommendations]]
- [[launchdarkly-ai-visibility-devrel-brief]]
