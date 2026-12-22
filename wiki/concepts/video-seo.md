---
type: concept
tags: [seo, aeo]
updated: 2026-12-22
---

# Video SEO

Video SEO is getting video to show up in Google's video features, in
YouTube search and recommendations, and in AI answers. As of late 2026
it is mostly a **YouTube structure problem**. YouTube is the main way
video reaches Google's results and Google's AI surfaces. Cited videos
win on structure (long-form, chapters, descriptions, transcripts), not
on views. On-site video earns video features only on dedicated watch
pages.

Actionable steps: [[video-seo-checklist]].

## 1. On-site video in Google Search

**The watch-page rule.** Google considers a site's video for video
features only when one video is the **main content** of a watch page
that is indexed *and* already performing well in Search
([[google-video-seo-best-practices]]). Google made this change in two
steps ([[google-video-main-content-change-2023]]):

- **2023-04-13:** thumbnails on the main results page limited to pages
  where video is the main content. Google reported "minimal impact on
  overall engagement for publishers."
- **2023-12-04:** Video mode limited the same way. Google told site
  owners to expect fewer indexed videos and video impressions, with the
  new Search Console reason "Video is not the main content of the page."
  Glenn Gabe then showed four sites whose Video mode clicks collapsed
  (via [[video-seo-research-brief-2026-11]]).

**What a non-watch page still gets.** A blog post, docs page or product
page with an embedded video can appear as a text result and as a Google
Images result with a video badge, but not in video features. The same
video can live on both a watch page and supporting pages
([[google-video-seo-best-practices]]). Google frames dedicated watch
pages as "if it makes sense for your business."

**Technical requirements** ([[google-video-seo-best-practices]],
[[google-video-structured-data]]):

- The watch page is indexed. Indexing the page doesn't guarantee the
  video gets indexed.
- A discoverable embed element (`video`, `embed`, `iframe`, `object`).
  No URL fragments, no loading on a click, swipe or typing. JS-injected
  video must appear in the rendered HTML.
- A valid thumbnail at a stable URL: at least 60x30 px, fetchable by
  Googlebot and Googlebot Images, and the same URL across all metadata.
  Expiring CDN URLs can block indexing.
- Fetchable video bytes (`contentUrl`, not robots-blocked or
  `noindex`ed) for previews and key moments. Both the page host and the
  streaming host need crawl capacity.
- Metadata: VideoObject structured data, a video sitemap or OGP.
  VideoObject requires `name`, `thumbnailUrl` and `uploadDate`, and
  Google recommends `contentUrl` (or `embedUrl`), `description` and
  `duration`. Name, description and thumbnail should be unique per
  video. See [[structured-data-and-ai-search]] and
  [[xml-sitemap-optimization-checklist]].
- Key moments: Google detects segments on its own but prefers ones you
  set. Use Clip markup (exact segments) or SeekToAction (timestamp URL
  pattern; needs fetchable files). Both need a video of 30+ seconds and
  a deep-linkable URL. For YouTube-hosted video, use timestamps in the
  description. `nosnippet` opts out.
- A YouTube or Vimeo embed can be indexed both on your page and on the
  platform page.
- Markup doesn't guarantee any video feature, and a past `expires` date
  silently removes the video from video results.

**The classic video SERP is shrinking.** Semrush Sensor shows carousel
presence falling from just over 30% of queries to under 20%. One
1,200-brand-query tracker saw an 85% drop in brands with a carousel on
2026-08-12. YouTube already dominates what's left: in Perficient's 2020
data, 83% of YouTube videos sat in carousels vs. 21% of non-YouTube
videos.

## 2. YouTube search and recommendations

YouTube's own help page names three inputs to its search ranking:

| Input | What it covers |
|---|---|
| Relevance | Title, tags, description, and the video's spoken content |
| Engagement | Watch time **for that specific query** |
| Quality | Channel expertise, authority and trust, especially for informational queries |

