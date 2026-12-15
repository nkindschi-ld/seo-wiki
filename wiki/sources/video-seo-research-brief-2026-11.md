---
type: source
tags: [seo, aeo]
date_published: 2026-11-30
date_ingested: 2026-11-30
origin: raw/reports/video-seo-research-brief-2026-11-30.md
---

# Video SEO: Research Brief and Authoritative Sources (Claude Docs, Nov 2026)

**Citation:** "Video SEO: Research Brief and Authoritative Sources."
Claude-generated research brief in Claude Docs, 2026-11-30.
https://claude.ai/artifact/K14cDMpBCLxWYDEcVrifp2

## What this source is

A **secondary synthesis**, not primary research. An AI-written brief
that pulls together about 20 sources on video SEO and video in AI
search, ranked into five authority tiers (official docs → academic →
large studies → benchmarks → surveys/secondary). Use it as a map to the
primary sources. Don't cite it as independent evidence.

Rigor notes:

- **Second-hand numbers.** None of the primary sources it summarizes
  were opened during this ingest. Figures new to this wiki (Google
  requirements, carousel decline, YouTube ranking papers, B2B
  benchmarks) are only as good as the brief's reading of them.
- **Partly circular.** About 40% of its AI-search material is already
  in this wiki ([[otterly-youtube-ai-citation-study-2026]],
  [[ahrefs-ai-brand-visibility-correlations]],
  [[xu-measuring-google-ai-overviews-2026]],
  [[derivatex-two-googles-one-query-aio-vs-serp-2026]],
  [[brightedge-ai-search-same-brands-different-sources]],
  [[konitzny-chatgpt-retrieval-leak-engine-list-2026]],
  [[otterly-ai-keyword-research-2026]],
  [[muckrack-generative-pulse-ai-reading-may-2026]]). It also cites
  this wiki's own pages ([[ai-citation-landscape]],
  [[ai-visibility-correlation-factors]]) as of a 2026-11-12 snapshot.
  Agreement with those pages is not corroboration.
- **Checked against Google's own docs (2026-11-30).** The Google
  material holds up against [[google-video-seo-best-practices]],
  [[google-video-structured-data]] and
  [[google-video-main-content-change-2023]], with one overstatement:
  non-watch pages can still get a Google Images result with a video
  badge, not "nothing more." Exact dates: 2023-04-13 and 2023-12-04.
- **One labeling slip.** It calls Wyzowl's report "State of Video
  Marketing 2026" but links to the `sovm-results-2025` page.
- **One unconfirmed assumption.** Its LaunchDarkly recommendations
  assume a webinar and demo library exists to repurpose. An open doc
  comment asks to confirm that.
- **Two charts not captured** (per-engine YouTube share; impact vs.
  effort 2x2). Their data is restated in the prose.

## Key takeaways

**New to this wiki:**

1. **On-site video features require a dedicated watch page.** Google
   indexes a site's video only when one video is the main content of an
   indexed page that already performs well. Thumbnails were limited to
   such pages from April 2023 and Video mode from December 2023
   ([Google Search Central blog](https://developers.google.com/search/blog/2023/12/video-is-the-main-content)).
   Embeds on blogs, docs and product pages help the text result but
   earn no video features. Glenn Gabe showed four sites whose Video
   mode clicks collapsed after the rollout.
2. **Google's technical requirements** (per
   [Google's video SEO docs](https://developers.google.com/search/docs/appearance/video)):
   a discoverable embed element (no load-on-click, no URL fragments),
   a stable thumbnail URL, fetchable video bytes (`contentUrl`, not
   robots-blocked) for previews and key moments, VideoObject markup or
   a video sitemap, and Clip or SeekToAction markup for key moments.
   For YouTube-hosted video, key moments come from description
   timestamps.
3. **The video carousel is shrinking.** Semrush Sensor: from just over
   30% of queries to under 20%. Jonas Sickler's tracking of 1,200 brand
   queries: an 85% drop in brands with a carousel on 2026-08-12 (via
   Search Engine Roundtable).
4. **YouTube dominates the carousel.** Perficient (2020): 83% of
   YouTube videos in its data sat in carousels vs. 21% of non-YouTube
   videos. Google and YouTube ranked the same videos in a different
   order about 64% of the time.
5. **How YouTube ranks.** YouTube's own help page names three inputs:
   relevance (title, tags, description, spoken content), engagement
   (watch time *for that query*) and quality (channel expertise,
   authority, trust). Goodrow (VP Engineering, 2021): "valued watch
   time" counts only videos rated 4–5 stars in surveys, with a model
   predicting ratings for everyone else. Two Google RecSys papers (2016,
   2019) describe ranking on expected watch time rather than clicks,
   and a multitask model that corrects for position bias.
6. **Older practitioner correlations.** Backlinko (2017, 1.3M videos):
   engagement correlated with rank, and first-page videos averaged
   14:50. Adilo via DreamHost (1.6M videos, secondary): 94% of top-3
   videos had transcripts, 89% custom thumbnails, 6% exact-match titles.
7. **Descriptions and transcripts are the text AI extracts.** Peec's
   30M-source analysis (Mar 2026) shows AI Mode answers built from the
   description in some cases and the auto-generated transcript in
   others.
8. **B2B video benchmarks (all vendor-published).** Wistia 2026 (900+
   survey, 13M videos of telemetry): software and tech videos do best
   at 3–30 minutes; LinkedIn is the top B2B video channel; under half
   connect video to CRM; 31–45 minute webinar replays get over 2× the
   engagement of ones under 30. Wyzowl (266 respondents): self-reported
   good ROI fell from 93% to 82%. Vidyard (1.78M videos, 2022):
   completion falls from 66% under 1 minute to 22% over 20 minutes.

**Restated from pages already in the wiki** (no new evidence): per-engine
YouTube citation shares, long-form 94% vs. Shorts 5.7%, Google-only
timestamp citations, popularity not predicting citation, YouTube
mentions as the strongest brand-level correlate (~0.737), no lift from
publishing your own videos, and the AIO 51-of-100 B2B queries figure.

**Conflicts:** none new. The brief explains the spread in AIO YouTube
share (5.49% to 36.6%) as different units, which this wiki already
records on [[ai-citation-landscape]].

## Pages this updated

- New concept: [[video-seo]]
- New playbook: [[video-seo-checklist]]
- [[ai-citation-landscape]] — Peec description/transcript point and a
  link to [[video-seo]]
- [[geo-content-optimization-tactics]] — link from the YouTube tactics
  section to [[video-seo-checklist]]
- [[structured-data-and-ai-search]] — VideoObject / key-moments pointer
