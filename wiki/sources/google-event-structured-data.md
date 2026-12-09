---
type: source
tags: [seo]
date_published: 2026-09-08
date_ingested: 2026-12-09
origin: raw/articles/google-event-structured-data.md
---

# Event (`Event`) structured data (Google Search Central)

**Citation:** Google Search Central, "Event (`Event`) structured data."
Living documentation, last updated 2026-09-08.
https://developers.google.com/search/docs/appearance/structured-data/event

## What this source is

Google's reference for the event experience in Search and Maps.
First-party docs, with a Google case study (Eventbrite: "100% increase"
in typical year-over-year Search traffic growth; no method given).

## Key takeaways

- **Three ways in.** If you post events on an integrated ticketing or
  social platform, that's enough. Otherwise use a CMS plugin, Data
  Highlighter, or your own markup.
- **Availability.** Nine region/language pairs (US, UK, Canada,
  Australia, India in English; Brazil; Germany; Spain; Latin America).
- **Technical.** One event per page: each event needs a unique URL (a
  leaf page) carrying its markup; don't mark up schedule or listing
  pages. Multi-day events need start and end dates; separately ticketed
  performances each get their own `Event`.
- **Content rules that matter for SaaS.**
  - "Virtual experiences that have no real-world component aren't
    supported. Events must take place in a physical location."
  - Events must be bookable by the general public; members-only or
    invite-only events are ineligible.
  - No non-events: product packages, sales ("50% off until Saturday"),
    business hours, coupons.
- **Dates.** ISO 8601 with a UTC offset; if no timezone, Google uses the
  event location's. Use a bare date when the time isn't known; don't
  write `T00:00:00`.
- **Status.** `EventCancelled` / `EventPostponed` / `EventRescheduled`
  keep the original data in place (rescheduled updates `startDate` and
  may add `previousStartDate`).
- **Required:** `name`, `startDate`, `location`. Recommended include
  `image` (1920 px wide recommended, 720 px minimum; 16×9, 4×3, 1×1),
  `offers` (lowest price including fees; `0` if free), `organizer`,
  `performer`, `eventStatus`, `endDate`.

## Relationship to existing wiki claims

New to the wiki. The key point for a SaaS site: webinars and online-only
launches don't qualify for the event experience; in-person conferences
and meetups open to the public can. Webinar replays belong under
VideoObject instead ([[video-seo-checklist]]).

## Pages this updated

- [[structured-data-implementation-checklist]]
