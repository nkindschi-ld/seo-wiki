---
type: source
tags: [seo, aeo]
date_published: 2026-12-21
date_ingested: 2026-12-22
origin: raw/studies/seer-hidden-content-ai-citations-2026.md
---

# Same Content, New Container: Hidden Content Moved to HTML (Seer Interactive)

**Citation:** Baginski, Denise. "Same Content, New Container: We Moved
Hidden Content to HTML and AI Citations Grew Over 3x." Seer Interactive
Insights, 2026-12-21.
https://www.seerinteractive.com/insights/hidden-content-ai-citations

## Data / method

- One client (a national automotive brand), one compact-car model page.
  Its feature content sat behind a "View All Features" pop-up. Fewer than
  20% of AI-referred visitors ever reached it.
- The fix moved the same copy onto the page: a short trim summary up top,
  then five expandable sections (engine and chassis, exterior, interior,
  amenities, safety), each as "standard on every trim, then what each
  trim adds". Server-side rendered, using native `<details>`/`<summary>`
  so the text stays in the HTML while collapsed. Live 2026-11-10; the page
  was locked against other changes during the windows.
- 35 shopper questions (18 name the model, 17 category questions that
  don't name the brand) asked of ChatGPT, Perplexity and AI Overviews
  several times a week since August, tracked in Scrunch. 4-week baseline,
  13-day post-launch read. A sister model page that didn't change served
  as the control.
- The change came out of an 8-shopper AI search user study: 6 of 8 named
  side-by-side comparison as the most valuable thing AI gave them.

## Rigor

**2/5.** One page, one brand, about two weeks of post-launch data, and
bundled changes (layout, summary and rendering all at once), so it can't
say which part did the work. The control page and p < 0.001 help, but
this is a pilot. Agency study; tracking relies on a vendor tool (Scrunch,
which the research-scout ledger flags as low-rigor). Engagement and
conversion guardrails aren't reported yet.

## Key takeaways

- **Model-question citations jumped within days.** Perplexity cited the
  page in 72% of answers (13% baseline); ChatGPT 44% (14%). The control
  page rose about 3 points on each (Perplexity 2.0% → 4.7%, ChatGPT
  1.0% → 4.3%).
- **Every model question cited the page at least once** after launch
  (18 of 18, up from 10 of 18).
- **The biggest gains were on content that had been in the pop-up:**
  interior materials 0% → 88%, transmission 0% → 78%.
- **Live-search engines moved first.** Perplexity's jump started the day
  after launch, ChatGPT two days later.
- **AI Overviews never cited the model page**, before or after. It cites
  the model's dedicated specs/features pages, which rose 48% → 65%.
- **Category questions didn't move** in two weeks.
- Practical rule from the authors: view the page source; if the content
  isn't in the raw HTML, assume AI crawlers can't see it. A JavaScript
  accordion and a native one look the same to a shopper but not to a
  crawler.

## Conflicts and agreement

- Agrees with the JS-rendering and "interactive tabs" risk on
  [[technical-seo-audit-checklist]] and the pricing-page finding in
  [[tryprofound-ai-pricing-visibility-2026]] (10 of 77 pricing pages hid
  40%+ of body content). This adds a before/after with a control.
- Extends [[chunkability]]: the "standard, then what each trim adds"
  pattern is a self-contained, quotable section structure.

## Pages updated

- [[technical-seo-audit-checklist]]
- [[chunkability]]
- [[geo-content-optimization-tactics]]
