# New section draft: "How to monitor agent behavior against a baseline"

**Page:** https://launchdarkly.com/blog/ai-agent-observability-and-monitoring/
**Suggested placement:** right after "How to monitor AI agents in production" and before "How to identify an agent failure". The baseline is what makes the identify step possible, and the alert closes with a pointer to the existing intervene section. Renumber the table of contents (00–05).
**Length:** about 750 words.

---

## How to monitor agent behavior against a baseline

An agent baseline is the normal range of behavior for one AgentControl config variation: how many tokens the variation uses, how long it takes, how often it errors, which tools it calls, and what data those tools reach. Set a separate baseline for each variation, because a new prompt, model, or tool list changes what normal looks like. Then alert when live behavior leaves that range, so your team hears about a drifting agent before your users do.

### Set a baseline for each config variation

The AgentControl [**Monitoring** tab](https://launchdarkly.com/docs/home/agentcontrol/monitor) breaks out every metric by variation for the selected config and environment. Its charts cover tokens, satisfaction, generations, time to generate, time to first token, error rate, and cost.

To set a baseline for a variation:

1. Open the config, select the **Monitoring** tab, and pick your production environment and a date range when the variation was healthy.
2. Filter by context kind if different populations behave differently, for example free and enterprise accounts. A single baseline that blends them hides drift in the smaller group.
3. Record a typical range for each metric, not a single average. Agent traffic follows daily and weekly cycles, so a p95 latency that's normal at peak can look like a regression overnight.
4. Click **Export data as CSV**, or pull the same numbers from the [metrics-by-variation REST endpoint](https://launchdarkly.com/docs/api/agentcontrol/get-agent-config-metrics-by-variation), and store the baseline next to the variation it describes.
5. Set a new baseline whenever you publish a new variation. A candidate variation has no history yet, so during a gradual rollout, compare it against the current variation's baseline.

The **Monitoring** tab shows only what your application records with the AI SDK's `track` calls. If a chart shows "No data" for a variation, that variation isn't instrumented. It doesn't mean the variation is idle.

### Track tool calls and data access

Token and latency baselines can miss changes in behavior. An agent can stay inside its cost and latency range while it calls a different tool, calls the same tool far more often, or pulls data it never needed before. Tool activity is where that kind of drift shows up first.

- **Count tool calls per variation.** Record each invocation with the AI SDK tracker's tool-call method (`trackToolCall` in Node.js, `track_tool_call` in Python). The turnkey Node.js AI SDK records tool-call events automatically. LaunchDarkly aggregates [tool call events](https://launchdarkly.com/docs/home/agentcontrol/agent-graphs#track-tool-usage) in the **Monitoring** and **Graph** views.
- **Compare the tools an agent calls with the tools it's allowed to call.** In AgentControl, you [attach tools](https://launchdarkly.com/docs/home/agentcontrol/tools) from the shared tools library to a specific variation. That attached list is the variation's expected tool set. A call outside that set, or a sharp change in how often one tool runs, is a departure worth investigating.
- **Trace data access with LLM observability.** With the Observability plugin in place, [LLM spans](https://launchdarkly.com/docs/home/observability/llm-observability) record tool names, arguments, and results, and each conversation summary breaks tool calls down by tool. Filter traces by config key or variation to see which records, documents, or APIs a variation's tools reached.
- **Keep sensitive data out of your baseline.** Content capture is on by default, so tool arguments and results can include personal data. If you turn content capture off, spans still keep tool names, token usage, duration, and the config and variation keys. That's enough to track which tools ran without storing what they returned.

### Alert when an agent departs from its baseline

[Observability alerts](https://launchdarkly.com/docs/home/observability/alerts) turn a baseline into a signal. Create one from **Observability** > **Alerts**, choose a source such as traces, logs, or observability metrics, and add filters for your production environment and the config you're watching. The two trigger types fit two kinds of baseline:

| Trigger type | How it uses the baseline | Use it for |
|---|---|---|
| Constant | Fires when a value crosses a fixed threshold you set, such as Above or Below. You can add a separate warning threshold. | Hard limits: error rate, cost per window, any call to a tool the variation should never use |
| Anomaly | Forecasts the expected range from recent history, adjusting for daily and weekly cycles, and fires when the latest value falls outside that range at the confidence level you choose | Drift that has no fixed number: tool-call volume, token use, latency that follows traffic |

A few settings decide whether an alert catches a real departure or just adds noise:

- **Group by** an attribute, such as the tool name, where the source supports grouping. Each tool then gets its own series, and a spike in one tool doesn't get lost in the total.
- **Alert window** and **Cooldown** should match how quickly the agent's traffic arrives. Short windows alert faster, and longer windows smooth out noise.
- **Evaluation delay** waits for late-arriving data before the alert evaluates, so a slow batch of spans doesn't hide a real spike.
- **Notifications** can go to email, Slack, PagerDuty, incident.io, Jira, or a webhook. If you use Vega, turn on **Auto remediation** so Vega starts investigating as soon as the alert fires.

Each alert needs a response prepared before it fires. An observability alert can act as the source for an adaptive trigger that serves a predefined variation, which is covered in the intervene section below. Adaptive triggers evaluate their source across the whole environment, so filter the alert to the config you mean to protect.

---

## Optional add-ons

**Key takeaways bullet** (if you want the new section reflected up top):

- Set a baseline for each config variation, covering tokens, latency, errors, cost, and tool calls, and alert when live behavior falls outside it rather than waiting for a fixed failure.

**FAQ entries** (fit the existing FAQ block):

**What is agent behavior monitoring?**
Agent behavior monitoring is tracking an AI agent's actions, tool use, and outcomes against a baseline so a team can see when its behavior changes. Teams record each config variation's normal tokens, latency, errors, and tool calls, then alert when live traffic departs from that range, which catches drift that service-health checks miss.

**What is a baseline for an AI agent?**
An AI agent baseline is the normal range of behavior for one config variation, including token use, latency, error rate, cost, and which tools the agent calls. Teams compare live traffic against that range and alert when behavior departs from it, which catches drift that a fixed threshold can miss.

---

## Notes for review

- **Docs sources checked (2026-12-11):** Monitor configs, Observability alerts, LLM observability, Tools, Agent graphs (Track tool usage), Tracking AI metrics / AI SDK references, Adaptive triggers (threshold settings), and the AgentControl metrics-by-variation API.
- **Two claims to confirm with Product before publishing:**
  1. That tool-call counts show on the **Monitoring** tab for every config, not just agent-graph configs. The docs mention them only on the Agent graphs page ("Graph and Monitoring views").
  2. That alerts can be grouped by tool name on the traces source. The docs say "Group by" isn't available for every source, which is why the draft says "where the source supports grouping."
- **Anomaly vs. hosted metrics:** the adaptive-trigger docs say anomaly thresholds aren't available for LaunchDarkly hosted metrics, only constant ones. The draft points anomaly alerts at telemetry sources (traces, logs, observability metrics) to stay clear of that limit.
- **Data access** has no dedicated feature in the docs. The draft covers it through tool calls (tools "retrieve data or take actions") and the tool arguments and results in LLM spans. Don't describe it as a separate data-access audit feature.
- **Wiki guidance applied:** a definitional answer in the first sentence and one idea per H3 ([[chunkability]]); every passage names the product and tab instead of saying "it" or "as mentioned above", so each one makes sense on its own ([[ai-search-reranking-pipeline]]); steps kept under one heading, and the table states what it compares ([[chunkability]]); specifics over adjectives ([[writer-checklist-blog-posts]]). The H2 uses the post's "How to …" pattern rather than a question, to match the other H2s.
