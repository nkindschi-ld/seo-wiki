---
type: playbook
tags: [seo, aeo]
updated: 2026-12-16
---

# Video SEO Checklist

**Why/when to use this:** use it when publishing video, repurposing a
webinar or demo, or auditing why a site's video gets no video features
or AI citations. Concept and evidence: [[video-seo]]. Sections 1–2 rest
on Google's own docs ([[google-video-seo-best-practices]],
[[google-video-structured-data]]). Sections 3–5 rest on
[[video-seo-research-brief-2026-11]] (a secondary synthesis) and
[[otterly-youtube-ai-citation-study-2026]].

## 1. Decide where each video should win

- [ ] **Flagship video that should earn Google video features** → give
      it its own watch page on your site (section 2).
- [ ] **Supporting video inside a blog, docs or product page** → embed
      it for readers, but don't expect video features. The page competes
      as a text result and can still get a Google Images result with a
      video badge. The same video can also have its own watch page.
- [ ] **Video meant for AI citation** → host it on YouTube, structured
      as in section 3. Google AI Overviews, AI Mode and Perplexity cite
      YouTube heavily; ChatGPT, Gemini, Copilot and Claude barely do.
- [ ] **Don't make Shorts your main search or AI asset.** They draw 5.7%
      of video citations, and the SERP video carousel is shrinking. One
      uncontrolled single-brand test did find Shorts cited more often per
      video than long-form on Google surfaces (26% vs. 8%;
      [[otterly-blogs-to-video-experiment-2026]]). Cutting long-form into
      Shorts is a cheap test, not a strategy. See Conflicting Evidence on
      [[video-seo]].

## 2. On-site watch pages (Google video features)

- [ ] One video per page, prominent, and the reason the visitor is
      there.
- [ ] The page is indexed and already performs in Search. A weak page's
      video is never considered.
- [ ] Embed with `video`, `embed`, `iframe` or `object`. No loading on
      click or swipe, no URL fragments. JS-injected video appears in the
      rendered HTML.
- [ ] Video not hidden behind other elements. Paywalled video has
      paywall structured data.
- [ ] Unique page title and meta description for each watch page.
- [ ] Thumbnail at a stable URL (no expiring CDN links), with the same
      URL in all metadata. At least 60x30 px, in a supported format, not
      blocked by robots.txt or a login.
- [ ] Video file or stream fetchable: supply `contentUrl` and don't
      block it with robots.txt or `noindex` (needed for previews and key
      moments). Both the page host and the streaming host can handle
      crawling.
- [ ] VideoObject structured data and/or a video sitemap. Required:
      `name`, `thumbnailUrl`, `uploadDate` (ISO 8601 with timezone).
      Add `contentUrl` (or `embedUrl`), `description` and `duration`.
      Unique name, description and thumbnail per video. Validate with
      the Rich Results Test. See [[google-video-structured-data]],
      [[structured-data-and-ai-search]] and
      [[xml-sitemap-optimization-checklist]].
- [ ] Key moments: Clip markup (exact labelled segments, no two sharing
      a start time) or SeekToAction (timestamp URL pattern, needs
      fetchable files). Both need a video of 30+ seconds and a URL that
      can deep-link to a timestamp (e.g. `?t=30`).
- [ ] No `expires` / `<video:expiration_date>` unless the video really
      expires. A past date silently drops it from video results.
- [ ] Optional: cap previews with `max-video-preview`. Livestreams:
      `BroadcastEvent` markup plus the Indexing API for the LIVE badge.
- [ ] YouTube or Vimeo embeds are fine: the video can be indexed on both
      your page and the platform page. Still add markup on your page.
- [ ] Don't promise a video feature. Google says markup doesn't
      guarantee one.
- [ ] Monitor in Search Console: video indexing report, video rich
      result report, and the Videos search appearance filter.

## 3. YouTube structure (YouTube ranking + AI citation)

- [ ] **Long-form first, about 8–15 minutes.** 10–20 minutes is the
      largest cited bucket in Otterly's data; in B2B, 5–15 minutes takes
      47.5% of citations with a median of 8.4
      ([[airops-youtube-ai-search-b2b-2026]]). Software buyers watch 3–30
      minutes in research mode.
- [ ] **Answer in the first minute.** AI Overviews' median timestamped
      citation lands 60 seconds in, and intro/hook chapters are cited at
      2.3x their share; summaries and outros at 0.3x. State the verdict or
      definition early.
