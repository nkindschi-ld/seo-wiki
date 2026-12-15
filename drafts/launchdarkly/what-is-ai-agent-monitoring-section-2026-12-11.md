# New section draft: "What is AI agent monitoring?"

**Page:** https://launchdarkly.com/blog/ai-agent-observability-and-monitoring/
**Placement:** directly under Key takeaways, before "How to monitor AI agents in production".
**Unchanged:** title tag ("AI Agent Observability: Monitoring in Production | LaunchDarkly") and H1 ("AI agent observability and monitoring: Identify, intervene, verify").

---

## What is AI agent monitoring?

AI agent monitoring is the continuous tracking of an agent's latency, errors, tool success, cost, and output quality in production. Teams record these measures for every run, tagged with the AgentControl config and variation that served it, and compare them against a baseline so they see when an agent's behavior changes before users report it.

Monitoring shows that an agent's behavior changed, while observability uses traces, logs, and evaluations to explain why.

---

## Notes for review

- **Definition:** 55 words. It names the five measures in the same order and wording the post already uses in "Operational and outcome measures" (latency, errors, tool success, cost) plus output quality.
- **Distinction line:** matches the post's existing FAQ answer and body copy ("Monitoring reveals that behavior changed"; traces, logs, and evaluations reconstruct the run), so the new section and the FAQ don't contradict each other.
- **Product naming:** uses "AgentControl config" to match the post. "AI Configs" doesn't appear in the body text.
- **Table of contents:** if the post's TOC numbers its sections, add this H2 and renumber. The baseline-section draft from earlier today (`agent-observability-baseline-section-2026-12-11.md`) also renumbers the TOC, so if both ship, renumber once for both.
- **Wiki guidance applied:** a question H2 with a self-contained, answer-first 40–60 word definition, so the passage can be quoted on its own ([[chunkability]]).
