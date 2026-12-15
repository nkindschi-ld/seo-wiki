---
type: source
tags: [seo, aeo]
date_published: 2026-11-23
date_ingested: 2026-12-14
origin: raw/studies/kaust-ai-search-agents-fetch-behavior-2026.md
---

# Fetch, Read, Reuse: How AI Search Agents Bend the Web's Rules (KAUST)

**Citation:** Chen, Yixi; Qazi, Zafar A.; Canini, Marco; Fahmy, Suhaib A.
"Fetch, Read, Reuse: How AI Search Agents Bend the Web's Rules." arXiv
2611.30546v1 (cs.NI), KAUST and LUMS, 2026-11-23. Preprint, not peer-reviewed.
https://arxiv.org/abs/2611.30546

**Data / method:** a black-box measurement of how AI search fetchers fetch,
read and reuse web pages.
- Two origins the authors control (one behind a CDN with caching bypassed, one
  served directly). Test pages carry unique codes and per-service URL tags, so
  each answer maps to the request behind it. The authors read the access log.
- API services: OpenAI (gpt-5-mini) and xAI (grok-4.3) through OpenRouter,
  Anthropic (claude-sonnet-5) direct, and Google (gemini-3.1-flash-lite, free
  tier, reported separately).
- Ten consumer apps in an appendix: Claude, ChatGPT, Gemini, Grok, DeepSeek,
  Mistral, Qwen, Meta AI, Perplexity and Copilot.
- Runs from 2026-09-15 to 2026-11-10. Eight document formats, 19 cache-header
  settings, JavaScript-only pages and page sizes up to 2 MB were tested.
- Public-page checks (about 90 frequently changing homepages, plus public
  endpoints) validate the controlled results but are not used to estimate rates.
- API cost was about $400. Code and data are released.

**Rigor:** 5/5. Controlled origins, request-level logs, repeated trials and
released data. **Conflict of interest:** none apparent (academic).

## Key takeaways

- **robots.txt is honored by only one of the three API fetchers.** Anthropic's
  Claude-User requested robots.txt before 99.9% of page requests, usually
  within a second. No robots.txt request was seen from OpenAI's ChatGPT-User
  or attributable to xAI's fetcher. "Not honored" here means no request was
  observed, and the origins served allow-all files with no Disallow tested.
  Claude-User caches robots.txt for roughly 60 to 70 minutes.
- **No service acts on Retry-After.** On server errors OpenAI retried 3 to 8
  times, Anthropic once, and xAI sent 5 to 7 parallel requests. xAI also sends
  a median of 6 requests per question, with browser-style user agents from
  more than a thousand networks, while OpenAI and Anthropic send 1.
- **JavaScript-only content is never read.** In all three API services, only
  the plain-HTML codes reached answers. JSON-LD and script blocks were also
  invisible to the API fetchers.
- **Format support differs.** Every service fetched every file, but OpenAI's
  fetcher rejected text/markdown, application/xml, text/csv and DOCX by
  Content-Type. It read text/html and text/plain. Google refused
  application/xml.
- **xAI reads only the first 512 KB.** On 1 MB and 2 MB pages it returned only
  the codes in the first half megabyte, in every trial.
- **Pages are shared across accounts and cached against the headers.** OpenAI,
  Anthropic and xAI reused fetched pages across models and accounts in every
  completed trial. Gemini refetched on every question. Cache-Control made no
  visible difference, and no fetcher sent conditional requests. OpenAI reused a
  page for about 30 minutes. Anthropic ignored no-store until 15 October, then
  changed. Anthropic cached failed fetches for up to about 11 hours.
- **Answers can be stale.** Update lag was roughly 1 hour for OpenAI, 8 hours
  for xAI and 11 hours for Anthropic. On about 90 frequently changing
  homepages, 65% of Anthropic's answers came from a copy more than an hour old
  and 7% from one more than a week old. Anthropic is the only vendor that
  exposes retrieval time. Google was almost always current on public pages.
- **Consumer apps differ.** Mistral read robots.txt. DeepSeek, Qwen, the
  Gemini app and the Grok app did not. Perplexity and Copilot fetched nothing
  in these tests.

## Limitations

- Stated: about $400 in API costs limited the parameter space. Sizes above
  128 KB were tested only sparsely.
- Stated: both controlled origins are new domains. Agents may treat
  established sites differently.
- Stated: public-page checks show only the answer, not the process. A stale
  answer is a lower bound on reuse, and these pages validate rather than
  estimate.
- Stated: findings are a snapshot. Anthropic changed its no-store behavior
  mid-study.
- Stated: pages were plain text. Images, video and ads were not tested.
- Google was excluded from the controlled-origin tests because its url_context
  tool errored on the new origins. Google results come only from public pages.
- The 65% and 7% staleness figures come from about 90 homepages and from
  Anthropic only, because it is the only vendor that reports retrieval time.
  The authors' stale label has 76% precision and 50% recall, so it under-counts.
- Results cover the API fetchers. Consumer-app behavior can differ.

## Conflicts and agreement

- **Agrees with** [[ai-assistants-robots-txt-compliance-2026]] on per-vendor
  robots.txt behavior, and adds that OpenAI's ChatGPT-User makes no
  robots.txt request.
- **Open tension, not a direct conflict:** the Weizenbaum/TU Berlin honeypot
  audit (arXiv 2612.05667, in the 2026-12-07 research digest) found that
  robots.txt-blocked content never reached OpenAI's answers. KAUST shows the fetcher does
  not request robots.txt. The two may measure different layers (live fetch vs.
  what reaches the answer). Compare the two on [[robots-txt-strategy]].
- **Conflicts with** [[llms-txt]]'s advice to serve the file as "text/plain or
  text/markdown": OpenAI's fetcher rejects text/markdown, so text/plain is the
  safer type. Logged as Conflicting Evidence there.
- **Extends** [[structured-data-and-ai-search]]: JSON-LD in script blocks was
  invisible to the API fetchers, so key facts need to appear in visible HTML.
- **Supports** [[agent-experience-ax]] and [[optimizing-for-the-agentic-web]]
  on server-rendered content and size limits.

## Pages updated

- [[robots-txt-strategy]]
- [[agent-experience-ax]]
- [[llms-txt]]
- [[structured-data-and-ai-search]]
- [[optimizing-for-the-agentic-web]]
