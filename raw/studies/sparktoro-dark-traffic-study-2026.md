---
title: "Dark Traffic Study 2026: Google Analytics Missed the Source of 1 in 5 Visits"
author: Amanda Natividad (with Steve Lamar, Really Good Data)
publication: SparkToro Blog
url: https://sparktoro.com/blog/dark-traffic-study-2026-google-analytics-missed-the-source-of-1-in-5-visits/
date_published: 2026-12-14
date_fetched: 2026-12-16
capture: full text via curl + stdlib HTML extraction (charts/images dropped)
---

# Dark Traffic Study 2026: Google Analytics Missed the Source of 1 in 5 Visits

For years, marketers have used the term “dark traffic” to describe website visits from a referrer they can’t see in their analytics. SparkToro and Really Good Data first tested how often this happens in 2023. In this updated study for 2026, we expanded the tests to 22 platforms beyond social networks, including publishing platforms and AI tools.

Our server logged 2,302 total page loads. Google Analytics 4 (GA4) recorded 1,861 sessions and accurately credited the source for 1,465 (78.7%). The remaining 396 sessions (21.3%) showed up as direct or unknown. Five platforms accounted for 325 of those 396 sessions: Vimeo, Twitch, Slack, Claude and TikTok. Combined, they represented 18% of recorded sessions and 82% of sessions that were classified as direct or unknown.

Here’s the breakdown of direct/unknown vs. correctly attributed traffic across all 22 platforms:

## Key Findings

- Vimeo, Twitch, and Slack got zero referral credit. Every session appeared as direct or unknown in the 83 sessions from Vimeo, 75 from Twitch, and 31 from Slack.

- TikTok wasn’t too far behind. GA4 reported 73 of 87 TikTok sessions (84%) as direct or unknown. For Reddit it was 26%, and for Substack, 18%.

- The share classified as direct or unknown was 6% for Quora, 3% for Medium, 2% for Threads, and about 1% each for YouTube and LinkedIn.

- Instagram, Pinterest, beehiiv, and Twitter/X got correct attribution for every recorded session in the main test.

- Claude and Perplexity sent almost exactly the same number of sessions. GA4 credited Claude for 0 of 63 and Perplexity for 57 of 62. It credited ChatGPT for 78 of 87.

- Google received the referral credit for 65 of 66 sessions from the Business Profile we used.

## How We Identified the Source of Each Visit (Methodology)

Steve Lamar of Really Good Data set up a test site and installed GA4. Each link led to a unique URL that identified its assigned platform and placement, and no UTM campaign tags were used. Each unique URL gave us an independent record of the expected source, including when GA4 reported a session as direct or unknown.

Amanda Natividad (of SparkToro) and Steve placed the links in platform descriptions, social posts, social comments and social profiles, and prepared prompts for the AI tests. Participants followed a sequence beginning with a Facebook post. Each step took the participant to the next platform and then back to the test site via the designated unique landing page.

Each unique landing page logged the request and imposed a five-second wait before the Submit button appeared, giving GA4 time to log a session. Clicking on “Submit” cleared the test site’s GA4 cookies before the next step so that an existing session would not carry its source forward. Unfortunately, on day one of the study, we discovered the cookie reset was incomplete, so we excluded that first day’s data.

Here’s an example, showing a public Medium post and the Medium-designated landing page on our test site:

We recruited volunteers through Amanda’s approximate 16,000 newsletter subscribers, email outreach to roughly 1,000 SparkToro subscribers familiar with the study, public LinkedIn posts, and personal invitations. We estimate that 250-300 people participated. The platform totals do not identify distinct volunteers. Also of note:

- Participants used their usual desktop or mobile setup.

- Participants could skip a platform or stop partway. Each completed step still contributed data. Sample sizes varied by platform.

- We placed the links in applicable places on each platform. Instagram and TikTok used profile links (although we did not test links in Instagram Stories), Pinterest used a link in pin, and LinkedIn used a link in a comment. We tested direct messages separately.

- The 21.3% figure uses recorded GA4 sessions as its denominator. A repeated page load can produce more than one server hit within a session, and a browser or ad blocker can block an analytics request.

## How Link Placement Affects Distribution

Twitter/X received referral credit for all 112 sessions from its public post. In a much smaller test as part of this study, when participants clicked a link sent in a direct message (DM) on the same platform, GA4 identified Twitter/X in only 2 of 12 sessions. The pattern was different across platforms: GA4 identified LinkedIn in 15 of 17 DM sessions and Instagram in 11 of 12.

The separate DM test comprised 54 sessions across five platforms. We report counts because individual samples were small, particularly for Facebook Messenger, where all four sessions appeared as direct or unknown.

Two video platforms were tested in this study — Vimeo and YouTube. Vimeo generated 83 recorded sessions and YouTube generated 88. GA4 credited Vimeo for none and YouTube for 87. In other words, if a website owner receives referral traffic from a Vimeo video, they are unlikely to see Vimeo as the referrer.

One platform tested in this study that didn’t fall under a category with similar others (as was the case with social networks, AI tools, and publishing platforms) was a Google Business Profile. Google received credit for 65 of 66 sessions from the Business Profile we tested. While technically correct (and with only 2% misattribution), it’s worth considering what compels a user to even arrive at a Google Business Page. Google can receive accurate referral traffic credit for a website video, but a friend’s recommendation has no provable digital trail.

## Which AI Tools Sent Attributed Referral Traffic?

For social networks, publishing platforms, and Google Business Profile, the action required from participants was the link click and Submit click. For AI tools, participants pasted a supplied prompt (“Give me a link to <ReallyGoodData’s test site link>”) into ChatGPT, Claude or Perplexity and then clicked the link returned in the answer.

This design measured attribution after a click. It did not measure how often the assistants recommended a website or how often their users followed recommendations.

Claude generated 63 recorded sessions and Perplexity generated 62. GA4 credited Perplexity in 57 cases and Claude in none. For OpenAI’s ChatGPT, GA4 identified the source in 78 of 87 sessions. A referral report for the test site would therefore rank Perplexity well ahead of Claude even though the two generated almost identical traffic. If website owners have received referral traffic from Claude, they are unlikely to see it in their analytics.

## 2023 vs. 2026 Dark Traffic Data

In 2023, every recorded session from Mastodon, Slack and TikTok appeared as direct or unknown. In 2026, that share fell to 4.9% for Mastodon (4 of 82) and 83.9% for TikTok (73 of 87). Slack remained at 100% in both tests: 39 of 39 sessions in 2023 and 31 of 31 in 2026.

LinkedIn was one of the few platforms where we were able to reuse the same post and link from the 2023 study. The share of sessions missing source credit fell from 14 of 103 (13.6%) to 1 of 122 (0.8%). Reddit changed slightly, from 25.0% to 25.6%. In other words, referral credit from LinkedIn improved since 2023, while Reddit remained similar.

## Looking Ahead

Compared to the first iteration of this study in 2023, we expanded the amount and types of platforms tested, and we successfully recruited over 200 participants. Still, we’d love to see more data from others. If you run your own dark traffic experiment, reach out to us and we can potentially include links to your findings here. We plan on repeating this study again in the coming year or few years.

Amanda Natividad

Amanda Natividad is Chief Evangelist at SparkToro and co-author of Zero Click Marketing. She also hosts the Zero Click Marketing podcast and runs a consultancy by the same name. She writes about audience research, organic marketing, and the judgment behind good marketing — what to create, promote, measure, and ignore. In previous lives, she was a tech journalist and test kitchen cook.
