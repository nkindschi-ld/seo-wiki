---
type: playbook
tags: [seo, aeo]
updated: 2026-12-23
---

Why / when to use this: use when setting up or refreshing recurring
stakeholder/client reporting — turns scattered tool data (GSC, GA4,
rank tracking, AI Visibility, backlinks, site audit) into one
consistent, business-facing narrative. Reporting now explicitly
includes AI-search performance alongside traditional metrics, not as a
separate initiative.

## What an SEO report is now

"An overview of selected metrics that illustrate a website's
performance in regular search **and** AI search" — AI Visibility (a
1-100 score, brand mentions, citation counts) is a standard reporting
section in current practice, not optional or experimental.

## Metrics to include

- Organic clicks (traffic from search results)
- AI Visibility score, brand mentions, and citation counts
- Click-through rate (CTR)
- Conversion rate
- Keyword rankings
- Backlinks and referring domains
- Site health / technical indicators

## Data sources, mapped to metric

- **Google Search Console** (Performance > Search Results) — organic
  clicks, average CTR, page-level export.
- **GSC Generative AI Performance Report** — impressions from AI
  Overviews and AI Mode, by page, country, date and device
  ([[google-generative-ai-performance-report]]). Rolling out gradually,
  so not every property has it yet.
- **Bing Webmaster Tools AI Performance Report** — citations (not
  clicks) in Copilot and Bing AI summaries, with grounding queries and
  citation share ([[bing-ai-performance-report]]). Don't add its
  citations to Google's impressions; they're different units.
- **AI Visibility tooling** — AI Visibility score, brand mentions,
  citation counts for engines with no first-party report (ChatGPT,
  Claude, Gemini, Perplexity). How to measure these and what the numbers
  can show: [[ai-visibility-measurement-methodology]].
- **Google Analytics 4** (Reports > Engagement > Landing page, filtered
  to organic) — conversions.
- **Organic Traffic Insights** (or equivalent) — de-anonymizes
  "not provided" keyword data by page.
- **Rank/position tracking** — weekly automated ranking updates. Since
  2026-09-13, scraped rank data can contain silently poisoned SERPs; see
  "Before reporting a ranking drop" below and [[serp-poisoning]].
- **Backlink tooling** — referring domains, new/lost backlinks,
  Authority Score/Domain Rating trend.
- **Site audit tooling** — crawlability, performance, and UX health
  across 100+ technical factors.

## Report structure

Executive summary → traffic overview → AI Visibility data → keyword
performance → conversions and ROI → backlink analysis → content
performance → technical health status → recommended actions.

## Post-click journey: show where organic visits convert or drop off

Per [[sej-track-user-journey-ga4-2025]] (practitioner how-to, no data):
traffic-only reporting stops at Impression → Click. To tie SEO to revenue,
report the rest of the journey too: Landing → Engagement → Micro-conversion →
Conversion/Drop-off. That turns "traffic grew" into "we removed friction at
step X and gained Y conversions."

1. **Build a GA4 Funnel Exploration** (Explore → Funnel exploration) with an
   **Organic traffic** segment in Segment Comparisons.
2. **Use an open funnel** if visitors can enter partway, e.g. landing
   straight on a product page. A closed funnel assumes everyone starts at
   step 1, which rarely fits organic landings.
3. **Define steps from custom events** (signup, CTA click, demo request)
   built in GTM and QA'd before use, not only GA4's default events.
4. **Break down by device first** (the most common source of friction), then
   by country. A gender breakdown requires Google Signals.
5. **Triage drop-offs three ways:** largest absolute user loss, highest
   percentage drop between steps, and biggest revenue impact. The step
   closest to conversion often matters more than the highest-volume step.
6. **Save it as a custom report** (Reports → Library → new Blank collection →
   topic → drag the exploration in → Save → Publish) so it sits in the left
   nav and gets checked every period. Use short, descriptive names.

Funnel Exploration measures a path you define. To discover the paths people
actually take (e.g. what MoFu readers do next), use Path Exploration; see
[[keyword-mapping-and-cannibalization]]. To see how AI-referred visitors
behave after the click, build the same funnel on an AI-referral segment
using the regex in [[seoclarity-track-ai-search-traffic]] (wiki synthesis).

## Tie organic to pipeline (B2B)

Agency practice from [[enlimited-b2b-seo-strategy-2026]],
[[deltavdigital-b2b-seo-strategy-2026]], [[curiodigital-b2b-saas-seo-2026]]
and [[perceptric-b2b-saas-seo-2026]]. They agree on the approach; none
shows that it improves results.

