---
type: concept
tags: [aeo]
updated: 2026-12-14
---

# Paid GEO Networks

A **paid GEO network** is a vendor-run set of user-generated-content
(UGC) accounts that publish promotional articles for paying clients. The
articles are built to be retrieved and cited by AI answer engines. It is
the generative-search version of a link network: the product sold is
visibility in AI answers, not links.

The only in-the-wild measurement so far is
[[geohunter-paid-geo-network-2026]] (UCLA and Georgia Tech, arXiv
preprint, 2026-11-19). It covers one Chinese vendor on Bilibili,
Baijiahao and 360kuai. Western evidence on the same mechanics comes from
controlled studies of self-promotional listicles
([[listicles-in-ai-search]]) and adversarial content
([[kumar-lakkaraju-manipulating-llms-2024]],
[[pfrommer-et-al-ranking-manipulation-conversational-search-2024]]).

## How the network works

- **Scale.** The authors bought placements for a fictitious company,
  then traced the publishing accounts outward. They identified 3,755
  network accounts and analyzed 1,985 of them, with about 466,000
  placements going back to 2019.
- **Format follows what engines search for.** Listicles grew from 16% to
  57% of placements between 2024 and 2025, as Chinese assistants added
  web search. 2026 listicle titles used top-N framing 63% of the time, a
  year stamp 51% and the query keyword 50%. This is the fan-out
  injection pattern ("best", "top", the current year) described on
  [[query-fanout]] and [[listicles-in-ai-search]].
- **The accounts look like small outlets or experts.** The median
  account had 9 followers (genuine outlets: 913), and 68% published a
  placement as their first article. 14% of titles had a near-identical
  twin on another account, and cross-platform copies followed a median
  of 32 minutes apart.
- **It adapts to scrutiny.** After a March 2026 public exposé, explicit
  ranking titles fell from 50% to 18% of Bilibili placements, and
  buyer-question titles rose. The coordination continued.

## How much engines cite it

Of 1,580 retrievable pages that nine engines cited for category
questions (2026-10-13 to 10-24), 4.5% were written by network accounts
(strict) and 20% were attributable at the broad level. The broad level
also counts genuine coverage that names a client, so the two figures
bracket the true share.

| Engine | Broad exposure |
|---|---|
| Baidu Wenxin | 38% |
| Metaso | 25% |
| Gemini* | 18% |
| ChatGPT* | 16% |
| Tencent Yuanbao | 15% |
| 360 AI Search | 15% |
| Google AI Mode | 13% |
| Google AI Overviews | 13% |
| DeepSeek | 5% |

\*The ChatGPT and Gemini probes used older models via third-party APIs
(`gpt-4o-2024-08-06`, `gpt-4o-mini`, `gemini-2.5-flash`), not the
current products. All questions were in Chinese.

Engines lean on their operator's own platform. Wenxin drew 27–41% of
its citations from Baidu's Baijiahao, and the network accounts it cited
were the ones on Baijiahao.

## Does it work for the client?

Weakly, and not in proportion to spend.

- An answer named the client 59% of the time when a cited page named
  it, against 15% otherwise. Naming follows what gets retrieved.
- But clients were named in 52% of census answers against 68% for
  category leaders. The gap isn't significant once clustered by
  question.
- **Publishing volume didn't predict naming** (Spearman −0.26, p =
  0.37; a 40-client probe agreed). The category did: clients were named
  in 79–100% of answers in five categories and at most 17% in four.
- Engines still reported a client's regulatory penalty when one was on
  record.
- Asked to recommend a GEO vendor, 21 of 25 answers named vendors the
  network itself advertises.

## Practical implications

- **Don't buy it.** The payoff evidence is weak and not volume-driven.
  The accounts are detectable (follower counts, twin titles, same-day
  bursts), and platforms and engines can act at the account level. It's
  the same risk class as the manipulation tactics on
  [[geo-content-optimization-tactics]] ("Known adversarial risk").
- **Expect it in your category's citations.** In markets where it's
  common, some of the "third-party listicles" engines cite are paid
  placements. When you benchmark which listicles get cited (see
  [[listicles-in-ai-search]]), check who published them.
- **Measurement hygiene.** Citation-share dashboards count these pages
  as earned coverage. Treat sudden competitor gains from many
  low-authority UGC listicles as a possible network, not a content win.
- **Scope caution.** All evidence is from the Chinese UGC ecosystem and
  older Western API models. There is no Western in-the-wild measurement
  yet.

## Conflicting Evidence

None yet. The listicle mechanics agree with [[listicles-in-ai-search]].
The weak volume-to-naming link doesn't contradict that page's
"concentration beats spread" claim, which is about how often a listicle
gets retrieved, not how many get published.

## See also

- [[geohunter-paid-geo-network-2026]] — the source.
- [[listicles-in-ai-search]] — why listicles win retrieval, and
  self-promotional listicle evidence.
- [[serp-poisoning]] — a different integrity problem, on the SERP side.
- [[ai-citation-landscape]] — the Chinese-language engine section.
- [[chinese-generative-search-citation-study-2026]] — Chinese
  generative-search citation patterns.
- [[ai-mediated-commercial-persuasion]] — how AI answers steer buying
  decisions.
- [[authority-in-generative-search]] — source-authority signals engines
  use, and which paid placements imitate.