Recommendations drive more viewing than search. They optimize for
predicted viewer satisfaction, not views. Per Goodrow (YouTube VP
Engineering, 2021), "valued watch time" counts only videos viewers rate
4–5 stars in surveys, with a model predicting that rating for everyone
else. Google's RecSys papers (Covington et al. 2016; Zhao et al. 2019)
rank on expected watch time per impression rather than click
probability, which penalizes clickbait, and correct for position bias.

In short: **metadata gets a video considered; retention and
satisfaction decide where it ranks.** Older practitioner correlations
point the same way: Backlinko 2017 found engagement correlated with
rank; Adilo found 94% of top-3 videos had transcripts and only 6% used
exact-match titles. Both are directional only.

Google's video carousel and YouTube's own ranking disagreed on the
order of the same videos about 64% of the time (Perficient), so each
surface has to be won separately.

## 3. Video in AI search

Most of the evidence here lives on other pages. In summary:

- **Which engines cite YouTube.** Google AI Overviews and AI Mode rely on
  it heavily; ChatGPT, Copilot, Gemini and Claude barely do. Perplexity is
  disputed: heavy in Otterly's data, under 0.5% of B2B answers in AirOps'
  (see Conflicting Evidence on [[ai-citation-landscape]]).
  Figures and the open Gemini discrepancy: [[ai-citation-landscape]]
  (YouTube sections), [[otterly-youtube-ai-citation-study-2026]],
  [[xu-measuring-google-ai-overviews-2026]]. For B2B software queries,
  AIO cited YouTube on 51 of 100 queries vs. 7 where the SERP ranked it
  ([[derivatex-two-googles-one-query-aio-vs-serp-2026]]). Semrush's
  Jan–Aug 2026 data has YouTube at 45% of tracked UGC citations in AIO,
  with AIO video citations up 74%
  ([[semrush-ai-citations-social-ugc-2026]]). Two Otterly field
  experiments on one test brand agree on the split: Gemini, AI Overviews
  and AI Mode cited the brand's new videos, while ChatGPT and Claude
  cited none ([[otterly-blogs-to-video-experiment-2026]],
  [[otterly-social-channels-geo-experiment-2026]]).
- **B2B YouTube citations on Google's AI (2026-12-16).**
  [[airops-youtube-ai-search-b2b-2026]] (20.1M B2B answers, Oct 31–Nov 9,
  2026): AI Overviews cite YouTube in 55.3% of B2B answers and AI Mode in
  33.2% (B2C 44.1% / 21.1%); every other engine is under 0.5%. On AIO it
  holds from awareness (63.8%) to purchase (46.5%). Review and best-of
  videos are 7.5% of cited videos but 24.3% of citations. Brand-owned
  channels earn 37.7% of B2B YouTube citations (twice the B2C share) and
  most demo citations. Half of citations go to videos under 1,000 views.
  5–15 minute videos take 47.5% (cite-weighted median 8.4 min). About half
  of Google's YouTube citations link to a timestamp (AIO median 60 seconds
  in, AI Mode 167 seconds); AI Mode lands within 5 seconds of a chapter
  start 48.8% of the time, and chaptered videos are 26% of cited videos but
  39% of citations. Intro/hook chapters are cited at 2.3x their share,
  definitions 1.6x, summaries and outros 0.3x. Measured right after an AIO
  format change (Oct 27–29) that lifted YouTube's rate, so treat the
  headline rates as high.
- **AI Mode's video share jumped on Nov 19, 2026.** In one B2B SaaS
  category (93 questions, daily, Nov 12–Dec 11), AI Mode answers citing a
  video went from ~11% to ~41% the day it doubled its sources per answer
  (~3 → ~6), and stayed there; YouTube became AI Mode's most-cited domain,
  with 400+ distinct videos cited in a month from small channels too
  ([[brand24-ai-citation-sources-2026]]). AIO linked YouTube in 2 of 3
  "how to" and "X vs Y" answers; ChatGPT cited almost none. Same direction
  as AirOps; a later window, so expect AI Mode rates above AirOps' 33.2%.