1. **Set the target backward from revenue.** New customers needed ÷ close
   rate = opportunities. Multiply by organic's share. Example: 24 customers
   at a 25% close rate is 96 opportunities, so a one-third share is 32.
2. **Agree on two definitions with sales first.** *Organic-sourced* deals
   start with an organic visit. *Organic-influenced* deals touch organic
   content at some point before closing. Report both, separately.
3. **Save the first landing page and lead source in the CRM** on every form.
4. **Report by page type** (solutions, integrations, comparisons, blog),
   using URL folders.
5. **Use two layers.** Leadership: pipeline, closed revenue, cost against
   paid. The SEO team: rankings, impressions, AI citations, conversion
   paths.
6. **Set expectations by phase.** Rankings, impressions and AI citations
   come first; pipeline follows. Enlimited's estimate for pipeline is
   six to 12 months, with no data behind it.
7. **Add "How did you hear about us?" to demo forms.** It catches some AI
   and word-of-mouth influence that analytics misses.

**Limits:** influenced pipeline shows contact, not cause, and it grows with
the amount of content you publish. Form data also undercounts B2B buyers:
only 35.2% use their real details
([[b2b-buyer-journey-and-ai-search]]).

## Before reporting a ranking drop

Since late September 2026, Google has been serving some rank-tracker
requests complete-looking SERPs with most of the usual sites swapped out
([[nozzle-poisoned-google-serps-2026]]: 8.0% of SERPs since Sep 13; a
tracked site falls out of the top 10 on 58.6% of them). Check before
explaining a drop:

1. **Compare against the keyword's usual page-1 sites over prior weeks,**
   not just last week's or yesterday's SERP, which may be poisoned too. If
   most of the usual sites vanished at once, suspect the data, not the
   site.
2. **Give it about three days.** 77.9% of poisoned SERPs are back to
   normal within three days. A real ranking change persists.
3. **Confirm in Search Console.** If impressions and clicks for the
   query or page are steady, nothing happened to the site.
4. **Note the higher-risk segments:** "near me" and long-tail queries,
   legal and home-services keywords, and markets like Australia, India and
   Canada.

If a drop fails these checks, report it as a data anomaly, not a loss.

## Before reporting an organic traffic decline: benchmark it, then explain it

A falling organic line is now the normal case, so report it against a
benchmark rather than against 2024. Same-site data from 554 small and
mid-sized websites ([[usermaven-organic-search-traffic-benchmark-2026]],
same six autumn weeks in 2024, 2025 and 2026):

| Where a site stands | 2025 → 2026 | 2024 → 2026 |
|---|---|---|
| Worst tenth | lost >69% | lost >83% |
| Worst quarter | lost >47% | lost >62% |
| **Median** | **−19%** | **−28%** |
| Best quarter | +7% or better | +7% or better |
| Best tenth | +51% or better | +64% or better |

- **Frame it as position, not loss.** "We lost 15% year over year; the
  median site lost 19%" is a better-than-typical result. A one-year loss
  above ~47% is worst-quarter territory and needs its own explanation.
  Sites that relied on search for more than half their traffic lost 45%;
  B2B SaaS sites lost 41% (only 30 sites, so a weak comparison).
- **Don't promise AI referrals will replace it.** Sites gained about 2
  recognized AI visits per 100 search visits lost, and AI visits barely
  grew from 2025 to 2026. Report AI referrals as their own small line and
  judge them by leads and signups, not visit growth.
- **Show the channel mix, not only totals.** Total sessions at the median
  site rose 9% while organic fell 28%, because direct grew 45% (direct's
  share went from 38% to 59%). A flat total can hide a shrinking largest
  known source.
- **Explain direct with care.** Some of it is AI and social traffic that
  analytics can't attribute: GA4 credited Claude for 0 of 63 test sessions
  and Slack and Vimeo for none ([[sparktoro-dark-traffic-study-2026]]).
  But direct grew *least* at sites that lost the most search, so don't
  claim lost search visits are simply showing up as direct.
- **Run the five diagnostic checks before naming a cause** (from the same
  source): impressions vs. clicks in Search Console (steady impressions
  with falling clicks point to SERP/AI answers; falling impressions point
  to rankings or demand); which pages lost (informational only vs.
  everything, including product and pricing); branded vs. unbranded clicks;
  drop dates vs. core updates and your own migrations; and the deep pages
  direct visitors land on.
- **Count results, not visits.** If the lost visits were quick-answer
  searches that never converted, the business cost is smaller than the
  visit count suggests. Pair the traffic line with organic signups or
  pipeline over the same period. See also [[aio-ctr-impact]] for
  AIO-specific CTR data and [[search-console-ai-visibility-analysis]] for
  Google's AI click data.

