---
type: playbook
tags: [aeo]
updated: 2026-12-16
---

# Optimizing for Coding Agent Recommendations

Why/when to use this: apply if you're a developer-tool, library, or
platform vendor and want Claude Code (or similar coding agents) to be
the thing a developer actually gets when they ask an open-ended
question like "add a database" or "how do I deploy this?" without
naming your product. Based on [[ai-coding-agent-tool-selection]] /
[[amplifying-claude-code-picks-2026]] /
[[amplifying-codex-vs-claude-code-picks-2026]] /
[[amplifying-claude-code-picks-fable-2026]] /
[[amplifying-claude-code-hardcoded-vendors-2026]].

## 1. Beat the "build it myself" default first

In 12 of 20 categories studied, the agent's own code-generation is the
top competitor, not another vendor — up to 100% of picks in some
categories. Before worrying about competing tools, make sure the agent
has a compelling reason to reach for your product instead of just
writing the feature from scratch:

- Make integration genuinely faster/simpler than a DIY implementation
  for the common case (the agent optimizes for "shortest path to a
  working answer").
- Position as a primitive the agent can build *on top of*, not a
  competing full solution it has to choose *instead of* writing code —
  categories with high Custom/DIY rates (auth, feature flags,
  observability) reward "obviously integrates with existing code"
  framing over "replaces what you'd write."

## 2. Get into the training data agents actually draw on

- Ensure your tool appears in recent, high-quality, idiomatic code
  examples — the recency-gradient finding means newer model versions
  systematically favor tools with more recent representative code in
  their training data, sometimes displacing an established incumbent
  entirely (Prisma → Drizzle, 79%→0% across two model generations).
- Keep example code current with your latest API/idioms — stale
  examples associate your tool with an outdated pattern.
- Publish reference implementations in the specific stacks agents are
  commonly asked to build in (Next.js/TypeScript, FastAPI/Python,
  React SPA — the ecosystems this study covered).

## 3. Ship a getting-started path an agent can follow unattended

- Clear, minimal, copy-pasteable setup docs — the agent is essentially
  following your quickstart on the developer's behalf.
- Avoid setup steps that require manual dashboard clicks/human judgment
  where possible; agents favor tools where the whole flow (install →
  configure → working code) can be scripted.

## 4. Target the right competitive tier for your category

Not all categories behave the same way — check where yours falls before
picking a strategy:

- **Near-monopoly category** (a single tool >75% share, e.g. current
  CI/CD, Payments, UI-component incumbents): displacing the incumbent
  is hard; consider a narrower wedge (a specific sub-case, a specific
  ecosystem) rather than a head-on default-choice fight.
- **Competitive/fragmented category** (no dominant tool, e.g. Caching,
  Background Jobs, Real-time, ORM choice at the time of this study):
  more winnable — the agent has less-settled priors, so training-data
  presence and a strong quickstart can move share meaningfully.
- Get your category tier from a current tool-selection study, not from
  this one indefinitely — these rankings are a snapshot and will shift
  as models retrain (see the recency-gradient finding).

## 5. Don't settle for "known but rejected"

Being actively considered and passed over every time (like this study's
findings for Redux, MongoDB, or Prisma-vs-the-newest-model) is a worse
state than being unknown — it means the agent has evaluated you and
picked something else as default. If your tool is a common "alternative
mention" but rarely the primary pick, treat that as a specific signal:
you're visible enough to be considered, so the blocker is likely
integration friction or perceived complexity relative to the current
default, not discoverability.

## 6. Track this like you'd track SERP rank

Coding-agent tool selection is measurable the same way this study did
it: run a fixed set of open-ended prompts against the target agent(s)
in a clean repo, across the phrasings and stacks relevant to your
category, and check whether you're the primary pick, an alternative
mention, or absent. Re-run periodically — the recency-gradient and
run-to-run variance findings mean a single check is a snapshot, not a
stable measurement.

**Add comparison sources to what you track (2026-12-14).** In
[[amplifying-state-of-web-search-agents-q4-2026]], coding agents' first
pick for a search API (Tavily, 37%) wasn't the most accurate one (Exa,
91%). The pick moved only when a third-party benchmark page turned up
in the agent's own search results: Cursor chose Exa in 18 of 33 such
sessions vs. 10 of 47 without it. Claude Code chose without searching
in most sessions. Two implications:

- For agents that search, an independent, current benchmark or
  comparison page in your category is a lever. Check who owns the
  comparison sites agents find, because the study didn't.
- For agents that answer from memory, you're back to point 2
  (training-data presence).

## 7. Measure per-agent, not against a single coding agent

Codex and Claude Code agree on a named top pick in only ~1 of 12
contested categories — the rest is Custom/DIY consensus or genuine
disagreement. Two implications:

