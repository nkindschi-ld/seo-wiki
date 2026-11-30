---
type: source
tags: [seo]
date_published: 2025-12-18
date_ingested: 2026-11-30
origin: raw/articles/google-video-seo-best-practices.md
---

# Video SEO best practices (Google Search Central)

**Citation:** Google Search Central, "Video SEO best practices." Living
documentation, last updated 2025-12-18.
https://developers.google.com/search/docs/appearance/video

## What this source is

Google's official guide to getting video into Google's video features
(the main results page, Video mode, Google Images, Discover). It's the
primary source for the watch-page rule and the technical requirements.
It's a living doc, so re-check it before treating any detail as current.

## Key takeaways

- **Discovery.** Google finds video in `<video>`, `<embed>`, `<iframe>`
  or `<object>` elements. Don't load video via URL fragments or on a
  user action (click, swipe, typing). JS-injected video must appear in
  the rendered HTML. With a media API, still inject the HTML video
  container if the API call fails. Metadata can come from structured
  data, video sitemaps or OGP.
- **Indexing requirements.** The watch page must be indexed **and
  performing well in Search** before its video is considered. "Just
  because the watch page is indexed doesn't mean that the video will
  also be indexed." The video must be embedded on the watch page, not
  hidden behind other elements, and have a valid thumbnail at a stable
  URL. Paywalled video needs paywall structured data.
- **Watch pages.** A watch page's main purpose is to show a single
  video (landing pages, episode pages, news, sports or event clips).
  Not watch pages: a blog post reviewing an embedded video, a product
  page with a 360 video, a category page of equally prominent videos,
  a review page with a trailer. Google frames dedicated watch pages as
  "if it makes sense for your business."
- **Non-watch pages aren't worthless.** The same video can sit on a
  watch page and on an article or product page. The non-watch page can
  still appear as a text result and as a Google Images result with a
  video badge.
- **Third-party players.** YouTube, Vimeo or Facebook embeds may be
  indexed on both your page and the platform's page. Google still
  recommends structured data and sitemaps on your page.
- **Stable URLs.** Quickly expiring CDN URLs can block indexing. Use one
  unique, stable thumbnail URL per video and the same URL across all
  metadata. Video files also need stable URLs for key moments and
  previews. You can serve `contentUrl` only to verified Googlebot.
- **Thumbnail specs.** BMP, GIF, JPEG, PNG, WebP, SVG or AVIF; at least
  60x30 px; fetchable by Googlebot and Googlebot Images (not blocked by
  robots.txt or a login); at least 80% of pixels with alpha above 250.
- **Unique metadata.** Unique `thumbnailUrl`, `name` and `description`
  per video, consistent with the video itself.
- **Features aren't guaranteed.** Not all features trigger on all
  queries, and markup doesn't guarantee a video feature.
- **Video previews** need Google to fetch the video file. Cap their
  length with the `max-video-preview` robots meta tag.
- **Key moments.** Google tries to detect segments on its own, but
  prioritizes ones you set. On your own site use `Clip` (exact segments,
  all languages) or `SeekToAction` (timestamp URL pattern, 12
  languages). On YouTube, put timestamps in the description. `nosnippet`
  opts out entirely.
- **LIVE badge** via `BroadcastEvent` structured data.
- **Fetching video files.** Needed for previews and key moments. Don't
  block the stream URL (such as M3U8) with `noindex` or robots.txt. Both
  the page host and the streaming host need enough server capacity for
  crawling.
- **Removal and restriction.** Return 404, add `noindex`, or set an
  expiration date (`expires` in structured data, `<video:expiration_date>`
  in sitemaps). A past expiration date removes the video from results,
  and it's easy to set one by accident. Restrict by country with
  `regionsAllowed` / `ineligibleRegion` or `<video:restriction>`.
- **Monitoring.** The Search Console video indexing report, the video
  rich result report, and the Videos search appearance filter in the
  Performance report.

## Relationship to existing wiki claims

Confirms the watch-page rule and technical requirements that
[[video-seo-research-brief-2026-11]] summarized second-hand. One
correction: the brief said embeds on non-watch pages help "the text
result, nothing more." Google also allows a Google Images result with a
video badge. Not a conflict between primary sources; [[video-seo]] now
cites this page directly.

## Pages this updated

- [[video-seo]] — section 1 now cites this page
- [[video-seo-checklist]] — sections 1–2 (non-watch-page eligibility,
  thumbnail specs, expiration pitfall, `max-video-preview`, server
  capacity)
