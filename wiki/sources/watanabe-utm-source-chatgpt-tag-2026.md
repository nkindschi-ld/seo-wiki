---
type: source
tags: [aeo]
date_published: 2026-12-17
date_ingested: 2026-12-22
origin: raw/studies/watanabe-utm-source-chatgpt-tag-2026.md
---

# What Does utm_source=chatgpt.com on a Visit Prove? (Watanabe, arXiv)

**Citation:** Watanabe, Keisuke (Glasp Inc.). "What does
utm_source=chatgpt.com on a visit prove? Measurements on one site,
December 2026." arXiv:2612.28568v1 [cs.IR], 2026-12-17. Preprint, not
peer-reviewed. https://arxiv.org/html/2612.28568v1

## Data / method

- One small, new site (aiseolabnotes.com, registered November 2026) with
  120 unlinked test pages, each holding a made-up word and code number. A
  beacon on each page logged referrer and utm_source; Cloudflare logs
  recorded agent fetches.
- Known clicks, made by Claude driving Chrome (Claude in Chrome) with
  existing accounts: ChatGPT web (free, signed in) and Claude web (paid),
  20 trials each; Perplexity 10 and Gemini 10 (9 linked). Extra ChatGPT
  arms: copied link (10), pasted address asked back (5), shared chat (3),
  pasted address for pages never fetched (5) and for addresses that don't
  exist (5).
- 1–15 December 2026. Plans committed to a private repo before each
  experiment (timestamps not externally verifiable). Data extract and a
  recount script released.

## Rigor

**3/5.** A controlled test with known ground truth, like
[[sparktoro-dark-traffic-study-2026]], and the data are released. But it's
one site, one account per assistant, an automated operator and 3–20 trials
a cell: it tells "always" from "never" and nothing finer. No population
rate. The author discloses that Claude drafted the paper and ran the
browser. No commercial interest in the result. (The research-scout digest
rated it 2/5 for size; 3/5 here because the claims are scoped to what the
design can show.)

## Key takeaways

- **Every ChatGPT answer-link click carried `utm_source=chatgpt.com` and
  no referrer** (20 of 20). So in analytics the tag can be the only sign a
  visit came through ChatGPT.
- **The tag doesn't prove a citation or a fetch.** When a full address was
  pasted into the chat and asked back, ChatGPT returned it tagged every
  time, including for pages its agents never requested in the logs (5 of
  5) and for addresses that don't exist and answer 404 (5 of 5). Links in
  answers about a word ChatGPT couldn't find (mostly Google search-result
  links) were tagged too.
- **The tag travels with the link:** copied out and opened by hand (10 of
  10) and on a shared-chat page (3 of 3, owner signed in).
- **Claude clicks carried neither tag nor referrer** (0 of 35 across two
  runs, ordinary and incognito chats), so they land as direct. Claude-User
  fetched the page each time.
- **Perplexity and Gemini passed a referrer and no tag.**
- A tagged GA4 test (5 clicks) found none of them under source chatgpt.com
  in GA4 reports; the author didn't check why and drew no conclusion.

## Conflicts and agreement

- Agrees with [[sparktoro-dark-traffic-study-2026]] (GA4 credited Claude
  for 0 of 63 sessions): an independent design reaching the same Claude
  result.
- Adds a caveat to [[ai-visibility-measurement-methodology]] and
  [[ai-traffic-scale-vs-hype]]: counting `utm_source=chatgpt.com` sessions
  counts clicks on any link ChatGPT showed, not pages it cited. It agrees
  with Profound ([[tryprofound-ai-mention-effect]]) that most AI-influenced
  visits carry no tag at all.

## Pages updated

- [[ai-visibility-measurement-methodology]]
- [[ai-traffic-scale-vs-hype]]
- [[seo-reporting]]
