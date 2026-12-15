---
type: source
tags: [seo]
date_published: 2026-09-24
date_ingested: 2026-11-30
origin: raw/articles/google-video-structured-data.md
---

# Video (VideoObject, Clip, BroadcastEvent) structured data (Google Search Central)

**Citation:** Google Search Central, "Video (VideoObject, Clip,
BroadcastEvent) structured data." Living documentation, last updated
2026-09-24.
https://developers.google.com/search/docs/appearance/structured-data/video

## What this source is

Google's official reference for video markup: which properties are
required, the key-moments options, the LIVE badge, and the guidelines.
A living doc, so re-check it before relying on a property list.

## Key takeaways

- **What markup does.** It influences what video results show
  (description, thumbnail, upload date, duration) and helps Google find
  the video. It goes on **watch pages**, and it must meet the video
  indexing requirements in [[google-video-seo-best-practices]].
- **VideoObject required properties:** `name` (unique per video),
  `thumbnailUrl` and `uploadDate` (ISO 8601, ideally with a timezone).
- **Recommended:** `contentUrl` ("the most effective way for Google to
  fetch your video content files"), with `embedUrl` as the fallback;
  `description` (unique per video; HTML ignored); `duration`;
  `creator`/`author`; `expires` (only if the video really expires);
  `hasPart` (Clips); `interactionStatistic`; `publication`
  (BroadcastEvent); `regionsAllowed` / `ineligibleRegion`.
- **Clip vs. SeekToAction.** `Clip` sets exact labelled segments (`name`,
  `startOffset`, `url`; `endOffset` recommended), and Google shows those
  instead of segments it detects itself. `SeekToAction` tells Google
  your timestamp URL pattern (`{seek_to_second_number}`) so it can link
  to the key moments it finds.
- **Guidelines for both.** The URL must deep-link to a point other than
  the start (e.g. `?t=30`). The markup must be on a page where users can
  watch the video. The video must be at least 30 seconds long. No two
  Clips on one page can share a start time. SeekToAction also requires
  Google to be able to fetch the video files.
- **YouTube timestamps.** Google may enable key moments from the
  YouTube description on its own, but prefers explicit timestamps.
  Format: `[hour]:[minute]:[second]` with the label on the same line,
  one timestamp per line, linked to that point, a label of at least one
  word, in chronological order.
- **LIVE badge.** Nest `BroadcastEvent` (`isLiveBroadcast`,
  `startDate`, `endDate`) and call the Indexing API when the stream
  starts, ends, or its markup changes. The Indexing API supports
  livestreams only.
- **Policy.** Markup outside the structured data guidelines can draw a
  manual action.
- **Process.** Validate with the Rich Results Test, check with URL
  Inspection, submit a sitemap, and monitor the video rich result
  report.

## Relationship to existing wiki claims

Primary source for the VideoObject and key-moments details on
[[video-seo]] and [[video-seo-checklist]], replacing the second-hand
summary in [[video-seo-research-brief-2026-11]]. Fits the general
"markup helps eligibility, doesn't guarantee features" line in
[[structured-data-and-ai-search]].

## Pages this updated

- [[video-seo]], [[video-seo-checklist]],
  [[structured-data-and-ai-search]]
