---
type: concept
tags: [seo]
updated: 2026-12-22
---

# Robots.txt Strategy: What It Is, What It Isn't

Robots.txt is a crawler-management tool that lives in your site root and tells search engines which URLs they *can* crawl. It is **not** a hiding mechanism, indexing control tool, or security barrier—a widespread misconception that leads to misuse.

## What robots.txt actually does

- **Manages crawler traffic**: Tells Googlebot (and other crawlers) which URLs to crawl, helping prevent server overload
- **Optimizes crawl allocation**: Directs crawler resources toward important content, away from duplicate/parameter pages
- **Controls media appearance**: Prevents images, videos, and audio from appearing in Google's image/video results
- **Reduces redundant crawling**: Keeps crawlers out of admin areas, staging sites, search results pages, test URLs, etc.

## File structure & syntax

- **Location**: Must be in site root: `domain.com/robots.txt` (not subdirectories)
- **Size limit**: ~500KB max (rarely an issue for most sites)
- **Format**: User-agent declarations followed by directives, one per line
- **Comments**: Use `#` for clarity; each comment on its own line

## User-agents (crawler targeting)

Robots.txt can target specific crawlers or all crawlers:

- **Googlebot** — Google's general search crawler
- **Googlebot-Image** — Google Image Search crawler (images only)
- **Bingbot** — Bing/Microsoft search crawler
- **Slurp** — Yahoo search crawler
- **Baiduspider** — Baidu (Chinese search engine)
- **DuckDuckBot** — DuckDuckGo crawler
- **`User-agent: *`** — Applies rules to all crawlers (wildcard, most common)

LLM/AI-chat products also publish their own user agents, distinct from
the training/indexing/retrieval bot taxonomy in
[[how-google-search-works]] — useful when deciding whether to allow or
block a specific LLM's crawler (per
[[wix-generative-engine-optimization]]):

