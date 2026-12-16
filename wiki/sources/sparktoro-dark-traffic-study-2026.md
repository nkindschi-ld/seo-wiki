---
type: source
tags: [seo, aeo]
date_published: 2026-12-14
date_ingested: 2026-12-16
origin: raw/studies/sparktoro-dark-traffic-study-2026.md
---

# Dark Traffic Study 2026 (SparkToro + Really Good Data)

**Citation:** Natividad, Amanda (with Steve Lamar, Really Good Data).
"Dark Traffic Study 2026: Google Analytics Missed the Source of 1 in 5
Visits." SparkToro Blog, 2026-12-14.
https://sparktoro.com/blog/dark-traffic-study-2026-google-analytics-missed-the-source-of-1-in-5-visits/

## Data / method

- A test site with GA4 installed. Each platform and placement got its own
  landing URL, with no UTM tags, so the server log recorded the true source
  even when GA4 didn't.
- Volunteers (an estimated 250–300, recruited from SparkToro's newsletter
  audience and LinkedIn) clicked through a chain of 22 platforms on their
  usual desktop or mobile setup. Each landing page waited five seconds,
  then cleared GA4 cookies so a session couldn't carry its source forward.
  Day one was dropped because the cookie reset failed.
- AI tools: participants pasted a supplied prompt ("Give me a link to…")
  into ChatGPT, Claude or Perplexity and clicked the returned link. This
  measures attribution after a click, not how often assistants recommend a
  site.
- 2,302 server-logged page loads; 1,861 GA4 sessions. Repeat of a 2023
  study with more platforms.

## Rigor

**4/5.** A controlled test with a known ground truth, which is rare in
attribution research. Per-platform samples are small (31–122 sessions; the
DM test was 54 sessions across five platforms), volunteers are a marketing
audience, and it's one site and one analytics tool (GA4). No obvious
conflict of interest in the finding.

## Key takeaways

- **GA4 missed the source of 21.3% of sessions** (396 of 1,861), recording
  them as direct or unknown. Five platforms (Vimeo, Twitch, Slack, Claude,
  TikTok) were 18% of sessions but 82% of the direct/unknown ones.
- **AI tools differ sharply.** GA4 credited **Claude for 0 of 63
  sessions**, Perplexity for 57 of 62 and ChatGPT for 78 of 87. A referral
  report would rank Perplexity far ahead of Claude though they sent almost
  the same traffic.
- **Zero credit:** Vimeo (83 sessions), Twitch (75), Slack (31). TikTok 84%
  direct/unknown, Reddit 26%, Substack 18%, Quora 6%, Medium 3%, Threads
  2%, YouTube and LinkedIn ~1%. Instagram, Pinterest, beehiiv and X got
  full credit in the main test.
- **Placement matters.** X public posts were credited 112 of 112 times, but
  links in X DMs only 2 of 12. LinkedIn DMs 15 of 17, Instagram DMs 11 of
  12, Facebook Messenger 0 of 4.
- **2023 → 2026:** LinkedIn's miss rate fell from 13.6% to 0.8% (same post
  and link), Mastodon from 100% to 4.9%, TikTok from 100% to 83.9%. Slack
  stayed at 100% and Reddit roughly level (25.0% → 25.6%).
- Google Business Profile was credited 65 of 66 times.

## Limitations

- The 21.3% uses GA4 sessions as the denominator. Ad blockers and blocked
  analytics requests aren't counted.
- Participants could skip platforms, so samples vary; platform totals
  don't identify distinct volunteers.
- The AI test used a link-request prompt, not organic recommendations, and
  doesn't say whether Claude's missing referrer comes from the web app,
  desktop app or both.

## Conflicts and agreement

- Agrees with and sharpens the attribution caveat on
  [[ai-traffic-scale-vs-hype]] and [[aio-ctr-impact]]
  ([[tryprofound-ai-mention-effect]]: ~97% of post-mention visits
  untagged). This is the first controlled, per-assistant test in the wiki:
  the undercount is concentrated in Claude, not spread across assistants.
- Helps read [[usermaven-organic-search-traffic-benchmark-2026]]'s rise in
  direct traffic: part of "direct" is known platforms GA4 can't see.

## Pages updated

- [[ai-traffic-scale-vs-hype]]
- [[ai-visibility-measurement-methodology]]
- [[seo-reporting]]
