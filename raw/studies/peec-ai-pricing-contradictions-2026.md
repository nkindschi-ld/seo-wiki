---
title: "Why pricing accounts for 38.5% of contradictions in AI answers"
author: David Konitzny
publication: Peec AI Blog
url: https://peec.ai/blog/pricing-contradictions
date_published: 2026-12-11
date_fetched: 2026-12-16
capture: full text via curl + stdlib HTML extraction (charts/images dropped)
---

# Why pricing accounts for 38.5% of contradictions in AI answers

Over 50,000 claims show what AI gets right and what it gets wrong.

PublishedDec 11, 2026

AuthorDavid Konitzny, GEO Researcher

CategoryResearch

Reading time14 min read

## Key takeaways

Here’s what Peec AI fact-checking data from October and November 2026 shows about contradictions in AI-generated answers:

- A contradiction means an AI-generated claim conflicts with a fact the company states about itself. That’s not necessarily an error, because claims are only compared with the company’s stated facts.

- Pricing accounts for 38.5% of all detected contradictions, ahead of features & capabilities (11.5%) and services & processes (6.9%).

- Pricing also has the highest contradiction rate: 6.06% of checked pricing claims contradict a company fact. Features rank high in volume but have the lowest contradiction rate (1.35%).

- On all major AI platforms, pricing claims contradict company facts 2.4 to 3.1 times more often than non-pricing claims.

- Pricing contradiction rates range from 4.28% for ChatGPT to 7.6% for AI Overviews.

- Subscription and plan pricing generates the most pricing contradictions (39.3%), but product and list prices have the highest rate of contradictions (12.15%).

- About 1% of pricing facts account for 27.5% of all pricing contradictions.

- Takeaway: A mention with a wrong price can hurt. To catch it, set up pricing facts per product or plan in Peec, check contradictions per platform, and fix the pages the platforms cite.

Introduction

When we evaluate performance in AI search, we usually look at brand visibility and source retrieval: how often a brand is mentioned and which pages the platforms cite. In both metrics, getting mentioned is a positive outcome. They don’t tell you whether the answer around that mention is correct, though.

A model can mention your brand in every answer and still quote last year's price, attach a fee to the wrong plan, or say a paid feature is free. Your visibility goes up, and the buyer leaves with the wrong information. Because more and more buyers settle questions about price and plans directly in ChatGPT, Gemini, or Claude (often without visiting your website), a wrong answer reaches your customer before your pricing page does.

To see how often this happens, I analyzed around 50,000 claims about more than 2,000 brands from Peec AI fact-checking data from October and November 2026. The question: which types of company information do AI answers contradict most often? Pricing came out on top by a wide margin, so the rest of this article focuses on why.

1Fact-checking

## How fact-checking in Peec works

The Fact-checking tab in Peec AI listing claims that contradict the brand's facts, with the selected claim's fact, verdict, prompt and sources in a side panel

Fact-checking is part of brand perception in Peec. It works with two lists:

- Facts are statements a company makes about itself, for example "The smallest package is called Starter and includes 50 prompts." Companies add their facts in their Peec project settings one by one, by CSV upload, or by letting Peec Agent draft them from the company website for review.

- Claims are the individual statements AI platforms make about a brand, extracted from answers to the prompts selected for fact-checking. One answer usually contains several claims. A sentence naming a starting price, an integration, and a customer count contains three claims, and each can be right or wrong on its own.

Each claim is evaluated against the company's facts and gets one of two verdicts:

- Supported when a fact confirms the claim. Example: "Peec AI's published Starter plan includes 50 prompts" is supported by the fact above.

- Contradicted when the claim conflicts with a fact.

A claim that none of the facts speaks to doesn’t get a verdict and isn’t counted in this analysis.

### A contradiction is not the same as an error

Peec does not decide what’s true about a company. That’s left up to companies themselves. Facts are what the company says about itself, and a contradiction means the answer says something other than that stated position. In most cases the company is right, because it knows its own prices. But not always: a fact can be outdated, or the answer can quote a real price from a source the company doesn't control.

In one example from the data, a company stated that it does not publish list prices. When an AI-generated claim mentioned a specific amount, it was classified as contradicted. That amount may well exist somewhere, for example on a reseller page. But the claim still conflicts with how the company presents its pricing. That is what this analysis measures: inconsistencies between AI answers and company-provided facts.

### The numbers used in this article

- Share of contradictions: Of all contradicting claims, the percentage that falls into a category like pricing or features. It shows which topics most contradictions come from.

