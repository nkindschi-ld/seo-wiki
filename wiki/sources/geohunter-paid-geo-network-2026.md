---
type: source
tags: [aeo]
date_published: 2026-11-19
date_ingested: 2026-12-14
origin: raw/studies/geohunter-paid-geo-network-2026.pdf
---

# GEOHunter: Mapping a Generative Engine Optimization Network in the Wild (UCLA / Georgia Tech)

**Citation:** Tang, Sean; Wang, Peiran; Li, Ying; Shivakumar, Esha; Meng, Tao;
Tian, Yuan. "GEOHunter: Mapping a Generative Engine Optimization Network in the
Wild." arXiv 2611.26564v1 (cs.CR), UCLA and Georgia Tech, 2026-11-19.
Preprint, not peer-reviewed. https://arxiv.org/abs/2611.26564
(Text extracted to `raw/studies/geohunter-paid-geo-network-2026.md`; the PDF
is saved alongside.)

**Data / method:** a measurement of one commercial GEO (paid placement)
operation, from the accounts that publish to the answers that cite them.
- Supply side (GEOHunteR tool): the authors ordered two articles for a
  fictitious company from the vendor, then snowballed from the publishing
  accounts across Bilibili, Baijiahao and 360kuai using coordination signals
  (shared clients, copied titles, same-day bursts). This identified 3,755
  network accounts. Feeds were collected for 2,016 and, after removing 31
  genuine news outlets, 1,985 were analyzed, with 466,357 inferred placements.
- Exposure side (GEOPRobe tool): nine engines were probed with category
  questions from 2026-10-13 to 10-24, using a pilot of nine category
  questions plus a GEO-vendor question. The engines were Baidu Wenxin, Metaso,
  Tencent Yuanbao, 360 AI Search, DeepSeek, Gemini, ChatGPT, Google AI
  Overviews and Google AI Mode. Cited URLs were traced back to the network
  at strict, extended and broad attribution levels.
- A census on 2026-10-25 covered 334 answers (eight engines, three runs each).
- Tools and a pseudonymized dataset are promised. There is an ethics appendix.

**Rigor:** 4/5. Large, multi-stage measurement with stated attribution
bounds, but exposure results are associations from small probe sets.
**Conflict of interest:** none apparent (academic). The authors bought seed
placements as part of the design.

## Key takeaways

- **One paid network supplies a measurable share of what engines cite.** Of
  1,580 retrievable distinct cited pages, 4.5% were written by a network
  account (strict), 7.2% are attributable at the extended level and 20% at the
  broad level, which also counts genuine coverage naming a client. Removing
  real news outlets lowers strict and extended to 3.9% and 5.8%.
- **Exposure varies by engine.** Every probed engine cited network pages.
  Baidu Wenxin was highest (18% strict, 22% extended, 38% broad). DeepSeek was
  lowest (5% broad).
- **Placements are mostly listicles from tiny accounts.** On core Bilibili
  accounts, listicles grew from 16% of placements in 2024 to 57% in 2025, as
  Chinese assistants added web search. The accounts present as news outlets or
  experts, with a median of 9 followers. Placements target ordinary consumer
  goods and services, and also supplements, private hospitals and
  stock-advice services.
- **Cited client page raises naming.** In the pilot, an answer named the
  client in 59% of cases when at least one cited page named it, against 15%
  otherwise. This is an association, not an isolated effect.
- **Clients are named almost as often as category leaders.** In the census,
  clients were named in 52% of answers (95% CI 47 to 57%) and leaders in 68%
  (63 to 73%), a ratio of 0.77. The difference is not significant when
  clustered by question (bootstrap interval -37 to +7 points, Wilcoxon p =
  0.15).
- **Category matters, volume does not.** Clients were named in 79 to 100% of
  answers in five categories and in at most 17% in four. Naming was unrelated
  to the client's placements in the prior twelve months (Spearman rho = -0.26,
  p = 0.37), and a separate probe of 40 clients across volume strata agreed.
- **Platform ties differ by engine.** Wenxin reaches the network mainly
  through Baidu's own platform and Metaso through Bilibili. The authors argue
  defenses must work at the account and platform level, because individual
  placements read as ordinary articles.

## Limitations

- Stated: the crawl is purposive and reaches only accounts whose titles carry
  a searched name, so the network is larger than measured.
- Stated: Baijiahao and 360kuai histories are capped, so trends rest on
  Bilibili. Membership evaluation used one annotator on Bilibili.
- Stated: strict attribution misses copies on uncrawled hosts, and broad
  attribution includes genuine coverage, so the two bracket the true share.
- Stated: probes cover ten pilot and 14 census questions from one US vantage
  point. Four pilot controls were chosen after the first round, Doubao could
  not be probed, and all engine-side results are associations.
- The ChatGPT and Gemini probes used third-party search-enabled API models
  (gpt-4o-2024-08-06, gpt-4o-mini-2024-07-18 and gemini-2.5-flash, per
  Appendix F), so they describe those API routes, not current consumer apps.
- The study is China-centered. The authors note that named clients may also
  have independent coverage.
- The authors' data identify publishing behavior, not intent or responsibility.

## Conflicts and agreement

- **Extends** [[serp-poisoning]]: it adds measured, in-the-wild paid GEO on
  UGC platforms, aimed at answer engines rather than link-clicking humans.
  Related source: [[nozzle-poisoned-google-serps-2026]].
- **Agrees with** [[listicles-in-ai-search]] that ranked-list pages are a
  favored format. Here the format is also what manipulators scaled.
- **Adds to** [[ai-citation-landscape]]'s Chinese-ecosystem coverage, next to
  [[chinese-generative-search-citation-study-2026]].
- **Tension to note:** the headline "52% vs 68%" suggests paid placement
  closes much of the gap to category leaders, but the difference is not
  significant by the authors' own test, and the sample is small. Treat it as
  suggestive.
- No direct conflict found with existing wiki claims.

## Pages updated

- [[paid-geo-networks]]
- [[listicles-in-ai-search]]
- [[serp-poisoning]]