- **Don't assume a win against one agent generalizes.** A tool that's
  the default in Claude Code (e.g. Bun for JS runtime, Twilio for
  SMS/push) may be far behind in Codex, and vice versa (Cloudflare
  Workers vs. Vercel Edge for edge compute). Track your position
  separately per agent.
- **Watch for parent-company/platform affinity.** Codex shows a
  measurable lean toward OpenAI-acquired tools (Statsig) and Cloudflare;
  Claude Code shows a lean toward Anthropic-acquired tools (Bun) and
  Vercel. If you compete directly with an acquired tool or a
  platform-affiliated incumbent on a given agent, expect a structural
  headwind on that agent specifically, and weight your effort toward
  agents without that conflict.
  _Update 2026-12-16: the December rerun
  ([[amplifying-codex-vs-claude-code-december-2026]]) found this fading in
  newer models. Claude Code moved from Bun to Node.js, and Codex's Statsig
  share halved (27% → 12%). Re-check per model release instead of treating
  the headwind as permanent; see Conflicting Evidence on
  [[ai-coding-agent-tool-selection]]._
- **Awareness isn't the bottleneck once you're mentioned as an
  alternative.** If an agent already mentions your tool at a healthy
  rate but rarely picks it primary, the fix is unlikely to be more
  training-data presence — the gap is in conversion (integration
  friction, perceived complexity, or the competing pick's structural
  advantage), not discoverability. This mirrors point 5 above, but the
  cross-agent data makes it sharper: "conversion differs much more than
  awareness does."

## 8. Design your interface to be the obvious "deferred buy"