- Contradiction rate: Of all claims in a category that received a verdict (supported or contradicted), the percentage that contradicts a company fact. It shows how likely a single claim in that category is to conflict with what the company says.

- Observed vs expected contradictions: Used for the platform comparison and explained in that section.

Our data is taken from around 50,000 claims with a verdict in Peec, across more than 2,000 brands, collected in October and November 2026. The platforms tracked are ChatGPT, Gemini, Perplexity, Google AI Mode, Google AI Overviews, Claude Sonnet 5.

2Prevalence

## Pricing accounts for nearly 40% of all detected contradictions

When I grouped contradictions by topic, pricing and cost-related information accounted for 38.5% of all detected contradictions. The two other major topics were:

- Features & capabilities (11.5% of contradictions)

- Services & processes (6.9% of contradictions)

Bar chart of the share of all contradictions by topic: pricing 38.5%, features 11.5%, services 6.9%

A large share alone doesn't mean that pricing is harder for AI platforms. A category with more checked claims produces more contradictions, even at the same error rate. Price is one of the most common things buyers ask AI about, and companies tend to set up many pricing facts because prices, plans, and fees are concrete and easy to write down. So pricing could account for an outsized volume simply because more pricing claims get checked.

That's why I also compared the contradiction rate within each category to see the share of checked claims showing a mismatch in that group.

Contradiction rate per category: pricing and costs 6.06%, services and processes 2.36%, features and capabilities 1.35%

This distinction matters most for features and capabilities. The category accounts for a large share of all contradictions but has the lowest contradiction rate of the topics shown here (1.35%). Its position in the ranking comes from the large number of feature-related claims. Per claim, features are rarely contradicted.

Pricing is different. It has both the largest share of contradictions and the highest contradiction rate (6.06% of all pricing claims). Pricing claims are frequent, and a single pricing claim is also the most likely to conflict with what the company says.

3Platforms

## Pricing contradictions differ considerably between AI platforms

Next, I checked whether the higher contradiction rate for pricing holds across AI platforms or is driven by platforms’ individual peculiarities. For each platform, I compared the contradiction rate of pricing and non-pricing claims.

The pattern is consistent: on the major platforms in the dataset, pricing claims contradicted company facts 2.4 to 3.1 times more often than non-pricing claims. The problem shows up on every platform, though the differences between platforms are considerable.

Bar chart of pricing and non-pricing contradiction rates by AI platform: ChatGPT 4.28% and 1.44%, Gemini 5.44% and 2.28%, Perplexity 6.17% and 2.17%, Google AI Mode 6.83% and 2.72%, Claude Sonnet 5 7.21% and 2.32%, Google AI Overviews 7.58% and 3.13%

ChatGPT has the lowest pricing contradiction rate (4.28%) among the broadly covered platforms. Gemini, Perplexity, Google AI Mode, and Claude Sonnet 5 fall in between, and Google AI Overviews has the highest rate at 7.58%.

These raw rates have one limitation. All platforms answer the same tracked prompts, but they emphasize different facts in their answers. One platform may mention a brand's prices in most answers, another may talk mostly about features. Because some fact categories are contradicted far more often than others, a platform whose answers lean toward difficult categories gets a higher contradiction rate without being less accurate.

To correct for this, I calculated an expected number of contradictions for each platform. For every fact category, I took its contradiction rate across all platforms. A platform's expected number is what it would get if its claims in each category contradicted company facts at those cross-platform rates. Comparing observed with expected contradictions gives a ratio: below 1.0 means the platform's claims contradict company facts less often than other platforms' claims in the same categories, above 1.0 means more often.

This adjusted comparison shows differences that the raw rates hide:

- ChatGPT contradicted company facts less often than expected for both pricing and non-pricing facts, with little difference between the two.

- Claude Sonnet 5 was further above expectations for pricing than for other company facts. This platform has a specific problem with prices.

- Perplexity showed the opposite pattern and did slightly better relative to expectations on pricing than on non-pricing facts.

For Gemini, Google AI Mode, and Google AI Overviews, the ratio was about the same for pricing and non-pricing facts. Their pricing accuracy is in line with their accuracy overall, with the higher raw contradiction rates reflecting the fact that pricing is harder for every platform.

What this means for you: If you only check one platform, you’ll get a skewed picture. A brand that looks fine in ChatGPT can still be misquoted in AI Overviews. In Peec, review contradicted pricing claims per platform, and start with the platforms your buyers actually use.