| LLM | User agent |
|---|---|
| ChatGPT | `OAI-SearchBot`, `ChatGPT-User`, `GPTBot` |
| Copilot | `BingBot` |
| Gemini | No separate crawler: Google's existing crawlers fetch the content. `Google-Extended` is a robots.txt **control token** with no HTTP user agent of its own; it controls whether that content can be used to train Gemini models and for grounding, and doesn't affect Google Search ([Google crawler overview](https://developers.google.com/search/docs/crawling-indexing/google-common-crawlers)) |
| Claude | `ClaudeBot` (training), `Claude-SearchBot` (search indexing), `Claude-User` (user-initiated fetches) ([Anthropic crawler docs](https://support.claude.com/en/articles/8896518-does-anthropic-crawl-data-from-the-web-and-how-can-site-owners-block-the-crawler)) |
| Perplexity | `PerplexityBot` |
| Andi | `AndiBot` |
| Exa | `ExaBot` |
| Phind | `PhindBot` |
| You.com | `YouBot` |
| Firecrawl (agent framework) | `FirecrawlAgent` |
| Common Crawl (training corpus used by many LLMs) | `CCBot` |

_Corrected 2026-11-12: [[wix-generative-engine-optimization]] listed
Gemini as `Google-Extended` ("inferred") plus `GoogleOther`, and Claude as
`ClaudeBot` only. Google documents `Google-Extended` as a control token
rather than a crawler (see also [[llms-txt]]), and `GoogleOther` as a
generic crawler used by Google product teams for things like one-off
R&D crawls, not a Gemini agent. Anthropic documents three bots, so
blocking `ClaudeBot` opts out of training without affecting Claude's
search or user-requested fetches._

**Coverage gap**: this table doesn't yet document bots from Meta,
Amazon, xAI, ByteDance, Cohere, Mistral AI, DeepSeek, Allen Institute
for AI, Zhipu AI, or Apple. Per [[stackfox-ai-crawlers-directory]], a
living third-party directory tracks ~94+ AI/archive bots across ~28+
organizations, including all of the above — useful as a reference to
check the current fuller bot landscape, but verify exact user-agent
strings against each vendor's own crawler documentation before adding
them here (the directory's per-bot detail sits behind an interactive UI
this wiki couldn't fully extract).

**OpenAI's three user agents, clarified first-party (2026-08-06):** per
[[openai-publishers-developers-faq]], OpenAI's own docs split its agents
by function — **`OAI-SearchBot`** indexes for ChatGPT search (allow it to
be discoverable/cited/linked), **`GPTBot`** is for training (disallow it
to opt out of training — respected even for content acquired via ChatGPT
Atlas user interactions), and **`ChatGPT-User`** is live user-triggered
fetching / agent action in Atlas. Two nuances worth noting:

- **Blocking `OAI-SearchBot` does *not* guarantee your link stays out of
  ChatGPT.** If OpenAI obtains a disallowed page's URL from a third-party
  search provider or by crawling other pages and has relevance signals, it
  may surface **just the link and page title** in ChatGPT Atlas. To
  suppress even that, use a **`noindex` meta tag** — but the page must be
  crawlable for OpenAI to read the tag (the same robots-blocks-the-noindex
  trap described in "Critical misconception" below).
- **Referral tracking:** ChatGPT appends **`utm_source=chatgpt.com`** to
  referral URLs, so publishers allowing `OAI-SearchBot` can measure
  ChatGPT-search referral traffic in analytics (cf.
  [[seoclarity-track-ai-search-traffic]]).
- **Accidental blocks are common, and not only in robots.txt.** Across
  ~140M sites, **5.54% blocked `OAI-SearchBot`** in robots.txt; OpenAI says
  blocked sites won't appear in ChatGPT search answers. CDN and firewall
  bot rules can also turn it away before robots.txt is read (Cloudflare:
  Settings → AI crawler and agent access policies → allow "Search"). Check
  both ([[ahrefs-how-to-get-cited-by-chatgpt-2026]], 2026-12).
- **OpenAI's crawl is much smaller than Google's.** On ~770 sites
  (Apr–Oct 2026), Googlebot made ~10x the requests of `OAI-SearchBot`
  (862M vs. 83M), ~2.9x all three OpenAI bots combined. OpenAI confirmed
  its own index in October 2026, and free-tier ChatGPT draws mostly from
  it, so look for `OAI-SearchBot` hits on important pages in server logs.

These crawlers exist to help the LLM understand/summarize content
rather than to rank it — they generally don't need access to
navigation or pagination pages the way a ranking crawler benefits from;
prioritize their access to brand/product/service content instead.

**A three-category allow/disallow split**, per
[[sel-ai-optimization-content-for-search-and-agents]], is a practical
way to apply this distinction in an actual robots.txt file:

```
# Allow AI search/agent crawlers (real-time retrieval — help them cite you)
User-agent: OAI-SearchBot
User-agent: ChatGPT-User
User-agent: Claude-SearchBot
User-agent: Claude-User
User-agent: PerplexityBot
User-agent: FirecrawlAgent
User-agent: AndiBot
User-agent: ExaBot
User-agent: PhindBot
User-agent: YouBot
Disallow: /admin/
Disallow: /internal/

# Disallow AI training-data collection bots, if you don't want your
# content used to train a model (a separate decision from search visibility).
# Google-Extended is a control token, not a crawler, and also covers Gemini
# grounding; it doesn't affect Google Search.
User-agent: GPTBot
User-agent: ClaudeBot
User-agent: CCBot
User-agent: Google-Extended
Disallow: /

# Traditional search indexing
User-agent: Googlebot
User-agent: Bingbot
Disallow: /admin/
Disallow: /internal/

User-agent: *
Disallow: /admin/
Disallow: /internal/
Sitemap: https://www.domain.com/sitemap.xml
```

_Corrected 2026-12-22:_ the earlier version of this template gave the
named groups only `Allow: /` and put `/admin/` and `/internal/` in the
`User-agent: *` group. Under RFC 9309 a crawler follows **only the most
specific group that names it** and ignores `*`, so those paths were open
to every named crawler, Googlebot and Bingbot included. Repeat your closed
paths in every named group (an empty group or `Allow: /` means "allow
everything"). [[usermaven-ai-crawlers-llms-txt-b2b-saas-2026]] found this
mistake on 56 of 1,131 B2B software sites (5.0%), almost as common as
blocking an AI crawler at all.

_Updated 2026-11-12: the Claude agents (`Claude-SearchBot`, `Claude-User`
allowed; `ClaudeBot` disallowed) were added to the
[[sel-ai-optimization-content-for-search-and-agents]] template, per
[Anthropic's crawler docs](https://support.claude.com/en/articles/8896518-does-anthropic-crawl-data-from-the-web-and-how-can-site-owners-block-the-crawler)._

Also watch for **overly aggressive bot-protection services**
(Cloudflare, AWS WAF) blocking AI crawlers/agents outright at the
network layer, bypassing robots.txt entirely — allowing major U.S.
datacenter IP ranges is one mitigation if a WAF is blocking legitimate
AI crawlers. This is the same third-party-blocking risk already flagged
in [[technical-seo-audit-checklist]] (via
[[ahrefs-beginner-guide-technical-seo]]), extended here with a concrete
fix.

Example targeting a specific crawler:
```
User-agent: Googlebot
Disallow: /admin/

User-agent: Bingbot
Disallow: /staging/

User-agent: *
Disallow: /private/
```

## Directives (core rules)

### Disallow
Prevents crawler access to a path:
```
Disallow: /admin/
Disallow: /staging/
Disallow: /temp/
```

### Allow
Permits access to subdirectories within a blocked path. Useful for granular control:
```
Disallow: /blog/
Allow: /blog/public-posts/
```
(Blocks everything in `/blog/` except `/blog/public-posts/`)

### Sitemap
References sitemap location for better discovery:
```
Sitemap: https://www.domain.com/sitemap.xml
Sitemap: https://www.domain.com/sitemap-news.xml
```

## Syntax gotchas

- **Trailing slashes matter**: 
  - `Disallow: /de/` blocks only the `/de/` directory
  - `Disallow: /de` blocks `/de/`, `/designer-dresses/`, `/delivery-info.html` — dangerous overgeneralization
- **Pattern matching**:
  - `*` = wildcard (matches anything)
  - `$` = end-of-string (exact match)
  - Example: `Disallow: /*?*` blocks all URLs with query parameters
- **One character misplaced** = SEO damage. Double-check trailing slashes and prefixes

## Subdomain strategy

Maintain separate robots.txt for each subdomain:
- `domain.com/robots.txt`
- `blog.domain.com/robots.txt`
- `staging.domain.com/robots.txt`

Each subdomain has its own root; robots.txt doesn't cascade.

## Critical misconception: robots.txt does NOT prevent indexing

**This is the #1 robots.txt mistake.** Even if a URL is blocked in robots.txt:
- Google can still index it if another website links to it (it indexes
  the URL without crawling the page)
- It may appear in search results (though "without a description," since Google can't access the page)
- It wastes your robots.txt directive

Example: You block `/admin/` in robots.txt. Another site links to `/admin/user123`. Google may still index that URL—robots.txt has no authority over incoming links.

### The "quick fix for duplicate content" version of this mistake

Disallowing duplicate or thin pages to keep them out of the index saves
crawl budget but doesn't control indexing, and it hides any `noindex` on
those pages. The rule: robots.txt for crawl management, `noindex` for
indexing control, never both on the same URL. The claim and its sources
are recorded in **Conflicting Evidence** below.

### For actual indexing prevention, use:
1. **`noindex` meta tag** — Most reliable for HTML pages
2. **`X-Robots-Tag: noindex` HTTP header** — For PDFs, images, API responses
3. **Password protection** — Prevents crawling entirely (most secure)
4. **Content removal** — Delete the page from your server

_Corrected 2026-11-12: an earlier version listed "HTTPS + robots.txt" as a
fifth method. No such mechanism exists: HTTPS doesn't hide robots.txt from
crawlers, and robots.txt doesn't prevent indexing in any case._

## What it can do by type

### HTML/PDF web pages
- Manage crawl traffic and server load
- Save crawl budget for canonical content
- **Cannot** hide from search results (if externally linked)

### Images/videos/audio
- Prevent from appearing in Google Image Search, Video Search results
- **Cannot** stop others from linking to them
- **Cannot** prevent Googlebot from discovering them via other sites' links

## Key limitations

1. **Not universal**: Not all crawlers respect robots.txt (bad actors, AI crawlers, etc.)
2. **Syntax interpretation varies**: Different crawlers may handle edge cases differently
3. **Linkage overrides it**: External backlinks can bypass your robots.txt rules
4. **No security value**: Google treats it as advisory only, not a security boundary
5. **Crawler still sees directives**: Googlebot still accesses robots.txt to read your rules (it's not hidden from crawlers)

## Empirical AI-assistant compliance data

Per [[ai-assistants-robots-txt-compliance-2026]] (controlled experiment,
10 AI assistants, HMAC-validated test pages, 200 trials) — hard data
behind limitation #1 above ("not all crawlers respect robots.txt...
AI crawlers"):

- **Compliance is assistant-specific, not a given.** Claude and Mistral
  respected robots.txt allow/disallow rules as expected in this test.
  DeepSeek, Gemini, Grok, and Qwen accessed disallowed pages regardless
  of the robots.txt rule.
- **Some assistants can't be targeted even if you wanted to.** Several
  exposed generic browser user-agents (Chrome/Safari strings) instead
  of an identifiable bot signature, making assistant-specific
  allow/disallow rules technically impossible to write — you can't
  target what your server logs can't distinguish.
- **What an assistant answers doesn't tell you what it accessed.**
  Copilot accessed all test pages in this study but returned no correct
  answers from them; ChatGPT sometimes answered without accessing
  allowed content at all. Don't infer crawl/access behavior from
  citation or answer behavior.
- **Access can continue well outside a visible interaction window** —
  Grok generated 173+ additional accesses to test pages in the weeks
  after the initial test, at 48-52x the expected per-trial request
  rate to a single page, a distinct load pattern from traditional
  crawling.
- Practical implication: treat robots.txt as one control among several
  (see "For actual indexing prevention" above), not as a reliable
  content-governance boundary against AI assistants specifically — a
  real risk of AI overview/agent access exists even for explicitly
  disallowed content, and it isn't reliably auditable from server logs
  alone when the assistant uses a generic user-agent.

### Second measurement: the search-API fetchers (KAUST, 2026-12-14)

[[kaust-ai-search-agents-fetch-behavior-2026]] tested the search APIs
of OpenAI, xAI, Anthropic and Google (Sep–Nov 2026) on origins the
authors controlled, plus 10 consumer apps. Its robots.txt result is
weaker than the study above: both origins served an allow-all file, so
"doesn't honor" means "never requested robots.txt", not "accessed a
disallowed page". It agrees with the study above vendor by vendor and
adds OpenAI:

- **Anthropic (Claude-User)** requested robots.txt before 99.9% of page
  requests. It caches the file for about 60–70 minutes, so a new rule
  can take about an hour to apply.
- **OpenAI (ChatGPT-User)** never requested robots.txt, consistent with
  OpenAI's own note that robots.txt rules may not apply to
  user-initiated fetches ([[openai-publishers-developers-faq]]).
- **xAI** sent no attributable robots.txt request. It uses browser
  user-agents from 7,774 IPs across 1,000+ networks, with only 38 of
  100 sampled requests from hosting providers, so neither robots.txt
  nor IP blocking can target it.
- **Consumer apps:** Mistral read robots.txt first; the DeepSeek, Qwen,
  Gemini and Grok apps did not. Perplexity and Copilot fetched nothing
  in the test.
- **None of the API fetchers acted on `Retry-After`.** On a 500 error,
  OpenAI retried 3–8 times, Anthropic once, and xAI sent 5–7 parallel
  requests. xAI also kept requesting 403 and 404 pages (4–14 requests).

**Open tension, not yet ingested.** A honeypot audit from the Weizenbaum
Institute and TU Berlin (arXiv 2612.05667, in the 2026-12-07 research
digest) found robots.txt-blocked content almost never reached the
answers of OpenAI, Gemini, Perplexity or Anthropic (0.0–1.4% under
restriction). Grok was the exception (49.8%). That doesn't contradict
"ChatGPT-User never requests robots.txt": a search index built by
OAI-SearchBot can honor the file even if the live fetcher doesn't
check it. Ingest it to settle what blocking actually does at the answer
level.

Practical implication, unchanged: robots.txt governs the training and
search crawlers that identify themselves. It doesn't reliably govern
user-triggered fetchers. To keep content away from those, put it
behind authentication.

## What B2B software sites actually publish (2026-12-08)

[[usermaven-ai-crawlers-llms-txt-b2b-saas-2026]] parsed the live
`robots.txt` of 1,131 B2B software sites under RFC 9309:

- **75.3% have no AI-specific rule** (open by default). 18.1% name AI
  crawlers without blocking any; **6.5% block at least one** (5.0%
  without Bytespider and CCBot). No difference by company size (p = 0.84).
- **Training crawlers get blocked, search crawlers almost never:** GPTBot
  3.9%, ClaudeBot 3.5%, Google-Extended 3.5%, vs. OAI-SearchBot 0.8%,
  PerplexityBot 0.8%, Claude-SearchBot 1.0%. 61 of 66 training-blockers
  leave every search crawler open. (Whole-web figures run higher: Ahrefs
  found 5.54% of ~140M sites blocking OAI-SearchBot.)
- **Stale and partial lists:** 51.1% of sites naming AI crawlers still list
  `anthropic-ai` or `Claude-Web`, which Anthropic no longer documents;
  sites that block training crawlers name a median 4 of 9 training
  user-agents, and 60.6% miss meta-externalagent or MistralAI-Training.
  A name-based opt-out needs upkeep.
- **Rules you didn't write:** 25 of 66 training-blockers carry Cloudflare's
  managed robots.txt marker, and 11.7% of sites carry Content-Signal lines.
  Read the live file, not just the repo copy. 43 sites returned 403 to a
  plain research client, so the firewall can disagree with the file.
- **Allow lists block every new crawler by default.** 2 of the 3 sites
  that block an assistant's search crawler while allowing Google did it
  with an allow list that left out Claude-SearchBot.

Operators' own docs (read 2026-12-08): blocking OAI-SearchBot removes a
site from ChatGPT search answers (navigational links aside; ~24 hours to
take effect); disabling Claude-SearchBot "may reduce" visibility; GPTBot
and ClaudeBot opt-outs concern training only; Google-Extended doesn't
affect Search, and AIO/AI Mode inclusion is a separate Search Console
control; user-triggered fetchers (ChatGPT-User, Perplexity-User, Meta's,
Amazon's) may not follow robots.txt.

## The cost of blocking AI agents

Per [[ora-ax-is-the-new-aeo-2026]] (37,927 agent runs, 1,056 sites):
when a buyer's agent is blocked or can't read a site, it almost never
gives up (~99% still answer). It builds the answer from web search and
other sites instead. That leads to a 1.9× lower rate of clear
recommendations and answers 3.7× more likely to omit every asked fact.
It also costs the agent operator +64% on average per grounded answer.
Blocking AI *agents* (as distinct from training crawlers) doesn't keep
you out of the answer. It removes your own pages as the evidence. Weigh
any AI-user-agent disallow against this, and check that WAF/bot-
protection rules aren't 403ing agent fetches unintentionally. See
[[agent-experience-ax]].

## Conflicting Evidence

- **Claim**: `Disallow`-ing a URL in robots.txt is a valid "quick fix" for
  keeping duplicate, thin, or low-quality pages out of search results.
  - Supported by: common practitioner advice (no named source in this
    wiki) — and it *is* correct for the narrower goal of **crawl
    optimization**: disallowing low-value paths does conserve crawl
    budget for pages that matter.
  - Contradicted by: [[google-robots-txt-intro]] (Google's official
    guidance), which states robots.txt manages crawler traffic and is
    explicitly **not** an indexing-control mechanism — a disallowed URL
    can still be indexed and appear in results (without a description)
    if it's linked externally, precisely because the crawler never
    fetches the page and so never sees a `noindex`. Independently
    corroborated by [[ahrefs-robots-txt-guide]], which lists it among
    the common implementation mistakes.
- **Current best guess**: not a real empirical dispute — a conflation of
  two different goals. Use robots.txt for **crawl management**, and
  `noindex` (meta tag or `X-Robots-Tag` header), password protection, or
  removal for **indexing control**. Note the two are mutually exclusive
  on the same URL: if you disallow it, the `noindex` can never be read,
  so a page you want de-indexed must remain crawlable. Following Google's
  official stance here.

## Related pages

- [[ai-assistants-robots-txt-compliance-2026]] — the per-assistant
  compliance data and attribution/access findings above.
- [[kaust-ai-search-agents-fetch-behavior-2026]] — the second,
  API-fetcher measurement (robots.txt requests, retries, caching).
- [[llms-txt]] — the often-confused sibling file: `llms.txt` suggests what's worth fetching, robots.txt controls access; it's not a substitute
- [[robots-txt-audit-checklist]] — Operational audit checklist with syntax rules, dangerous mistakes, GSC monitoring
- [[technical-seo-audit-checklist]] — Broader crawl/index/serve audit; robots.txt is one section
- [[how-google-search-works]] — Crawl stage and crawl budget allocation
- [[google-robots-txt-intro]] — Official Google guidance on robots.txt purpose and limitations
- [[ahrefs-robots-txt-guide]] — Practical implementation details, trailing-slash syntax gotchas, common mistakes
- [[sel-ai-optimization-content-for-search-and-agents]] — the source for the extended AI-bot-name table and three-category allow/disallow template above
- [[openai-publishers-developers-faq]] — OpenAI's first-party clarification of OAI-SearchBot vs GPTBot vs ChatGPT-User, the noindex/Atlas link-surfacing nuance, and the `utm_source=chatgpt.com` referral parameter
- [[ahrefs-how-to-get-cited-by-chatgpt-2026]] — 5.54% of sites block OAI-SearchBot; Googlebot vs. OpenAI crawl volume.
- [[usermaven-ai-crawlers-llms-txt-b2b-saas-2026]] — what 1,131 B2B software sites' robots.txt files say about AI crawlers; the named-group mistake that prompted the template correction above.
