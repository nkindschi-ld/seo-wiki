---
title: "Video SEO: Research Brief and Authoritative Sources"
author: Claude-generated research brief for Neal Kindschi (Claude Docs)
url: https://claude.ai/artifact/K14cDMpBCLxWYDEcVrifp2
date_published: 2026-11-30
date_captured: 2026-11-30
note: "Converted from Claude Docs XML. Two embedded charts (per-engine YouTube citation share; impact-vs-effort 2x2) not captured; their data is restated in the prose. One open doc comment: author assumed LaunchDarkly has a webinar/demo library to repurpose — unconfirmed."
---

# Video SEO: Research Brief and Authoritative Sources

## Executive summary

Video SEO in late 2026 is mostly a YouTube structure problem: YouTube is how video reaches Google's SERPs and Google's AI answers, and cited videos win on chapters, descriptions and transcripts rather than popularity. On-site video only earns video features on dedicated watch pages.
- **On-site video features require a watch page.** Since 2023, Google shows video features only where one video is the page's main content. Embeds on blogs, docs and product pages help the text result, nothing more.
- **Classic video SERP space is shrinking.** Carousel presence fell from about 30% to under 20% of queries in Semrush data, and by 85% on brand queries in one tracker (Aug 2026).
- **Google AI surfaces lean on YouTube; other engines do not.** YouTube is the top-cited domain in AI Overviews and heavy in Perplexity, but near zero in ChatGPT, Gemini and Claude.
- **Structure beats popularity for AI citation.** Views and subscribers do not correlate with citation; long-form, chapters, long descriptions and clean transcripts do. Small B2B channels can win.
- **YouTube ranking rewards satisfaction.** Metadata gets a video considered; query-level watch time, survey-predicted satisfaction and channel authority decide rank.
- **Brand mentions on YouTube correlate with AI visibility, but publishing alone has not shown lift.** Being covered by creators likely matters more than uploading.
- **B2B ROI data is vendor-grade.** Self-reported ROI fell to 82%. B2B effort flows to LinkedIn and webinars, which have no search surface, leaving long-form assets under-distributed.

## On-site video indexing in Google

Google indexes a site's video only when one video is the main content of an indexed watch page that already performs well in Search. Blog posts, product pages and video hubs with embedded video can still rank as text results, but they lose video features.

### What Google requires (official documentation)