4Price types

## Subscription plans generate the most contradictions, but list prices have the highest contradiction rate

To understand the distribution within pricing, I split pricing facts into subcategories: subscription and plan pricing, fees and commissions, product and list prices, statements about free products or services, and other pricing conditions.

Subscription and plan pricing accounted for the largest share: 39.3% of all pricing contradictions, followed by fees and commissions (15.0%), statements about free products or services (13.9%), and product and list prices (10.2%).

The contradiction rate tells a different story. Product and list prices had the highest rate at 12.15%, followed by fees and commissions at 10.92%. Subscription and plan pricing reached 7.87%, while statements about free products or services had a considerably lower rate of 2.58%.

Bar chart of pricing contradictions by subtype, comparing each subtype's share of all pricing contradictions with its contradiction rate, from subscriptions (39.3% share, 7.87% rate) to shipping (3.9% share, 7.77% rate)

One possible explanation is that subscription pricing often combines several tiers, billing intervals, or conditions that have to be read together. The high rate for list prices shows that even plain monetary amounts are hard for LLMs to reproduce consistently. The low rate for statements about free products or services suggests that simple yes/no pricing statements are easier to get right than specific amounts (although the data doesn't establish a causal relationship).

Looking only at subscription and plan pricing, the platforms' contradiction rates were:

- ChatGPT: 5.83%

- Gemini: 7.53%

- Perplexity: 7.95%

- Google AI Mode: 8.19%

- Google AI Overviews: 10.53%

- Claude Sonnet 5: 11.49%

Bar chart of subscription pricing contradiction rates by AI platform, from ChatGPT at 5.83% to Claude Sonnet 5 at 11.49%

The observed vs expected comparison confirms the earlier pattern. ChatGPT stayed below the expected number of contradictions for subscription pricing, and Perplexity was slightly below as well. AI Overviews and Claude Sonnet 5 were substantially above.

What this means for you: If you sell subscriptions, start there. Models have to combine plan names, prices, billing intervals, and conditions, and a mistake in any one of them produces a contradiction. In Peec, set up one fact per plan that states the plan’s name, price, and billing interval together, for example "The Pro plan costs $X per month, billed annually." On your pricing page, state the same combination in one place, so models don't have to piece it together. Then review the contradicted claims from AI Overviews and Claude separately, since they diverge most from the other platforms.

5Causes

## Are LLMs inventing wrong prices, or misusing companies’ numbers?

After identifying the categories with the highest contradiction rates, I wanted to know what exactly differed between the claims and the facts. For each contradicting pricing claim, I compared the numbers in the claim with the numbers in the company fact it was checked against.

The contradictions fall into four groups:

- 41.1% contain numerical values that don’t appear in companies’ facts. These numbers conflict with the values companies list as facts about their brands.

- 33.6% contain no numerical value. The claim contradicts a pricing fact without naming an amount, for example by saying a service costs extra or is free.

- 16.4% contain a matching numerical value, but still contradict the fact. The claim has at least one number from the fact, usually attached to the wrong plan, interval, or condition.

- 8.9% name an amount where the fact doesn’t. The company fact doesn't contain a number, for example when the company doesn't publish list prices.

Bar chart of the types of pricing contradictions: different numbers 41.1%, claim without number 33.6%, matching number present 16.4%, fact without number 8.9%, with breakdowns for lower (21.9%) and higher (19.3%) numbers, additional costs (10.1%) and free or no fees (5.3%)

The largest group consists of claims with numbers that differ from the company fact.

You might expect LLMs to underestimate prices, since older prices and cheaper plans are easy to find online. The data doesn't show a strong bias in either direction, though:

- 21.9% of all pricing contradictions involved lower numerical values.

- 19.3% involved higher numerical values.

The difference is small, so mismatches go both ways. Brands can't assume AI makes them look cheaper — or more expensive — than they are. Check the direction of each contradicting price in Peec.

Claims without an amount are mostly about extra costs and free offers. Statements suggesting additional costs or paid services accounted for 10.1% of all pricing contradictions, and statements claiming that something was free or without fees accounted for 5.3%.

What this means for you: Getting the number right is only part of the job. A third of all pricing contradictions contain no numerical value at all. They are about whether something is free, whether fees apply, or what a plan includes. If your facts only list amounts, claims like these get no verdict in Peec and stay invisible to you and your team. Add facts in Peec for the conditions too: what is free, which fees apply, and what each plan includes. Make sure your pricing page states these conditions just as clearly.

6Same numbers

## The same numerical value can still result in a contradiction

My research showed that the largest share of pricing contradictions involves a number different from those contained in companies’ facts. This section looks at the 16.4% of cases where the number in the claim is right, and shows that a correct number can still lead to a wrong answer.

In these cases, a claim contains at least one number that also appears in the company fact it was checked against. In one example, the model stated the price of a company's Standard Plus plan but presented it as the price of the Standard plan. Here, the number was correct. The plan name, however, wasn’t. In other cases, models mixed up account types or added conditions (such as taxes or fees) that the company's facts didn't mention.

For a buyer, the result is the same as a wrong price. They expect to pay the amount for the plan that the model named. Here, the fix is different from the fixes for other contradiction problems. Updating the number on your pricing page won't help if the page doesn't tie each price clearly to its plan name, billing interval, and conditions.

Two illustrative examples of pricing context changing the meaning: a price stated for the Standard Plus plan that an AI claim attaches to the Standard plan, and a price that an AI claim describes as subject to additional taxes or fees

Contradictions are also heavily concentrated. The most frequently contradicted pricing facts, about 1% of all pricing facts analyzed, accounted for 27.5% of all pricing contradictions.

This 1% consists of facts such as transaction fees tied to specific payment thresholds, monthly account charges, statements about unpublished list prices, and subscription plans with very specific usage conditions. Some of these facts reached contradiction rates of 50%. The more conditions a pricing fact carries, the more likely it is to be contradicted.

What this means for you: You don't need to fix everything at once. In Peec, find the few pricing facts that collect the most contradicting claims. Then update the pages the platforms cite for those claims, usually your pricing page, help center articles, or third-party listings. For most brands, these facts are the ones with thresholds, conditions, or several plans involved.

7Implications

## What these contradictions reveal about AI search

One possible explanation for these patterns is the way LLMs retrieve and combine information from different sources. Pricing details are often spread across pricing overviews, product descriptions, help centers, and documentation. These pages may refer to different tiers, billing conditions, or product versions, which makes it harder for a model to tell which information applies to a particular claim.

The differences between platforms also suggest that the way information is retrieved, interpreted, and combined into an answer affects how often pricing contradictions occur. This analysis can't tell whether the differences originate in source retrieval, interpretation, or answer generation.

This raises several questions companies should ask themselves about how they communicate pricing:

- Are prices consistently tied to the correct products, plans, and billing conditions across the pages the company controls?

- Can LLMs tell subscription tiers apart when their names or features are similar?

- What happens when pricing differs between official websites, third-party platforms, and older sources?

These questions matter because pricing directly affects purchasing decisions. An answer that links a price to the wrong tier or adds fees that don't exist changes how a buyer evaluates a product, especially since buyers increasingly don’t navigate to companies’ pricing pages.

8Fixes

## What you can do about pricing contradictions

### In Peec

- Set up your pricing facts. Use one fact per product or plan with name, price, billing interval, and what's included. Add facts for fees, free offers, and conditions, not just amounts. If you don't publish list prices, set that up as a fact, too.

- Check the prompts where prices come up. Fact-checking only reads answers to the prompts you select for it. Include the questions buyers actually ask about cost, plans, and alternatives.

- Measure the right numbers. Track the contradiction rate of your pricing claims over time and per platform. Also watch the facts marked "Never comes up": that’s information the platforms aren’t passing on to their users at all.

- Trace each contradiction to its sources. Every claim lists the pages cited for it, the pages cited elsewhere in the answer, and the pages retrieved but not cited. Start with the pages cited for the claim.

### On your website and third-party sites

- Fix it at the source. On your own site, update or remove outdated pricing pages, help-center articles, and old announcements, and tie every price to its plan name and billing interval on one canonical pricing page. If the contradictions come from third-party sites such as comparison portals, review platforms, and resellers, request corrections there.

### Back in Peec

- Recheck. After a fix, watch whether the contradicting claims for that fact decrease over the following weeks.

9Conclusion

## Conclusion

Brand visibility and source retrieval show how often a company appears and which sources shape its representation. Neither shows whether the final answer gets the company's products, prices, and conditions right. A mention with the wrong price can cost you more than no mention at all.

Pricing is where this gap is widest: nearly 40% of all contradictions, the highest share of contradictions of any topic, with large differences between platforms. As AI-generated answers become a regular part of the customer journey, tracking these inconsistencies in a tool like Peec becomes part of measuring how a brand is represented in AI search.