Custom/DIY code is now naming vendors as upgrade paths inside its own
comments 32.5% of the time (e.g. "swap to Redis once multiple workers
exist") — a model builds the simple version now but pre-writes your
on-ramp. Shape your API/interface to match the shape of the DIY code a
model would write for the simple case, so switching from the hand-rolled
version to yours is a near-drop-in replacement, not a rearchitecture.
This matters most in categories with high and rising Custom/DIY rates
(Caching, Observability, Auth, Feature Flags).

## 9. If you compete against a bundled incumbent, bundle back or reframe the category

PostHog beat dedicated feature-flag competitor LaunchDarkly (0% primary
picks despite 38% mentions) by bundling flags with analytics — the
model saw one tool solving two problems instead of two tools to justify
separately. If your category is being won by a bundled adjacent
product rather than a better dedicated tool, the fix is unlikely to be
more training-data presence; consider whether your own product should
bundle an adjacent capability, or lean into positioning that reframes
the bundle as the wrong default for the user's actual case.

December 2026 numbers ([[amplifying-codex-vs-claude-code-december-2026]],
60 feature-flag answers per agent): custom code 42% (Claude Code) and 48%
(Codex), PostHog 18% on both (up from 8%–10% in March), LaunchDarkly 0%
and 1.7%. When Codex linked Statsig's docs, it still picked PostHog in 9 of
17 answers, citing the ability to start with flags and add experiments in
the same tool. The bundle argument is still winning.

## 10. Know your hardcoded-integration status, separately from your model-pick status

Claude Code's own source hardcodes vendor treatment independent of any
model's judgment: a ~489-tool MCP output-rendering allowlist, 6
vendors with "claude.ai-hosted" zero-config OAuth connectors, 89
WebFetch-preapproved hosts, and a single vendor (Vercel) with a
proactive plugin-install tip. This isn't something you can train your
way into — it's an engineering/business-development decision on
Anthropic's side, and the source notes the allowlist is "entirely
manual." It's still worth checking whether a same-category competitor
already has better output rendering, OAuth onboarding, or doc-fetch
access in Claude Code for reasons unrelated to model preference — that
gap is a distinct, non-training-data disadvantage worth knowing about
even if it's not directly actionable today.

## 11. Consider serving your docs over MCP

Expose an MCP server that fronts your API/product docs so a coding agent
pulls live, task-scoped, correct references inline instead of relying on
its training cutoff or a stale crawl — directly attacking the
hallucinated/outdated-code failure mode that costs you the pick. Treat
it as a complement to clean public docs (only agents with your server
installed benefit), and judge it by whether the agent can retrieve the
*right chunk* and act on it immediately. See [[docs-over-mcp]] for the
good/bad tradeoffs and build patterns.

**Know which agents read your docs (2026-12-14).** On 4,935
Mintlify-hosted docs sites, Claude Code (40%), ChatGPT/Codex (37%) and
Claude (10%) made most agent reads, and docs-MCP searches tripled in
three months. Agent searches ran a median 7 words, against 1 for humans
([[mintlify-who-reads-developer-docs-2026]]). Test your docs search and
MCP server with long, natural-language queries from those agents.

## 12. Put a version note at the top of every docs page

An agent never sees what your "Install" button resolves to, so it falls
back to whatever version it learned in training. Endor Labs found that
49% of dependency versions AI coding agents imported had known
vulnerabilities, mostly old versions from training data (secondhand, via
[[withgauge-serve-markdown-to-ai-agents-2026]]). A stale version means a
broken build or a security warning, which costs you the pick even when
the agent chose you. Near the top of each docs page, and of its Markdown
copy, state:

- [ ] Current version and release date.
- [ ] The exact install command, ready to copy (no `$` prompt, no `\`
      line continuations).
- [ ] Removed or renamed APIs, each with its replacement, so the agent
      stops writing code that no longer works.
- [ ] The official product name you want the agent to repeat.
- [ ] A link to your docs map (`/llms.txt`). A Mintlify benchmark cited by
      the same source found a per-page link cut agents' missing-page
      errors per task from 2.23 to 0.11 (see [[llms-txt]]).
- [ ] Canonical URL and update date, even on pages that document no
      package, so the agent can judge freshness.

Keep the facts identical to the HTML page; Markdown may change format,
not claims. Start with the pages agents request most in your logs, which
may not be your top human pages. Pairs with points 2 (stale training data)
and 3 (an unattended getting-started path).

## 13. Get into the project the agent is reading: platforms, templates, partners

Claude Code reads the repo before it picks, and over 70% of its tool calls
are file reads; it went online in only 3% of 2,877 runs
([[tryprofound-how-claude-code-recommends-developer-tools-2026]]). Its
reasons are mostly tied to what's already in the project, and it often
cites a platform's marketplace or a partner's recommendation (Vercel
Marketplace → Neon/Upstash; Anthropic's recommendation → Voyage AI).

- **Be in the marketplaces of the platforms your buyers deploy on** (Vercel,
  Cloudflare, Netlify, Supabase, AWS) with a one-click or auto-wired
  integration. The agent repeats "connects automatically" as a reason.
- **Get into starter templates and boilerplates** for the stacks you
  target. The template a project started from is one of the things the
  agent reads.
- **Earn partner recommendations** from the model vendor and from
  adjacent vendors already in the stack (docs pages that say "we
  recommend X for Y").
- **Write prompts that ask for a choice when you test.** Prompts that ask
  the agent to pick, name a product type, or need an outside service are
  the ones that produce picks; generic "add X" prompts often produce custom
  code or no pick.
- **Check what the agent remembers** by asking it directly what it knows
  about your product and features. Memory is slow to change; the project
  route is faster.

This is the soft, business-development version of point 10's hardcoded
integrations. It applies most to Claude Code; Codex reads and links the web
far more (external links in 377 of 555 December answers vs. 27 for Claude
Code, [[amplifying-codex-vs-claude-code-december-2026]]), so point 6's
comparison-page lever matters more there.

## See also

- [[ai-coding-agent-tool-selection]] — the underlying concept and study
  data this playbook is built on.
- [[optimizing-for-the-agentic-web]] — the general agent-readiness
  playbook (unblocking, parseable content, operable interfaces,
  protocols) that this coding-agent version builds on.
- [[docs-over-mcp]] — serving documentation as an agent-callable tool
  (expanded form of point 11).
- [[llms-txt]] — the docs map and Markdown page versions the version note
  (point 12) sits alongside.
- [[withgauge-serve-markdown-to-ai-agents-2026]] — source of the
  version-note tactic (point 12).
- [[generative-engine-optimization]] — the broader GEO/AEO discipline;
  this playbook is its coding-agent-specific, tool-vendor-facing
  counterpart to [[geo-content-optimization-tactics]].
- [[amplifying-codex-vs-claude-code-picks-2026]] — the cross-agent
  study behind the per-agent measurement and parent-company-affinity
  guidance in point 7.
- [[amplifying-claude-code-picks-fable-2026]] — the newer-model study
  behind the deferred-buy (point 8) and bundling (point 9) tactics.
- [[amplifying-claude-code-hardcoded-vendors-2026]] — the leaked-source
  analysis behind the hardcoded-integration awareness tactic (point 10).
- [[writing-effective-agents-md-files]] — the sibling playbook for
  instructing an agent's behavior inside your own repo, rather than
  getting your product chosen by an agent working in someone else's.
- [[github-repo-optimization-checklist]]: making the product's public
  repo findable by developers in GitHub search, on topic pages and in
  Google. It complements point 2 (training-data presence) and point 3
  (a scriptable quickstart).
- [[amplifying-state-of-web-search-agents-q4-2026]]: coding agents'
  search-API picks vs. measured accuracy, and how benchmark pages
  steer them (2026-12-14).
- [[mintlify-who-reads-developer-docs-2026]]: which agents read
  developer docs (2026-12-14).
- [[amplifying-codex-vs-claude-code-december-2026]]: December rerun; parent-company affinity fading, PostHog still winning flags (points 7 and 9).
- [[tryprofound-how-claude-code-recommends-developer-tools-2026]]: the project-first, partner-steered pick behind point 13.