- [ ] **Chapters with timestamps in the description.** Google AI
      surfaces cite at the chapter level, and chaptered videos get cited
      across 2–5 chapters. This is also how YouTube video gets key
      moments in Google Search. Google's format: `[h:]mm:ss` with the
      label on the same line, one per line, linked, chronological, each
      label at least one word ([[google-video-structured-data]]).
      Name chapters after the questions buyers ask, and make each segment
      make sense on its own: AI Mode lands within 5 seconds of a chapter
      start 48.8% of the time, and chaptered videos take 39% of B2B
      citations from 26% of cited videos ([[airops-youtube-ai-search-b2b-2026]]).
- [ ] **Long, specific description.** Description length is the
      strongest measured positive (r = 0.31). AI Mode sometimes builds
      answers from it directly.
- [ ] **Review and correct the transcript before publishing.** AI Mode
      sometimes quotes the auto-generated transcript, and spoken content
      counts toward YouTube relevance.
- [ ] **Title for intent, not exact match.** Only 6% of top-3 videos
      used exact-match titles in one study.
- [ ] **Custom thumbnail** (89% of top-3 videos had one).
- [ ] **Build for retention in the first 30 seconds.** Watch time is
      judged per query, and recommendations reward predicted
      satisfaction, not clicks.
- [ ] **Stay on one topic across the channel.** Channel authority is a
      quality input for informational queries.
- [ ] **Don't chase views or subscribers as a citation proxy.** They show
      no correlation with citation (r ≈ -0.03); small channels get
      cited.

## 4. Brand-level AI visibility

- [ ] **Earn mentions from creators on YouTube.** YouTube mentions are
      the strongest brand-level AI visibility correlate (~0.737). See
      [[ai-visibility-correlation-factors]].
- [ ] **Get reviewed in best-of and comparison videos.** Review and best-of
      videos are 7.5% of cited B2B videos but 24.3% of citations. Find the
      creators who already review your category and give them what they
      need ([[airops-youtube-ai-search-b2b-2026]]).
- [ ] **Publish demos and walkthroughs on your own channel,** mapped to
      evaluation and purchase questions. Brand channels earn 37.7% of B2B
      YouTube citations on Google's AI surfaces, and most demo citations.
- [ ] **Don't promise lift from uploading alone.** One experiment found
      no citation lift from publishing your own videos
      ([[otterly-ai-keyword-research-2026]]).

## 5. Measure honestly

- [ ] Tie video to pipeline, not views. Under half of companies connect
      video to CRM, and most ROI figures are self-reported (Wyzowl: 82%,
      down from 93%).
- [ ] Track video citations per engine separately (Google AI surfaces
      vs. the rest). See [[ai-visibility-measurement-methodology]]. Judge
      video on AI Overviews and AI Mode; in B2B data every other engine
      cites YouTube in under 0.5% of answers, so a ChatGPT-only check will
      say video doesn't work.

## LaunchDarkly priorities (impact vs. effort)

Positions are judgment calls from [[video-seo-research-brief-2026-11]].
**Unconfirmed assumption:** that LaunchDarkly has a webinar and demo
library worth repurposing. If it doesn't, items 1–2 become net-new
production and move down the list.

1. **Add chapters and long descriptions to existing YouTube videos.**
   Low effort, the strongest measured citation levers, and AIO cited
   YouTube on 51 of 100 B2B software queries
   ([[derivatex-two-googles-one-query-aio-vs-serp-2026]]).
2. **Republish webinars and demos as chaptered long-form YouTube
   videos**, with reviewed transcripts.
3. **Audit the Search Console video indexing report.** Confirm which
   docs and blog embeds show "Video is not the main content of the
   page", and stop expecting video features from them.
4. **Build watch pages for a few flagship videos** on launchdarkly.com,
   only where the page already performs.
5. **Earn creator coverage on YouTube** (DevRel / partner channels). See
   [[launchdarkly-ai-visibility-devrel-brief]].
6. **Deprioritize** self-hosted video aimed at SERP features. Treat
   Shorts as an optional add-on cut from long-form, worth testing only if
   Gemini and Google AI surfaces matter to your audience.

For coding-agent discoverability, video is a weak lever: ChatGPT and
Claude barely cite YouTube, so docs stay the main path
([[optimizing-for-coding-agent-recommendations]]).

## See also

- [[video-seo]] — the concept page
- [[video-script-and-production-checklist]] — the same guidance split by role, for script writers, presenters and producers
- [[image-seo-checklist]] — the sibling media checklist
- [[geo-content-optimization-tactics]] — YouTube-specific AI tactics in
  context
- [[technical-seo-audit-checklist]]
