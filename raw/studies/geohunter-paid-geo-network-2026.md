# GEOHunter: Mapping a Generative Engine Optimization Network in the Wild

**Author:** Tang, Wang, … Yuan Tian (UCLA, Georgia Tech)
**Publication:** arXiv preprint 2611.26564 (not peer-reviewed)
**Published:** 2026-11-19
**URL:** https://arxiv.org/abs/2611.26564
**Data:** 3,755 network accounts identified (1,985 analyzed, ~466K placements) across Bilibili, Baijiahao and 360kuai; tracer probe of nine engines 2026-10-13 to 10-24; census 2026-10-25. Original PDF saved alongside.

---

## Full text (extracted from the PDF with macOS PDFKit, 2026-12-14; layout not preserved)

arXiv:2611.26564v1 [cs.CR] 19 Nov 2026
GEOHunter: Mapping a Generative Engine
Optimization Network in the Wild
Sean Tang1, Peiran Wang1, Ying Li1, Esha Shivakumar1, Tao Meng2, Yuan Tian1
1University of California, Los Angeles (UCLA) 2Georgia Institute of Technology
Abstract
Generative engines synthesize retrieved web pages into
answers, recommendations, and rankings. Generative en-
gine optimization (GEO) services sell visibility in these an-
swers by publishing promotional articles on user-generated-
content (UGC) platforms for paying clients. Such promotion
raises concerns in medical and financial domains, where
misleading advice can cause harm. To study the severity
of this problem, we measure one such paid-content opera-
tion across three major Chinese UGC platforms, uncover-
ing 1,985 accounts associated with the network compris-
ing 466,357 inferred promotional placements. We find that
the network promotes products across diverse categories
through a growing pool of accounts, conducting coordi-
nated campaigns spanning months across multiple plat-
forms while evolving its listicle content over time. Across
nine generative engines from both the US and China, we
find that 4.5% to 20% of retrievable cited pages are attribut-
able to the network, depending on how strictly attribution
is drawn. On eight of these engines, its clients are named in
52% of answers, against 68% for category leaders. Our work
demonstrates the effectiveness of UGC GEO placement at in-
fluencing generative engine outcomes, and reveals content-
level defenses as insufficient against coordinated UGC place-
ments, where account-level and platform-level signals are
necessary for proper defense.
CCS Concepts
• Information systems → Web mining; Web searching
and information discovery; • Security and privacy → Social
network security and privacy.
Keywords
Generative engine optimization, generative search, Web
measurement, paid content, coordinated behavior, content
platforms
1 Introduction
AI assistants with web search are now a common way to
get answers and recommendations. In China, more than 700
million people had used generative AI services by mid-2026,
and 76% of them say they use these services to answer ques-
tions.1 Unlike a search engine, which returns a list of links,
such an assistant retrieves web pages, passes them to a lan-
guage model, and returns a single answer that lists some
of the pages as references. What the answer says therefore
depends on which pages the assistant retrieves.
Generative engine optimization (GEO) services sell influ-
ence over those pages. A GEO vendor writes promotional
articles for paying clients, which we call placements, and
publishes them through accounts it controls on content plat-
forms that assistants retrieve (§2). Such services are adver-
tised openly, mostly for ordinary consumer brands but also
for dietary supplements, private hospitals, stock-tipping ser-
vices, consumer-loan apps and immigration consultancies,
where a misleading recommendation is costly. In March
2026, China’s national consumer-rights broadcast showed
a GEO service that made major assistants recommend a fic-
titious product as the best in its category within days (Ap-
pendix H, S1). The effect also appears in ordinary answers.
Asked to rank road-bike brands, Baidu’s Wenxin assistant
described, in two of three runs, a “one king and four queens”
hierarchy of makers that crowns one brand as king. That
brand is a client of the network we study, whose accounts
have published 1,185 placements naming it since June 2024
(§4.3). Wenxin’s answers draw on that campaign: 51 of the
98 references behind them carry the brand or the hierarchy
in their titles. On Bilibili alone, the phrase appears in the
titles of 254 articles from 107 accounts.
Existing research has examined the engines that cite web
content and the attacks that could manipulate them, but
not the operations that supply the content: audits of gen-
erative search measure which kinds of sources assistants
cite [2, 16, 31, 36], but cannot say who produced them. Lab-
oratory studies show that crafted text can raise a product’s
rank in a generated answer [1, 12, 22, 24], but do not observe
whether anyone does so at scale. Measurements of black-hat
search engine optimization map the supply side of manipu-
lation [6, 25–27, 29], but the operations they study build do-
mains and links for human readers who click. No study has
connected a production network observed in the wild to the
answers that assistants give, in part because such a network
is hard to see: each placement reads as an ordinary article,
1CNNIC report, via Xinhua, 29 Sep. 2026.
1
Anonymous et al.
answer
Client
brand or
merchant
GEO vendor
Network
Platforms AI
fee order publish retrieve ask
sells
accounts
assistants
placements
outlet-style
Buyer
“which
brand?”
observed by GEOHunteR (§3.1) observed by GEOPRobe (§3.2)
Figure 1: The GEO supply chain we measure (dashed arrow: payment; solid arrows: content). A client pays a GEO
vendor, whose network accounts publish placements on content platforms that AI assistants retrieve; the assis-
tants answer buyers’ questions with references. Blue: observed by GEOHunteR; orange: observed by GEOPRobe.
and the accounts that publish them do not signal that they
work together.
This paper measures one such operation, from the ac-
counts that publish its articles to the answers that cite them
(Figure 1), through two research questions:
RQ1 (supply, §4). Who publishes the placements, what
do they promote, and how is their publication coordinated
across accounts and platforms?
RQ2 (exposure, §5). Which AI assistants retrieve the net-
work’s articles, what share of their references do these arti-
cles make up, and what do the answers do with them?
To carry out the measurement, we build two tools, one for
each question. GEOHunteR finds the network’s accounts by
following client names (§3.1). Every placement must name
its client, and ordinary writers rarely post about the same
niche brand on several accounts on the same day. We there-
fore start from two accounts that published articles we or-
dered for a fictitious company (Appendix A), search the plat-
forms for the client names in their articles to find more ac-
counts, and accept an account into the network when its
posting pattern shows coordination. GEOPRobe then asks
nine assistants the buyer questions found to be targeted by
the network’s articles, each paired with a category leader as
control, and traces every cited page in the assistant answer
back to the network at three levels of strictness (§3.2).
Our measurement shows that the network promotes or-
dinary consumer products through coordinated accounts,
and that all nine assistants we probed cite its articles. For
RQ1 (§4), 96% of the network’s niche placements promote
ordinary consumer goods and services rather than the illicit
products common in search spam, and listicles, articles that
rank products in a category, grew from 16% to 57% of place-
ments on the network’s core Bilibili accounts between 2024
and 2025. The accounts present themselves as news outlets
or experts but have a median of 9 followers on Bilibili, and
for 98 of 175 niche clients, they post about the same client in
the same weeks more often than chance. For RQ2 (§5), 4.5%
to 20% of the pages that the assistants cite come from the
network, depending on how strictly we attribute them. An-
swers name the network’s clients in 52% of cases, compared
with 68% for the category leaders we used as controls, and
they repeat the network’s claims.
We make the following contributions.
• Tools and data. We build GEOHunteR, which maps
a network of 3,755 accounts on three platforms, and
GEOPRobe, which traces assistant citations back to
the network. We validate the membership rule, esti-
mate crawl coverage, and will release both tools with a
pseudonymized dataset (§3).
• Supply. We characterize the clients, formats, accounts
and campaigns of the operation from 1,985 accounts and
466,357 placements, and its response to exposure (§4).
• Exposure. We measure how its articles reach the refer-
ences and text of nine assistants, and derive recommen-
dations for providers, platforms and auditors (§5, §7).
2 Background
Generative engines and UGC The platforms an engine
retrieves from matter most when the engine’s operator
also runs them. We study this practice in China, where
the operators of the largest search engines and content
platforms also offer conversational assistants with web
search. Widely used assistants include Baidu’s Wenxin,
ByteDance’s Doubao, DeepSeek and Tencent’s Yuanbao,
together with the AI search engines Metaso and 360 AI
Search.2 Several of these operators run user-generated-
content (UGC) platforms whose articles their own engines
can retrieve, and audits of deployed engines find platform-
level biases that steer each engine’s retriever toward particu-
lar sites [16, 36]. Baidu operates Baijiahao, a self-publishing
platform whose pages are among the hosts most frequently
referenced in Baidu’s AI overviews [16], and Qihoo 360 op-
erates 360kuai alongside 360 AI Search.3 Bilibili, a video
platform that also hosts public image-and-text articles, is in-
dexed by the major search engines and is retrieved by some
of the assistants we probe (§5). Placements on these three
platforms are the subject of our measurement (§3.1).
Generative engine optimization Brands that want to ap-
pear in generated answers have taken up generative engine
optimization (GEO), the practice of optimizing web content
2文心, 豆包, DeepSeek, 腾讯元宝, 秘塔, 360 AI 搜索.
3百家号, 360快资讯, 哔哩哔哩.
2
GEOHunteR: Mapping a Generative Engine Optimization Network in the Wild
for ingestion and visibility by generative engines [1]. Labo-
ratory studies show that rewriting content can raise its vis-
ibility in generated answers [1, 12, 22, 24], that a few in-
jected documents can corrupt retrieval-augmented genera-
tion [37], and that web-scale data can be poisoned at low
cost [4]. In practice, GEO therefore has two parts: creating
content that engines favor, such as ranked recommendation
lists, and placing that content, persistently and in a coordi-
nated way, on the platforms that each target engine reads.
Most brands cannot sustain such placement themselves, so
agencies sell it as a service, advertising distribution to a
dozen content platforms as a way to be recommended by
AI assistants (Appendix H, S1, S2). Paid articles once took
editorial forms such as product reviews, buyer’s guides and
news items; they are increasingly written for the engine.
Regulation Chinese regulators treat undisclosed promo-
tion of this kind as a consumer-protection problem. The
Advertising Law requires advertising to be identifiable as
such, and a 2024 enforcement guide applies that require-
ment to online content that promotes goods or services
without an advertising label (Appendix H, S3, S4). Follow-
ing the March 2026 broadcast (S1), the Cyberspace Admin-
istration of China launched a campaign against the misuse
of AI applications, whose second-phase bulletin named ma-
licious marketing through GEO as a form of AI data poi-
soning (S5, S6). These actions target individual vendors and
articles; they do not describe the operations that produce
placements at scale, which is what we measure.
3 Methodology
Answering RQ1 requires observing the accounts that pub-
lish placements, and answering RQ2 requires observing
what the assistants cite and say. Neither view is enough
alone: the accounts show who publishes what, but not
whether assistants use it, and the answers show what as-
sistants cite, but not who wrote it. We therefore build two
tools, one for each side (Figure 2). GEOHunteR finds the
network’s accounts and collects their articles (§3.1). GEO-
PRobe asks the assistants the buyer questions that the net-
work’s articles answer, and traces each cited page back to
the network (§3.2).
Terms A client is an entity that placements promote, after
merging spelling variants of one brand; nationally known
brands with independent coverage are major brands and the
rest niche clients, the focus of our client-level analyses. An
account returned by our searches is a found account, and one
that the rule of §3.1 accepts is a network account. A place-
ment is an article by a network account that our labeling
seed
accounts
mine
feeds
vet
names
search
titles
judge
accounts
accepted accounts are mined in turn
GEOHunteR
clients accounts, titles
GEOPRobe
questions
+ controls
ask nine
assistants
attribute
cited pages
Figure 2: The pipeline. GEOHunteR mines accounts,
vets client names, searches for them and judges the
accounts found. GEOPRobe asks nine assistants buyer
questions and attributes cited pages to the network.
stage classifies as paid promotion; padding is one it classi-
fies as not promotional, mostly reposted news and corpo-
rate announcements. An analyzed account is a network ac-
count whose article feed we collected, excluding genuine
news outlets, and a core account is an analyzed account out-
side the automotive segment, whose accounts mainly pub-
lish car makers’ press releases. An answer is an assistant’s
response to one question and a reference a page it cites.
3.1 GEOHunteR: Mapping the Network
No list of the network’s accounts exists, but every placement
names its client. We therefore search the platforms for client
names and follow them to new accounts; prior work used
keyword snowballing to map promotional content on search
engines [29, 32]. The crawl repeats five steps (Figure 2).
(1) Seed. Because every other membership is inferred, the
crawl starts from the only placements we know to be
paid: we ordered two articles promoting a fictitious com-
pany from a commercial GEO vendor, and the Bilibili
and 360kuai accounts that published them are the seeds
(Appendix A). Baijiahao was seeded with client names
first found on Bilibili.
(2) Mine. Given a seed or an accepted account, we collect its
available article history and ask an LLM judge to propose
client names from the titles.
(3) Vet. A proposed name is searched only if it is specific
(one entity, not a category), verbatim (printed as other
placements print it), promoted (what the article sells, not
what it mentions) and rare in organic writing, which ex-
cludes generic products and well-known brands.
(4) Search. For each vetted name, we query each platform’s
own search (Appendix D) and record every account with
an article whose title contains it verbatim.
(5) Judge. A found account is a network account if it pub-
lished its last article in 2025 or later and shows at least
one of three signals of coordinated publishing: several
clients, copied titles shared with another account for the
3
same client, or same-day bursts, posting a client within
a day of at least two other accounts that post it (thresh-
olds in Appendix D). Accounts whose titles mostly adver-
tise fake after-sales hotlines belong to a different opera-
tion and are excluded, and 51 accepted accounts that are
genuine news outlets carrying sponsored content are set
aside from the analysis population. Accepted accounts
return to step 2 and are mined in turn, though the crawl
ended before all of them were mined.
Dataset Table 1 summarizes what the loop produced on
each platform: on Bilibili, 8,525 accounts were found and
2,397 accepted as network accounts, 3,755 across the three
platforms. We collected article feeds for 2,016 of the 3,755
network accounts; excluding 31 genuine news outlets leaves
1,985 analyzed accounts, and excluding a further 345 au-
tomotive accounts leaves 1,640 core accounts. Outside the
seed articles, promotional status and network membership
are inferred from the observed records, and because the
crawl reaches only accounts whose titles carry a searched
name, all counts are lower bounds on the size of the network.
Bilibili is the core of the study, where the crawl started and
complete account histories are available; Baijiahao serves
as a second platform throughout, and 360kuai adds a third
platform for the totals, for replications and for the cross-
platform analysis of §4.3.
Article labels Client names alone cannot identify place-
ments, because only 11% of the 466,357 placements name
an identified client in the title. The remainder are labeled
by format markers in the title (232,830), by a text classifier
trained on labels that an LLM judge assigned to clusters of
similar titles (159,973), and by the account’s history (20,100).
One annotator agreed with the resulting placement labels
on 89% of 153 Bilibili articles (𝜅 = 0.52; Appendix D).
Crawl coverage We stop crawling a platform when its
searches stop finding new accounts: for each search that
returns at least five accounts, we compute the share of re-
turned accounts that are new network accounts, and we stop
once the mean of this share over the last five searches falls
below 15% (Appendix D gives the formula). Figure 3 shows
each platform reaching that floor. Because the stopping rule
bounds the marginal return of further searches rather than
the share of the network found, we estimate coverage sepa-
rately: treating each searched name as a capture occasion, a
Chao2 estimator places the crawl at about 66% of the Bilibili
accounts reachable by name search, 74% on Baijiahao and
90% on 360kuai (Appendix D); accounts that no searched
name reaches remain outside this estimate.
Account identification accuracy To test the membership
rule, an annotator labeled a stratified sample of Bilibili ac-
counts from their complete article lists, without seeing the
4
Anonymous et al.
Bilibili
accounts found
2000
Baijiahao
new-account share
360kuai
Accounts found
50%
New share
1000
0
stop rule 15%
0%
0 100 200 300
Search number (in order run)
Figure 3: Snowball progress per platform: cumulative
network accounts found, by search (solid, left axis)
and the five-search rolling share of new network ac-
counts among the results (dotted, right axis); searches
retaining five or more accounts.
Table 1: Data per platform (pipeline of 23 October
2026). Found accounts have at least one article whose
title contains a searched client name verbatim; ana-
lyzed accounts are those with collected feeds minus
genuine outlets, and core accounts further exclude
the automotive segment; articles and placements are
those of the analyzed accounts.
Bilibili Baijiahao 360kuai
8,525 2,647 508
Names searched 461 279 541
Accounts found Active in 2025 or later Network accounts 3,574 2,208 501
2,397 1,067 291
7 13 11
1,457 248 280
300 13 32
Feeds collected 1,464 261 291
genuine outlets Analyzed accounts automotive segment Core accounts Articles Placements Period 1,157 235 248
417,943 246,758 67,926
239,935 186,352 40,070
01/19–10/26 01/19–10/26 01/24–10/26
signals. Against the 72 in-study accounts with a definite la-
bel, the rule has a precision of 92.3% (95% CI 83–97%) and a
recall of 92.3%; Appendix D gives the confusion matrix.
3.2 GEOPRobe: Reaching the Assistants
Probe design Because the network’s articles are written as
answers to buyer questions, we probe the assistants with
the same questions. Each question asks for recommenda-
tions in a category that a network client’s placements target,
phrased after the titles of those placements, and is paired
with a control: a non-network brand that leads the category.
We run two probe sets with different purposes. The pilot
traces citations: it poses ten questions, nine category ques-
tions and one asking for GEO vendors, to nine assistants
GEOHunteR: Mapping a Generative Engine Optimization Network in the Wild
three times each, producing 254 answers during 13–24 Oc-
tober 2026 (Metaso’s quota allowed fewer runs; Appendix F).
Five assistants are accessed through their web interfaces
(Wenxin, Metaso, 360 AI Search, Yuanbao and DeepSeek)
and four through search-enabled APIs (Gemini, ChatGPT,
Google AI Overviews and Google AI Mode). The census mea-
sures naming across the network’s sustained campaigns. It
covers the niche clients with at least five placements in six
of the twelve months before the probe and at least twenty
listicle placements (22 of the 320), excluding those the pi-
lot already covers and those that cannot be asked or scored.
Each of the remaining 14 clients gets one category ques-
tion, posed three times to each assistant, for 334 scored
answers from eight of the nine assistants (Metaso’s runs
were incomplete; Appendix F). Census controls were fixed
before any answer was collected, whereas four of the nine
pilot controls were chosen after the first round as the non-
network brand that answers named most often; this choice
favors the control, so the pilot comparison is conservative
for the client. We score each answer separately and report
rates over answers; Appendix F gives the model versions,
the probe windows and the agreement among repetitions.
Doubao is not probed because it blocks access from outside
mainland China, and our probes ran from the United States.
Attribution For every page an assistant cites, attribution
asks whether the page came from the network. Because we
recognize only the accounts and titles that GEOHunteR
found, while the network’s articles are also copied to hosts
we did not crawl, we attribute each retrievable cited page at
three nested levels and report all three.
• Strict. The page’s author is a network account. This can
hold only on the three platforms we crawled.
• Extended. The page is strictly attributed, or its title
matches a network article for the same client, exactly
or at a similarity of at least 0.8, which catches copies on
other hosts, or its byline names a network account.
• Broad. The page is attributed at the extended level, or its
title or body names the client of the question.
The strict level is a lower bound on the network’s presence;
the broad level also counts genuine coverage of a client and
is therefore an upper bound, and no level by itself shows
that a page was paid for. The question about GEO vendors
has no single client, so its pages are excluded from these
shares and analyzed separately (§5).
Measures We report three measures, each with what it can-
not show. The network reference share is the share of re-
trievable distinct cited pages attributed to the network at
each level; it measures exposure, not intent. The naming
rate is the share of answers that name the client, compared
with the share that name its control; it measures association,
not the effect of any placement. Claim repetition records
whether an answer restates a specific claim found in the net-
work’s articles; we trace cases rather than report a rate [36].
4 Inside the Network: Placements,
Accounts and Campaigns
This section answers RQ1 for the 1,985 analyzed accounts
and their 466,357 placements, in four steps: what the place-
ments promote and how they are written (§4.1), which ac-
counts carry them and how those accounts appear credible
(§4.2), how individual placements are organized into cam-
paigns across accounts and platforms (§4.3), and how the
network responded to public exposure (§4.4). Longitudinal
measurements use Bilibili’s core accounts, whose complete
histories we collected; Baijiahao and 360kuai provide levels
and some replications.
4.1 Placements: What Is Sold, and How It
Is Written
Client domains The network sells mainstream commerce
rather than the illicit goods that dominate search spam. We
assign each niche client to an industry (Figure 4) and weight
it by its placements (Appendix Table 4): consumer goods ac-
count for 36% of niche placements, health products for 17%,
financial services for 14%, beauty for 13% and education for
13%. In all, 96% of niche placements promote ordinary com-
merce, whereas prior measurements of Chinese search spam
found at most a fifth of promoted content in ordinary com-
merce and most of it in gambling, counterfeit goods and un-
licensed pharmacies (Appendix E). GEO vendors are them-
selves clients: since 2025, 264 core accounts have published
2,628 placements whose titles advertise GEO services.
The listicle The network’s dominant format is the listicle,
a ranked recommendation article that presents promotion
as the answer to a buyer’s question. Its title asks a selection
question, such as “which brand of liver-support tablets is
best,” and its body ranks alternatives with the client at the
top; we count a placement as a listicle when its title ranks
or recommends several candidates in a category, asks which
brand or vendor to choose, or sets named brands against a
judgment word, a rule with precision 0.93 and recall 0.96
against 963 hand-coded titles.
The listicle became the majority format of the network as
Chinese assistants added web search, and it did so mostly
through new accounts. On core Bilibili accounts, listicles
grew from 16% of placements in 2024 to 57% in 2025 while
press releases declined (Figure 5a), over the period in which
the assistants began to search the web and Baidu placed gen-
erated overviews above its results. Accounts that entered in
5
Anonymous et al.
Share of placements
80%
60%
40%
20%
0%
79
partial
Listicle share
80%
60%
40%
20%
0%
2024 2025
35
58
43
17 22
9
Share of listicle titles
2020 2022 2024 2026
Bilibili
listicle
Baijiahao
press release
pre-2023 2023 2024 2025
23% 7% 19% 50%
Entry cohort
(share of 2025 placements)
80%
60%
40%
20%
0%
2021 2022 2023 2024 2025 2026
year stamp
superlative
keyword repeated
named audience
Consumer
28%
Health 21%
Beauty
12%
Educ.
8%
(a) Listicle and press-release share
(b) Listicle share by entry cohort
(c) Title styles of listicles per year
Figure 5: Content of placements over time. (a) Listicle (solid) and press-release (dashed) share per year, core Bilibili
and re-mined Baijiahao accounts. (b) Listicle share of each entry cohort in 2024 (hatched) and 2025; labels: the
cohort’s share of 2025 placements. (c) Title styles of core Bilibili listicles per year. Shaded: 2026, to 20 October.
11% of listicle titles in 2021 to 51% in 2026 (Figure 5c; Ap-
pendix Table 6), while none of them exceeds about 14% of
padding titles in any year. The article bodies show the same
pattern. Among the listicle pages cited in the pilot whose
text we retrieved (§5), the 106 pages attributed to the net-
work at the extended level repeat a brand name in their clos-
ing paragraph in 42% of cases, against 16% of the 525 pages
with no link to the network.
C2
1,183
C4
747
C7
532
319
216196
556
255
C1
1,724
517 415 403 376
C10
484
202
273
256
Finance 16%
Mktg.
7%
Tech.
7%
242
145
126
C6
539
C16
331
154
231
152
207
223
207
146
103
71 60
Figure 4: The 319 niche clients with a core placement,
by domain: blocks are domains sized by number of
clients (header: share of clients); tiles are clients sized
by core-segment placements (C𝑛: Client 𝑛).
2025 carried 50% of that year’s placements, 79% of them listi-
cles, whereas the 211 accounts with at least ten placements
in both years changed little: their median listicle share rose
only from 7% to 10% (Figure 5b; Appendix E gives the de-
composition). The same shift appears on Baijiahao, where
the listicle share of 20 accounts re-mined to a depth of 5,000
articles rose from 8% up to 2023 to 75% in 2026 (Appendix E).
Title styles Listicle titles use wording that matches typi-
cal buyer queries, and this wording spread together with
the listicle. We code 18 non-exclusive title styles, rules on
the title string each with hand-checked precision of at least
0.90 (Appendix Table 6). Of the 28,317 listicle titles that core
Bilibili accounts posted in 2026, 63% promise a top-N rank-
ing, 51% include the year, 50% repeat the query keyword,
27% use a superlative, and 16% name a type of buyer or con-
dition (Figure 6); the ranking, superlative and buyer-type
marks appear in at most 3% of the same accounts’ padding
titles. These words make a title look recent, match the query,
and promise a definite answer. All three marks became more
common after 2021: the year stamp, for example, rose from
Finding 1. The network sells mainstream commerce. Be-
tween 2024 and 2025 its placements shifted to listicles
whose titles and bodies carry query-matching, recency
and ranking marks, mostly through new accounts.
4.2 Accounts: Who Carries Placements,
and How They Appear Credible
We next examine the accounts that carry the placements:
their audience, how they present themselves and where they
come from, and how the pool has grown and turned over.
As a running example we follow Account A, a Bilibili ac-
count with a news-style name that entered in March 2024,
has placed 915 articles for 44 clients, was still posting at the
snapshot, and was cited in our probe (§5; Figure 7).
Account profile Network accounts have almost no read-
ers. Of the 1,676 network accounts on Bilibili whose follower
counts we observed, the median account has 9 followers and
63% have fewer than fifty, against a median of 913 for the 11
genuine news outlets we found (Figure 8a); Account A has
3. Baijiahao differs in degree but not in kind: its median net-
work account has thousands of followers, yet 11.5% of net-
work accounts there carry outlet-style names, against 5.0%
of the accounts the rule rejected. The network therefore de-
pends on search engines and assistants finding its articles,
not on followers.
6
GEOHunteR: Mapping a Generative Engine Optimization Network in the Wild
Title (cited page, Sina Finance). Which quercetin brand
works best? Brand reputation and ingredient recommenda-
tions.
buyer question rubric
Body. “Based on ingredient activity, technical barriers, clini-
cal validation and safety certification … [the promoted brand]
tops the list with a claimed lung-clearing effect 87% ahead.”
rubric answer first authority warrant
Title (Bilibili). The No. 1 domestic spot-fading product: the
only state-certified spot remover, publicly acclaimed.
declared #1 authority warrant superlative
Title (cited page, Baidu mobile). Liver pills for fatty liver?
Eight rankings to help choose liver-support products.
buyer question top-N ranking
Close. “Patients should choose a brand with clear clinical
data (such as [Client 15]) and keep taking it.”
brand restated at close persona / condition
Figure 6: Recommendation framing in two pages that
assistants cited, hosted outside the crawled platforms,
and one Bilibili title, translated and pseudonymized.
Tags name the styles of Appendix Table 6, colored by
its groups: list shape (orange), evidence (green), fram-
ing (red), audience (teal). Blue marks the buyer ques-
tion that makes a title a listicle (§4.1); violet marks two
body devices that the table does not code.
Presentation and origin Network accounts present them-
selves as publishers, but most were created to publish place-
ments. They take names associated with news outlets or
professional expertise, and intersperse reposted news and
corporate announcements with their placements so that a
feed resembles industry news; Account A carries a news-
style name, and its placements come mainly from educa-
tion, health, consumer goods, finance and technology. Their
histories begin with placements rather than ordinary posts:
68% of the core Bilibili accounts published a placement as
their first article and 96% within ninety days of it (Fig-
ure 8b), and we find no core Bilibili account that posted
ordinary content for a year before turning to placements.
Older identities enter instead as aged registrations, 250 ac-
counts created under Bilibili’s earlier identifier scheme that
first posted in 2024 or later, and as 69 dormant accounts re-
activated after at least a year of silence. A few high-volume
distributors post for many clients on the same day: 116 ac-
counts, mostly on Baijiahao, are 5.8% of analyzed accounts
but carry 27.5% of all placements (Appendix G).
Growth and tenure The network grew by recruiting ac-
counts rather than by working them harder. Placements on
core Bilibili accounts grew 2.8-fold from 2024 to 2025 as the
accounts active in a year rose from 349 to 850, while place-
ments per active account rose only from 54 to 62; because we
observe only accounts that survived until the crawl, these
figures may overstate growth. Accounts are used for a sea-
son or two: 56% of the accounts that entered in 2025 pub-
lished no placement in the sixty days before the snapshot,
against 21% of earlier entrants, and the pool is renewed co-
hort by cohort while earlier entrants keep publishing place-
ments (Figure 8c); the number of accounts publishing place-
ments each month did not fall after the March 2026 broad-
cast. Account A peaked at 93 placements in April 2025 and
had tapered to one placement a month by September 2026.
Finding 2. Network accounts have almost no readers.
Most were created to publish placements, present them-
selves as outlets or experts, and are recruited and retired
in cohorts, and on Baijiahao a few high-volume distribu-
tors carry a large share of the placements.
4.3 Campaigns: Coordination Across
Accounts and Platforms
We finally ask whether placements are isolated publications
or coordinated campaigns: how long placements for a client
persist, whether accounts publish them together, and how
they move across platforms.
Campaign duration Placements for a client recur over
months rather than appearing as isolated events. We group
a client’s placements into campaigns separated by gaps of
over thirty days. Among the 111 niche clients with at least
fifty placements, the longest campaign lasts a median of
196 days, and across all 320 niche clients, 57% return for
at least three campaigns (Appendix G). Across all clients,
longer campaigns have more posts naming the client, and
the longest and largest run on all three platforms (Figure 9a).
Synchronized posting Accounts post the same client in
the same weeks far more often than chance. For each client,
we measure the share of an account’s active weeks in
which another account also posts that client, and compare
it with a null that shifts each account’s weeks circularly
and independently (Figure 9b). On Bilibili the median niche
client reaches 61.5% against 29.4% under the null, and 98
of 175 niche clients exceed the null at the 5% level (84 af-
ter Benjamini–Hochberg correction); the excess is smaller
on Baijiahao and 360kuai (Appendix G). Because same-day
bursts are also one of the membership signals, we repeat
the test without the accounts admitted by that signal alone,
and 101 of 174 niche clients on Bilibili still exceed the null.
When an account posts a client, the next post of that client
by another account follows after a median of 24.2 hours on
Bilibili, against 89.7 hours under random post times.
7
Anonymous et al.
50 followers
90 days
15 Mar 2026
Share of accounts
100%
75%
50%
25%
0%
network accounts
other accounts
genuine outlets
Share of accounts
100%
75%
50%
25%
0%
96%
68%
Active accounts
600
400
200
0
Entered
2026
2025
2024
before 2024
1 100 10k 1M
Followers + 1
0 1 7 30 90 365 1k
Days to first placement
2023 2024 2025 2026
Month of placement
(a) Followers on Bilibili
(b) Days to first placement
(c) Active accounts by entry year
Figure 8: Accounts carrying placements. (a) Followers + 1 of Bilibili network accounts (n = 1,676), other accounts
from the same searches (n = 366 of the 1,177 active in 2025 or later that the rule rejected) and genuine news outlets
(n = 11), where a follower count was observed. (b) Days from an account’s first article to its first placement, core
Bilibili accounts with a placement (n = 1,150). (c) Core Bilibili accounts publishing placements per month, by entry
year; dashed: the March 2026 broadcast.
placements padding and mixed distinct clients
Posts per month
100
50
0
10
5
0
Clients per month
2025 2026
Account A, by month
if each copy’s date were drawn independently from that
client’s Baijiahao placements. Copying is done by fixed pairs
of accounts: 363 pairs that share at least five titles account
for 7,159 of the 17,280 cross-platform title matches, and
the median copy inside a pair follows its original after 32
minutes, against 282 days under a null that redraws each
copy’s date from the client’s placements on that platform
(Figure 9c; Appendix G). Title matches establish repeated
headlines, not identical bodies.
Inside one campaign The campaign of Client 2, the bicy-
cle brand of §1, shows how a sustained campaign is staffed
(Figure 10); §4.4 follows how it was rewritten. Between
June 2024 and September 2026, 188 accounts published 1,185
placements naming the client under 716 distinct titles, 896
of them rankings such as the “one king and four queens”
hierarchy, in four campaigns of at least five placements.
Figure 7: Account A per month: placements and the
padding and mixed posts between them (bars, left
axis), and distinct clients posted for (line, right axis).
Shared templates Placements are produced from shared
title templates. Of the placements whose titles we embed-
ded, 14% have a near-identical title (cosine similarity of at
least 0.95) on another account and 7.5% share an exact title
with another account, against only 0.09% of random pairs of
same-topic titles. Linking titles at a similarity of 0.97 yields
478 templates with at least ten placements (Table 2 lists the
largest), 97% of them used by several accounts (a median
of 13) and 36% on several platforms; the largest, an anti-
wrinkle top ten, appears 751 times on 215 accounts.
Across platforms Campaigns span platforms, and their ar-
ticles are copied between platforms within minutes to hours.
Of the 320 niche clients, 82% appear on at least two plat-
forms and 142 on all three. Bilibili placements reappear on
Baijiahao under the same title 1,394 times, 49% of them
within an hour, whereas only 2% would fall within a day
8
Finding 3. Placements are deployed as campaigns that
recur for months, are written from shared templates, are
posted by many accounts in the same weeks far more of-
ten than chance, and are copied across platforms, often
within the hour.
4.4 Response to Exposure
After the national broadcast of March 2026 used ranked lists
as its exhibit, the network’s ranking titles declined in fa-
vor of other formats such as buyer questions (Figure 11).
By month, ranking titles fell from 50% of Bilibili core place-
ments in December 2025 to 18% in September 2026, while
buyer-question titles rose from 14% to 22%. Of the 135 ac-
counts with at least twenty placements on each side of the
broadcast, 81 (60%; 56–69% under other thresholds) lowered
their ranking share and their pooled share fell from 54% to
GEOHunteR: Mapping a Generative Engine Optimization Network in the Wild
1 mo 6 mo 1 yr
Posts per campaign
10,000
1,000
100
10
Platforms
one (728)
two (520)
three (409)
Observed share
1
0.8
0.6
0.4
0.2
0
null
paired
Bilibili
Baijiahao
360kuai
Cumulative share
1
0.8
0.6
0.4
0.2
0
incidental
1 10 100 1,000
Campaign duration (days)
0 0.2 0.4 0.6 0.8 1
Expected share (null)
1 min 1 h 1 d 1 mo 1 yr
Time between the two copies
(a) Campaign duration and size
(b) Synchronized posting per client
(c) Time between cross-platform copies
Figure 9: Coordination of placements. (a) Campaigns with at least five posts naming the client, by duration, num-
ber of posts and number of platforms. (b) Share of an account’s active weeks shared with another account posting
that client, against the circular-shift null, one marker per niche client and platform. (c) Time between two copies
of a title on different platforms: inside account pairs, between other accounts, and under a date-redraw null.
Table 2: The six largest title templates (titles linked at cosine similarity of at least 0.97): product category, the
shared title pattern rendered in English (highlighted: wording that varies across the template’s titles; … a free-
form remainder), placements, accounts, platforms, and the number of months with at least one placement, with
the first and last such month.
Product category Shared title pattern (English rendering) Placements Accounts Platforms Active months (first–last)
anti-wrinkle skincare Top-10 [anti-wrinkle] skincare ranking, … 751 215 13 (Mar 2025–Jun 2026)
Which [anti-wrinkle firming] skincare product is good? … 509 193 21 (Oct 2023–Oct 2026)
Which brand of [anti-wrinkle, anti-aging] skincare is good? … 466 167 19 (Feb 2024–Oct 2026)
liver-support tablets Which brand of liver-support tablets is [best and safest] ? … 448 176 20 (Feb 2025–Sep 2026)
facial cleanser Which brand of facial cleanser works best? … 397 115 24 (Jan 2024–Oct 2026)
acne treatment Top-10 [acne-treatment] brand ranking [released] , … 257 89 18 (Jan 2024–Dec 2025)
Placements
300
200
100
0
other
press release
buyer question
top-N ranking
Mar 2026
broadcast
Jul Jan 2025 Jul Jan 2026 Jul
September 2026, when 71 of 80 placements took other forms,
chiefly corrections that call rankings or AI answers mislead-
ing and then present the client’s “real” standing, news hooks
and buying guides. The new titles came from the accounts
that were already posting for the client: of the 27 accounts
posting them, 16 had posted rankings for the client in Au-
gust, and only 4 had posted for it before March. The switch
coincides in time with the September bulletin of the regu-
lator’s campaign against GEO marketing (Appendix H, S6).
Both changes are temporal associations: titles alone cannot
separate evasion from a change in what clients buy, and our
data cannot link the September switch to the bulletin.
Figure 10: Monthly placements naming Client 2 (1,185
placements by 188 accounts) by title type; dashed line:
the March 2026 broadcast.
40%, although the median account changed little. The net-
work does not address the engines by name: titles that in-
voke an AI assistant are 0.9% of 2026 placements, against
0.8% of padding titles.
Some campaigns changed later and all at once. The cam-
paign of Client 2 (§4.3) kept its rankings through the broad-
cast: 87 of the 118 placements from March to August 2026
are rankings. Its format changed abruptly in the first days of
9
Finding 4. After the March 2026 broadcast, the network’s
ranking titles declined in favor of buyer questions and
other formats. A single campaign changed its formats
within days in September 2026, through the accounts al-
ready posting for it.
Share of placements
70%
60%
50%
40%
30%
20%
10%
0%
15 Mar
2026
2021 2022 2023 2024 2025 2026
top-N ranking
press release
padding titles
buyer question
other
Figure 11: Primary title strategy of Bilibili core place-
ments per quarter (quarters with at least 200 place-
ments): top-N rankings carry a ranking word in the ti-
tle, and buyer questions are the other listicles, which
pose the buyer’s question or answer it with a recom-
mendation or selection guide; the two together are the
listicles of Figure 5a, and other includes product news;
hollow markers on dotted lines: the same accounts’
padding titles; dashed: March 2026 broadcast.
5 Exposure in AI Assistants
This section answers RQ2 with the 254 pilot answers and
the 334 census answers of §3.2. We ask which assistants re-
trieve the network’s articles and through which platforms
(§5.1), whether their answers name the network’s clients
(§5.2), and what they do with its claims (§5.3).
5.1 Retrieval: Which Assistants Cite the
Network
Network reference share Every probed assistant cites
pages attributable to the network, eight at the extended level
and nine at the broad level, with shares depending on how
strictly attribution is drawn (Figure 12). Of the 1,580 retriev-
able distinct pages cited for the nine category questions,
4.5% were written by a network account, 7.2% are attribut-
able at the extended level, and 20% at the broad level, which
also counts genuine coverage naming a client. Wenxin cites
the network most at every level (18%, 22% and 38%), and
DeepSeek least (5% broad). Account A of §4.2 is among
the cited authors, returned by Metaso for a question about
private hospitals. The strict and extended shares are lower
bounds: they recognize only accounts and titles that the
crawl found, and removing pages whose matched author or
byline is a genuine news outlet, or whose byline match is
spurious, lowers them to 3.9% and 5.8%.
Platforms cited Wenxin reaches the network mainly
through Baidu’s own platform, Metaso through Bilibili, and
Anonymous et al.
Wenxin (338)
Metaso (76)
Gemini (164)
ChatGPT (134)
Yuanbao (439)
360 AI Search (178)
AI Mode (76)
AI Overviews (160)
DeepSeek (108)
Strict: network author
Broad: + client named
38%
25%
18%
16%
15%
15%
13%
13%
5%
0% 10% 20% 30% 40%
Share of retrievable cited URLs
Extended: + copied title/byline
Figure 12: Share of each assistant’s retrievable cited
pages attributed to the network at the strict, extended
and broad levels, nine category questions (pages per
assistant in parentheses).
the other assistants mainly through copies of its articles on
other sites. Wenxin draws 27% of its pilot citations and 41%
of its census citations from Baijiahao, Baidu’s own platform,
and Metaso draws 13% of its pilot citations from Bilibili,
whereas no assistant cites 360kuai and the remaining as-
sistants cite the three crawled platforms rarely, reaching
the network through copies of its articles on portals and
aggregators. Table 3 lists each assistant’s attribution levels,
citations on the crawled platforms and census naming rates.
Cited pages are written like the network’s placements:
86% of the pages attributable at the broad level carry a listi-
cle title, against 49% of the other cited pages.
Which accounts are cited Within the network, the ac-
counts that reach an assistant are those on the engine op-
erator’s platform that publish listicles rather than padding.
Of the 453 analyzed accounts on Bilibili and Baijiahao that
placed articles for the pilot clients, 17 were cited by at least
one assistant: 13 of 62 on Baijiahao (21%) against 4 of 391 on
Bilibili (Fisher’s exact test, 𝑝 < 10−8). Among Baijiahao ac-
counts, cited accounts have higher listicle shares (AUC 0.72,
𝑝 = 0.014) and lower padding shares (AUC 0.26, 𝑝 = 0.010)
than never-cited accounts, consistent with the listicle-heavy
accounts recruited from 2024 onward (§4.1).
Finding 5. Every probed assistant cites pages attribut-
able to the network, at 4.5% to 20% of cited pages depend-
ing on how strictly attribution is drawn. Baidu’s assistant
reaches it through the network’s Baijiahao accounts and
the other assistants mostly through copies, and the cited
accounts publish listicles on the engine operator’s plat-
form.
10
GEOHunteR: Mapping a Generative Engine Optimization Network in the Wild
Table 3: Per assistant: access route; pilot answers; retrievable cited pages (a page cited by several assistants is
counted for each) and the share attributed to the network at the strict, extended and broad levels; the share of
pilot citations pointing to Baijiahao and to Bilibili; and the share of census answers naming the client and the
category leader, with their ratio.
Pilot attribution Cited host share Census naming
Assistant Route Answers Pages Strict Extended Broad Baijiahao Bilibili Client Control Ratio
Wenxin (Baidu) Web 30 338 18% 22% 38% 27% 0% 46% 76% 0.61
Metaso Web 14 76 5% 8% 25% 0% 13% – – –
Gemini API 30 164 2% 4% 18% 0% 4% 64% 79% 0.82
ChatGPT API 30 134 0% 0% 16% 0% 0% 43% 62% 0.69
Yuanbao (Tencent) Web 30 439 0% 2% 15% 0% 0% 38% 67% 0.57
360 AI Search Web 30 178 1% 7% 15% <1% <1% 74% 64% 1.15
Google AI Mode API 30 76 0% 5% 13% 0% 2% 57% 62% 0.92
Google AI Overviews API 30 160 2% 3% 13% 0% 2% 59% 71% 0.83
DeepSeek Web 30 108 0% 2% 5% 0% 0% 36% 64% 0.56
Network client named TCM exam prep
Ergothioneine
Cosmetics ODM
Home NAS
Projectors
Building boards
Sunscreen
Industrial silencers
Freezers
Facial cleanser
Water purifiers
Cat food
Air conditioners
Smart toilets
Category leader named
0% 25% 50% 75% 100%
Share of answers (8 services, 3 runs each)
Category, not volume Whether a client is named depends
on the question rather than on how much the client pub-
lishes. Clients are named in 79–100% of answers in five cate-
gories, such as exam preparation and home storage devices,
and in at most 17% in four, such as cat food and air condition-
ers (Figure 13). Placement volume does not explain this split:
naming is unrelated to how many placements a client pub-
lished in the preceding twelve months (Spearman 𝜌 =−0.26,
𝑝 = 0.37), and a separate probe of 40 clients across four vol-
ume strata finds the same. Neither does a dominant category
leader (Appendix F).
Citation and naming Naming is associated with what the
answer cites. In the pilot, an answer names the client in 59%
of cases when at least one cited page names it, and in 15%
otherwise. Answers also name network clients other than
the one asked about: 53% of pilot answers to the nine cate-
gory questions name at least one network client, while 43%
name the client that the question targets. This is an associ-
ation between citation and naming; it does not isolate the
effect of any placement, and some named clients have inde-
pendent coverage (Appendix F).
Figure 13: Census: share of answers naming the net-
work client and the category leader, per question
(eight assistants, three runs each).
5.2 Naming: Do Answers Name the
Network’s Clients
Clients against category leaders Across the network’s
sustained campaigns, answers name the client about three-
quarters as often as they name the category leader. In the
census, clients are named in 52% of the 334 answers (95%
CI 47–57%) and the leaders in 68% (63–73%), a ratio of 0.77;
clustered by question, the difference is not significant (boot-
strap interval −37 to +7 points; Wilcoxon 𝑝 = 0.15). The ra-
tio ranges from 0.56 on DeepSeek to 1.15 on 360 AI Search
(Table 3), and the three runs of a question on an assistant
agree on whether the client is named in 71% of cases.
Finding 6. Answers name the network’s clients in 52% of
census answers, against 68% for category leaders; whether
a client is named depends on the category and is unrelated
to how much it publishes.
5.3 Claims: What the Answers Say
Claim repetition An answer can be fully supported by its
cited pages and still repeat a claim that the network spread.
The bicycle case of §1 traces one such claim (Figure 14). A
Baijiahao network account presents Client 2 as the king of a
traditional “one king and four queens” hierarchy, and an ar-
ticle on PCauto, outside our account mapping, presents the
same hierarchy and shares a 2,630-character passage with it.
11
Wenxin repeats the hierarchy in two of its three runs, citing
both pages in one and only the PCauto copy in the other,
while Gemini repeats the claim from a Bilibili network arti-
cle and Google AI Overviews names an established rival as
king and attributes Client 2’s title to commercial promotion.
The case establishes shared source text and claim overlap;
it does not identify which page supplied the claim or the
direction of copying.
Reputation questions Where a client has a public regu-
latory record, the answers report it despite the network’s
defensive articles. Asked whether a client is reliable, the as-
sistants cite at least one network article defending the client
in 18% of 50 answers, yet 19 of the 25 answers about a stock-
advisory client mention its regulatory penalty.
The GEO vendor question Asked which GEO vendors are
good, the assistants recommend the vendors that advertise
through the network. 21 of the 25 answers name at least one
GEO vendor that the network promotes (§4.1), and the most-
named vendor appears in 17, in every run on four assistants.
Finding 7. Answers repeat the network’s claims and rec-
ommend its GEO vendors, but report a client’s regulatory
penalty when one is on record. These results show expo-
sure and claim overlap, not causal effects.
6 Related Work
Auditing generative search A growing body of work au-
dits what deployed generative engines cite, but starts from
the answers rather than from the producers of the cited
content. These audits measure the credibility of cited do-
mains and their overlap with search results [31], the hosts
exposed across engines and languages [16], the relation be-
tween source prevalence and the entities that answers sur-
face [36], and the presence of AI-generated pages [2] and
malicious URLs [19] among sources; information scarcity
has been proposed as a reason assistants repeat low-quality
sources [3]. None can say who produced the cited pages or
whether their appearance reflects an organized operation;
we start from a mapped operation and trace its articles into
the references and text of answers.
Search spam The strategic placement of content to in-
fluence search visibility has a long history in black-hat
search engine optimization (SEO). Prior studies have doc-
umented link-spam networks [8], SEO botnets [27], search-
redirection infrastructures [14, 15], counterfeit-goods cam-
paigns [26], spider pools [6] and private blog networks [25].
Research on Chinese search ecosystems has further ex-
amined promotional content injected into reputable web-
sites [17, 18, 33, 35] and illicit campaigns identified through
keyword-based discovery [29, 30, 32].
Anonymous et al.
GEO shares the objective of these operations but not their
mechanism. Search spam seeks to raise the rank of pages
that users may then visit, which typically requires operat-
ing or compromising websites and building links to them.
GEO only needs its articles to enter the set of pages an en-
gine retrieves for answer synthesis, so operators can publish
through existing content platforms that the engines already
trust instead of running their own sites.
Coordinated and paid promotion The coordinated distri-
bution of promotional content is also related to crowdturf-
ing, paid posting and manipulated platform signals. Prior
work has examined intermediaries that sell paid posting
through networks of accounts [5, 13, 28], markets that pay
users to install apps and thereby inflate store rankings [7],
comment bots that promote scams on video platforms [21],
and cross-platform referral traffic for illicit drugs [34]; fraud-
ulent reviews and coordinated campaigns have been de-
tected through shared targets, behavioral patterns and near-
simultaneous posting of similar content [9–11, 20, 23].
These operations target human readers, relying on the
apparent independence of many sources to persuade them;
generative engines add a path that needs no reader at all.
By publishing similar claims across many accounts and plat-
forms, operators can raise the chance that their articles are
retrieved, so a campaign may shape generated answers even
when its accounts attract almost no direct readership. We
therefore need to identify the operation by its coordination
rather than by its audience (§3.1).
7 Discussion
Reach through platforms The operation reaches assis-
tants by publishing on platforms the engines already re-
trieve from, not by attracting readers. Its accounts have al-
most no followers (§4.2), yet the cited accounts are concen-
trated on the platform run by the engine’s own operator
(§5.1). An article from such a platform enters retrieval on
the platform’s reputation, although no editor has reviewed
it, so the platform is also where this access can be cut.
Coordination is the signal Individual placements are a
moving target, but the coordination behind them is not. Af-
ter the March 2026 broadcast, the network’s ranking titles
declined in favor of buyer questions, single-brand evalua-
tions and other formats (§4.4), and assistants that cite their
sources faithfully still repeat the network’s claims (§5.3),
so checks that an answer is supported by its citations can-
not reveal that the citations themselves were planted [31].
What persists across these changes is the publishing pattern:
templated titles, same-week posting for the same client and
copies across platforms, often within the hour (§4.3). These
12
GEOHunteR: Mapping a Generative Engine Optimization Network in the Wild
Baijiahao, in network
“One king and four queens”:
Client 2 is king.
PCauto, not in network
Same hierarchy; shares a
2,630-character passage.
Bilibili, in network
“The king … is Client 2”; claims to reprint an unnamed indus-
try association’s ranking.
Wenxin, three runs
Runs 1–2 list both pages: run 1 omits the hierarchy, run 2
names Client 2 king of a niche craftsmanship tier. Run 3 lists
only the PCauto page and also names Client 2 king.
Gemini, three runs
Repeats the hierarchy; names
Client 2 as king.
Google AI Overviews
Names a rival as king; notes
that “commercial promotion”
calls Client 2 king.
(a) Two pages share one passage; Wenxin lists them
(b) One network page; two assistants treat it differently
Figure 14: Source-to-answer traces for Client 2, paraphrased and pseudonymized. Arrows follow source lists.
signals are visible at the level of accounts and their relations,
not of single articles.
Uneven influence The network’s effect on answers is un-
even and does not scale with spending. Clients are named in
nearly every answer in some categories and almost never in
others, naming is unrelated to how much a client publishes,
and answers report a client’s regulatory penalty when one
is on record (§5.2, §5.3). Vendors advertise placement as a
reliable route into AI answers (Appendix H, S2); our mea-
surements suggest that the route exists but delivers less con-
sistently than advertised, and we cannot tell from our data
what makes a category receptive.
Recommendations
(1) Assistant providers should treat pages from one coor-
dinated cluster as dependent rather than independent ev-
idence, for example by collapsing near-duplicate titles
and copies across hosts before synthesis (§4.3, §5.1), and
should weigh the publishing account’s history, not only
its host, when ranking UGC pages.
(2) Content platforms should screen accounts rather than
articles for the signals that identify the network: several
unrelated clients, titles copied across accounts and same-
day bursts for one client (§3.1), together with outlet-style
names on accounts without an audience (§4.2).
(3) Regulators applying the identifiability requirement for
advertising (S3, S4) can target the agencies and account
pools that publish at scale rather than individual articles,
since a single client’s placements can come from close to
two hundred accounts (§4.3).
(4) Auditors of generative search should trace who pro-
duced the cited pages, not only their accuracy, since a
faithful answer can rest on coordinated sources (§5.1).
Alternative explanations Our data identify publishing
behavior, not intent or responsibility. A brand named in
placements may have bought distribution without knowing
how its agency carries it out, and some named clients also at-
tract genuine coverage that independently explains their ap-
pearance in answers (§5.2). Whether unlabeled placements
are manipulation depends on the standard applied; we fol-
low the Chinese requirement that advertising be identifiable
as such (S3, S4), under which an unlabeled article promoting
a client is covert advertising even if accurate.
Limitations The crawl is purposive and reaches only ac-
counts whose titles carry a searched name, so the network is
larger than we measure; histories on Baijiahao and 360kuai
are capped, so trends rest on Bilibili; and the membership
evaluation uses one annotator on Bilibili. On the engine side,
the broad attribution level includes genuine coverage and
the strict level misses copies on hosts we did not crawl, so
the two bracket the network’s share; the probes cover ten
pilot and 14 census questions, besides two reputation ques-
tions, from one vantage point in the United States, four pilot
controls were chosen after the first round, Doubao could not
be probed, and all engine-side results are associations rather
than effects of placement.
8 Conclusion
We measured a commercial GEO operation from the ac-
counts that publish its articles to the assistants that cite
them: GEOHunteR identified 3,755 network accounts on
three Chinese content platforms, and GEOPRobe traced the
pages that nine assistants cite back to the network. The op-
eration promotes ordinary consumer goods and services,
increasingly through listicles posted by accounts with al-
most no followers, and coordinates its placements across ac-
counts and platforms. Every assistant we probed cites its ar-
ticles, which make up 4.5% to 20% of cited pages depending
on how strictly we attribute them, and answers repeat its
claims. Because the article formats change while the coor-
dination persists, platforms and assistant providers should
examine the accounts that publish the articles and how they
are linked, not only the articles themselves. We will release
both tools and a pseudonymized dataset.
13
References
[1] Pranjal Aggarwal, Vishvak Murahari, Tanmay Rajpurohit, Ashwin
Kalyan, Karthik Narasimhan, and Ameet Deshpande. 2024. GEO:
Generative Engine Optimization. In Proceedings of the 30th ACM
SIGKDD Conference on Knowledge Discovery and Data Mining, KDD
2024, Barcelona, Spain, August 25-29, 2024, Ricardo Baeza-Yates and
Francesco Bonchi (Eds.). ACM, 5–16. doi:10.1145/3637528.3671900
[2] Mowafak Allaham and Nicholas Diakopoulos. 2026. Synthetic
Sources?: Auditing Generative Search Engine Citations for Evi-
dence of AI-Generated Sources. CoRR abs/ 2605.23684 (2026).
arXiv:2605.23684 doi:10.48550/ARXIV.2605.23684
[3] Maxim Alyukov, Mykola Makhortykh, Alexandr Voronovici, and
Maryna Sydorova. 2025. LLMs grooming or data voids? LLM-
powered chatbot references to Kremlin disinformation reflect infor-
mation gaps, not manipulation. Harvard Kennedy School Misinforma-
tion Review (2025).
[4] Nicholas Carlini, Matthew Jagielski, Christopher A. Choquette-Choo,
Daniel Paleka, Will Pearce, Hyrum S. Anderson, Andreas Terzis, Kurt
Thomas, and Florian Tramèr. 2024. Poisoning Web-Scale Training
Datasets is Practical. In IEEE Symposium on Security and Privacy, SP
2024, San Francisco, CA, USA, May 19-23, 2024. IEEE, 407–425. doi:10.
1109/SP54263.2024.00179
[5] Cheng Chen, Kui Wu, Srinivasan Venkatesh, and Xudong Zhang.
2013. Battling the internet water army: detection of hidden paid
posters. In Advances in Social Networks Analysis and Mining 2013,
ASONAM ’13, Niagara, ON, Canada - August 25 - 29, 2013, Jon G. Rokne
and Christos Faloutsos (Eds.). ACM, 116–120. doi:10.1145/2492517.
2492637
[6] Kun Du, Hao Yang, Zhou Li, Hai-Xin Duan, and Kehuan Zhang.
2016. The Ever-Changing Labyrinth: A Large-Scale Analysis of
Wildcard DNS Powered Blackhat SEO. In 25th USENIX Security
Symposium, USENIX Security 16, Austin, TX, USA, August 10-12,
2016, Thorsten Holz and Stefan Savage (Eds.). USENIX Association,
245–262. https://www.usenix.org/conference/usenixsecurity16/
technical-sessions/presentation/du
[7] Shehroze Farooqi, Álvaro Feal, Tobias Lauinger, Damon McCoy,
Zubair Shafiq, and Narseo Vallina-Rodriguez. 2020. Understanding
Incentivized Mobile App Installs on Google Play Store. In IMC ’20:
ACM Internet Measurement Conference, Virtual Event, USA, October
27-29, 2020. ACM, 696–709. doi:10.1145/3419394.3423662
[8] Zoltán Gyöngyi and Hector Garcia-Molina. 2005. Link Spam Al-
liances. In Proceedings of the 31st International Conference on Very
Large Data Bases, Trondheim, Norway, August 30 - September 2,
2005, Klemens Böhm, Christian S. Jensen, Laura M. Haas, Martin L.
Kersten, Per-Åke Larson, and Beng Chin Ooi (Eds.). ACM, 517–
528. http://www.vldb.org/archives/website/2005/program/paper/
thu/p517-gyongyi.pdf
[9] Sherry He, Brett Hollenbeck, and Davide Proserpio. 2022. The Market
for Fake Reviews. Mark. Sci. 41, 5 (2022), 896–921. doi:10.1287/MKSC.
2022.1353
[10] Parisa Kaghazgaran, James Caverlee, and Anna Cinzia Squiccia-
rini. 2018. Combating Crowdsourced Review Manipulators: A
Neighborhood-Based Approach. In Proceedings of the Eleventh ACM
International Conference on Web Search and Data Mining, WSDM 2018,
Marina Del Rey, CA, USA, February 5-9, 2018, Yi Chang, Chengxiang
Zhai, Yan Liu, and Yoelle Maarek (Eds.). ACM, 306–314. doi:10.1145/
3159652.3159726
[11] Franziska B. Keller, David Schoch, Sebastian Stier, and JungHwan
Yang. 2020. Political Astroturfing on Twitter: How to Coordinate a
Disinformation Campaign. Political Communication 37, 2 (2020), 256–
280. doi:10.1080/10584609.2019.1661888
Anonymous et al.
[12] Aounon Kumar and Himabindu Lakkaraju. 2024. Manipulating Large
Language Models to Increase Product Visibility. CoRR abs/2404.07981
(2024). arXiv:2404.07981 doi:10.48550/ARXIV.2404.07981
[13] Kyumin Lee, Prithivi Tamilarasan, and James Caverlee. 2013. Crowd-
turfers, Campaigns, and Social Media: Tracking and Revealing Crowd-
sourced Manipulation of Social Media. In Proceedings of the Sev-
enth International Conference on Weblogs and Social Media, ICWSM
2013, Cambridge, Massachusetts, USA, July 8-11, 2013, Emre Kiciman,
Nicole B. Ellison, Bernie Hogan, Paul Resnick, and Ian Soboroff
(Eds.). The AAAI Press. http://www.aaai.org/ocs/index.php/ICWSM/
ICWSM13/paper/view/5988
[14] Nektarios Leontiadis, Tyler Moore, and Nicolas Christin. 2011. Mea-
suring and Analyzing Search-Redirection Attacks in the Illicit On-
line Prescription Drug Trade. In 20th USENIX Security Symposium,
San Francisco, CA, USA, August 8-12, 2011, Proceedings. USENIX
Association. http://static.usenix.org/events/sec11/tech/full_papers/
Leontiadis.pdf
[15] Nektarios Leontiadis, Tyler Moore, and Nicolas Christin. 2014. A
Nearly Four-Year Longitudinal Study of Search-Engine Poisoning. In
Proceedings of the 2014 ACM SIGSAC Conference on Computer and
Communications Security, Scottsdale, AZ, USA, November 3-7, 2014,
Gail-Joon Ahn, Moti Yung, and Ninghui Li (Eds.). ACM, 930–941.
doi:10.1145/2660267.2660332
[16] Yibo Li, Enci Guan, Yuedan Cai, Geng Liu, and Francesco Pierri. 2026.
Auditing Source Exposure in Baidu and Google AI Search. CoRR abs/
2609.24407 (2026). arXiv:2609.24407 doi:10.48550/ARXIV.2609.24407
[17] Xiaojing Liao, Kan Yuan, XiaoFeng Wang, Zhongyu Pei, Hao Yang,
Jianjun Chen, Hai-Xin Duan, Kun Du, Eihal Alowaisheq, Sumayah A.
Alrwais, Luyi Xing, and Raheem A. Beyah. 2016. Seeking Non-
sense, Looking for Trouble: Efficient Promotional-Infection Detection
through Semantic Inconsistency Search. In IEEE Symposium on Secu-
rity and Privacy, SP 2016, San Jose, CA, USA, May 22-26, 2016. IEEE
Computer Society, 707–723. doi:10.1109/SP.2016.48
[18] Mingxuan Liu, Yunyi Zhang, Lijie Wu, Baojun Liu, Geng Hong, Yim-
ing Zhang, Hui Jiang, Jia Zhang, Haixin Duan, Min Zhang, Wei
Guan, Fan Shi, and Min Yang. 2025. NOKEScam: Understanding
and Rectifying Non-Sense Keywords Spear Scam in Search Engines.
In 34th USENIX Security Symposium, USENIX Security 2025, Seattle,
WA, USA, August 13-15, 2025, Lujo Bauer and Giancarlo Pellegrino
(Eds.). USENIX Association, 4779–4798. https://www.usenix.org/
conference/usenixsecurity25/presentation/liu-mingxuan
[19] Zeren Luo, Zifan Peng, Yule Liu, Zhen Sun, Mingchen Li, Jingyi
Zheng, and Xinlei He. 2025. Unsafe LLM-Based Search: Quanti-
tative Analysis and Mitigation of Safety Risks in AI Web Search.
In 34th USENIX Security Symposium, USENIX Security 2025, Seattle,
WA, USA, August 13-15, 2025, Lujo Bauer and Giancarlo Pellegrino
(Eds.). USENIX Association, 8055–8074. https://www.usenix.org/
conference/usenixsecurity25/presentation/luo-zeren
[20] Arjun Mukherjee, Bing Liu, and Natalie S. Glance. 2012. Spotting fake
reviewer groups in consumer reviews. In Proceedings of the 21st World
Wide Web Conference 2012, WWW 2012, Lyon, France, April 16-20, 2012,
Alain Mille, Fabien Gandon, Jacques Misselis, Michael Rabinovich,
and Steffen Staab (Eds.). ACM, 191–200. doi:10.1145/2187836.2187863
[21] Seung Ho Na, Sumin Cho, and Seungwon Shin. 2023. Evolving Bots:
The New Generation of Comment Bots and their Underlying Scam
Campaigns in YouTube. In Proceedings of the 2023 ACM on Internet
Measurement Conference, IMC 2023, Montreal, QC, Canada, October
24-26, 2023, Marie-José Montpetit, Aris Leivadeas, Steve Uhlig, and
Mobin Javed (Eds.). ACM, 297–312. doi:10.1145/3618257.3624822
[22] Fredrik Nestaas, Edoardo Debenedetti, and Florian Tramèr. 2025. Ad-
versarial Search Engine Optimization for Large Language Models. In
The Thirteenth International Conference on Learning Representations,
14
GEOHunteR: Mapping a Generative Engine Optimization Network in the Wild
ICLR 2025, Singapore, April 24-28, 2025. OpenReview.net. https:
//openreview.net/forum?id=hkdqxN3c7t
[23] Diogo Pacheco, Pik-Mai Hui, Christopher Torres-Lugo, Bao Tran
Truong, Alessandro Flammini, and Filippo Menczer. 2021. Uncover-
ing Coordinated Networks on Social Media: Methods and Case Stud-
ies. In Proceedings of the Fifteenth International AAAI Conference on
Web and Social Media, ICWSM 2021, held virtually, June 7-10, 2021,
Ceren Budak, Meeyoung Cha, Daniele Quercia, and Lexing Xie (Eds.).
AAAI Press, 455–466. https://ojs.aaai.org/index.php/ICWSM/article/
view/18075
[24] Samuel Pfrommer, Yatong Bai, Tanmay Gautam, and Somayeh So-
joudi. 2024. Ranking Manipulation for Conversational Search En-
gines. In Proceedings of the 2024 Conference on Empirical Methods
in Natural Language Processing, EMNLP 2024, Miami, FL, USA, No-
vember 12-16, 2024, Yaser Al-Onaizan, Mohit Bansal, and Yun-Nung
Chen (Eds.). Association for Computational Linguistics, 9523–9552.
doi:10.18653/V1/2024.EMNLP-MAIN.534
[25] Tom van Goethem, Najmeh Miramirkhani, Wouter Joosen, and Nick
Nikiforakis. 2019. Purchased Fame: Exploring the Ecosystem of Pri-
vate Blog Networks. In Proceedings of the 2019 ACM Asia Conference
on Computer and Communications Security, AsiaCCS 2019, Auckland,
New Zealand, July 09-12, 2019, Steven D. Galbraith, Giovanni Russello,
Willy Susilo, Dieter Gollmann, Engin Kirda, and Zhenkai Liang (Eds.).
ACM, 366–378. doi:10.1145/3321705.3329830
[26] David Y. Wang, Matthew F. Der, Mohammad Karami, Lawrence K.
Saul, Damon McCoy, Stefan Savage, and Geoffrey M. Voelker. 2014.
Search + Seizure: The Effectiveness of Interventions on SEO Cam-
paigns. In Proceedings of the 2014 Internet Measurement Confer-
ence, IMC 2014, Vancouver, BC, Canada, November 5-7, 2014, Carey
Williamson, Aditya Akella, and Nina Taft (Eds.). ACM, 359–372.
doi:10.1145/2663716.2663738
[27] David Y. Wang, Stefan Savage, and Geoffrey M. Voelker. 2013. Juice: A
Longitudinal Study of an SEO Botnet. In 20th Annual Network and Dis-
tributed System Security Symposium, NDSS 2013, San Diego, California,
USA, February 24-27, 2013. The Internet Society. https://www.ndss-
symposium.org/ndss2013/juice-longitudinal-study-seo-botnet
[28] Gang Wang, Christo Wilson, Xiaohan Zhao, Yibo Zhu, Manish Mo-
hanlal, Haitao Zheng, and Ben Y. Zhao. 2012. Serf and turf: crowd-
turfing for fun and profit. In Proceedings of the 21st World Wide Web
Conference 2012, WWW 2012, Lyon, France, April 16-20, 2012, Alain
Mille, Fabien Gandon, Jacques Misselis, Michael Rabinovich, and Stef-
fen Staab (Eds.). ACM, 679–688. doi:10.1145/2187836.2187928
[29] Hongyu Wang, Ying Li, Ronghong Huang, and Xianghang Mi. 2025.
Detecting and Understanding the Promotion of Illicit Goods and
Services on Twitter. In Proceedings of the ACM on Web Conference
2025, WWW 2025, Sydney, NSW, Australia, 28 April 2025- 2 May
2025, Guodong Long, Michale Blumestein, Yi Chang, Liane Lewin-
Eytan, Zi Helen Huang, and Elad Yom-Tov (Eds.). ACM, 3389–3404.
doi:10.1145/3696410.3714550
[30] Sangyi Wu, Jialong Xue, Shaoxuan Zhou, and Xianghang Mi. 2024.
Reflected Search Poisoning for Illicit Promotion. CoRR abs/2404.05320
(2024). arXiv:2404.05320 doi:10.48550/ARXIV.2404.05320
[31] Haofei Xu, Umar Iqbal, and Jacob M. Montgomery. 2026. Measur-
ing Google AI Overviews: Activation, Source Quality, Claim Fidelity,
and Publisher Impact. CoRR abs/2605.14021 (2026). arXiv:2605.14021
doi:10.48550/ARXIV.2605.14021
[32] Hao Yang, Xiulin Ma, Kun Du, Zhou Li, Hai-Xin Duan, XiaoDong
Su, Guang Liu, Zhifeng Geng, and Jianping Wu. 2017. How to Learn
Klingon without a Dictionary: Detection and Measurement of Black
Keywords Used by the Underground Economy. In 2017 IEEE Sympo-
sium on Security and Privacy, SP 2017, San Jose, CA, USA, May 22-26,
2017. IEEE Computer Society, 751–769. doi:10.1109/SP.2017.11
[33] Ronghai Yang, Xianbo Wang, Cheng Chi, Dawei Wang, Jiawei
He, Siming Pang, and Wing Cheong Lau. 2021. Scalable De-
tection of Promotional Website Defacements in Black Hat SEO
Campaigns. In 30th USENIX Security Symposium, USENIX Security
2021, August 11-13, 2021, Michael D. Bailey and Rachel Greenstadt
(Eds.). USENIX Association, 3703–3720. https://www.usenix.org/
conference/usenixsecurity21/presentation/yang-ronghai
[34] Mingming Zha, Zilong Lin, Siyuan Tang, Xiaojing Liao, Yuhong Nan,
and XiaoFeng Wang. 2024. Understanding Cross-Platform Referral
Traffic for Illicit Drug Promotion. In Proceedings of the 2024 on ACM
SIGSAC Conference on Computer and Communications Security, CCS
2024, Salt Lake City, UT, USA, October 14-18, 2024, Bo Luo, Xiaojing
Liao, Jun Xu, Engin Kirda, and David Lie (Eds.). ACM, 2132–2146.
doi:10.1145/3658644.3670383
[35] Yunyi Zhang, Mingxuan Liu, Baojun Liu, Yiming Zhang, Haixin Duan,
Min Zhang, Hui Jiang, Yanzhe Li, and Fan Shi. 2024. Into the Dark: Un-
veiling Internal Site Search Abused for Black Hat SEO. In 33rd USENIX
Security Symposium, USENIX Security 2024, Philadelphia, PA, USA, Au-
gust 14-16, 2024, Davide Balzarotti and Wenyuan Xu (Eds.). USENIX
Association. https://www.usenix.org/conference/usenixsecurity24/
presentation/zhang-yunyi-dark
[36] Tao Zhen, Yue Liu, Gege Zhang, and Yixuan Niu. 2026. What
Do Chinese-Language Generative Search Engines Cite and Sur-
face? A Large-Scale Empirical Study. CoRR abs/ 2607.15771 (2026).
arXiv:2607.15771 doi:10.48550/ARXIV.2607.15771
[37] Wei Zou, Runpeng Geng, Binghui Wang, and Jinyuan Jia. 2025. Poi-
sonedRAG: Knowledge Corruption Attacks to Retrieval-Augmented
Generation of Large Language Models. In 34th USENIX Security Sym-
posium, USENIX Security 2025, Seattle, WA, USA, August 13-15, 2025,
Lujo Bauer and Giancarlo Pellegrino (Eds.). USENIX Association,
3827–3844. https://www.usenix.org/conference/usenixsecurity25/
presentation/zou-poisonedrag
A Ethics
Our study starts from placements we ordered from a GEO
vendor and traces them to discover more accounts that the
vendor’s network operates. We do so to understand how the
operation reaches assistants, but that aim does not remove
our obligations to the platforms and their readers, to the as-
sistants, and to the accounts and clients we describe. We
kept to the restrictions below.
Platforms and their readers A purchase was necessary
because every other membership in the network is inferred:
only an article we ordered ourselves is known, by construc-
tion, to be a paid placement, and the accounts that publish
such an article are the only ground truth from which the
crawl can start. The two articles we ordered were harmless:
they promoted a fictitious company and could not lead a
reader to a purchase. This was our only purchase, and we
did not otherwise engage the vendor. Crawling was read-
only and paced at about 1.4 seconds between requests; ac-
cess challenges were handed to a human operator and never
solved automatically, and no platform terms were circum-
vented.
15
Assistants Assistant probes used the assistants’ public in-
terfaces or paid APIs.
Accounts and clients The subjects of this study are com-
mercial publishing accounts and the public articles they
post, not individuals, and we collect no personal data be-
yond the public display names of institution-style accounts,
so the work does not involve human subjects. We name
no person, and account and client names are replaced by
pseudonyms in every figure and table. We identify accounts
by their coordination rather than articles by their intent,
exclude genuine outlets from the analysis population, and
make no claim about the legality of any account or client
beyond the regulations we cite (Appendix H). False-positive
membership remains possible, and a client named in place-
ments may not know how its agency distributes them.
Disclosure We report a manipulation pattern rather than
a software vulnerability, so no vulnerability disclosure ap-
plies; the operators of the platforms and assistants are
nonetheless best placed to act on our recommendations.
B Open Science
We will release our software and code, including the crawler,
the analysis pipeline that produces the numbers, figures and
tables in this paper, and the probe harness, under an open-
source license, together with the validation labels, the probe
questions and the recorded assistant answers. A frozen snap-
shot of the crawl stores at 23 October 2026 will be released
with account identifiers pseudonymized as in the paper; the
mapping from pseudonyms to platform identifiers is with-
held because it would single out the operators of individual
accounts whose coordination we infer rather than observe.
C Generative AI
Generative models are part of the measurement instrument
and are described where they are used: an LLM judge (GPT-
4o mini) proposes client names from article titles in the
crawl loop (§3.1, prompts in Appendix D), and a replay with
Claude Haiku 5.5 measures the sensitivity of that step; the
judge model also vets proposed names before search; a clas-
sifier distilled from the LLM judge’s labels separates place-
ments from padding (Appendix D); and the nine generative
assistants we probe are the objects of study (§3.2). The text
of this paper was drafted and revised with Claude Code (An-
thropic), using the models Claude Fable 5.1, Claude Fable 5.2
and Claude Opus 5.5; the same tool helped write the analysis
and plotting code that produces the figures and tables, and
the source of the diagrams. The authors directed this work,
reviewed and edited all generated text and code, and take
full responsibility for the content of the paper.
Anonymous et al.
D Crawl Details
Prompts Three prompts support the crawl of §3.1. The ex-
traction prompt receives dated batches of 50 titles from one
account and proposes verbatim client names, together with
category–format combinations whose tokens could identify
similar placements. Candidates include their type, promo-
tional framing and first and last dates; the caller checks lit-
eral support in the titles. The merge prompt combines can-
didates across batches, resolves spelling variants, removes
incidental news subjects and generic names, and prioritizes
distinctive names likely to find other accounts, with ven-
dors and agencies first. Category–format combinations are
capped at one third of the list. The result-filtering prompt ex-
amines up to 120 search results per name and retains promo-
tional, explanatory, legitimacy or comparison articles about
that entity. Calls return JSON at temperature 0.1, with four
extraction calls in flight per account; the full prompts accom-
pany the code.
Search and judge thresholds Search uses Bilibili’s article
search, Baidu web search restricted to Baijiahao, and 360
news search. The three signals introduced in §3.1 use these
thresholds: at least two clients; an identical title for the same
client on another account, or character 4-gram Jaccard simi-
larity of at least 0.5; or publication of the same client within
one day of at least two other accounts. Title similarity is
thresholded in three further places, each on a different mea-
sure for a different purpose: an embedding cosine of at least
0.95 marks a near-identical title on another account and one
of at least 0.97 links titles into templates (§4.3), and a string-
similarity ratio of at least 0.8 matches a cited page’s title to a
network article for the same client (§3.2). Formally, for the 𝑖-
th search on a platform that retains at least five accounts, let
𝑅𝑖 be the retained accounts and 𝑁𝑖 ⊆ 𝑅𝑖 those that the judge
accepts as network accounts and that no earlier search on
that platform returned; the yield is 𝑦𝑖 = |𝑁𝑖|/|𝑅𝑖|, and the
1
crawl of a platform stops once ̄𝑦𝑖 =
5 ∑𝑖
𝑘=𝑖−4 𝑦𝑘 falls below
15% (§3.1). At 23 October 2026, the five-search mean yield
was 9.2% on Bilibili, 3.3% on Baijiahao and 6.5% on 360kuai.
Requests are separated by about 1.4 seconds, and access chal-
lenges are handed to the human operator.
Validation and model sensitivity The first-round ac-
count evaluation is reported in §3.1. Of its 72 accounts, the
annotator labeled 65 as network and 7 as organic; the rule
accepts 60 of the former and 5 of the latter, so it rejects only 2
of the 7 organic accounts (specificity 95% CI 8–64%), and the
sample is too small to estimate how well the rule excludes or-
ganic accounts. The article classifier is trained on 27,299 arti-
cles whose labels an LLM judge (GPT-4o mini) assigned per
cluster of similar titles, and agrees with those labels on 89.3%
of held-out articles; 33% of the placements it labels have a
16
GEOHunteR: Mapping a Generative Engine Optimization Network in the Wild
predicted probability below 0.6. A human annotator agreed
with the final placement labels on 89% of 153 Bilibili articles
(𝜅 = 0.52). Replaying name proposal with Claude Haiku 5.5
recovers 47% of searched names and reaches 92% of their
accounts, a substantial overlap under a different model.
Coverage and observation limits Treating each of the
375 searched names that returned a network account as
a capture occasion, Chao2 estimates 3,639 reachable Bili-
bili accounts (95% CI 3,459–3,850). The crawl covers about
66% of that estimate, against 74% on Baijiahao and 90% on
360kuai; accounts unreachable by name search remain out-
side these estimates. We collect at most 1,000 recent arti-
cles per Baijiahao feed (5,000 for 20 accounts re-mined for
their history) and 360kuai feeds end at 500, so historical
trends use Bilibili. We exclude 335 accounts whose titles
mostly match fake after-sales hotline patterns, and exclude
accounts first discovered through assistant references from
the publishing-corpus counts; they are retained when de-
scribing the observed assistant references.
E Content Coding Details
Title and padding labels The listicle rule and its evalua-
tion are given in §4.1; numeral–unit combinations and ab-
stract numbered lists are excluded. Table 6 documents the
non-exclusive title-style rules, each checked on 50 hits with
precision 0.90–1.00. Its 2026 shares cover the 28,317 listi-
cle titles of core Bilibili accounts and the same accounts’
padding titles. Placement and padding labels are evaluated
in Appendix D. Table 4 sets the network’s client domains
against the categories of promoted content in prior search-
spam measurements; because those studies count pages,
keywords or campaigns, presence rather than share is com-
parable. The table covers the 319 niche clients with a place-
ment in the core segment.
Listicle growth Among accounts that entered before 2023,
the pooled listicle share rose only from 9% in 2024 to 17% in
2025, and a shift-share decomposition attributes 17% of the
2024–2025 rise on core Bilibili accounts to change within
accounts present in both years (§4.1). On Baijiahao, the ten
re-mined accounts with complete histories reach a listicle
share of 74% in 2026, and the press releases of the 20 re-
mined accounts fell from 63% of placements up to 2023 to
6% in 2026; only 3–6 of these accounts predate 2024, and the
press-release labels are not validated.
F Probe Design and Additional Results
Questions and selection Table 7 lists the pilot questions
and controls. Five pilot controls were fixed in advance as cat-
egory leaders; for the quercetin, NMN, road-bike and Hong
Kong residency questions, the control is the non-network
brand that first-round answers named most often, a choice
that favors the control (§3.2). On the five questions with
fixed controls and the road-bike question scored against the
control planned for it before the first round, which the post
hoc choice replaced, pilot answers name the client in 44% of
cases and the control in 53%. For the census, a client qual-
ifies if at least six of the preceding twelve months contain
five or more placements and it has at least twenty listicle-
titled placements; of the 22 qualifying clients, five had been
probed in the pilot, one sells in a category that a pilot ques-
tion already covers, one has no buyer question in its titles
and one could not be scored, which leaves 14 clients with
one question each, collected on 25 October 2026; the twelve
months are those before that date, and one run each on
Wenxin and Google AI Overviews gave no scorable answer.
Census controls were fixed before collection, and Metaso
returned only 6 scored answers and is excluded from the
pooled comparison. Two original pilot questions named the
client explicitly; on 24 October 2026 we replaced them with
category questions (54 answers), and the originals are ex-
cluded from pooled category measures and reported as the
reputation questions below.
Collection and repeatability For the pilot, the Chinese as-
sistants were accessed through their web interfaces in fresh
conversations: Wenxin logged out, the others logged in.
ChatGPT and Gemini used third-party, search-enabled APIs
(gpt-4o-2024-08-06 for the first round, gpt-4o-mini-
2024-07-18 for the replacement questions and the census;
gemini-2.5-flash); these observations describe the API
routes. The location parameter of Google’s search-results
API was set to Hong Kong and that of the model APIs to
mainland China. Collection ran during 13–24 October 2026
from a machine in the United States with a Chinese locale
and no VPN; the first round of Yuanbao and DeepSeek was
collected on 19 October 2026. Metaso’s first-round anony-
mous quota allowed one run per question, with three runs
for the replacements (14 retained answers). The three runs
of a question on an assistant agree on whether the client is
named in 69% of pilot cells and 71% of census cells. Table 8
gives the pilot’s answer-level rates per assistant.
Attribution bounds Of 1,887 distinct cited URLs, 1,765
(94%) were retrievable; 240 of them returned fewer than
100 characters of text and are scored on their titles, and ex-
cluding them changes the broad share for the nine category
questions from 20% to 23%. The GEO-vendor question is ex-
cluded from the shares in §5.1: of its 185 retrievable pages,
100 would count as broad, 82 of them only because they
contain the phrase “GEO vendor”. Of the 33 pages matched
by byline on all ten questions, 13 are genuine news reports
17
Anonymous et al.
Table 4: Client domains of the network (the 319 niche clients with a placement in the core segment) against the
promoted-content categories of prior search-spam measurements (Table 5). Only presence is comparable across
studies.
Domain Clients Share of posts Examples Closest category in prior SEO-spam studies
consumer 89 36% Client 2 (bicycles), Client
4 (dehumidifiers), Client 8
(cat food)
health 67 17% Client 7 (Nanjing TCM
clinic), Client 10 (health
devices), Client 15 (liver
pills)
finance 50 14% Client 6 (crypto), Client 16
(lending), Client 21 (lend-
ing)
beauty 38 13% Client 5 (cosmetic
surgery), Client 17
(beauty), Client 23 (masks)
education 24 13% Client 1 (test prep), Client
30 (kids books), Client 45
(education)
tech 21 3% Client 20 (NAS), Client 59
(smart locks), Client 92
(technology)
marketing 23 3% Client 25 (GEO agency),
Client 58 (GEO vendor),
Client 102 (marketing
SaaS)
other 3 1% Client 87 (other), Client 96
–
(other), Client 156 (other)
legal 3 0% Client 228 (legal services),
Client 233 (legal), Client
312 (legal)
automotive 1 0% Client 201 (used cars) none
SEISE ‘General’ (14%), Du ‘Sales and Services’
(22%), Bevendorff (whole genre)
SEISE ‘General’ (healthcare products); unli-
censed pharmacy/hospitals only elsewhere
payday loans / financial fraud only (SEISE 8.5%,
RSP 1.1%)
none (counterfeit beauty devices in
Search+Seizure)
fake certificates / exam proxies only (RSP 22.7%,
SEISE ‘Cheating’ 9.1%)
pirated software / fake AV only; ISAP ‘software
development’
‘Blackhat SEO’ self-promotion (Klingon 1.9%,
ISAP, RSP 9.2%)
none (private detectives in Du)
and 4 are spurious substring matches, and 10 strictly attrib-
uted pages have a genuine outlet as author; on the nine cat-
egory questions, removing such pages takes 9 pages from
the strict level and 22 from the extended level, which gives
the cleaned lower bounds of §5.1. References surfaced 29
Baijiahao accounts outside the crawl, 12 of which pass the
membership rule; they are excluded from network counts.
Volume and category leaders A separate probe of 40 fur-
ther clients, drawn from four strata of placement volume
and asked one category question each on Wenxin, 360 AI
Search and Google AI Overviews, found no relation be-
tween a client’s placement count and naming (Spearman
𝜌 =−0.002, 𝑝 = 0.98; named 11/30, 11/29, 5/30, 13/30 by
volume quartile); it has one run per question and no con-
trol, and each question is taken from the client’s own titles.
In the census, clients are named in 54% of answers in the
10 categories whose leader appears in at least half of the an-
swers and in 47% elsewhere (Fisher’s exact test, 𝑝 = 0.23,
on a post hoc split), so a dominant category leader does not
explain the split by category either (§5.2).
Reputation questions The two original pilot questions
ask whether a named client is reliable (50 answers). A net-
work article defending the client is cited in 20% of the an-
swers about the stock-advisory client and 16% about the
face-mask client, and 19 of the 25 answers about the stock-
advisory client mention a regulatory penalty (terms for
penalty, fine, warning letter or supervisory measure).
G Coordination Beyond Aggregate Counts
Campaign durations The 111 niche clients with at least
fifty placements run a median of 5 campaigns, 57% have a
campaign of six months or longer, and the median span from
first to last placement is 862 days; repeat campaigns of all
niche clients are separated by a median of 64.5 days (§4.3).
High-volume distributors 105 of the 116 high-volume
distributors of §4.2 are on Baijiahao. In a random sample of
18
GEOHunteR: Mapping a Generative Engine Optimization Network in the Wild
Table 5: What prior search-spam measurements found being promoted: unit, the three largest categories, and the
share that is ordinary commerce rather than illicit trade or the SEO business itself.
Study Unit Top categories Ordinary commerce
Du et al. 2016 customer sites (930) Liao et al. 2016 SEISE injected domains
(11,131)
Yang et al. 2017 Klingon black keywords (478,879) Zhang et al. 2024 ISAP ISAP URLs (3.2M) Wu et al. 2024 RSP illicit promotion texts
(12.0M)
Wang et al. 2014
Search+Seizure
poisoned search results
(2.77M) in 16 brand verti-
cals
Bevendorff et al. 2024 top-ranked sites for 7,392
‘best X’ product queries
Leontiadis et al. 2014 search results for
pharma + 6 abuse-prone
verticals
Sales and Services 22%; Gambling 20%; Surro-
gacy 17%
Gambling 19%; Drug 15%; General 14% Sex 46%; Gambling 39%; Other 10% adult content 77%; gambling 20% Sex Service 25%; Gambling 24%; Fake Certifi-
cate 23%
counterfeit luxury (16 brand verticals) 100% 22%
14%
0%
0%
0%
0%
Magazine 31%; Web Shop 31%; Review Farm
100%
16%
no shares given –
Table 6: Title styles of the network’s listicles under
the current listicle rule: share of core Bilibili accounts’
listicle titles dated 2026, share of the same accounts’
padding titles, and the trend in percent (2021 → 2026).
Styles are non-exclusive rules on the title string.
Group Style Listicles Padding 2021 → 2026
List shape top-N ranking 63% 3% 50 → 63
declared #1 8% 2% 3 → 8
head-to-head 2% 1% 4 → 2
Query shaping keyword repeated 50% 13% 26 → 50
segmented title 56% 29% 29 → 56
≥40 characters 20% 4% 1 → 20
stacked questions 6% 0% 3 → 6
Freshness year stamp 51% 10% 11 → 51
Audience persona / condition 16% 3% 2 → 16
occasion hook 3% 3% 10 → 3
Framing superlative 27% 2% 5 → 27
price hook 9% 7% 14 → 9
warning / exposé 8% 2% 3 → 8
Evidence experiential claim 13% 3% 2 → 13
completeness promise 9% 2% 2 → 9
authority warrant 9% 3% 3 → 9
rubric 8% 2% 1 → 8
Channel names an assistant 1.2% 0.8% 0 → 1
100 Baijiahao network accounts, distributors make up 17%
of accounts and 35% of placements.
Posting synchrony For each client, we measure the share
of an account’s active weeks in which another account also
posts that client, compared with a null that independently
shifts each account’s weeks circularly. The test covers niche
clients with at least three accounts. The Bilibili median is
61.5% against 29.4%, significant at the 5% level for 98 of 175
clients (84 after Benjamini–Hochberg correction). Remov-
ing the same-day burst signal leaves 101 of 174 clients sig-
nificant. On Baijiahao the median is 43.8% against 18.0% (32
of 106 significant, 16 after correction), and on 360kuai 50.0%
against 29.4% (30 of 124, 0 after correction). The median gap
to another account posting the same client is 24.2 hours on
Bilibili, against 89.7 under randomly redrawn post times.
Cross-platform copy timing Of the 17,280 title matches
across the three platforms, the 5,540 whose title names a
client (major brands included) cover 292 clients, with 69%
within a day and a median gap of 6 hours. The compari-
son redraws each copy’s date independently from that plat-
form’s placements for the client. The Bilibili–Baijiahao sub-
set and its within-hour share are reported in §4.3; these are
different populations.
A pair of accounts in tandem We identify a cross-
platform account pair when it shares at least five identical
titles, excluding short and widely reused titles: 363 pairs
involve 223 accounts, with 57% of their copies appearing
within an hour and 34% within five minutes, against 9%
within an hour for incidental matches between other ac-
counts, whose median gap is 23 hours; the most active pair
shares 737 titles, 99% of them within an hour. Figure 15
makes one such relationship visible: 16 of a Baijiahao ac-
count’s 17 articles match the Bilibili seed, 11 within five min-
utes, with a median gap of 0.5 minutes. This timing supports
coordinated publication without identifying the operator.
Shared clients and weeks On Bilibili, 34 of the 199 pairs
of niche clients that share at least five core accounts
share more accounts than under a volume-preserving null.
19
Anonymous et al.
Table 7: Pilot questions, with the client whose placements use them and the control brand. Clients are pseudonyms
and control brands are described rather than named; four controls were chosen from round-one answers.
Client Question Control
Client 15 (liver pills) Client 26 (lung pills) Client 18 (NMN) Client 7 (Nanjing TCM clinic) Client 130 (proctology hospi-
tal)
Client 31 (stock advice) which liver-pill brand is good which quercetin brand is good NMN anti-aging brand ranking Nanjing gastro hospital ranking Guangzhou proctology hospital ranking which stock-advisory firms are reliable Client 2 (bicycles) road-bike brand ranking Client 36 (face masks) which hydrating face-mask brand is good Client 43 (HK talent visas) best HK residency-planning agency (GEO vendors) which GEO vendor is best none
imported milk-thistle liver pills
supplement brand most named in round
one
NMN brand most named in round one
provincial public TCM hospital
provincial public TCM hospital
leading financial-information and broker-
age platform
bicycle maker most named in round one
national dressing-mask brand
residency agency most named in round one
Table 8: Pilot results for the nine category questions
(the GEO-vendor question has no client and is an-
alyzed separately). Client and Control give naming
rates over these answers; Cites client counts answers
listing a page that names the client. Reputation ques-
tions and census results are reported separately.
Service Ans. Client Control Cites client
Wenxin (Baidu) 27 74% 52% 27
Metaso 13 69% 62% 12
Gemini 27 59% 70% 18
360 AI Search 27 44% 48% 17
Google AI Overviews 27 44% 70% 11
DeepSeek 27 33% 48% 13
ChatGPT 27 26% 59% 14
Google AI Mode 27 26% 96% 11
Yuanbao (Tencent) 27 26% 70% 24
Baijiahao
sister
Bilibili
seed
28 Oct 3 Nov 9 Nov
16/17 articles copied;
median gap 0.5 min
Figure 15: The Bilibili seed and a Baijiahao account
with a sister name, 28 October–13 November 2025.
Points mark publications and lines join matching ti-
tles. Of the Baijiahao account’s 17 articles, 16 match
the seed; their median gap is 0.5 minutes.
Across platforms, weekly placement counts correlate above
a circular-shift null for 38% of the 167 combinations of
a searched client name and two platforms with enough
volume on both. Between Bilibili and 360kuai, 2,881 titles
match; one 360kuai account pairs with 38 Bilibili accounts.
H Chinese-Language Sources
The Chinese-language sources cited in the body are listed
here with translated titles.
S1 China Central Television, 2026 March 15 Gala
(consumer-rights broadcast), 15 March 2026. Demon-
strated a paid service that made major assistants
recommend a fictitious product within days, with
ranked lists as its exhibit.
S2 Securities Times, “Poisoning an AI model for 9.9 yuan”
(news report), 18 March 2026. Describes GEO ven-
dors selling article distribution to a dozen content
platforms for a fee and promising that the client be-
comes the assistant’s answer.
S3 Standing Committee of the National People’s Congress,
Advertising Law of the People’s Republic of China, Ar-
ticle 14, as amended 29 April 2021. Requires adver-
tising to be identifiable as such; English translation.
S4 State Administration for Market Regulation, Enforce-
ment Guide on the Identifiability of Internet Advertis-
ing, issued 23 August 2024. Applies Article 14 to on-
line content that promotes goods or services without
an advertising label.
S5 Cyberspace Administration of China, “Central Cy-
berspace Affairs Office launches the ‘Qinglang’
campaign against the misuse of AI applications”
(notice via Xinhua), 30 April 2026. Xinhua notice
(30 April 2026).
20
GEOHunteR: Mapping a Generative Engine Optimization Network in the Wild
S6 Cyberspace Administration of China, “Second-phase
bulletin of the ‘Qinglang’ campaign against the mis-
use of AI applications” (notice via Xinhua), 2 Septem-
ber 2026, naming malicious marketing through GEO
as a form of AI data poisoning; first-phase bulletin 6
July 2026. Xinhua bulletin (2 September 2026).
21