## Presentation best practices

- Use a logical structure aligned to business goals, not a raw metrics
  dump.
- Explain **why** a metric changed and what caused the movement — don't
  just report the delta.
- Keep a consistent cadence (weekly, monthly, or quarterly — monthly is
  most common).
- End on actionable positives and next steps, not just a list of
  problems.
- Use data visualizations to simplify complex or multi-metric sections.

## Automation

Drag-and-drop/widget-based reporting tools can pull from multiple data
sources into one dashboard, schedule automated report generation, and
handle recurring email delivery — worth setting up once cadence and
structure are settled, rather than rebuilding the report manually each
period.

## Checklist

- [ ] Report includes both traditional metrics and AI Visibility
      metrics.
- [ ] Structure follows: summary → traffic → AI visibility → keywords →
      conversions/ROI → backlinks → content → technical health →
      actions.
- [ ] Each significant metric change has a stated cause, not just a
      number.
- [ ] Conversions section includes a saved GA4 organic funnel (open
      funnel, custom-event steps) with the biggest drop-off step named.
- [ ] For B2B: organic-sourced and organic-influenced pipeline are reported
      separately, using definitions agreed with sales.
- [ ] Any ranking drop was checked against the keyword's multi-week
      history and Search Console before reporting (rules out
      [[serp-poisoning]]).
- [ ] AI visibility is reported as presence/share over a period (per
      engine), not single-run screenshots or "ranked #1 in ChatGPT".
      Exact AI answers almost never repeat day to day; leaders do
      persist ([[ai-answer-volatility]]).
- [ ] Any organic traffic decline is placed against a benchmark (e.g. the
      median −19% one-year change in
      [[usermaven-organic-search-traffic-benchmark-2026]]) and shown next to
      the channel mix and conversions, not only as a raw delta.
- [ ] AI visibility changes are judged against the tracker's minimum
      detectable change: at 20 questions, ~18 points for a brand named
      in 20–40% of answers, ~31 if the question list changed
      ([[ranqo-ai-visibility-score-measurement-2026]]). Model, search or
      prompt-instruction changes are marked as trend breaks.
- [ ] Mentions per prompt are the AI trend line, citations the
      diagnostic, with a dated engine-update changelog on the chart
      ([[growth-memo-citation-churn-2026]]).
- [ ] AI referrals are compared like weekday to like weekday, and
      `utm_source=chatgpt.com` counts are described as clicks on links
      ChatGPT showed, not citations
      ([[watanabe-utm-source-chatgpt-tag-2026]]).
- [ ] Report ends with recommended next actions, not only problems.
- [ ] Cadence is fixed and consistent across reporting periods.
- [ ] Automated/scheduled delivery set up if this is a recurring
      report.

## See also

- [[generative-engine-optimization]] and [[ai-visibility-correlation-factors]]
  — background on what AI Visibility metrics actually measure.
- [[ai-visibility-measurement-methodology]] — the first-party Google and
  Bing AI reports, how to estimate visibility on engines with no native
  report, and the limits of both.
- [[ai-answer-volatility]] — why AI visibility needs window-based
  measurement.
- [[search-console-ai-visibility-analysis]] — Google's own AI-feature
  clicks, CTR, query groups and impression share, for the AI Visibility
  section.
- [[seo-competitive-analysis]] — competitor benchmarking data that can
  feed into the same report.
- [[keyword-mapping-and-cannibalization]] — the keyword-ranking data
  source for the keyword-performance section.

- [[serp-poisoning]] — why scraped rank data since Sep 2026 can show
  fake drops.
- [[sej-track-user-journey-ga4-2025]] — source for the post-click GA4
  funnel section.

See [[semrush-seo-report]] for the full source writeup, and
[[nozzle-poisoned-google-serps-2026]] for the rank-drop check.
- [[usermaven-organic-search-traffic-benchmark-2026]] — same-site organic benchmark (2024–2026) and the five diagnostic checks.
- [[sparktoro-dark-traffic-study-2026]] — which platforms GA4 can't attribute (Claude, Slack, Vimeo, TikTok, DMs).
- [[ranqo-ai-visibility-score-measurement-2026]] — how large an AI visibility change must be before it's real.
- [[growth-memo-citation-churn-2026]] — mentions vs. citations as KPIs; weekday referral pattern.
- [[watanabe-utm-source-chatgpt-tag-2026]] — reading tagged ChatGPT traffic.
