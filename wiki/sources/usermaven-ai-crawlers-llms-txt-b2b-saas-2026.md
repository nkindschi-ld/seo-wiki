---
type: source
tags: [seo, aeo]
date_published: 2026-12-15
date_ingested: 2026-12-22
origin: raw/studies/usermaven-ai-crawlers-llms-txt-b2b-saas-2026.md
---

# 6.5% of B2B Software Websites Block AI Crawlers, 60% Publish llms.txt (Usermaven)

**Citation:** Essa, Imrana (Usermaven Research). "6.5% of B2B software
websites block AI crawlers, and 60% publish llms.txt." Usermaven
Research, 2026-12-15. https://usermaven.com/research/ai-crawlers-b2b-saas

## Data / method

- 1,197 B2B software websites: 1,017 active B2B companies from Y
  Combinator's public directory (stratified random sample by size) plus
  180 large software vendors chosen by hand.
- Homepage, `robots.txt`, `llms.txt` and `llms-full.txt` fetched
  2026-12-08 with an honestly labeled research client (not spoofing any
  crawler), plus a fake-address check on 12-09 to catch sites that return
  the same content for every path.
- `robots.txt` parsed under RFC 9309 for 23 AI user-agents (plus Googlebot
  and bingbot). Validated against 576 manual verdicts (all matched) and a
  second, simpler parser (agreed on 28,275 pairs). Wilson intervals;
  chi-square tests by size.
- Section 6 summarizes each operator's own crawler documentation, read
  2026-12-08.

## Rigor

**4/5.** Careful parsing, validation and honest limits. But it reads
published files only (not what firewalls do), the sample skews to
YC startups, it covers the main host only (not docs subdomains), and it
measures no outcomes. Usermaven sells analytics including AI traffic
tracking; no stake in whether sites block.

## Key takeaways

- **75.3% have no AI-specific rule** (no group naming an AI crawler, no
  site-wide disallow), so they're open by default. 90.8% serve a working
  `robots.txt`; median size 197 bytes.
- **6.5% disallow at least one AI crawler** (5.0% without Bytespider and
  CCBot). Bytespider 5.6%, CCBot 4.5%, meta-externalagent 4.0%, GPTBot
  3.9%, Amazonbot 3.6%, ClaudeBot 3.5%, Google-Extended 3.5%.
- **Search/answer crawlers are almost never blocked:** Claude-SearchBot
  1.0%, OAI-SearchBot 0.8%, PerplexityBot 0.8% (Googlebot 0.7%). Only one
  site disallows the three assistants' search crawlers by name. 61 of 66
  sites that disallow a training crawler leave every search crawler open.
- **Naming AI crawlers to allow them is 2.8x as common as blocking them**
  (18.1% vs. 6.5%).
- **A common robots.txt mistake:** 56 sites (5.0%) disallow paths for all
  crawlers but give AI crawlers their own group with no Disallow line.
  Under RFC 9309 a crawler follows only the most specific group naming it,
  so those paths are open to the named AI crawlers.
- **Lists go stale:** 51.1% of sites that name AI crawlers still list
  `anthropic-ai` or `Claude-Web`, neither on Anthropic's current page.
  60.6% of training-blockers leave meta-externalagent or MistralAI-Training
  open. 25 of 66 training-blockers carry Cloudflare's managed robots.txt
  marker (all small companies). 11.7% carry Content-Signal lines. Google's
  shared AI-training signal (announced 2026-10-30) appeared on none.
- **Size makes no difference to blocking** (4.9%–7.0% per size group,
  p = 0.84).
- **60.2% publish `llms.txt`** (676 of 1,123 with a clear answer; 73.9% at
  201+ employees, p < 0.001; 56.5% counting non-answers as no file).
  16.7% also serve `llms-full.txt`. At least 4% say a tool generated them.
- **llms.txt is being used as a positioning brief:** 70.4% mention pricing,
  46.6% MCP. At least 15.5% contain instructions to AI (which pages to cite,
  not to invent prices), and at least 6.8% tell AI how to describe,
  categorize or recommend the company (10.9% at large companies).
- Sites with `llms.txt` block AI crawlers about as often (7.0% vs. 5.6%).
- **Operators' own docs:** OpenAI says opting out of OAI-SearchBot removes
  a site from ChatGPT search answers (navigational links aside), settings
  are independent, changes take ~24 hours. Anthropic says disabling
  Claude-SearchBot may reduce visibility and accuracy. User-triggered
  fetchers (ChatGPT-User, Perplexity-User, Meta's and Amazon's) may not
  follow robots.txt. **No operator says its crawler reads `llms.txt`**;
  Google lists it among things site owners can ignore.
- 43 of 1,197 sites answered the plain research client with access denied
  for `robots.txt` (24 of them large), a reminder that a firewall can
  answer differently from the file.

## Conflicts and agreement

- Agrees with the no-effect consensus on [[llms-txt]] (no operator reads
  it) and adds the first B2B SaaS adoption baseline, far above the 10.13%
  of 300K domains (SE Ranking) and the 2.13% (2025 Web Almanac) already
  cited. Different populations and dates, not a conflict.
- Not a conflict with [[ahrefs-how-to-get-cited-by-chatgpt-2026]]'s 5.54%
  of ~140M sites blocking OAI-SearchBot: that's the whole web; this is B2B
  software sites (0.8%).
- Exposed a bug in the wiki's own robots.txt template on
  [[robots-txt-strategy]] (named groups without the general group's
  Disallow lines); corrected there.

## Pages updated

- [[robots-txt-strategy]]
- [[robots-txt-audit-checklist]]
- [[llms-txt]]