- **What gets a video cited.** Long-form (94% of citations vs. 5.7% for
  Shorts); chapters, which only Google surfaces cite at the timestamp
  level; longer descriptions (r = 0.31). Views, likes and subscribers
  show no correlation (r ≈ -0.03). Small channels can win. The Otterly
  experiments repeat the no-correlation result (r = -0.05) but disagree
  on format; see Conflicting Evidence. On length, Otterly's largest
  cited bucket is 10–20 minutes, while AirOps' B2B data peaks at 5–15
  minutes (median 8.4). The buckets overlap and both rule out very short
  and very long; roughly 8–15 minutes fits both.
- **The extracted text is the description and the transcript.** Peec
  documents AI Mode answers built from each
  ([[video-seo-research-brief-2026-11]]). An unreviewed auto-transcript
  is what the AI may quote.
- **ChatGPT's YouTube retrieval may be gated** to the deeper-reasoning
  tier ([[chatgpt-vertical-retrieval-engines]],
  [[konitzny-chatgpt-retrieval-leak-engine-list-2026]]; single
  unverified source).
- **Brand-level lift is unresolved.** YouTube *mentions* are the
  strongest correlate of brand AI visibility (~0.737), but publishing
  your own videos showed no citation lift. The current reading is that
  being discussed on YouTube by others matters more than uploading. See
  [[ai-visibility-correlation-factors]]. The first field data (Otterly,
  uncontrolled) points the other way for Google surfaces only; see
  Conflicting Evidence.

## 4. B2B video strategy and ROI

The evidence is vendor-grade: every major dataset comes from a company
that sells video hosting or production, and no independent study of
B2B video revenue impact turned up ([[video-seo-research-brief-2026-11]]).

| Source | Method | Finding |
|---|---|---|
| Wistia 2026 | 900+ survey + 13M videos of telemetry | Software and tech videos do best at 3–30 min. LinkedIn is the top B2B video channel. Under half connect video to CRM. 31–45 min webinar replays get over 2× the engagement of ones under 30 min. |
| Wyzowl (late 2025) | Survey, 266 respondents | 82% report good ROI, down from 93%. Many judge ROI on views, not revenue. |
| Vidyard (2022 data) | 1.78M videos | Completion: 66% under 1 min, 50% at 2–10 min, 39% at 10–20 min, 22% over 20 min. |
| Vidyard (2017) | 250k B2B videos | 84% of views on workdays, 86% on desktop. |

**The strategic gap.** B2B teams ship video mainly to LinkedIn and
webinars, and neither has a search surface. Completion data favors
short video, but AI citation favors long-form with chapters. The
long-form webinars and demos most B2B companies already have are
under-distributed to search. See [[b2b-buyer-journey-and-ai-search]]
and [[saas-seo-strategy]].

**For coding-agent discoverability, video is a weak lever.** ChatGPT
and Claude barely cite YouTube, so text docs stay the main path. See
[[optimizing-for-coding-agent-recommendations]].

## Conflicting Evidence

- **Claim**: Long-form video is what gets cited; Shorts barely are (94%
  of YouTube citations vs. 5.7%).
  - Supported by: [[otterly-youtube-ai-citation-study-2026]] (2026),
    observational, share of all YouTube citations across many channels.
  - Contradicted by: [[otterly-blogs-to-video-experiment-2026]]
    (2026-11-23) and [[otterly-social-channels-geo-experiment-2026]]
    (2026-11-30). On one test brand, a larger share of Shorts than of
    long-form videos was cited at least once (26% vs. 8%; 39% vs. 20%).
- **Current best guess**: different measures. Share of all citations
  favors long-form, which dominates what is published and cited.
  Per-video hit rate on one new sloth-niche channel favored Shorts. The
  field experiments have no control and rate 2/5 on rigor. Keep
  long-form with chapters as the default, and treat Shorts as a cheap
  add-on worth testing on Google surfaces. Flagged unresolved.

