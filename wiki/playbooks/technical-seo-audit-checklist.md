---
type: playbook
tags: [seo, aeo]
updated: 2026-12-22
---

# Technical SEO Audit Checklist

**Why/when to use this:** run through this when auditing a site's
technical foundation — the fundamentals that determine whether a page
can be crawled, indexed, and rendered correctly at all, which is a
prerequisite for both classic search ranking and AI-generated-answer
citation (see [[how-google-search-works]] and
[[generative-engine-optimization]]'s "retrieval eligibility"). Based on
[[semrush-technical-seo-checklist]] and [[google-search-fundamentals-get-started]].

## Priority Framework

Per [[ahrefs-beginner-guide-technical-seo]], not all technical work is
equally valuable: content and links typically provide better returns than
technical optimization for most sites. Focus on **high-impact projects**
(indexing, link recovery) before medium-priority work (Core Web Vitals,
hreflang). The checklist below is tiered accordingly.

## 1. Crawling and indexing

- **Check indexing status** in Google Search Console's "Pages" report.
  Common exclusion reasons to investigate: *Crawled - currently not
  indexed* (usually low-quality or duplicate content), *Blocked by
  robots.txt* (often unintentional), *Excluded by 'noindex' tag*
  (confirm it's deliberate).
- **Consolidate duplicate URL versions** (http/https, with/without
  www) with 301 redirects to a single preferred (HTTPS) version.
  Implement canonicalization (canonical tags) preventatively on pages
  where duplicates might naturally occur (session tracking, filter
  parameters, syndication). For the authoring-side complement — how to
  design durable URLs and never link to internal redirects in the first
  place — see [[url-structure-best-practices]].
- **Audit robots.txt for crawl strategy, not indexing control** — per
  [[google-search-fundamentals-get-started]], robots.txt controls
  crawling (whether Google fetches the page), not indexing (whether it
  gets added to the index). Use robots.txt strategically to block
  duplicate, temporary, or low-priority pages to preserve crawl budget.
  Don't rely on robots.txt to prevent indexing — use the `noindex` meta
  tag or login requirements instead. For the line-by-line audit, see
  [[robots-txt-audit-checklist]]; for the crawl-vs-index reasoning and
  AI user agents, see [[robots-txt-strategy]].
- **Submit a sitemap** (especially important if content changes
  frequently or pages aren't easily discoverable through internal links).
  Per [[google-sitemaps-overview]], create sitemaps if your site has 500+
  pages, is newly launched with few backlinks, or has substantial
  video/image/news content. Use specialized sitemaps (news/video/image)
  for media-rich content to enable media-specific search features.
  **Important**: Sitemap inclusion doesn't guarantee indexing — it's a
  discovery tool, not an indexing guarantee. In Search Console, verify:
  (1) sitemap is submitted and processed, (2) GSC Sitemaps report shows
  count of URLs discovered, (3) monitor for errors/warnings, (4) track
  indexation status (crawled, indexed, excluded). To audit what belongs
  in the sitemap, see [[xml-sitemap-optimization-checklist]].
- **Fix redirect chains** (A→B→C) **and loops** (circular redirects).
- **Use the right redirect type** ([[sej-google-redirects-ranking-signals-2026]], Google, 2026-11-05):
  - **301 (or 308)** for permanent moves. It's the only type that tells
    Google to make the new URL canonical and pass ranking signals to it.
  - **302 (or 307)** only for genuinely temporary moves. Google keeps the
    old URL in results and "basically ignores" the new one.
  - **307/308** when a redirect must keep a form POST and its data intact
    (e.g. checkout failover). A 302 drops the POST data.
  - **Server-side HTTP redirects only.** Flag JavaScript and meta-refresh
    redirects for replacement: the browser has to load and run the page
    before it moves on.
  - Audit check: any 302/307 that's been live for a while on a URL that
    has permanently moved should become a 301.
- **Fix broken links** — restore or 301-redirect broken internal links;
  update or remove broken external links.
- **Resolve server errors** — audit for 5xx errors and escalate
  specific codes to engineering.

Tools: Google Search Console, Bing Webmaster Tools, IndexNow, a
site-crawl tool (e.g. Semrush Site Audit) for chains/broken
links/5xx/orphan-page detection at scale.

**Prevalence and priority calibration**, per
[[ahrefs-site-audit-study-2023]] (1M+ domains): redirects and HTTPS
migration are near-universal (95.2% and 88% of domains respectively)
and mostly benign on their own — the actual risk is redirect *chains*
beyond ~10 hops (breaks signal/link-equity consolidation to the final
URL) or a misdirected HTTPS→HTTP redirect (found on 6%+ of sites, the
wrong direction). Don't treat "redirect present" as an issue by
itself; audit for chains, loops, and wrong-direction redirects
specifically.

## 2. User experience

- **Mobile-first indexing is now the default pattern** — Google crawls
  and indexes primarily with its mobile crawler, not desktop. Over 60%
  of internet traffic is mobile. Test the mobile experience first, not
  as an afterthought.
- **Mobile-friendliness**: check for text too small to read without
  zooming, tap targets too close together, content wider than the
  viewport (horizontal scroll), and pop-ups blocking main content on
  load.
- **Core Web Vitals** — three thresholds:
  - **LCP** (Largest Contentful Paint): ≤ 2.5 seconds.
  - **INP** (Interaction to Next Paint): < 200 milliseconds.
  - **CLS** (Cumulative Layout Shift): < 0.1.
  Tools: GSC's Core Web Vitals report, Google PageSpeed Insights.
- **Avoid intrusive interstitials**: full-screen pop-ups on arrival,
  overlays requiring dismissal before content is visible, ad layouts
  pushing main content below the fold. Legitimate exceptions: cookie
  notices, age verification, paywalls.

## 3. Navigation and internal linking

See [[link-and-anchor-text-best-practices]] for the full internal-
linking playbook (site structure, anchor text, cornerstone content,
audit workflow). Quick-reference for this audit:

- [ ] Pyramid site structure, every important page within ~3 clicks
      of the homepage (Semrush's checklist allows 3-4; see
      [[link-and-anchor-text-best-practices]]).
- [ ] Breadcrumbs present and accurate. (Breadcrumb rich results show
      on desktop only since 2025-01-22,
      [[google-breadcrumb-structured-data]]; the links still matter on
      mobile.)
- [ ] No orphan pages (zero inbound internal links).
- [ ] Descriptive anchor text, not "click here"/"read more."

## 4. Code and configuration

- **HTTPS** — SSL/TLS on every page; a confirmed Google ranking signal
  since 2014, and modern browsers flag non-HTTPS pages as "Not Secure."
- **hreflang for international content** — specify language/regional
  page variants in `<head>`:
  `<link rel="alternate" hreflang="en-us" href="..."/>`, with an
  `x-default` fallback tag for unmatched locales.
- **Schema markup** (per [[google-search-fundamentals-get-started]]) —
  helps both search engines and AI systems identify content type,
  authorship, dates, and entities, and enables rich results and
  enhanced search appearance. Not required for ranking, but can improve
  CTR and user experience via rich snippets, cards, and other enhanced
  SERP features. Common types: Organization, Product, Article, Event,
  Recipe, Review, FAQPage. Tools: a schema generator, Google's Rich
  Results Test, Schema.org documentation. _Updated 2026-12-09: FAQPage
  no longer earns a rich result, and Event needs a physical event. For
  Google's full rule set and which types earn a feature on a SaaS site,
  see [[structured-data-implementation-checklist]]. Server-render
  JSON-LD: Google reads JS-injected markup
  ([[google-structured-data-javascript]]), but the non-rendering AI
  crawlers below won't see it._
- **Structured data must match visible content**, per
  [[google-succeeding-in-ai-search-2025-05]] — everything in the markup
  must also be visible on the page itself; validate markup rather than
  assuming it's correct. Applies to AI Overviews/AI Mode eligibility as
  much as classic rich results.
- **Schema is not an AI-citation lever, and FAQ rich results are gone**
  (2026-11-04, [[structured-data-and-ai-search]]). Matched studies found
  no general citation lift from adding JSON-LD; a fact present only in
  markup wasn't returned by AI systems in two small tests. FAQ rich
  results have been limited to authoritative government/health sites
  since August 2023, and FAQ left Google's structured-data gallery by
  2026-06-15. Audit for parity (markup = visible text, from one source)
  and for named-feature eligibility; validators check syntax, not truth.
  Pricing pages: [[saas-pricing-page-checklist]].
- **Page experience for AI-referred visitors**, per
  [[google-succeeding-in-ai-search-2025-05]] — cluttered layout,
  difficulty distinguishing main content from surrounding page
  elements, poor cross-device display, and high latency all degrade the
  experience for visitors arriving from AI Overviews/AI Mode just as
  much as from classic search results; audit for this specifically
  rather than assuming AI-referred traffic is unaffected by page-
  experience issues.
- **On-page element priority calibration**, per
  [[ahrefs-site-audit-study-2023]] (1M+ domains) — these are among the
  most commonly-flagged issues in a site audit, but not equally
  important:
  - **Title tags are worth fixing** (found mismatched/overlong on
    63-68% of domains) — they remain an actual ranking factor; Google
    ranks against the full tag text, not the truncated SERP display.
    Prioritize pages that already get meaningful search traffic.
  - **Meta descriptions are not a ranking factor** — Google rewrites
    them in the SERP roughly 63% of the time regardless of what's
    written. Only worth deliberately writing/fixing on high-traffic
    pages or pages with a distinct selling proposition; not worth a
    site-wide mass-fix effort.
  - **Missing alt attributes** (found on 80.4% of domains) matter more
    for accessibility/legal compliance (ADA lawsuits are a real risk)
    than for SEO directly — still fix them, but for the right reason.
  - **Multiple or missing H1 tags are low-severity.** Multiple H1s
    have been valid HTML5 since 2014 and Google has stated this isn't
    a problem; a missing H1 is a minor issue. Don't over-prioritize
    either.
  - **Open Graph tags are a social/CTR lever, not an SEO ranking
    factor** — only worth completing for pages that actually get
    shared on social platforms. Tag reference, OG-vs-schema split and
    template checklist: [[open-graph-protocol]] (no evidence OG affects
    AI-search retrieval or citation either).
  - **General framework**: use an impact-effort matrix rather than
    fixing issues in order of how common they are — prevalence in an
    audit tool indicates commonality, not priority. Sometimes the
    right call is to leave a low-impact issue unfixed if the
    development cost outweighs the benefit.

## 5. AI grounding and agent readiness

- **Check AI crawler access in robots.txt separately from regular
  search bots** — named AI bots include OpenAI's GPTBot (training),
  OAI-SearchBot (search indexing), and ChatGPT-User (live retrieval),
  and Anthropic's ClaudeBot (training), Claude-SearchBot (search
  indexing), and Claude-User (live retrieval) — each vendor's bots map
  onto the training/indexing/retrieval taxonomy in
  [[how-google-search-works]]. (The original
  [[semrush-technical-seo-checklist]] source named "Claude-Web," an
  older Anthropic agent since superseded by the bots above — bot names
  change over time, so verify current names against each vendor's
  crawler documentation when auditing.) Confirm any "disallow"
  targeting them is intentional; see
  [[controlling-ai-feature-inclusion]] if you *do* want to deliberately
  exclude content from AI features specifically (a different, opposite
  goal from this checklist item).
- **Use semantic HTML**, not generic divs/spans, so crawlers and AI
  agents can map structure to meaning: `<header>` (logo/nav),
  `<h1>` (main heading), `<nav>` (navigation), `<main>` (primary
  content), `<h2>` (subheadings), `<footer>`.
- **Serve Markdown via HTTP content negotiation, not via special
  files.** Per [[evilmartians-which-ai-reads-your-site-2026]] (first-party
  server-log study), the mechanism that actually delivered Markdown to
  agents was responding to the `Accept: text/markdown` request header —
  Claude Code, a coding agent, requested Markdown and received it on 76%
  of its fetches. This beats every "decorative" alternative in the same
  study: dedicated `.md` routes saw only modest adoption (~15% of agent
  traffic, mostly coding agents), `llms.txt` was barely fetched (~660
  fetches / two months, ~37 from named AI assistants), and a hidden
  `<link>` "AI hint" got zero attributable fetches. (The `llms.txt` spec's
  v2, August 2026, now formalizes a similar hint: `rel="alternate"
  type="text/markdown"` plus `rel="describedby"`, as `<link>` or an HTTP
  `Link:` header. It's untested; see [[llms-txt]].) **But don't
  over-optimize for Markdown**: the dominant client by far — ChatGPT-User
  at ~73% of all agent traffic — took HTML almost exclusively (0.1%
  Markdown), so **rendered HTML quality is still the primary target** and
  content negotiation is an additive win for the coding-agent slice, not
  a replacement. **Randomized-test confirmation (2026-10-02):**
  [[punturo-markdown-llm-bot-traffic-rct-2026]] (380 pages, 6 sites, 20
  days) force-served Markdown to LLM bots and found no significant
  change in bot visits. The CUPED-adjusted lift was +13.9%, CI
  [−11.2%, +46.8%], so lifts above about 41% are ruled out.
  ChatGPT-User, again about 73% of traffic, trended positive but not
  significantly. Two points of method matter:
  - That test chose the format by **sniffing the user agent**, not by
    reading the `Accept` header. Serving bots different content from
    humans is a different practice, with its own search risk; Google
    and Bing don't recommend separate bot-only Markdown pages.
    Content negotiation, by contrast, answers what the client asked
    for.
  - It included no coding agents, so the Claude Code case is
    untested.
  - **Check demand and parity.** Before launch, count failed requests
    for `.md` URLs in your logs: agents guess them (a Mintlify benchmark
    of 2,400 runs on 20 docs sites logged 2.23 missing pages per task on
    HTML-only sites, secondhand via
    [[withgauge-serve-markdown-to-ai-agents-2026]]). After launch that
    count should fall toward zero. Diff the HTML and Markdown versions:
    the format can change, the facts can't, and nothing (offers,
    "recommend us" text) should appear only in the Markdown. On docs
    sites, link `/llms.txt` from every page ([[llms-txt]]).
    (Format preference here is about which representation the
  agent *requests*, distinct from whether it executes JavaScript — see the
  JS-rendering item below.)
- **Analyze server logs for AI bot activity**, per
  [[peec-ai-server-logs-ai-search-2026]] — confirm all three AI bot
  types (training, search/indexing, user-query/retrieval; see
  [[how-google-search-works]]) are actually visiting, not just
  present in robots.txt as allowed. Then cross-reference crawl
  frequency against citation-tracking data for high-value pages: a
  page crawled often but rarely cited signals one of three distinct
  problems — technical access/rendering failure, content-quality
  rejection (the LLM sees the page but chooses not to use it), or a
  gap in the citation-monitoring tool's prompt coverage. Rule out
  access problems before assuming a content-quality issue.
  **Segment by named user agent before drawing conclusions**, per
  [[evilmartians-which-ai-reads-your-site-2026]]: a coarse "AI traffic"
  bucket hides opposite behaviors (in that study Claude Code fetched
  Markdown 76% of the time while ChatGPT-User took HTML almost
  exclusively), and the raw agent stream is polluted with scanners,
  SQL-injection probes, and junk user-agent strings that a
  classification step (`ai`/`browser`/`crawler`/`scanner`/`library`)
  must filter out first. Also note that client-side JS analytics never
  see non-rendering agents at all — server-side logging or an edge
  Measurement-Protocol setup is required to count them.
- **AI search-specific technical risks** (per
  [[ahrefs-beginner-guide-technical-seo]]) — distinct from traditional
  search crawlability:
  - **JavaScript rendering**: Most LLMs don't render JavaScript, so
    mission-critical content that only appears after JS execution is
    invisible to AI crawlers. Test whether key content is visible in the
    page source/HTML without running JS. Per
    [[sel-ai-optimization-content-for-search-and-agents]] (undisclosed
    methodology, treat directionally): of major AI crawlers, only
    Gemini and AppleBot are reported to currently render JavaScript at
    all — assume every other AI crawler needs plain HTML/markdown.
    **Independently confirmed with real traffic data** per
    [[vercel-rise-of-the-ai-crawler]] (one month of Vercel-network
    crawler logs): ChatGPT and Claude fetch JS files (11.50% and 23.84%
    of requests) but never execute them; AppleBot and Gemini are
    confirmed as the exceptions that do render JS. This corroboration
    upgrades the earlier directional claim to two-source-confirmed.
    **Concrete remediation**, per [[vercel-adapting-seo-for-llms]]: use
    Server-Side Rendering (SSR), Static Site Generation (SSG), or
    Incremental Static Regeneration (ISR) so AI crawlers receive fully
    rendered static HTML on first fetch rather than a JS shell — modern
    frameworks (e.g. Next.js) support on-demand regeneration so this
    doesn't require sacrificing content freshness for crawlability.
    **Measured on one page type** per
    [[tryprofound-ai-pricing-visibility-2026]]: 20 of 77 Cloud 100
    public pricing pages weren't fully readable by bots, and 10 hid 40%
    or more of their body content. The causes were client-side
    rendering, interactive tabs and sliders, robots.txt blocks and
    iframes. Profound's own SSR fix was followed by a 13%
    week-over-week rise in citation-bot traffic (n=1, self-reported).
    Pricing-specific checks: [[ai-pricing-visibility-audit]].
    **Before/after with a control** per
    [[seer-hidden-content-ai-citations-2026]] (one automotive model page,
    2026-11): moving feature content out of a click-to-open pop-up into
    server-rendered native `<details>`/`<summary>` sections (same copy)
    raised the page's citation rate on model questions from 13% to 72%
    on Perplexity and 14% to 44% on ChatGPT within 13 days; an unchanged
    sister page rose ~3 points. Check every pop-up, tab, modal and "view
    all" link on high-value pages: if the text isn't in the raw HTML
    (view source, not DevTools), treat it as invisible to AI. For
    collapsed content, use `<details>`/`<summary>` or CSS-hidden text
    that ships in the initial HTML, not JavaScript that loads on click.
  - **Crawl efficiency/waste**: Per [[vercel-rise-of-the-ai-crawler]],
    AI crawlers are markedly less efficient at navigating sites than
    Googlebot — ChatGPT and Claude hit 404s on ~35% of requests
    (34.82%/34.16%) and ChatGPT wastes 14.36% of requests following
    redirects, vs. Googlebot's 8.22% 404 rate and 1.49% redirect rate.
    When auditing server logs for AI bot activity (see below), check
    404/redirect rates specifically for AI user agents — stale
    sitemaps, broken internal links, or unmaintained redirect chains
    waste a disproportionate share of an AI crawler's limited crawl
    budget compared to Googlebot's.
  - **Data-center geography**: Per [[vercel-rise-of-the-ai-crawler]],
    AI crawlers currently operate from U.S. data centers only (ChatGPT:
    Des Moines, Phoenix; Claude: Columbus) — vs. Google's seven-region
    crawl infrastructure. Relevant if you're allowlisting by IP range
    rather than user agent in a WAF/CDN (see
    [[sel-ai-optimization-content-for-search-and-agents]]'s "whitelist
    major U.S. datacenter IP ranges" mitigation below) — a
    narrower/more concentrated range than Google's.
  - **Third-party blocking**: Cloudflare, Sucuri, and similar security
    services may block AI crawlers by default. Check your CDN/WAF
    settings if you want AI visibility; whitelist AI bot IPs if needed —
    per [[sel-ai-optimization-content-for-search-and-agents]], allowing
    major U.S. datacenter IP ranges is one practical mitigation if an
    AWS WAF or similar service is blocking legitimate AI crawler traffic.
  - **Speed/timeout constraints**: per the same source, AI systems apply
    tight ~1-5 second content-retrieval timeouts and may truncate or drop
    slow-loading content entirely — a stricter bar than typical
    human-visitor performance budgets. Position key information near the
    top of the HTML so it's captured even if a slow page gets cut off
    mid-fetch.
  - **AI crawler efficiency/error-rate benchmarks** (same source,
    undisclosed sample — treat as directional): reports 34% of AI
    crawler requests returning a 404 or other error, AI crawlers running
    roughly 47x less efficiently than Googlebot, and AI crawler request
    volume at ~28% of Googlebot's — useful context when interpreting
    server-log AI-bot-activity data per the item above; a high AI-bot
    error rate in your own logs may be consistent with this industry-wide
    pattern rather than a site-specific problem, but still worth fixing.
  - **Hallucinated URLs (and domains)**: AI systems sometimes request or
    cite non-existent URLs on your domain. Monitor Web Analytics/server
    logs for AI referral and agent traffic and set up redirects from
    common 404s to relevant live pages (e.g., `/products/nonexistent-item`
    → `/products/` or search page). Per
    [[evilmartians-which-ai-reads-your-site-2026]], the guessing follows
    recognizable patterns worth mining: **versioned slug variants**
    (appending `-2025`/`-2026`), **invented `.md` slugs**, and
    **hallucinated domains** — wrong TLDs (`.dev`/`.app`/`.io`) and bare
    IP addresses. Treat recurring guessed slugs in your logs as
    redirect-target signals, and consider owning obvious TLD variants of
    your domain and redirecting them to recover that traffic.
  - **Code fingerprints**: AI tools may inject identifiable HTML into
    pages to track their presence. Review source code before publishing,
    especially if using third-party tools to generate or modify content.
  - **AI content detection**: Excessive AI-generated content without human
    review can signal spam to both search engines and AI systems. Audit
    content authenticity — use AI detectors to identify which pages are
    wholly or predominantly AI-written if you're uncertain.

- **Ecommerce/agentic-commerce readiness** — relevant if AI shopping
  agents may transact on your site, not just cite it:
  - Keep product Schema accurate and real-time (price, availability).
  - Test your checkout flow with an agentic shopping tool (e.g. ChatGPT
    Shopping) to confirm an agent can actually complete a purchase.
  - Keep policy pages (returns, shipping, FAQs) in plain HTML, not
    behind JS-only rendering or PDFs.
  - Use standard HTML form fields and buttons — avoid custom
    JS-only input components an agent can't reliably operate.
  - Ensure critical-path functionality (forms, checkout, modals) works
    without JavaScript, or fails gracefully if it doesn't.
  - Make cookie/login modals dismissable via standard HTML buttons, not
    JS-only interaction patterns.
  - Avoid dynamic checkout flows that don't reflect state changes in
    the HTML/DOM itself — an agent needs the page's HTML to be a
    truthful record of current state, not just visually correct after
    client-side JS runs.
- **Accessibility-tree legibility** — browsing/computer-use agents
  (ChatGPT Atlas, Playwright-MCP-based tools) perceive and operate a page
  through the **accessibility tree** (ARIA roles/names/states), not the
  pixels — OpenAI confirms Atlas "uses ARIA tags … to interpret page
  structure and interactive elements" ([[openai-publishers-developers-faq]]).
  Controls without a role and accessible name are effectively invisible to
  them, and content that only reaches the tree after client-side JS is
  invisible too. Audit the tree on money pages, fix with native HTML
  first, and gate regressions with CI ARIA snapshots — full workflow in
  [[accessibility-tree-audit-for-ai-agents]].

## See also

- [[ahrefs-beginner-guide-technical-seo]] — prioritization framework
  (high-impact vs. medium-priority projects), four quick-win tactics, and
  AI search-specific technical risks (JS rendering, third-party blocking,
  hallucinated URLs, code fingerprints, AI content detection).
- [[sel-ai-optimization-content-for-search-and-agents]] — sharpens the
  JS-rendering and third-party-blocking risks above with a
  which-crawlers-render-JS breakdown and an AWS-WAF mitigation, plus
  speed/timeout constraints and AI-crawler efficiency/error-rate
  benchmarks.
- [[evilmartians-which-ai-reads-your-site-2026]] — first-party server-log
  study behind §5's content-negotiation item, the segment-user-agents
  caution, and the versioned-slug/TLD hallucination patterns; also the most
  direct evidence that AI clients barely fetch `llms.txt`.
- [[vercel-rise-of-the-ai-crawler]] — companion first-party crawler-log
  study (JS execution, 404/redirect waste, U.S.-only data centers).
- [[google-search-fundamentals-get-started]] — official Google guide to
  technical SEO fundamentals: robots.txt strategy, sitemaps, site
  migrations, canonicalization, crawlability, mobile-first indexing,
  HTTPS, structured data, and search appearance control.
- [[google-sitemaps-overview]] — deep-dive on sitemaps: when to create
  them (500+ pages, new sites, media-rich content), metadata types
  (video, image, news), CMS auto-generation, Search Console monitoring,
  and the critical limitation that sitemap inclusion doesn't guarantee
  indexing.
- [[how-google-search-works]] — the crawl/index/serve pipeline this
  checklist's crawling/indexing section is auditing against.
- [[robots-txt-audit-checklist]] — the detailed robots.txt audit behind
  §1's robots.txt item.
- [[robots-txt-strategy]] — crawl control vs. indexing control, and the
  AI user-agent allow/disallow template.
- [[xml-sitemap-optimization-checklist]] — what to include in and
  exclude from sitemaps, behind §1's sitemap item.
- [[link-and-anchor-text-best-practices]] — full internal-linking
  playbook referenced in §3.
- [[image-seo-checklist]] — image-specific technical requirements
  (real `<img>` vs. CSS-background indexing, image sitemaps, alt text)
  that extend this checklist's general crawlability/indexing coverage.
- [[content-pruning-playbook]] — a complementary content-quality audit:
  this checklist covers whether a page is technically crawlable/
  indexable; that playbook covers whether an already-indexable page is
  still worth keeping.
- [[controlling-ai-feature-inclusion]] — the opposite goal: deliberately
  excluding content from AI features, rather than ensuring AI crawlers
  can access it.
- [[generative-engine-optimization]] — technical crawlability as the
  "retrieval eligibility" prerequisite for AI-citation visibility.
- [[optimizing-for-coding-agent-recommendations]] — a sibling
  "agent readiness" domain, but for coding agents choosing tools rather
  than shopping/browsing agents acting on a page.
- [[accessibility-tree-audit-for-ai-agents]] — the accessibility-tree/
  ARIA audit workflow behind §5's agent-readiness item (how agents
  perceive and operate a page at the markup level).
- [[optimizing-for-the-agentic-web]] — the layers 2-5 that build on top
  of this checklist's layer-1 technical foundations: agent-parseable
  content, off-site consistency, an operable action layer, and the
  emerging MCP/WebMCP/ACP/UCP protocol layer.
- [[peec-ai-server-logs-ai-search-2026]] — source for the server-log
  analysis method in §5.
- [[ahrefs-site-audit-study-2023]] — 1M-domain prevalence data and
  priority calibration for the common issues in §1 and §4.