| Requirement | What it means in practice | Source |
|---|---|---|
| Watch page is indexed and performing well | Indexing the page does not guarantee indexing the video. Weak pages never get their video considered. | [Google: Video SEO best practices](https://developers.google.com/search/docs/appearance/video) |
| Video is the main content | One video per page, prominent, the reason the user is there. Thumbnails limited to such pages since April 2023; Video mode since December 2023. | [Google Search Central blog, Dec 2023](https://developers.google.com/search/blog/2023/12/video-is-the-main-content) |
| Discoverable embed | Use video, embed, iframe or object elements. No URL fragments. No loading on click or swipe. JS-injected video must appear in rendered HTML. | [Google: Video SEO best practices](https://developers.google.com/search/docs/appearance/video) |
| Valid thumbnail at a stable URL | Expiring CDN URLs can block indexing. Use one thumbnail URL per video across all metadata. | [Google: Video SEO best practices](https://developers.google.com/search/docs/appearance/video) |
| Fetchable video bytes | Required for video previews and key moments. Supply contentUrl; do not robots-block the file or stream URL. | [Google: Video SEO best practices](https://developers.google.com/search/docs/appearance/video) |
| Metadata | VideoObject structured data, video sitemaps or OGP. Unique name, description and thumbnail per video. | [Google: Video structured data](https://developers.google.com/search/docs/appearance/structured-data/video) |
| Key moments | Clip markup (exact segments) or SeekToAction (timestamp URL pattern). For YouTube-hosted video, timestamps in the description. | [Google: Video SEO best practices](https://developers.google.com/search/docs/appearance/video) |
| Third-party players | A YouTube or Vimeo embed can be indexed on both your page and the platform page. Google still recommends markup and sitemaps on your page. | [Google: Video SEO best practices](https://developers.google.com/search/docs/appearance/video) |

Monitor with the Search Console video indexing report, the video rich result report and the Videos search appearance filter. The issue "Video is not the main content of the page" drew a surge of site-owner complaints after the 2023 change.

### What the market data shows
- **YouTube owns the video carousel.** Perficient's study found 83% of YouTube videos in its data sat in carousels, while non-YouTube videos reached the carousel only 21% of the time and skewed to organic listings. Google and YouTube ranked the same videos in a different order about 64% of the time. ([Search Engine Land on Perficient](https://searchengineland.com/youtube-remains-dominant-source-of-video-in-top-google-ranking-positions-344458), 2020; older data, direction still cited widely.)
- **The 2023 main-content change cut real clicks.** Glenn Gabe shared charts of four sites whose Video mode clicks collapsed after rollout, a ranking change, not only a display change. ([Search Engine Roundtable](https://www.seroundtable.com/google-video-is-not-the-main-content-of-the-page-36539.html), Dec 2023.)
- **The video carousel is shrinking.** Semrush Sensor showed carousel presence falling from just over 30% of queries to under 20%. Jonas Sickler's daily tracking of 1,200 brand-name queries showed an 85% drop in brands with a carousel on August 12, 2026. ([Search Engine Roundtable](https://www.seroundtable.com/google-video-carousel-drops-41894.html), Aug 2026.)

Net: on-site video SEO now pays only for dedicated watch pages. Supplementary embeds help the text page, not video visibility.

## YouTube search and recommendation ranking

YouTube search ranks on relevance, query-level engagement and channel-level quality. Recommendations drive more viewership than search or subscriptions and optimize for predicted viewer satisfaction, not views. Metadata gets a video considered; retention and satisfaction decide where it lands.

| Source | Type | Key finding |
|---|---|---|
| [YouTube Help: How YouTube search works](https://support.google.com/youtube/answer/16090438) | Official | Three elements: relevance (title, tags, description, video content), engagement (watch time for that specific query) and quality (channel expertise, authoritativeness, trustworthiness). Weighting varies by query type. Personal history can reorder results. |
| [Goodrow, On YouTube's recommendation system](https://blog.youtube/inside-youtube/on-youtubes-recommendation-system/) (Sep 2021) | Official, VP Engineering | 80B+ signals. Adding watch time in 2012 cut views 20%, accepted as a trade for value. "Valued watchtime" counts only videos rated 4 or 5 stars in surveys; a model predicts ratings for everyone else. News and info videos are scored for authoritativeness by raters using Google's public rater guidelines. |
| [Covington, Adams, Sargin: Deep Neural Networks for YouTube Recommendations](https://research.google/pubs/deep-neural-networks-for-youtube-recommendations/) (RecSys 2016) | Peer-reviewed, Google | Two-stage system: candidate generation, then ranking. The ranking model predicts expected watch time per impression rather than click probability, which penalizes clickbait. |
| [Zhao et al.: Recommending What Video to Watch Next](https://research.google/pubs/recommending-what-video-to-watch-next-a-multitask-ranking-system/) (RecSys 2019) | Peer-reviewed, Google | Multitask ranking that jointly optimizes engagement (clicks, watch duration) and satisfaction (likes, ratings). A dedicated shallow tower removes position bias, so being ranked high is not self-reinforcing. |
| [Backlinko: 1.3M video ranking factors](https://backlinko.com/youtube-ranking-factors) (2017) | Practitioner, correlational | Comments, views, shares and likes correlated with rank. First-page videos averaged 14:50 long. Predates the satisfaction model; treat as directional only. |
| [DreamHost summary of Adilo 1.6M-video study](https://www.dreamhost.com/blog/youtube-seo-strategy/) | Practitioner, secondary | Of top-3 videos: 94% had transcripts, 89% custom thumbnails, only 6% exact-match titles, 4% came from channels under 1,000 subscribers. Primary data not reviewed. |

Implications for a B2B channel:
- Write titles for intent, not exact match. Relevance includes the spoken content, so captions and transcripts matter.
- Optimize the first 30 seconds and chapter structure for retention. Watch time is judged per query.
- Channel authority is a quality input for technical and informational queries. Consistent topical focus beats one-off uploads.
- Google's video carousel and YouTube's own ranking disagree often (see the Perficient data above). Win each surface separately.

## Video in AI search

YouTube is the most-cited single domain in Google AI Overviews and a heavy source for Perplexity, but close to absent in ChatGPT, Gemini and Claude. Cited videos win on structure (long-form, chapters, descriptions, transcripts), not on views or subscribers.

[Embedded chart, not captured: Otterly YouTube Citation Study 2026; BrightEdge via Search Engine Land · 6 engines]

Both datasets put Google's AI surfaces and Perplexity far above ChatGPT, Copilot and Gemini.

### How much each engine cites YouTube
- **Otterly, 100M+ citation instances, 6 engines, 30 days** ([study](https://otterly.ai/blog/youtube-ai-citation-study-2026/), Mar 2026): the per-engine shares charted above; the largest dataset here.
- **BrightEdge, May 2024 to Sep 2025** ([Search Engine Land](https://searchengineland.com/youtube-ai-search-citations-data-462830)): YouTube is the top-cited domain in AI Overviews, ahead of Mayo Clinic (12.5%), and is cited 200x more than any other video platform.
- **Ahrefs Brand Radar** ([Ahrefs](https://ahrefs.com/blog/ai-overview-citations-top-10)): YouTube is the most-cited domain in AI Overviews and grew 34% in six months.
- **Xu, Iqbal, Montgomery (WashU), 55,393 queries** ([arXiv 2605.14021](https://arxiv.org/abs/2605.14021), May 2026): youtube.com is the single most-cited AIO domain, yet only 5.49% of AIO references. AIOs cite less UGC than the first page does (14.2% vs 41.4%).
- **DerivateX, 100 B2B software queries** ([report](https://derivatex.agency/report/google-aio-vs-serp-benchmark/), Jul 2026): AIO cited YouTube on 51 of 100 queries vs 7 where the SERP ranked it, a 7.3x gap. Video was 9% of the AIO source mix. Closest proxy for LaunchDarkly's query set.
- **Claude** cites YouTube effectively never (0% per Muck Rack data in the LaunchDarkly SEO wiki page "AI Citation Landscape").

Magnitudes conflict (5.49% to 36.6% for AIO) because units differ: share of citations vs share of responses, trending vs brand-tracking corpora. Direction does not conflict: Google AI surfaces lean on YouTube far more than other engines.

### What gets a specific video cited
- **Long-form over Shorts:** 94% of citations go to long-form, 5.7% to Shorts. The largest duration bucket is 10 to 20 minutes (32.1%); median cited length is under 8 minutes. ([Otterly](https://otterly.ai/blog/youtube-ai-citation-study-2026/))
- **Popularity does not predict citation:** views, likes and subscribers all correlate at about r = -0.03. 40.83% of cited videos have under 1,000 views. Description length (r = 0.31) and recency (about 0.3) are weak positives. ([Otterly](https://otterly.ai/blog/youtube-ai-citation-study-2026/))
- **Chapters are a Google-only multiplier:** timestamped citations appear only in AI Overviews (73%) and AI Mode (27%). 78% of chaptered videos get cited across 2 to 5 chapters. ([Otterly](https://otterly.ai/blog/youtube-ai-citation-study-2026/))
- **Descriptions and transcripts are the extracted text:** Peec's 30M-source analysis documents AI Mode answers built from the description in some cases and the auto-generated transcript in others. Review transcripts before publishing. ([Peec](https://docs.peec.ai/research/youtube-in-ai-search), Mar 2026)
- **ChatGPT access is gated:** a leaked retrieval config lists a dedicated web-YouTube engine reachable only in the deeper-reasoning tier. Single unverified source. ([Konitzny, LinkedIn](https://www.linkedin.com/pulse/complete-list-every-search-engine-hidden-inside-leak-david-konitzny-uwofe/), Sep 2026)

### Does video lift brand-level AI visibility?

Unresolved. Ahrefs' 75k-brand study found YouTube mentions are the strongest correlate of AI-mention visibility (about 0.737), above branded web mentions (0.656 to 0.709) and far above Domain Rating (0.266 to 0.326) ([Ahrefs](https://ahrefs.com/blog/ai-brand-visibility-correlations/), Dec 2025). Otterly's 2025 experiment found publishing your own YouTube content produced no measurable citation lift ([Otterly](https://otterly.ai/blog/ai-keyword-research/)). Best reading: being discussed on YouTube by others correlates with visibility; uploading company videos alone does not cause it.

## B2B SaaS video strategy and ROI

B2B video ROI evidence is mostly vendor surveys and platform telemetry, and self-reported ROI fell from 93% to 82% in one year. For software buyers, 3 to 30 minute research-mode videos, product videos and webinars perform best. B2B teams now ship video mainly to LinkedIn and webinars, neither of which has a search surface.

| Source | Method | Key findings |
|---|---|---|
| [Wyzowl State of Video Marketing 2026](https://wyzowl.com/sovm-results-2025/) | Survey, 266 respondents, late 2025 | 91% of businesses use video. 82% report good ROI, down from 93% in 2025. Many judge ROI on views and engagement, not revenue. |
| [Wistia 2026 State of Video Report](https://wistia.com/blog/video-marketing-statistics) | Survey of 900+ plus telemetry on 13M videos and 79M viewing hours | Software and tech videos perform best at 3 to 30 minutes (buyers in research mode) and have the highest play counts of any industry. Product videos and webinars rated most impactful. LinkedIn is the top B2B video channel (81% share there vs 76% on YouTube). Under half connect video to CRM. Lead-gen forms get the highest click-through; end-of-video CTAs beat mid-roll. Webinar replays of 31 to 45 minutes get over 2x the engagement of those under 30. Video choices are driven by company goals and launches, rarely by SEO. |
| [Vidyard business video benchmarks](https://www.marketingprofs.com/charts/2023/49949/business-video-benchmarks-retention-rates-by-length) | Telemetry, 1.78M videos, 2022 data | Completion falls with length: 66% under 1 minute, 56% at 1 to 2, 50% at 2 to 10, 39% at 10 to 20, 22% over 20. |
| [Vidyard B2B benchmarks 2017](https://www.marketingprofs.com/charts/2017/31483/b2b-video-benchmarks-for-2017) | Telemetry, 250k videos from 500 B2B companies | 84% of views on workdays, 86% on desktop. A large share of viewers exits in the first 10% of any video. Older, but the only B2B-only behavioral set found. |

Read these with vendor bias in mind: each publisher sells video hosting or production. No independent, peer-reviewed study of B2B video revenue impact surfaced.

The strategic gap: completion favors short video, but Wistia shows 30 to 60 minute videos get the highest click-through and longer webinar replays hold engagement better, and AI citation favors long-form with chapters. Long-form webinars and demos already exist in most B2B libraries; they are under-distributed to search.

## Source register, ranked by authority

Tier 1 states the rules; Tiers 2 and 3 measure behavior; Tiers 4 and 5 are directional only. Within a tier, newest first.

| Tier | Source | Date | Evidence type | Best use |
|---|---|---|---|---|
| 1 Official | [Google: Video SEO best practices](https://developers.google.com/search/docs/appearance/video) | Updated Dec 2025 | Platform documentation | Indexing rules, watch pages, key moments |
| 1 Official | [YouTube Help: How YouTube search works](https://support.google.com/youtube/answer/16090438) | Current | Platform documentation | YouTube search ranking elements |
| 1 Official | [Google Search Central: Video mode main-content change](https://developers.google.com/search/blog/2023/12/video-is-the-main-content) | Dec 2023 | Platform announcement | Why embedded video lost features |
| 1 Official | [Goodrow: On YouTube's recommendation system](https://blog.youtube/inside-youtube/on-youtubes-recommendation-system/) | Sep 2021 | Engineering leadership disclosure | Recommendation signals, valued watch time |
| 2 Academic | [Xu, Iqbal, Montgomery: Measuring Google AI Overviews](https://arxiv.org/abs/2605.14021) | May 2026 | Preprint, 55k queries | AIO source mix vs SERP, YouTube share |
| 2 Academic | [Zhao et al.: Recommending What Video to Watch Next](https://research.google/pubs/recommending-what-video-to-watch-next-a-multitask-ranking-system/) | 2019 | Peer-reviewed, RecSys | Multi-objective ranking, position-bias correction |
| 2 Academic | [Covington et al.: Deep Neural Networks for YouTube Recommendations](https://research.google/pubs/deep-neural-networks-for-youtube-recommendations/) | 2016 | Peer-reviewed, RecSys | Watch-time ranking objective |
| 3 Large study | [Wistia 2026 State of Video](https://wistia.com/blog/video-marketing-statistics) | Apr 2026 | Telemetry (13M videos) plus survey | B2B length, format and channel benchmarks |
| 3 Large study | [Peec: Top domains cited by AI search](https://docs.peec.ai/research/youtube-in-ai-search) | Mar 2026 | 30M AI sources | Description and transcript extraction |
| 3 Large study | [Otterly: YouTube Citation Study 2026](https://otterly.ai/blog/youtube-ai-citation-study-2026/) | Mar 2026 | 100M+ citations, 6 engines | Per-engine share, what makes a video citable |
| 3 Large study | [Ahrefs: AI Overview citations and the top 10](https://ahrefs.com/blog/ai-overview-citations-top-10) | 2026 | 863k keywords, 4M AIO URLs | YouTube as top AIO domain, fan-out |
| 3 Large study | [Ahrefs: 75k brand AI visibility correlations](https://ahrefs.com/blog/ai-brand-visibility-correlations/) | Dec 2025 | Correlational, 75k brands | YouTube mentions vs AI visibility |
| 3 Large study | [BrightEdge via Search Engine Land](https://searchengineland.com/youtube-ai-search-citations-data-462830) | 2025 | Vendor platform data | YouTube share by AI engine |
| 3 Large study | [Vidyard retention by length](https://www.marketingprofs.com/charts/2023/49949/business-video-benchmarks-retention-rates-by-length) | 2023 | Telemetry, 1.78M videos | Completion benchmarks |
| 3 Large study | [Perficient via Search Engine Land](https://searchengineland.com/youtube-remains-dominant-source-of-video-in-top-google-ranking-positions-344458) | 2020 | SERP study | YouTube carousel dominance |
| 4 Benchmark | [Search Engine Roundtable: carousel decline](https://www.seroundtable.com/google-video-carousel-drops-41894.html) | Aug 2026 | Semrush Sensor plus 1,200-brand tracking | Carousel presence trend |
| 4 Benchmark | [DerivateX: AIO vs SERP, 100 B2B queries](https://derivatex.agency/report/google-aio-vs-serp-benchmark/) | Jul 2026 | Disclosed method, small sample | B2B software AIO video share |
| 4 Benchmark | [Otterly: AI keyword research and 2025 experiment](https://otterly.ai/blog/ai-keyword-research/) | Apr 2026 | Small experiment | YouTube publishing showed no lift |
| 4 Benchmark | [Backlinko: 1.3M YouTube videos](https://backlinko.com/youtube-ranking-factors) | 2017 | Correlational | Historical engagement correlates |
| 5 Survey or secondary | [Wyzowl State of Video Marketing 2026](https://wyzowl.com/sovm-results-2025/) | Late 2025 | Survey, 266 respondents | Adoption and self-reported ROI trend |
| 5 Survey or secondary | [Konitzny: ChatGPT retrieval leak](https://www.linkedin.com/pulse/complete-list-every-search-engine-hidden-inside-leak-david-konitzny-uwofe/) | Sep 2026 | Unverified config dump | ChatGPT YouTube retrieval path |
| 5 Survey or secondary | [DreamHost on Adilo study](https://www.dreamhost.com/blog/youtube-seo-strategy/) | 2026 | Secondary summary | Top-video traits (transcripts, thumbnails) |

AI-search sources also appear in the LaunchDarkly SEO/AEO wiki (snapshot Nov 12, 2026), pages "AI Citation Landscape" and "AI Visibility Correlation Factors", which log the open conflicts noted above.

## Implications for LaunchDarkly: impact vs effort

The fastest gains come from restructuring video LaunchDarkly already has for YouTube and Google AI surfaces; new production and Shorts rank last.

[Embedded chart, not captured: Video SEO/AEO actions · impact vs effort]

Positions are judgment calls from the evidence above. Impact means expected gain in Google video features, YouTube reach and Google AI citations.
- **Chapter and describe existing videos:** timestamps are cited only by AI Overviews and AI Mode, and chaptered videos get cited across 2 to 5 chapters. Description length is the strongest measured positive (r = 0.31).
- **Webinars to chaptered YouTube:** long-form takes 94% of video citations, and AIO cited YouTube on 51 of 100 B2B software queries. Existing webinars and demos cost little to repurpose.
- **Audit the video indexing report:** confirm which docs and blog embeds carry "Video is not the main content of the page" and stop expecting video features from them.
- **Watch pages for flagship videos:** the only route to video features on launchdarkly.com, and only if the page already performs well.
- **Earn creator mentions on YouTube:** the strongest brand-level AI visibility correlate (about 0.737); own uploads alone showed no lift.
- **Deprioritize Shorts and self-hosted video for SERP features:** Shorts draw 5.7% of video citations; YouTube owns the shrinking carousel.

For coding-agent discoverability, video is a weak lever: ChatGPT and Claude barely cite YouTube, so text docs remain the primary path there.