- **Claim**: Publishing your own videos shows no measured lift in brand
  AI visibility (only third-party YouTube mentions correlate).
  - Supported by: [[ai-visibility-correlation-factors]] (brand-level
    correlation data).
  - Contradicted by: [[otterly-blogs-to-video-experiment-2026]]. Own
    videos earned 13.0% of the brand's AI citations over 28 days and
    25.8% in the final week (digest figures), including 65% of its
    Gemini and 80% of its AI Mode citations. Its follow-up
    [[otterly-social-channels-geo-experiment-2026]] found the same on
    Google surfaces.
  - Further support, observational (2026-12-16):
    [[airops-youtube-ai-search-b2b-2026]] finds brand-owned channels earn
    37.7% of B2B YouTube citations on Google's AI surfaces. That shows own
    videos get cited there; it doesn't show they lift the brand's overall
    AI visibility.
- **Current best guess**: own video can add citations on Google's AI
  surfaces (Gemini, AIO, AI Mode), not on ChatGPT or Claude. The
  evidence is one uncontrolled single-brand test in a tiny niche, so it
  doesn't show brand-level lift in competitive categories. Flagged
  unresolved.

Open questions tracked on other pages:

- **YouTube's share of AIO citations** ranges from 5.49%
  ([[xu-measuring-google-ai-overviews-2026]]) to 36.6%
  ([[otterly-youtube-ai-citation-study-2026]]). AirOps adds 55.3% of B2B
  answers / 15.6% of B2B citations ([[airops-youtube-ai-search-b2b-2026]],
  after an Oct 27–29 format change). It's mostly a units
  difference (share of citations vs. share of responses, different
  query sets); the direction agrees. Tracked on
  [[ai-citation-landscape]].
- **Gemini's YouTube share** (0.2% Otterly vs. ~2% Muck Rack) is
  unresolved on [[ai-citation-landscape]]. Two new data points lean
  higher: about 11% of Gemini API sources were YouTube in a bilingual
  API audit ([[terra-cortiz-query-fanout-audit-2026]]), and videos took
  65% of one test brand's Gemini citations
  ([[otterly-blogs-to-video-experiment-2026]]). Units and query sets
  differ, so the gap stays open. A large B2B dataset leans back low: Gemini
  cited YouTube in under 0.5% of 20.1M B2B answers
  ([[airops-youtube-ai-search-b2b-2026]]).
- **Does publishing video lift brand AI visibility?** A correlation for
  mentions, no measured lift from publishing. Tracked on
  [[ai-visibility-correlation-factors]].

## Sources

- [[google-video-seo-best-practices]] — primary source for section 1
  (Google docs, updated 2025-12-18).
- [[google-video-structured-data]] — primary source for VideoObject and
  key-moments markup (updated 2026-09-24).
- [[google-video-main-content-change-2023]] — Google's April and
  December 2023 announcements.
- [[video-seo-research-brief-2026-11]] — secondary synthesis; still the
  source for the carousel data and sections 2 and 4 until the YouTube
  docs and B2B studies are ingested directly.
- [[otterly-youtube-ai-citation-study-2026]]
- [[ahrefs-ai-brand-visibility-correlations]]
- [[otterly-ai-keyword-research-2026]]
- [[xu-measuring-google-ai-overviews-2026]]
- [[derivatex-two-googles-one-query-aio-vs-serp-2026]]
- [[otterly-blogs-to-video-experiment-2026]] — single-brand field
  experiment, blog to video (added 2026-12-14)
- [[otterly-social-channels-geo-experiment-2026]] — follow-up across six
  social channels (added 2026-12-14)
- [[semrush-ai-citations-social-ugc-2026]] — UGC and video citation
  trends by AI platform, Jan–Aug 2026
- [[terra-cortiz-query-fanout-audit-2026]] — Gemini API YouTube source
  share
- [[airops-youtube-ai-search-b2b-2026]] — B2B YouTube citations by engine,
  video type, channel type, length, timestamps and chapters (added
  2026-12-16)

## See also

- [[video-seo-checklist]] — the playbook for this page
- [[video-script-and-production-checklist]] — role-by-role checklist for script writers, presenters and producers
- [[image-seo-checklist]] — the sibling media-SEO playbook
- [[geo-content-optimization-tactics]] — YouTube-specific AI citation
  tactics
- [[structured-data-and-ai-search]] — VideoObject markup context
- [[brand24-ai-citation-sources-2026]] — AI Mode video share 11% → 41% after Nov 19, 2026 (B2B SaaS).
