---
type: source
tags: [aeo]
date_published: 2026-12-11
date_ingested: 2026-12-16
origin: raw/studies/peec-ai-pricing-contradictions-2026.md
---

# Why Pricing Accounts for 38.5% of Contradictions in AI Answers (Peec AI)

**Citation:** Konitzny, David. "Why pricing accounts for 38.5% of
contradictions in AI answers." Peec AI Blog, 2026-12-11.
https://peec.ai/blog/pricing-contradictions

## Data / method

- ~50,000 claims with a verdict, about 2,000+ brands, from Peec's
  fact-checking feature, Oct–Nov 2026. Platforms: ChatGPT, Gemini,
  Perplexity, Google AI Mode, Google AI Overviews, Claude Sonnet 5.
- **Facts** are statements companies enter about themselves. **Claims** are
  individual statements extracted from AI answers to prompts the company
  selected for fact-checking. Each claim is marked supported or
  contradicted against the facts; claims no fact speaks to get no verdict
  and aren't counted.
- Metrics: share of contradictions by topic; contradiction rate per topic
  (contradicted ÷ claims with a verdict); and an observed-vs-expected ratio
  per platform that corrects for each platform's topic mix.

## Rigor

**3/5.** Large sample with clear definitions and a mix correction for
the platform comparison. But a "contradiction" only means the claim
conflicts with what the company says, not that it's wrong. Companies
choose both the facts and the prompts, and pricing facts are easy to
write down, so pricing is likely over-checked. Peec sells the tool, and
each section ends in a Peec how-to. No significance testing.

## Key takeaways

- **Pricing is 38.5% of all contradictions**, ahead of features &
  capabilities (11.5%) and services & processes (6.9%).
- **Pricing also has the highest rate:** 6.06% of checked pricing claims
  contradict a company fact, vs. 2.36% for services and 1.35% for features
  (features are high-volume, low-rate).
- **Every platform gets pricing wrong 2.4–3.1x more often than other
  facts.** Pricing vs. non-pricing rates: ChatGPT 4.28% / 1.44%, Gemini
  5.44% / 2.28%, Perplexity 6.17% / 2.17%, AI Mode 6.83% / 2.72%, Claude
  Sonnet 5 7.21% / 2.32%, AI Overviews 7.58% / 3.13%.
- **After the mix correction:** ChatGPT did better than expected on both
  pricing and other facts. Claude Sonnet 5 had a pricing-specific problem.
  Perplexity did slightly better on pricing than on other facts. Gemini,
  AI Mode and AIO were about equally (in)accurate on both.
- **By price type:** subscription/plan pricing is 39.3% of pricing
  contradictions (rate 7.87%); fees & commissions 15.0% (10.92%); "free"
  statements 13.9% (2.58%); product/list prices 10.2% (12.15%, the highest
  rate). Subscription-plan contradiction rates: ChatGPT 5.83%, Gemini
  7.53%, Perplexity 7.95%, AI Mode 8.19%, AIO 10.53%, Claude Sonnet 5
  11.49%.
- **What the contradictions look like:** 41.1% contain a number the
  company's facts don't; 33.6% have no number (e.g. says a fee applies or
  something is free); **16.4% have the right number attached to the wrong
  plan, interval or condition**; 8.9% name an amount where the company
  publishes none. No direction bias: 21.9% too low, 19.3% too high.
- **Concentrated:** about 1% of pricing facts produce 27.5% of pricing
  contradictions. These are facts with thresholds, conditions or several
  plans (transaction fees above a payment threshold, monthly account
  charges, "we don't publish list prices"), some contradicted 50% of the
  time.
- **Fixes:** state each plan's name, price, billing interval and inclusions
  together in one place on one canonical pricing page; state conditions
  (what's free, which fees apply) as clearly as amounts; remove or update
  stale pricing pages, help articles and announcements; request
  corrections on third-party listings, resellers and review sites; recheck
  over the following weeks.

## Conflicts and agreement

- **Agrees** with [[tryprofound-where-inaccurate-ai-claims-come-from]]
  (pricing is 12% of claims but 24% of inaccurate ones), from a different
  vendor and method. Both put ChatGPT among the most accurate platforms;
  Profound ranks Copilot worst (not in Peec's set) and Claude mid-pack,
  while Peec finds Claude Sonnet 5's problem is specific to pricing.
- Extends [[ai-pricing-visibility-audit]] and [[saas-pricing-page-checklist]]
  with the "right number, wrong plan" failure mode and the fix of stating
  plan, price and interval together.

## Pages updated

- [[ai-pricing-visibility-audit]]
- [[saas-pricing-page-checklist]]
