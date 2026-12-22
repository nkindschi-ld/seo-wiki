---
title: "What Does an AI Visibility Score Measure? Separating the Brand from the Noise in GEO"
author: Pratyush Kumar, Nisha Kumari (Ranqo Labs)
publication: arXiv:2612.20318v1 [cs.IR] (preprint)
url: https://arxiv.org/html/2612.20318v1
date_published: 2026-12-13
date_fetched: 2026-12-22
capture: full text via curl + stdlib HTML extraction (charts/images dropped; alt text kept as [image: ...])
---

1Introduction              Skip to main content

License: CC BY 4.0

arXiv:2612.20318v1 [cs.IR] 13 Dec 2026

What Does an AI Visibility Score Measure?

Separating the Brand from the Noise in GEO

| Pratyush Kumar  | Nisha Kumari

| pratyush@ranqo.ai   | nisha@ranqo.ai

Ranqo Labs · ranqo.ai

Preprint, December 2026

Abstract

AI visibility tools report how often ChatGPT, Claude or Gemini names a brand when buyers ask about its category, usually as a score that moves from week to week. Our earlier study, GEO at Scale (Kumar, 2026), measured 102,025 such answers from five AI engines and found global brands named in 73% of unbranded answers and niche brands in 11%. Here we ask how much of a visibility score is real. We tested Ranqo’s own tracker on Claude in an experiment whose analysis was fixed before any answer came in: 2,016 answers to 96 buyer questions in 12 categories, each checked for its category’s 30 brands (60,480 brand checks in all), under seven tracker setups over three days. About half of the variation in whether an answer names a brand comes from the brand itself (51.4%). Another 29.6% comes from how the brand fits the particular questions on the list, and the day of the run adds only 3.0%. With 20 questions, a brand named in 20 to 40% of answers has to move about 18.1 points before the change is real, and about 30.6 points if the question list changed, so two tools with different lists can disagree by that much about a brand that has not changed. Adding questions buys more precision than repeating them. We found no evidence that web search helps little-known brands more than famous ones (p=0.137p=0.137). The tracker’s own settings matter: moving from Claude Sonnet 5 to Sonnet 5.5 reordered brands more than a rerun did (Kendall’s τb\tau_{b} 0.78 against 0.90, p=0.007p=0.007), and an instruction asking for community and review sources made Claude search for Reddit in 91.0% of answers, though its search never returned a Reddit page. The paper gives the method behind each number, so any tracker can apply it.

Key findings

- •

The test made 60,480 brand checks: 2,016 AI answers, each read for its category’s 30 brands, in seven setups.

- •

About half of the variation in whether an AI answer names a brand comes from the brand itself (51.4%). How the brand fits the particular questions asked accounts for 29.6%, and the day of the run for 3.0%.

- •

With 20 questions, a brand named in 20 to 40% of answers has to move about 18.1 points before a change in its score is real; smaller moves cannot be told apart from noise.

- •

A new question list raises that bar to about 30.6 points, so two tools with different question lists can disagree that much about the same brand.

- •

Adding new questions makes a score more precise than asking the same questions again.

- •

We found no evidence that web search helps little-known brands more than famous ones.

- •

Moving from Claude Sonnet 5 to Sonnet 5.5 reordered brands more than running the same model again did.

- •

Asked for community and review sources, Claude searched for Reddit in 91.0% of answers, but its own web search never returned a Reddit page.

- •

On whether a brand is named, Ranqo’s production parser matched the study’s labels almost exactly (F1 0.998, where 1 is perfect); plain name matching found only 44% of the mentions of brands whose names are everyday words.

Explore these findings interactively at ranqo.ai/research/ai-visibility-score.

Keywords: generative engine optimization (GEO); answer engine optimization (AEO); AI search visibility; AI visibility score; LLM brand tracking; share of voice; Claude; measurement reliability; generalizability theory; minimum detectable change.

## 1 Introduction

A brand that wants to know how often AI assistants name it can buy the answer from a tracker. The tracker keeps a fixed list of buyer questions for the brand’s category, asks one or more AI engines each question on a schedule, often weekly, and reports the share of the answers that name the brand. That share is the brand’s visibility score, the number that generative engine optimization (GEO) sets out to raise. Trackers often add share of voice against a set of competitors and the brand’s position in the answers.

Our earlier study, GEO at Scale (Kumar, 2026), measured brand visibility in 102,025 answers from five AI engines in Ranqo’s tracking data from March to May 2026. It found a steep ladder by brand stature: global brands were named in 73% of unbranded answers, mid-market brands in 44% and niche brands in 11%. It also found that only 2.9% of 149,912 citations pointed to a brand’s own website, and that sentiment flipped 6.7 times more often than whether a brand was named. Those results rest on visibility scores of the kind described above, and this paper asks how much of such a score belongs to the brand.

Figure 1: With 20 questions, a brand named in 20 to 40% of answers has to move about 18.1 points before a change is real, about 30.6 if the question list changed, and two brands at that level, read on the same answers, must differ by about 23.5 before one can be said to lead. Bars give the minimum detectable change (MDC95, points), the smallest change that can be told from noise at the 95% level, for 20 questions asked once per run with the instruction and search on (Section 3.2). Table 5 adds the setup without the instruction; Table 11, intervals and the 60 to 100% band. So a brand that moves from 25% to 35% of answers on the same list has not changed beyond noise.

Suppose a marketing team sees its brand’s score fall by a few points. It might start new pages or outreach, and a later rise might be reported as the result of that work. To read either change, the team needs to know how much of the score belongs to the brand and how much to the particular questions on the list, and how large a change has to be before it is more than the noise of asking again (Figure 1). It also matters what the tracker itself puts into the number, since the tracker chooses the instruction sent with each question, whether the engine may search the web, and which model version answers.

Earlier work shows that a single answer is a noisy draw (Kirsten et al., 2026; Grossman et al., 2026; Mizrahi et al., 2024; Chen et al., 2024), and recent frameworks call for factorial designs with repeated measurement (Martinez, 2026) and for splitting an evaluation pipeline’s error into its components (Messing, 2026). To our knowledge no study has split a brand’s visibility score into its components in one crossed design that also varies the tracker’s instruction, search and model, or reported how large a change in the score must be before it can be detected, for brands at different levels. We do this for Claude.

We make four contributions.

- 1.

A measurement model for a visibility score (Section 3). It splits a brand’s score into brand, question, day and answer components with generalizability theory, gives the detectable change for a fixed and for a changed question list, and proves three propositions (Appendix A): more questions beat more repeats (P1), a stable score is not an accurate one (P2), and reading stature off the same answers manufactures a stature effect (P3).

- 2.

A controlled test of Ranqo’s own tracker on Claude, fixed in a hashed analysis plan before any answer was collected (Section 4): 2,016 answers to 96 buyer questions under seven setups that vary the tracker’s instruction, web search and model, with every answer read for its category’s 30 brands (60,480 brand checks).

- 3.

Estimates of what makes up a visibility score and of the smallest change it can detect, for brands at different levels (Sections 5 and 9). The brand is about half of the variance, its fit to the particular questions 29.6 to 32.8% and the day of the run 1.4 to 3.0%; at 20 questions, a brand named in 20 to 40% of answers must move 18.1 points on the same list and 30.6 on a new one.

- 4.

Planned tests of what the tracker’s own settings put into the score, each reported whichever way it came out (Sections 6 and 7). Moving from Sonnet 5 to Sonnet 5.5 reordered brands more than a rerun did (H6), and we found no evidence that search helps little-known brands (H3), though the same data show that pattern when stature is read off the answers, as P3 predicts.

An AI visibility score measures mostly the brand, as seen through the tracker’s question list and settings. Section 8 checks how accurately the answers are read, and Section 10 turns the results into rules for reading a score and a reporting minimum for trackers.

The authors work with Ranqo, an end-to-end AI search visibility platform, and the test runs on Ranqo’s own tracker. Working inside it let us switch the instruction, search and model one at a time while its own code built every request, a control an outside study of a tracker cannot have. The measurement model and the analysis plan were fixed on 30 November 2026, before collection, and kept with their SHA-256 hashes. Each analysis script was hashed before it first read the main data, and the paper reports the planned tests whichever way they came out.

## 2 Related work

#### Optimizing for generative engines.

Aggarwal et al. (2024) introduced generative engine optimization (GEO), measuring how page edits change a source’s visibility in generated answers on a fixed benchmark. Puerto et al. (2025) built a benchmark for such conversational SEO methods and found most of them largely ineffective, while moving a source up the model’s context mattered more. Our earlier study (Kumar, 2026), described in Section 1, reported large differences by brand stature. All three treat a visibility number as given, and here we ask how much of that number is the brand.

#### Variability of generative search.

Answers from AI search systems change from one run to the next and from one day to the next. Kirsten et al. (2026) find that generative search engines differ in how stable their answers and sources are, and Grossman et al. (2026) find low overlap between the sources of Google Search, Gemini and AI Overviews, with AI Overview sources moving markedly under small edits to the query. In LLM evaluation more broadly, results from a single prompt wording are brittle (Mizrahi et al., 2024), and a model’s behavior can change between releases (Chen et al., 2024). These studies establish that one answer is a noisy draw, but they do not decompose a brand’s score or vary the tracker’s own settings.

#### Measurement frameworks.

Martinez (2026) surveys GEO studies and, treating generative search as a stochastic multistage pipeline, recommends factorial designs with repeated measurement. Messing (2026) decomposes the error of LLM evaluation pipelines into interacting components and projects it with design studies, the approach this paper takes for a visibility score. None of the work above applies such a decomposition to a brand’s visibility score with the tracker’s own settings varied in one crossed design.

#### Auditing brands in generative search.

Monaco et al. (2026) audited brand popularity bias in generative search and found that market-dominant brands are cited more often than the average brand, and that a brand’s mentions rise with its search volume whether search is turned on or off. We repeat their comparison on our rosters in Appendix B, as a descriptive check beside our own test of stature (Section 7).

#### Reliability of retrieval measurements.

Generalizability theory (Cronbach et al., 1972; Brennan, 2001) splits a score’s variance into the facets of the measurement design. Information retrieval has used it to ask how many topics a test collection needs (Bodoff and Li, 2007; Urbano et al., 2013). A visibility tracker faces the same question with questions in place of topics, plus two facets a test collection does not have: the day an answer is drawn and the answer itself, since the same question asked twice gets two different answers. A decision study then answers the tracker’s two design questions: how many questions to ask, and whether to repeat each one (Section 3.2).

#### Rank similarity and change scores.

We compare brand orders with Kendall’s τb\tau_{b} (Kendall, 1945), a rank correlation that runs from −1-1 to 1, where 1 is the same order, and with rank-biased overlap (Webber et al., 2010, RBO;), which gives most weight to agreement near the top of the two orders. Its persistence parameter sets how fast that weight falls with depth, and its ties are handled as Corsi and Urbano (2024) recommend. Our third proposition is a form of the old result that a change regressed on its own starting value has a negative slope even when nothing changes (Oldham, 1962; Blomqvist, 1977).

## 3 Measurement model

### 3.1 Scores

Within one category and one tracker setup, let bb index the category’s roster brands, qq its questions, oo the days (occasions) and rr the asks of a question on a day. Yb​q​o​r=1Y_{bqor}=1 when the answer names brand bb and 0 otherwise. An answer that only asks the user a clarifying question counts as naming no brand. A brand’s visibility score under a setup is the question-balanced share of answers naming it,

|   | Vb=1nq​∑q1na,q​∑o,rYb​q​o​r,V_{b}=\frac{1}{n_{q}}\sum_{q}\frac{1}{n_{a,q}}\sum_{o,r}Y_{bqor},  |

reported in points (×100\times 100). An answer’s roster named rate is the share of the category’s 30 roster brands it names. Its reciprocal rank for brand bb is Yb​a/πb​aY_{ba}/\pi_{ba}, where πb​a\pi_{ba} is one plus the number of named roster brands first mentioned earlier, and its mean reciprocal rank is the mean over the 30 brands. Share of voice is SoVb​(K)=Mb/∑k∈KMk\mathrm{SoV}_{b}(K)=M_{b}/\sum_{k\in K}M_{k}, where MbM_{b} is the number of answers that name brand bb, for a stated set KK of counted brands, here the roster; its level depends on KK, so levels are compared only within one KK.

A class check described in Section 4.2 gives each answer its status (an answer, a clarifying question only, a clarifying question that also names options, or a reply that names no product) and two answer-level outcomes: no winner named (the answer discusses options but recommends none), and the source caveat, where the answer says it could not find or could not access Reddit, forum or review-site sources, or that they had little on the topic. Search outcomes come from the answer’s own record: whether it searched, its queries, and the pages its searches returned (retrieved) and the pages attached to its text as citations (cited), matched by host. A web address written into the text without a citation does not count as cited.

### 3.2 Variance components

A generalizability study (G-study) estimates how much each part of the design adds to the variance of a score, and a decision study (D-study) projects those parts to other numbers of questions and answers. For one category and setup, the G-study model is

|   | Yb​q​o​r=μ+βb+θq+ωo+(β​θ)b​q+(β​ω)b​o+(θω)q​o+(βθω)b​q​o+αr:q​o+εb​r:q​o,Y_{bqor}=\mu+\beta_{b}+\theta_{q}+\omega_{o}+(\beta\theta)_{bq}+(\beta\omega)_{bo}\\ {}+(\theta\omega)_{qo}+(\beta\theta\omega)_{bqo}+\alpha_{r:qo}+\varepsilon_{br:qo},  |

with brands crossed with questions and days and asks nested in question-days. Each term has a variance component σ2\sigma^{2}, estimated by expected mean squares on the 0/1 data (Brennan, 2001), pooled over categories, with negative estimates left untruncated. Each component’s interval comes from the delete-one-category jackknife, which estimates the components again with each category left out in turn. For a design with nqn_{q} questions asked on one day with nan_{a} answers each, the error variances for ranking brands (relative error) and for a brand’s level (absolute error) are

|   | σδ2\displaystyle\sigma^{2}_{\delta}  | =σb​o2+σb​q2+σb​q​o2nq+σε2nq​na,\displaystyle=\sigma^{2}_{bo}+\frac{\sigma^{2}_{bq}+\sigma^{2}_{bqo}}{n_{q}}+\frac{\sigma^{2}_{\varepsilon}}{n_{q}n_{a}},  |

|   | σΔ2\displaystyle\sigma^{2}_{\Delta}  | =σδ2+σo2+σq2+σq​o2nq+σα2nq​na,\displaystyle=\sigma^{2}_{\delta}+\sigma^{2}_{o}+\frac{\sigma^{2}_{q}+\sigma^{2}_{qo}}{n_{q}}+\frac{\sigma^{2}_{\alpha}}{n_{q}n_{a}},  |

with the generalizability coefficient E​ρ2=σb2/(σb2+σδ2)E\rho^{2}=\sigma^{2}_{b}/(\sigma^{2}_{b}+\sigma^{2}_{\delta}), the reliability of the brands’ order, and the dependability coefficient Φ=σb2/(σb2+σΔ2)\Phi=\sigma^{2}_{b}/(\sigma^{2}_{b}+\sigma^{2}_{\Delta}), the reliability of a brand’s level. Both run from 0 to 1.

For one brand tracked over time, its own components of question σ2q:b\sigma^{2}_{q:b}, day σ2o:b\sigma^{2}_{o:b}, question-by-day σ2q​o:b\sigma^{2}_{qo:b} and residual σ2e:b\sigma^{2}_{e:b} give the variance of a change between two runs,

|   | Varsame=2(σo:b2+σ2q​o:bnq+σ2e:bnq​na)\mathrm{Var}_{\text{same}}=2\biggl(\sigma^{2}_{o:b}+\frac{\sigma^{2}_{qo:b}}{n_{q}}+\frac{\sigma^{2}_{e:b}}{n_{q}n_{a}}\biggr)  |

on the same question list, and

|   | Varnew=Varsame+2σ2q:b/nq\mathrm{Var}_{\text{new}}=\mathrm{Var}_{\text{same}}+2\sigma^{2}_{q:b}/n_{q}  |

when each run draws a new list. The minimum detectable change (MDC95), the smallest change that can be told from noise at the 95% level, and the minimum detectable effect (MDE80), the smallest change detected with 80% power, are

|   | MDC95=1.96​Var,MDE80=(1.96+0.84)​Var.\mathrm{MDC}_{95}=1.96\sqrt{\mathrm{Var}},\qquad\mathrm{MDE}_{80}=(1.96+0.84)\sqrt{\mathrm{Var}}.  |

For two brands bb and b′b^{\prime} of one category read on the same answers, the same four components of the difference between their answers give the variance of their gap in one run, Vargap=σo:b​b′2+(σq:b​b′2+σq​o:b​b′2)/nq+σe:b​b′2/(nqna)\mathrm{Var}_{\text{gap}}=\sigma^{2}_{o:bb^{\prime}}+(\sigma^{2}_{q:bb^{\prime}}+\sigma^{2}_{qo:bb^{\prime}})/n_{q}+\allowbreak\sigma^{2}_{e:bb^{\prime}}/(n_{q}n_{a}), and its MDC95 is the gap two brands must exceed before one can be said to lead.

### 3.3 Three propositions

###### Proposition P1 (Questions beat repeats).

Draw nqn_{q} questions at random from a category’s question population and ask each rr times, with pb​qp_{bq} the chance that an answer to qq names bb. Then

|   | Var⁡(Vb)=Varq​(pb​q)nq+Eq​[pb​q​(1−pb​q)]nq​r.\mathrm{Var}(V_{b})=\frac{\mathrm{Var}_{q}(p_{bq})}{n_{q}}+\frac{E_{q}[p_{bq}(1-p_{bq})]}{n_{q}r}.  |

At a fixed number of answers N=nq​rN=n_{q}r the variance is smallest at r=1r=1. With a cost cqc_{q} per new question and cac_{a} per answer, the best number of asks is

|   | r∗=Eq​[p​(1−p)]Varq​(p)⋅cqca.r^{*}=\sqrt{\frac{E_{q}[p(1-p)]}{\mathrm{Var}_{q}(p)}\cdot\frac{c_{q}}{c_{a}}}.  |

The proof is the law of total variance, exact for binary outcomes, and the allocation is the two-stage sampling result of Cochran (1977). For ranking brands, Varq​(p)\mathrm{Var}_{q}(p) is σb​q2\sigma^{2}_{bq} and E⁡[p⁡(1−p)]E[p(1-p)] is σε2\sigma^{2}_{\varepsilon}, so r∗r^{*} can be read off a G-study. Repeating a question shrinks only the answer-to-answer term; the brand-by-question term falls only with more questions.

###### Proposition P2 (Stability is not accuracy).

With one fixed list of nqn_{q} questions, a run’s error against the brand’s true score has variance

|   | σ2q:b/nq+σ2o:b+σ2q​o:b/nq\sigma^{2}_{q:b}/n_{q}+\sigma^{2}_{o:b}+\sigma^{2}_{qo:b}/n_{q}  |

plus the residual term. Repeated runs of that list reveal only σ2o:b+σ2q​o:b/nq\sigma^{2}_{o:b}+\sigma^{2}_{qo:b}/n_{q} and the residual, because the list term cancels in every difference.

A tracker’s week-to-week noise band therefore understates how far a score can sit from the brand’s true visibility, and two trackers with different lists can disagree by more than either one’s noise band. For this reason we report two detectable changes, one for change over time on the same list and one for comparing trackers or switching lists.

###### Proposition P3 (Splitting brands by the same answers manufactures a stature effect).

Let a brand’s score in the two arms, with search removed and with search offered, be

|   | Y0=T+e0,Y1=T+Δ+e1,Y_{0}=T+e_{0},\qquad Y_{1}=T+\Delta+e_{1},  |

where TT is the part of the brand’s score that both arms share, the search effect Δ\Delta is the same for every brand, and the errors have conditional mean zero given TT and each other. Then the slope of D=Y1−Y0D=Y_{1}-Y_{0} on Y0Y_{0} is −Var(e0)/Var(Y0)=−(1−ρ0)-\mathrm{Var}(e_{0})/\mathrm{Var}(Y_{0})=-(1-\rho_{0}), where ρ0=Var⁡(T)/Var⁡(Y0)\rho_{0}=\mathrm{Var}(T)/\mathrm{Var}(Y_{0}). On a stature measure Z=T′+uZ=T^{\prime}+u, the brand’s true stature T′T^{\prime} (which may be correlated with TT) plus a measurement error uu, both independent of e0e_{0} and e1e_{1}, the slope is 0.

Here e0e_{0} holds the sampling noise of the search-off answers and the search-off arm’s own brand-by-question deviations, the part of a brand’s fit to the questions that the other arm does not share. Both meet the condition, so no normality is needed, and the second is the larger here: search on and off agreed less on brand order than two repeats did (Section 6, descriptive). It follows that any study that takes stature from the same answers it uses to measure the search effect is biased, by −(1−ρ0)-(1-\rho_{0}), toward finding that search “helps the little-known”, so a negative slope read that way is not evidence on its own. We measure stature from outside the answers.

### 3.4 Inference

A setup contrast compares two setups question by question: dqd_{q} is the difference in the question’s mean (over days, asks and roster brands) between the two setups, and the test is the studentized sign-flip test over the 96 values of dqd_{q} (Janssen, 1997; Chung and Romano, 2013), which compares the observed result with 100,000 random flips of their signs (exact when 20 or fewer questions differ). Intervals are the paired tt interval on 95 degrees of freedom, with a question bootstrap stratified by category beside it. Every significance test is two-sided at α=0.05\alpha=0.05. Tests are grouped in four families, and within each the Holm correction (Holm, 1979) adjusts the pp-values for the number of tests in the family; a predicted direction is supported when its Holm-adjusted pp is below 0.05 and the estimate has the predicted sign. The tests of H3, H5 and H6 (Section 4) are single tests outside the four families. Placebo contrasts, between two runs of the same setup, are comparisons in which nothing changed, so any difference is noise; they check that the test keeps its false-positive rate and are not adjusted. Equivalence is judged by two one-sided tests (Schuirmann, 1987, TOST;): a difference counts as equivalent to zero when its 90% interval lies inside a margin fixed in the plan. Rank agreement between two setups is Kendall’s τb\tau_{b} between the brands’ scores within a category, with RBO as a secondary measure, each set against the agreement between two repeats of one setup. RBO handles ties by averaging over 500 random tie-breaks per category and pair of setups (seed 20261203), a Monte Carlo stand-in for the tie-aware RBOa of Corsi and Urbano (2024).

## 4 Data and design

### 4.1 The controlled test

Table 1: Question-balanced means by setup over 288 answers each. A setup’s name gives the instruction (none or full) and web search (on or off); _repeat is a second run and _s5 runs Sonnet 5. Rates in %, counts per answer. Pages count each URL once per answer. Review site cited: the answer cites a page on a review site from a list fixed in the analysis plan, matched by host.

| Measure  | none_on  | none_on_repeat  | none_off  | full_on  | full_on_repeat  | full_off  | full_on_s5

| Roster named rate (%)  | 13.4  | 13.3  | 12.7  | 14.4  | 14.5  | 14.2  | 12.5

| Searched (%)  | 94.8  | 94.1  | 0.0  | 99.0  | 99.0  | 0.0  | 99.0

| Queries per answer  | 1.00  | 0.99  | 0.00  | 1.96  | 1.95  | 0.00  | 2.18

| Reddit in a query (%)  | 0.0  | 0.0  | 0.0  | 91.0  | 91.0  | 0.0  | 93.1

| Pages retrieved  | 9.6  | 9.5  | 0.0  | 18.1  | 18.1  | 0.0  | 19.8

| Pages cited  | 5.9  | 5.7  | 0.0  | 9.8  | 9.8  | 0.0  | 8.6

| Reddit page cited (%)  | 0.0  | 0.0  | 0.0  | 0.0  | 0.0  | 0.0  | 0.0

| Review site cited (%)  | 2.8  | 2.4  | 0.0  | 11.5  | 10.4  | 0.0  | 18.1

| Source caveat (%)  | 0.0  | 0.0  | 0.0  | 52.8  | 51.7  | 27.1  | 0.0

| No winner named (%)  | 72.6  | 68.1  | 77.8  | 64.2  | 66.7  | 70.8  | 68.1

| Mean reciprocal rank (pts)  | 6.49  | 6.41  | 6.29  | 6.71  | 6.70  | 6.65  | 6.36

#### Categories, rosters and questions.

The test covers 12 buyer categories: CRM, project management, email marketing and accounting software, VPN services, language learning and budgeting apps, running shoes, headphones, skincare, hotel chains and online brokers. Each category has a roster of 30 brands, built from category lists, directories and the vendor sites that rank for the category, and frozen before any question was asked. Ten brands fall in each third of an outside stature measure: the mean of three zz-scores (standardized values) computed within the category, for log Wikipedia pageviews, log branded Google search volume and the negative log Tranco rank (a research ranking of popular websites), so that a higher score means a better-known brand. Each category has eight unbranded English questions that ask for a choice: four from Google’s People Also Ask results and four from Ranqo’s question generator, given a profile of the category alone. That gives 96 questions and 360 roster brands.

#### Setups.

Seven setups vary three things (Table 1). The tracking instruction is either absent or the tracker’s own, which among other guidance points the engine to community and review sites by name. Web search is either offered, through Anthropic’s web search tool, or removed. The model is claude-sonnet-5-5, except in full_on_s5, which runs the previous release, claude-sonnet-5. A setup’s name gives the instruction (none or full) and web search (on or off); _repeat marks a second run of the same setup and _s5 the Sonnet 5 run. The two repeats, none_on_repeat and full_on_repeat, serve as placebos. Every request was built by the tracker’s own code, with only the instruction, the tool and the model switched. The placebo contrasts are C0 (none_on against none_on_repeat) and C0f (full_on against full_on_repeat). C1 and C2 measure search, without and with the instruction (none_on against none_off, full_on against full_off); C3 and C4 measure the instruction, with and without search (full_on against none_on, full_off against none_off); C5, C2 minus C1, is their interaction; and C6, full_on against full_on_s5, is the model release. Hypothesis numbers follow the analysis plan’s numbered research questions. What a score is made of (research question 1), how well the answers are read (research question 4) and how much change can be detected are estimated rather than tested, each against an expectation the plan stated in advance, so there is no H1 or H4. The four hypotheses are:

- •

H2: the instruction raises the share of answers whose queries mention Reddit, the share that cite a Reddit page and the share that give a source caveat;

- •

H3: offering search helps little-known brands more than well-known ones;

- •

H5: brand scores agree less across the two question sources than within one;

- •

H6: Sonnet 5 and Sonnet 5.5 agree less on brand rank than two repeats of one setup.

#### Collection.

Each setup asked each question once a day on 30 November, 1 December and 2 December 2026, in a seeded random order that interleaved the setups within each day, so that a change during a day affected every setup equally in expectation. That gives 288 answers per setup and 2,016 in all. No answer failed. The protocol, the measurement model, the label guide, the materials and the study’s code were drafted with an AI assistant (Claude) under the first author’s direction and review.

### 4.2 How the answers were read

Each answer was read three ways, by readers that saw the question, the answer and the roster but never the setup. The production parser is Ranqo’s own reader, built on Claude models, with the 30 roster brands configured as competitors. The alias matcher is a plain text matcher on the answer, with web addresses removed, matching brand names and aliases as whole words. The class check (claude-sonnet-5, with thinking) labels each answer’s status, whether it names no winner, and the source caveat, quoting the words that decide each field. The plan fixed in advance which reader gives the record for naming: the production parser, unless its F1 on a 100-answer selection set fell below 0.85 while the alias matcher’s reached it. F1 balances precision, the share of the brands a reader reports that the answer really names, against recall, the share of the named brands it finds. The production parser scored 0.995 (the alias matcher 0.956), so it is the reading of record.

### 4.3 Labels

A seeded draw of 350 answers (10,500 brand-level labels), 100 for the selection set and 250 for the gold set, was labeled by four AI coders working alone from a written label guide: two on claude-opus-5-5 and two on claude-fable-5-2, each in a fresh agent per batch of at most four answers from one category, seeing only the guide, the blinded answers and the category’s roster (some agents’ searches also read other blinded answers, which carry no setup, model or labels). Each coder recorded, for every roster brand, whether it is named, its order of first mention, its place in a ranked list and its sentiment, and for the answer its status, no winner named, the source caveat and the general caveat (the answer says it could not reach current information at all). A cell, one such field for one brand or for the answer, stands as coded when all four coders agree. In all, 153 cells went to settlement: those without four matching values, plus first-mention cells that depended on a ruled cell. Of these, 88 were settled on the agreement of three coders, and the first author, without seeing any coder’s value, setup or model, ruled on the other 65, including 5 first-mention cells that all four coders agreed on but the consistency checks on the settled labels flagged. Agreement among the four coders is high: Krippendorff’s α\alpha (Krippendorff, 2019), which is 1 for perfect agreement and 0 for agreement by chance, is 1.000 for whether a brand is named, 0.992 for status, 0.985 for the source caveat, 0.913 for sentiment and 0.913 for no winner named. The labels are AI labels with the first author’s 65 rulings, and are reported as such; because the coders and two of the readers are Claude models, the alias matcher serves as the reader that is not a model.

## 5 What a score is made of

Table 2: Variance components of the named outcome, as shares of the total (%), by setup family. “none” pools none_on with none_on_repeat and “full” pools full_on with full_on_repeat, two asks per question and day; the other three have one, so their residual includes the brand-by-question-by-day term. Day is the summed share of the day components with its jackknife upper bound; in the one-ask studies it covers only the day and brand-by-day components. The last column is a brand’s standard error in points at 20 questions, each asked once.

| G-study  | Brand  | Question  | Brand ×\times question  | Residual  | Day (upper)  | SE at 20 q.

| none  | 50.1  | 2.6  | 32.8  | 13.0  | 1.4 (3.7)  | 5.4

| full  | 51.4  | 2.6  | 29.6  | 13.3  | 3.0 (5.2)  | 5.7

| none_off  | 50.7  | 2.0  | 31.9  | 15.4  | −0.1 (0.1)  | 5.1

| full_off  | 53.0  | 2.7  | 30.2  | 14.0  | 0.0 (0.4)  | 5.4

| full_on_s5  | 50.1  | 1.4  | 26.2  | 22.0  | 0.2 (0.7)  | 5.4

The brand is half of the variance in every setup family (Table 2 and Figure 2): 50.1% without the instruction and 51.4% with it. The next largest component is how the brand fits each question, σb​q2\sigma^{2}_{bq}, at 32.8% and 29.6%. The answer-to-answer residual is 13.0% and 13.3%, and the question on its own (some questions draw more roster brands than others) is 2.6%. The day components are small, 1.4% and 3.0% of the variance with jackknife upper bounds of 3.7% and 5.2%. Both of the plan’s expectations hold: the brand-by-question component exceeds the residual in both two-ask studies (difference 0.0231 on the variance scale of the 0/1 outcome, 95% interval [0.0135, 0.0327], without the instruction; 0.0203, [0.0107, 0.0300], with it), and the day components stay under 5% in all five studies, judged as planned by the point estimate.

Figure 2: About half of the variation in whether an answer names a brand is the brand itself (51.4% with the tracking instruction); how the brand fits each question adds 29.6% and the day of the run 3.0%. Shares of the variance by component, for the two setup families with two asks per question (Table 2). The pairs of values in the legend are without and with the instruction.

Table 3: The eleven tests of the four Holm families. Means in points; pp from the studentized sign-flip test over 96 questions; pp cat. is the plan’s sensitivity analysis, the sign-flip test on the 12 category means, a check that the result holds with categories rather than questions as the unit. Pred.: the direction the plan predicted, with a dash where it predicted none. In the Decision column, “supported” means a hypothesis’s Holm-adjusted pp is below 0.05 with the predicted sign, and “significant” marks another planned test whose Holm-adjusted pp is below 0.05. Table 8 gives each test day by day.

| Family  | Contrast  | Outcome  | Pred.  | Mean  | 95% interval  | pp  | pHolmp_{\mathrm{Holm}}  | pp cat.  | Decision

| Search  | C1  | named rate  | –  | 0.68  | [−0.14, 1.51]  | 0.1110.111  | 0.2220.222  | 0.2500.250  | not significant

| Search  | C2  | named rate  | –  | 0.10  | [−0.76, 0.97]  | 0.8340.834  | 0.8340.834  | 0.8650.865  | not significant

| Instruction  | C3  | Reddit in query  | >0>0  | 91.0  | [85.6, 96.4]  | <0.001<0.001  | <0.001<0.001  | <0.001<0.001  | supported

| Instruction  | C3  | Reddit cited  | >0>0  | 0.0  | [0.0, 0.0]  | 1.0001.000  | 1.0001.000  | 1.0001.000  | not supported

| Instruction  | C3  | source caveat  | >0>0  | 52.8  | [44.4, 61.1]  | <0.001<0.001  | <0.001<0.001  | <0.001<0.001  | supported

| Instruction  | C3  | named rate  | –  | 0.98  | [0.35, 1.62]  | 0.0030.003  | 0.0060.006  | 0.0190.019  | significant, above 0

| Instruction  | C4  | source caveat  | >0>0  | 27.1  | [20.2, 34.0]  | <0.001<0.001  | <0.001<0.001  | <0.001<0.001  | supported

| Instruction  | C4  | named rate  | –  | 1.56  | [0.86, 2.26]  | <0.001<0.001  | <0.001<0.001  | 0.0030.003  | significant, above 0

| Interaction  | C5  | named rate  | –  | −0.58  | [−1.56, 0.41]  | 0.2550.255  | 0.2550.255  | 0.1810.181  | not significant

| Interaction  | C5  | source caveat  | –  | 25.7  | [16.3, 35.1]  | <0.001<0.001  | <0.001<0.001  | 0.0040.004  | significant, above 0

| Model  | C6  | named rate  | –  | 1.87  | [1.12, 2.63]  | <0.001<0.001  | <0.001<0.001  | <0.001<0.001  | significant, above 0

Figure 3: More questions lower the bar for a real change, and asking the same questions again lowers it less. The minimum detectable change (MDC95, points) for a brand named in 20 to 40% of answers, with the tracking instruction and search on, by the number of questions, each asked once in each of the two runs compared, on the same list and on a new one, computed with the formulas of Section 3.2 from this band’s components. The hollow marks are the same 20 questions asked three times each (60 answers): 13.9 and 28.4 points, against 13.1 and 19.4 for 60 questions asked once, so the gain from new questions is small on the same list and large on a new one.

Proposition P1 turns these components into a design rule. With a new question costing as much as a new answer, the best number of asks per question for ranking brands is 0.63 (95% interval [0.54, 0.72]) without the instruction and 0.67 ([0.55, 0.79]) with it. Both are below one, so a tracker should ask each question once and spend any extra answers on more questions. For a brand named in 20 to 40% of answers, with the instruction and search on, 50 questions asked once give a minimum detectable change of 13.6 points on the same list and 20.8 on a new one. Twenty questions asked three times, which uses more answers, give 13.9 and 28.4 (Figure 3), so the gain from new questions is small on an unchanged list and large when the list changes. At 20 questions asked once, a brand’s score has a standard error of about 5.4 to 5.7 points, and the generalizability coefficient E​ρ2E\rho^{2} is 0.955 (Table 6 gives other numbers of questions and answers). That figure reflects a roster that spans well-known and little-known brands: a 20-question score orders brands of different stature reliably, while a small change, or the gap between two close rivals, needs the larger margins of Section 9.

## 6 What the tracker’s settings change

Table 4: Rank agreement of brand scores between two setups (mean over 12 categories), beside the agreement between two repeats of one setup: Kendall’s τb\tau_{b} and RBO at persistence 0.9, averaged over 500 random tie-breaks (a Monte Carlo stand-in for RBOa). Pair names the contrast and the placebo it is set against (C0f for C2, C3 and C6; C0 for C1 and C4).

| Change  | Pair  | τb\tau_{b}  | Repeat τb\tau_{b}  | Difference  | Categories lower  | RBO  | Repeat RBO

| Search, no instruction  | C1 vs C0  | 0.768  | 0.904  | −0.136  | 11 of 12  | 0.746  | 0.862

| Search, with instruction  | C2 vs C0f  | 0.756  | 0.901  | −0.145  | 11 of 12  | 0.749  | 0.856

| Instruction, with search  | C3 vs C0f  | 0.859  | 0.901  | −0.042  | 6 of 12  | 0.849  | 0.856

| Instruction, no search  | C4 vs C0  | 0.837  | 0.904  | −0.067  | 10 of 12  | 0.806  | 0.862

| Model release  | C6 vs C0f  | 0.781  | 0.901  | −0.121  | 9 of 12  | 0.807  | 0.856

#### The instruction (H2).

The tracking instruction changes what Claude does when it searches (Table 1). Without the instruction no query mentions Reddit. With it, 91.0% of answers searched for Reddit (95% interval [85.6, 96.4], pHolm<0.001p_{\mathrm{Holm}}<0.001), yet in this test Claude’s search tool returned no Reddit page in any setup, so no answer cited one. The instruction raises the share of answers carrying a source caveat by 52.8 points with search ([44.4, 61.1], pHolm<0.001p_{\mathrm{Holm}}<0.001) and by 27.1 points without it ([20.2, 34.0]). H2 is supported for Reddit in queries and for the source caveat, and not supported for Reddit citations, because no answer in any setup cited a Reddit page (Table 3). The roster named rate rises slightly but significantly: 0.98 points with search ([0.35, 1.62], pHolm=0.006p_{\mathrm{Holm}}=0.006) and 1.56 without ([0.86, 2.26], pHolm<0.001p_{\mathrm{Holm}}<0.001). The planned equivalence claim for C3 at ±2\pm 2 points holds (90% interval [0.45, 1.52], pTOST=0.001p_{\mathrm{TOST}}=0.001), so the instruction changes how Claude searches and what it says about its sources far more than how many roster brands it names. In this test, as an exploratory observation, the instruction also roughly doubled the distinct pages retrieved per answer (9.6 to 18.1) and, with search, raised the share of answers citing a review site from 2.8% to 11.5%.

#### The interaction (C5).

The instruction’s effect on the source caveat is 25.7 points larger with search than without ([16.3, 35.1], pHolm<0.001p_{\mathrm{Holm}}<0.001), with no significant interaction on the named rate (−0.58 points, [−1.56, 0.41]).

#### Placebos.

Neither placebo contrast found a significant difference on any outcome, and C0f passed its own TOST at ±2\pm 2 points (pTOST<0.001p_{\mathrm{TOST}}<0.001), as the planned equivalence claims require.

#### Search.

We found no significant change in how often roster brands are named: 0.68 points without the instruction ([−0.14, 1.51]) and 0.10 with it ([−0.76, 0.97]), neither significant (pHolm=0.222p_{\mathrm{Holm}}=0.222 and pHolm=0.834p_{\mathrm{Holm}}=0.834). An exploratory equivalence check puts both within ±2\pm 2 points (90% intervals [−0.01, 1.37] and [−0.62, 0.83]). Table 4 and Figure 4 set each contrast’s rank agreement beside the agreement between two repeats of the same setup. In this test, rank agreement between search on and off (τb=\tau_{b}= 0.77 without the instruction, 0.76 with it) was lower than between repeats (0.90), in 11 of 12 categories without the instruction and 11 with it, and close to the agreement across the model release (0.78). The instruction’s rank agreement (0.86 and 0.84) sits closer to the repeats. These rank comparisons are descriptive and were not tested; only H6 is a test.

Figure 4: Moving from Sonnet 5 to Sonnet 5.5 reordered brands more than running the same setup again. Kendall’s τb\tau_{b} between the brand orders of two setups in each of the 12 categories (small dots), with its mean (large dots, labeled); 1 means the same order. The dashed line (rerun) marks the mean agreement between two runs of the same setup without the instruction (0.90). Only the model release (H6, in bold) was a planned test; the other comparisons are descriptive (Table 4).

#### The model release (H6).

With the instruction, search and the days held constant, Sonnet 5 and Sonnet 5.5 agree less on the order of the roster brands than two repeats of Sonnet 5.5 do: mean τb\tau_{b} 0.78 against 0.90, a difference of −0.121 (p=0.007p=0.007, exact over 4,096 sign patterns), lower in 9 of 12 categories. H6 is supported. By RBO, the secondary measure, the difference is −0.049 at persistence 0.9 (p=0.046p=0.046) and −0.048 at persistence 0.8 (p=0.157p=0.157). Sonnet 5.5 also names more roster brands, by 1.87 points ([1.12, 2.63], pHolm<0.001p_{\mathrm{Holm}}<0.001), and its mean reciprocal rank is higher by 0.35 points ([0.17, 0.53]; no test; Table 8 gives every contrast); the planned equivalence of the named rate at ±2\pm 2 points is inconclusive (90% interval [1.25, 2.50]). The two models also differ in what they say about sources: Sonnet 5 gave the source caveat in none of its 288 answers, while Sonnet 5.5 gave it in 52.8% (Table 1).

#### Question source (H5).

Agreement across the two question sources was not detectably lower than within a source: the mean difference in τb\tau_{b} (across minus within) is −0.013 (p=0.681p=0.681), so H5 is not supported. Removing the comparisons that split a near-duplicate question pair, which leaves 10 categories, gives −0.036 (p=0.436p=0.436). Within Google’s questions the two halves agree at 0.67; the generated questions’ halves, which split them by intent (discovery and problem-solution against use case and expert), agree at 0.56; the four cross-source pairs range from 0.56 to 0.63. Because the generated halves differ by intent, their agreement is as low as the lowest cross-source pair, so the test’s within-source baseline is partly a comparison across intents. The G-study model (Section 3.2) has no term for a question’s source, and this result is consistent with that choice.

## 7 Search and stature

Our earlier study found global brands named in 73% of unbranded answers and niche brands in 11% (Kumar, 2026). Web search could narrow that gap by bringing a lesser-known brand’s pages into the answer. H3 predicted that offering search helps little-known brands more than well-known ones, and this test found no evidence of it, so H3 is not supported (Figure 5). The slope of a brand’s search effect (its score with search offered minus its score with search removed) on its outside stature, with category effects and standard errors clustered by category (Cameron and Miller, 2015), is 1.31 points per unit of stature (SE 0.81, p=0.137p=0.137; a wild cluster bootstrap, a check that stays accurate with only 12 clusters, gives p=p= 0.124). The estimated slope is positive, against the prediction. The data bound how much search could favor little-known brands: the slope’s 95% interval runs from −-0.48 to 3.10 points per unit of stature, and the least-known third’s search effect lies between −-0.89 and ++0.13 points, so a gain from search of more than 0.13 points for that third is ruled out at the 95% level. A simulation of the design with no search effect, run before the main data were unblinded, rejected in 101 of 2,000 replications (5.05%), so the tt test keeps its false-positive rate. C1’s estimate is positive (0.68 points). Because the mean search effect is positive and most brands are named in under half of the answers, an effect that is the same for every brand on the log-odds (logit) scale adds more points to better-known brands, which gives a positive outside slope (Appendix B). The scale alone cannot produce the negative slope H3 predicts, and the outside slope decides H3, as the plan specifies.

The same data tell the opposite story when stature is read from the answers themselves, as Proposition P3 predicts. Regressing the search effect on the brand’s search-off score gives a slope of −0.071 (SE 0.019), which reads as “search helps the little-known”. An instrumental slope, which corrects for the noise in the first two days’ search-off score by predicting it from a third day’s search-off answers (the instrument), is −0.047 (SE 0.025), still negative because those answers share the search-off arm’s own brand-by-question deviations; with full_off’s third day as the instrument it is −0.006 (SE 0.043). Only the outside measure is free, by construction, of the error the search-off score carries. With none_on_repeat as the search arm the results are similar: an outside slope of 1.25 points (p=0.143p=0.143), a naive slope of −0.082 and an instrumental slope of −0.054. By stature third, the mean search effect is 1.39 points for the best-known third, 1.04 for the middle and −0.38 for the least known.

Figure 5: Offering web search did not help little-known brands more. The mean effect of offering search on a brand’s score in points (search offered minus search removed, without the instruction), by third of outside stature, which comes from Wikipedia pageviews, Tranco rank and branded search volume rather than from the answers, with 95% intervals of ±1.96\pm 1.96 standard errors. H3 predicted the largest effect for the least-known third.

Figure 6: Plain name matching (the alias matcher) misses brand mentions that the production parser finds, most of all for brands whose names are everyday words. The share of the settled labels’ brand mentions each reader found (recall) on the 250 gold answers, with answer-cluster bootstrap 95% intervals and the number of mentions in each row; each reader’s recall is printed next to its dots. The rows are all mentions, brands whose names are everyday words, mentions a coder marked as an unlisted short form, a product name alone or a former name or abbreviation, and brands in the middle third of stature, the third where the matcher’s recall is lowest. On all mentions, both readers almost never report a brand that the answer does not name (precision in Table 9).

Table 5: Minimum detectable change (MDC95, points) for a brand’s score from 20 questions, each asked once in each of the two runs compared, by the brand’s level band, on the same list and on new lists. A brand’s band comes from its score in the other setup pair, so the banding does not select on the noise being measured. Under each band’s label is the band’s mean level without and with the instruction. Table 11 (Appendix C) adds the brand counts, MDE80, the fourth band (60 to 100%), the difference two brands of one category must exceed on the same answers, and bootstrap intervals.

| Setup pair  | Lists  |

| under 20%

| (mean 1.7, 2.5%)

|

| 20–40%

| (mean 27.8, 29.1%)

|

| 40–60%

| (mean 43.8, 46.8%)

| All brands

| Without instruction  | same list  | 6.2  | 13.5  | 14.4  | 8.1

| Without instruction  | new lists  | 8.6  | 27.9  | 31.0  | 15.0

| With instruction  | same list  | 6.1  | 18.1  | 19.2  | 9.8

| With instruction  | new lists  | 9.2  | 30.6  | 33.2  | 15.8

## 8 Reading the answers

The production parser agrees with the settled labels on whether a brand is named almost exactly: F1 0.998 (95% interval [0.996, 1.000]; Table 9). The alias matcher reaches 0.959 ([0.950, 0.967]). Its losses are concentrated in brands whose names are everyday words, where its recall is 0.440 against 0.983 for the parser (Figure 6). The parser’s first-mention order matches the labels exactly in 95.3% of cases and its list rank in 88.8%, and at the answer level its set of named brands has precision 0.999 and recall 0.998. The plan expected the choice of reader to move share of voice, position and sentiment by about as much as run-to-run noise. Share of voice moves about that much with the alias matcher in place of the parser, and position less. The parser’s error in share of voice is 0.011 points, a small fraction of the 0.466 points by which two repeats of full_on differ, and the alias matcher’s, 0.416, is close to that noise. The parser’s first-mention order is off by 0.073 places on average, and the two readers differ by 0.132 places, against 0.614 between repeats.

The parser does less well on sentiment, where it agrees with the labels at ordinal α=\alpha= 0.40. Sentiment was also the least stable measure in our earlier study, where it flipped 6.7 times more often than whether a brand was named (Kumar, 2026). The parser calls neutral 184 of the 904 mentions the coders read as positive, so its sentiment score, on a 0 to 100 scale (positive 100, neutral 50, negative 0), differs from the labels’ by −9.1 points on average (absolute 10.3), a bias the repeat comparison does not show (signed −0.5, absolute 9.0). For sentiment the absolute error is comparable to the repeats’, but the parser leans toward neutral where the repeats do not.

#### The class check.

On the gold answers the class check agrees with the settled labels on status in 100.0% of answers, on the source caveat in 98.0% and on no winner named in 91.2%, lowest in full_on (85.7%) and full_on_s5 (83.8%; Table 10). The coders apply the label guide’s ranked-list ruling to no winner named, which the class check does not read, so part of that disagreement is definitional. For the source caveat with the instruction its sensitivity is 0.979 and its specificity 0.958; without the instruction no answer gave the caveat and its specificity is 1.000. Corrected for these error rates (Rogan and Gladen, 1978), the caveat rates with the instruction are 51.9% and 50.8% (as read 52.8% and 51.7%) with search and 24.5% without (as read 27.1%); for Sonnet 5, whose rate as read is 0.0%, the correction gives an impossible −4.4%. The planned corrections of C3 and C4 are undefined, because no answer without the instruction gave the caveat, so the sensitivity there is unknown.

## 9 How much change can be detected

The plan expected a same-list MDC95 near 20 points, larger for brands at middle levels than for brands near zero. Across brands the figure is 8.1 points without the instruction and 9.8 with it, well below 20 (Table 5), because most roster brands are rarely named. By level the expectation holds: the change needed is larger in the middle bands than near zero, and with the instruction close to 20 points there. With the instruction and search on, a change must exceed about 6.1 points to be detected for a rarely named brand (the under-20% band), 18.1 (95% interval [15.0, 20.9]; Figure 1) for one at 20 to 40% and 19.2 ([13.7, 23.7]) at 40 to 60%; without the instruction the two middle bands give 13.5 ([10.3, 16.1]) and 14.4 ([13.9, 15.0]). The brands in the under-20% band are named in about 1.7 to 2.5% of answers on average, so its figures describe rarely named brands rather than every brand under 20%. The 40 to 60% band rests on 11 or 12 brands, and its bootstrap, drawn within category and band, may understate its uncertainty. One noise band for every level is therefore too wide for brands that are rarely named and too narrow for brands in the middle.

When each run draws a new question list, the change needed rises to 30.6 points at 20 to 40% and 33.2 at 40 to 60%, as Proposition P2 predicts. The third bar in Figure 1 is the bar for a lead over a rival: two brands of one category, both in the band and read on the same answers, must differ by about 23.5 points at 20 to 40% before one can be said to lead (8.9 for rarely named brands; Table 11). What the two brands share cancels from their gap, but each brand’s own fit to the particular questions does not, so a lead must be larger than a same-list change before it counts. Figure 3 shows how the figures for a brand at 20 to 40% fall as questions are added, and the calculator at ranqo.ai/research/ai-visibility-score applies the same formulas, with the components estimated here, to a user’s own scores, number of questions and asks per question.

## 10 Discussion

#### How to read a visibility score.

For the marketing team in the Introduction, the results come down to five rules, stated here for Claude with the tracking instruction and search on.

- 1.

Judge a change against the detectable change for the brand’s own level: at 20 questions, about 6.1 points for a rarely named brand, one named in about 2.5% of answers, and 18.1 for one named in 20 to 40% (Table 5).

- 2.

Use the new-list figure, 30.6 points at 20 to 40%, when the questions have changed, and before trusting a gap between two tools.

- 3.

Read a lead over a rival the same way: two brands of one category, each named in 20 to 40% of answers and read on the same answers, must differ by about 23.5 points before one can be said to lead. That is more than the band is wide, so at 20 questions no lead inside the band can be told from noise.

- 4.

Ask more questions rather than asking the same ones again (Proposition P1, Figure 3).

- 5.

Treat a change of model, search or instruction as a break in the trend: moving from Sonnet 5 to Sonnet 5.5 reordered brands more than a rerun did (H6), turning search on or off reordered them about as much (a descriptive comparison), and the instruction raised the named rate and changed what answers said about their sources (Section 6).

Suppose the team’s brand, tracked on 20 questions asked once, falls from 35% to 27% of answers. The fall of 8 points is inside the 18.1-point bar for a brand at that level, so it cannot be told from noise. A fall to 15%, a drop of 20 points, would clear the bar on an unchanged list, though not if the list had changed, where the bar is 30.6 points. A real change at this level is caught four times in five once it reaches about 25.9 points (MDE80, Table 11); smaller effects of new pages or outreach need more questions: at 50 questions the 18.1-point bar falls to 13.6 points.

#### What a tracker should report.

Each rule above needs facts that only the tracker has, so a score is worth only as much as what is reported with it. With each score, a tracker should report:

- •

the number of questions behind it, how many times each was asked, and whether the list is fixed, since together they set how far the score must move before a change is real (rules 1, 2 and 4);

- •

that detectable change for the brand’s own level, so the user does not have to work it out (Table 5);

- •

how accurately it finds brand names in the answers, and the answers themselves, so a reading can be checked: plain name matching found only 44% of the mentions of brands whose names are everyday words (Section 8);

- •

the brands its share of voice counts, since a share depends on the set it is divided by (Section 3);

- •

the engine and model version with the dates the answers were collected, the search setting, and whether an instruction is sent, since a change in any of them is a break in the trend (rule 5).

Averages over many brands and questions, such as the stature ladder in our earlier study (Kumar, 2026), are where the noise measured here averages out; a single brand’s weekly score is where it does not.

#### The study’s own design.

Measured against the protocol Martinez (2026) recommends, the study names the engine and model versions with dates, and its repeat setups give two asks per question on each of three consecutive days. It keeps the answers in which Claude chose not to search as outcomes rather than dropping them (with search offered, 94.8% of answers searched without the instruction and 99.0% with it). It samples 96 distinct buyer questions rather than paraphrasing a few, so differences in wording enter the question components that the new-list detectable change already carries. Checking scores against an outside measure of a brand’s visibility (criterion validity) is beyond this study’s scope.

#### Limitations.

The controlled test covers one engine, Claude, in two model versions, in English with no location set, over three days. Its 12 categories were chosen, and the brands and questions within them were drawn by seed from pools built by fixed rules, so the estimates apply to these categories.

## 11 Conclusion

An AI visibility score measures mostly the brand, as seen through the tracker’s question list and settings. On Claude the brand is about half of the variation in whether an answer names it, its fit to the particular questions 29.6 to 32.8%, and the day of the run only 1.4 to 3.0%. How large a change has to be before it counts depends on the brand’s level and on whether the list stayed the same. At 20 questions, with the instruction and search on, for a brand named in 20 to 60% of answers, the change detectable at the 95% level (MDC95) is about 18.1 to 19.2 points on the same list and 30.6 to 33.2 points between two independent lists. Across all brands the two figures are 9.8 and 15.8 points, lower because most roster brands are rarely named. The tracker’s settings also enter the score. The instruction changed how Claude searched and what it said about its sources far more than how many roster brands it named. Moving from Sonnet 5 to Sonnet 5.5 reordered brands more than a rerun did (H6), and turning search on or off went with reorderings of a similar size, in a comparison that was descriptive. We found no evidence that search favors little-known brands. Reading stature off the same answers does give that pattern, a negative slope, and Proposition P3 shows that such a design produces one even when search helps every brand equally. On whether a brand is named, Ranqo’s production parser matched the settled labels at F1 0.998, while plain name matching found only 44% of the mentions of brands whose names are everyday words. A later version of this study will fit the components on the log-odds scale (logistic mixed models), check the new-list figures on separate question lists, and report how closely brands’ true scores agree across setups. For a tracker with a fixed budget of answers, the practical rule is to ask more questions once each, since asking a question again buys less precision than asking a new one.

## Disclosures

#### Competing interests.

The authors are co-founders of Ranqo. Ranqo is an end-to-end AI search visibility platform, and the tracker studied here, with its request builder, tracking instruction and parser, is part of it. A result can favor or harm the product, and the paper reports every confirmatory test whichever way it came out. To limit the conflict, the measurement model and the analysis plan were fixed and hashed before the main data existed. The test’s questions, rosters, stature measures, AI labels and the first author’s rulings, the readings’ brand verdicts and citations, the brand-level results, the study’s own code and the hashes of the files fixed before collection are available from the authors on reasonable request. The labels come from a documented AI process, in which the first author, without seeing any coder’s value, setup or model, ruled on 65 cells. No AI visibility tool is in the rosters.

#### Data and code.

The test’s questions, rosters, stature measures, AI labels and the first author’s rulings, the readings’ brand verdicts and citations, the brand-level results, the study’s own code and the hashes of the files fixed before collection are available from the authors on reasonable request. The answer text is not shared, nor is Ranqo’s production code, which builds each request, the tracking instruction included, and parses each answer; the paper describes what it does.

## References

- Aggarwal et al. (2024)  P. Aggarwal, V. Murahari, T. Rajpurohit, A. Kalyan, K. Narasimhan, and A. Deshpande.   GEO: Generative Engine Optimization.   KDD 2024, 5–16. doi:10.1145/3637528.3671900.
- Blomqvist (1977)  N. Blomqvist.   On the relation between change and initial value.   Journal of the American Statistical Association, 72(360):746–749, 1977.
- Bodoff and Li (2007)  D. Bodoff and P. Li.   Test theory for assessing IR test collections.   SIGIR 2007, 367–374. doi:10.1145/1277741.1277805.
- Brennan (2001)  R. L. Brennan.   Generalizability Theory.   Springer, 2001.
- Cameron and Miller (2015)  A. C. Cameron and D. L. Miller.   A practitioner’s guide to cluster-robust inference.   Journal of Human Resources, 50(2):317–372, 2015. doi:10.3368/jhr.50.2.317.
- Chen et al. (2024)  L. Chen, M. Zaharia, and J. Zou.   How Is ChatGPT’s Behavior Changing Over Time?   Harvard Data Science Review, 6(2), 2024. doi:10.1162/99608f92.5317da47.
- Chung and Romano (2013)  E. Chung and J. P. Romano.   Exact and asymptotically robust permutation tests.   Annals of Statistics, 41(2):484–507, 2013. doi:10.1214/13-AOS1090.
- Cochran (1977)  W. G. Cochran.   Sampling Techniques, 3rd edition, chapter 10.   Wiley, 1977.
- Corsi and Urbano (2024)  M. Corsi and J. Urbano.   The treatment of ties in rank-biased overlap.   SIGIR 2024, 251–260. doi:10.1145/3626772.3657700.
- Cronbach et al. (1972)  L. J. Cronbach, G. C. Gleser, H. Nanda, and N. Rajaratnam.   The Dependability of Behavioral Measurements: Theory of Generalizability for Scores and Profiles.   Wiley, 1972.
- Grossman et al. (2026)  R. Grossman, S. Liu, M. K. Chen, M. Smith, C. Borcea, and Y. Chen.   How Generative AI Disrupts Search: An Empirical Study of Google Search, Gemini, and AI Overviews.   SIGIR 2026. doi:10.1145/3805712.3809667.
- Holm (1979)  S. Holm.   A simple sequentially rejective multiple test procedure.   Scandinavian Journal of Statistics, 6(2):65–70, 1979.
- Janssen (1997)  A. Janssen.   Studentized permutation tests for non-i.i.d. hypotheses and the generalized Behrens-Fisher problem.   Statistics and Probability Letters, 36(1):9–21, 1997. doi:10.1016/S0167-7152(97)00043-6.
- Kendall (1945)  M. G. Kendall.   The treatment of ties in ranking problems.   Biometrika, 33(3):239–251, 1945. doi:10.1093/biomet/33.3.239.
- Kirsten et al. (2026)  E. Kirsten, J. Große Perdekamp, Q. Wu, M. Upadhyay, K. P. Gummadi, and M. B. Zafar.   Characterizing Web Search in The Age of Generative AI.   Findings of ACL 2026, 10827–10848. doi:10.18653/v1/2026.findings-acl.526.
- Krippendorff (2019)  K. Krippendorff.   Content Analysis: An Introduction to Its Methodology, 4th edition.   Sage, 2019.
- Kumar (2026)  P. Kumar.   Generative Engine Optimization at Scale: Measuring Brand Visibility Across AI Search Engines.   arXiv:2606.20065, 2026. doi:10.48550/arXiv.2606.20065.
- Martinez (2026)  O. Martinez.   Optimizing Visibility in Generative Engines: A Critical Survey of Generative Engine Optimization (2023–2026).   arXiv:2607.14035, 2026. doi:10.48550/arXiv.2607.14035.
- Messing (2026)  S. Messing.   Hidden Measurement Error in LLM Pipelines Distorts Annotation, Evaluation, and Benchmarking.   NeurIPS 2026. arXiv:2604.11581.
- Mizrahi et al. (2024)  M. Mizrahi, G. Kaplan, D. Malkin, R. Dror, D. Shahaf, and G. Stanovsky.   State of What Art? A Call for Multi-Prompt LLM Evaluation.   Transactions of the Association for Computational Linguistics, 12:933–949, 2024. doi:10.1162/tacl_a_00681.
- Monaco et al. (2026)  G. Monaco, J. Lenti, and F. Pierri.   The Popular Get More Popular: Auditing Brand Bias in Generative Search.   arXiv:2611.07614, 2026. doi:10.48550/arXiv.2611.07614.
- Oldham (1962)  P. D. Oldham.   A note on the analysis of repeated measurements of the same subjects.   Journal of Chronic Diseases, 15(10):969–977, 1962.
- Puerto et al. (2025)  H. Puerto, M. Gubri, T. Green, S. J. Oh, and S. Yun.   C-SEO Bench: Does Conversational SEO Work?   NeurIPS 2025, Datasets and Benchmarks Track. arXiv:2506.11097.
- Rogan and Gladen (1978)  W. J. Rogan and B. Gladen.   Estimating prevalence from the results of a screening test.   American Journal of Epidemiology, 107(1):71–76, 1978. doi:10.1093/oxfordjournals.aje.a112510.
- Schuirmann (1987)  D. J. Schuirmann.   A comparison of the two one-sided tests procedure and the power approach for assessing the equivalence of average bioavailability.   Journal of Pharmacokinetics and Biopharmaceutics, 15(6):657–680, 1987. doi:10.1007/BF01068419.
- Urbano et al. (2013)  J. Urbano, M. Marrero, and D. Martín.   On the measurement of test collection reliability.   SIGIR 2013, 393–402. doi:10.1145/2484028.2484038.
- Webber et al. (2010)  W. Webber, A. Moffat, and J. Zobel.   A similarity measure for indefinite rankings.   ACM Transactions on Information Systems, 28(4):20:1–20:38, 2010. doi:10.1145/1852102.1852106.

## Appendix A Proofs

#### Proposition P1.

Condition on the drawn questions. Given qq, each of the rr answers names bb independently with probability pb​qp_{bq}, so VbV_{b} given the questions has mean p¯=nq−1​∑qpb​q\bar{p}=n_{q}^{-1}\sum_{q}p_{bq} and variance nq−2​∑qpb​q​(1−pb​q)/rn_{q}^{-2}\sum_{q}p_{bq}(1-p_{bq})/r. By the law of total variance, with the questions drawn independently,

|   | Var⁡(Vb)=Var⁡(p¯)+E⁡[1nq2​∑qpb​q​(1−pb​q)r]=Varq​(pb​q)nq+Eq​[pb​q​(1−pb​q)]nq​r.\mathrm{Var}(V_{b})=\mathrm{Var}(\bar{p})+E\Big[\frac{1}{n_{q}^{2}}\sum_{q}\frac{p_{bq}(1-p_{bq})}{r}\Big]=\frac{\mathrm{Var}_{q}(p_{bq})}{n_{q}}+\frac{E_{q}[p_{bq}(1-p_{bq})]}{n_{q}r}.  |

No distributional assumption beyond the binary outcome is used. At N=nq​rN=n_{q}r fixed, the second term equals Eq​[p⁡(1−p)]/N{E_{q}[p(1-p)]/N} for every split, and the first falls as nqn_{q} rises, so r=1r=1 (the largest nqn_{q}) minimizes the variance. With cost C=nq​cq+nq​r​caC=n_{q}c_{q}+n_{q}rc_{a}, minimizing Varq​(p)/nq+Eq​[p⁡(1−p)]/(nq​r)\mathrm{Var}_{q}(p)/n_{q}+E_{q}[p(1-p)]/(n_{q}r) subject to fixed CC gives Cochran’s two-stage allocation (Cochran, 1977, chapter 10),

|   | r∗=Eq​[p​(1−p)]Varq​(p)⋅cqca.r^{*}=\sqrt{\frac{E_{q}[p(1-p)]}{\mathrm{Var}_{q}(p)}\cdot\frac{c_{q}}{c_{a}}}.  |

#### Proposition P2.

Write a run of a fixed list LL on day oo as Vb​(L,o)=μb+δ¯L+ωo+γ¯L,o+ε¯V_{b}(L,o)=\mu_{b}+\bar{\delta}_{L}+\omega_{o}+\bar{\gamma}_{L,o}+\bar{\varepsilon}, with δ¯L\bar{\delta}_{L} the list’s mean question effect, ωo\omega_{o} the day effect, γ¯L,o\bar{\gamma}_{L,o} the mean question-by-day effect and ε¯\bar{\varepsilon} the mean residual, all with mean zero and independent. Its error against μb\mu_{b}, and the difference of two runs of the same list, which share δ¯L\bar{\delta}_{L}, have variances

|   | Var⁡(Vb​(L,o)−μb)\displaystyle\mathrm{Var}\bigl(V_{b}(L,o)-\mu_{b}\bigr)  | =σq:b2/nq+σo:b2+σq​o:b2/nq+σe:b2/(nqna),\displaystyle=\sigma^{2}_{q:b}/n_{q}+\sigma^{2}_{o:b}+\sigma^{2}_{qo:b}/n_{q}+\sigma^{2}_{e:b}/(n_{q}n_{a}),  |

|   | Var⁡(Vb​(L,o)−Vb​(L,o′))\displaystyle\mathrm{Var}\bigl(V_{b}(L,o)-V_{b}(L,o^{\prime})\bigr)  | =2(σo:b2+σq​o:b2/nq+σe:b2/(nqna)),\displaystyle=2\bigl(\sigma^{2}_{o:b}+\sigma^{2}_{qo:b}/n_{q}+\sigma^{2}_{e:b}/(n_{q}n_{a})\bigr),  |

and the second carries no σ2q:b\sigma^{2}_{q:b}. Two runs on independent lists add 2σ2q:b/nq2\sigma^{2}_{q:b}/n_{q}.

#### Proposition P3.

Cov⁡(D,Y0)=Cov⁡(Δ+e1−e0,T+e0)=−Var⁡(e0)\mathrm{Cov}(D,Y_{0})=\mathrm{Cov}(\Delta+e_{1}-e_{0},T+e_{0})=-\mathrm{Var}(e_{0}), since Δ\Delta is constant and the errors are uncorrelated with TT and with each other. With Var⁡(Y0)=Var⁡(T)+Var⁡(e0)\mathrm{Var}(Y_{0})=\mathrm{Var}(T)+\mathrm{Var}(e_{0}), the slope of the best linear predictor is Cov(D,Y0)/Var(Y0)=−Var(e0)/Var(Y0)=−(1−ρ0)\mathrm{Cov}(D,Y_{0})/\mathrm{Var}(Y_{0})=-\mathrm{Var}(e_{0})/\mathrm{Var}(Y_{0})=-(1-\rho_{0}). Conditional mean zero is all that is needed, and both parts of e0e_{0}, the sampling noise and the search-off arm’s own brand-by-question deviations, have it. For a stature measure Z=T′+uZ=T^{\prime}+u, with e0e_{0} and e1e_{1} uncorrelated with uu and with T′T^{\prime}, Cov⁡(D,Z)=Cov⁡(e1−e0,T′+u)=0\mathrm{Cov}(D,Z)=\mathrm{Cov}(e_{1}-e_{0},T^{\prime}+u)=0, so the slope is 0 under no interaction.

## Appendix B Exploratory results

#### Search volume.

Following Monaco et al. (2026), we regress visibility (points) on log10\log_{10} of one plus each brand’s Google Ads search volume, with category effects, over the 347 roster brands with a volume (13 left out). Each tenfold rise in volume goes with 15.0 points (SE 1.4) of visibility with search removed and 16.3 (SE 1.7) with it offered, a difference of 1.26 (SE 0.76). Monaco et al. (2026) report 0.87 and 0.89 mentions per 100 answers, a difference of 0.02. Our gradients are about 17 and 18 times theirs, for reasons this test cannot identify, so the two are not directly comparable; relative to each study’s own gradient, offering search adds about 8% here and about 2% there.

#### Constant logit effect.

In the design simulation, a search effect fixed at one value on the logit scale for every brand gives an outside slope of 0.83 points (truth 0.83, 300 replications). The simulated effect was set before the data and is not the size observed here, so the result shows only that a constant logit effect yields a positive slope.

#### Answers that say they lack current information.

From the coded answers: with the instruction and without search, 41 of 50 answers said they could not reach current information, against at most 1 of 50 in any other setup.

#### Reddit.

No retrieved or cited page in any setup was from Reddit, and 63.2% of answers with the instruction and without search wrote a Reddit address into their text without a citation.

## Appendix C Further planned results

The tables below give the planned results that the main text summarizes.

Table 6: Decision study (D-study) for one run: a brand’s standard error and the relative error SD (points), and the generalizability and dependability coefficients E​ρ2E\rho^{2} and Φ\Phi (Section 3), by the number of questions and of answers per question.

|   |   | Without instruction  | With instruction

| Answers  | Questions  | Brand SE  | Relative SD  | E​ρ2E\rho^{2}  | Φ\Phi  | Brand SE  | Relative SD  | E​ρ2E\rho^{2}  | Φ\Phi

| 1  | 10  | 7.6  | 7.4  | 0.914  | 0.909  | 7.9  | 7.7  | 0.916  | 0.911

| 1  | 20  | 5.4  | 5.2  | 0.955  | 0.952  | 5.7  | 5.5  | 0.955  | 0.952

| 1  | 50  | 3.4  | 3.3  | 0.981  | 0.980  | 3.8  | 3.6  | 0.980  | 0.978

| 1  | 100  | 2.5  | 2.4  | 0.991  | 0.990  | 2.9  | 2.7  | 0.988  | 0.987

| 3  | 10  | 6.9  | 6.7  | 0.928  | 0.924  | 7.2  | 6.9  | 0.930  | 0.925

| 3  | 20  | 4.9  | 4.7  | 0.963  | 0.960  | 5.2  | 5.0  | 0.963  | 0.960

| 3  | 50  | 3.1  | 3.0  | 0.985  | 0.983  | 3.5  | 3.3  | 0.983  | 0.981

| 3  | 100  | 2.2  | 2.1  | 0.992  | 0.991  | 2.7  | 2.5  | 0.990  | 0.989

Table 7: The eleven family tests day by day: the mean per-question difference in points on each day.

| Family  | Contrast  | Outcome  | Day 1  | Day 2  | Day 3

| Search  | C1  | named rate  | 0.38  | 0.63  | 1.04

| Search  | C2  | named rate  | 0.24  | 0.21  | −0.14

| Instruction  | C3  | Reddit in query  | 88.54  | 91.67  | 92.71

| Instruction  | C3  | Reddit cited  | 0.00  | 0.00  | 0.00

| Instruction  | C3  | source caveat  | 48.96  | 57.29  | 52.08

| Instruction  | C3  | named rate  | 1.42  | 1.11  | 0.42

| Instruction  | C4  | source caveat  | 25.00  | 30.21  | 26.04

| Instruction  | C4  | named rate  | 1.56  | 1.53  | 1.60

| Interaction  | C5  | named rate  | −0.14  | −0.42  | −1.18

| Interaction  | C5  | source caveat  | 23.96  | 27.08  | 26.04

| Model  | C6  | named rate  | 2.08  | 1.87  | 1.67

Table 8: Difference in mean reciprocal rank by contrast: the mean per-question difference in points (no test, as the plan specifies).

| Contrast  | Difference (pts)  | 95% tt interval  | 95% bootstrap

| C1  | 0.20  | [−0.05, 0.44]  | [−0.01, 0.42]

| C2  | 0.06  | [−0.16, 0.27]  | [−0.14, 0.25]

| C3  | 0.21  | [0.06, 0.37]  | [0.08, 0.35]

| C4  | 0.35  | [0.17, 0.54]  | [0.19, 0.52]

| C5  | −0.14  | [−0.38, 0.10]  | [−0.37, 0.09]

| C6  | 0.35  | [0.17, 0.53]  | [0.18, 0.51]

Table 9: Naming accuracy on the gold answers by subset of rows, with answer-cluster bootstrap 95% intervals for F1. A row is one roster brand in one gold answer; n counts rows, and Figure 6 counts the mentions among them. Flagged rows are rows a coder marked as an unlisted short form, a product name alone, or a former name or abbreviation; parse-only brands have an everyday-word name and no alias to search.

|   |   | Production parser  | Alias matcher

| Rows  | n  | Precision  | Recall  | F1  | 95% interval  | Precision  | Recall  | F1  | 95% interval

| all rows  | 7,500  | 0.999  | 0.997  | 0.998  | [0.996, 1.000]  | 1.000  | 0.921  | 0.959  | [0.950, 0.967]

| without flagged rows  | 7,456  | 1.000  | 0.998  | 0.999  | [0.997, 1.000]  | 1.000  | 0.926  | 0.961  | [0.953, 0.970]

| without parse-only brands  | 7,332  | 0.999  | 0.997  | 0.998  | [0.996, 1.000]  | 1.000  | 0.936  | 0.967  | [0.959, 0.975]

| everyday-word names  | 603  | 1.000  | 0.983  | 0.991  | [0.978, 1.000]  | 1.000  | 0.440  | 0.611  | [0.522, 0.693]

| best-known third  | 2,500  | 0.999  | 0.999  | 0.999  | [0.997, 1.000]  | 1.000  | 0.947  | 0.973  | [0.965, 0.981]

| middle third  | 2,500  | 1.000  | 0.990  | 0.995  | [0.987, 1.000]  | 1.000  | 0.806  | 0.893  | [0.856, 0.926]

| least-known third  | 2,500  | 1.000  | 1.000  | 1.000  | [1.000, 1.000]  | 1.000  | 0.963  | 0.981  | [0.936, 1.000]

| flagged rows only  | 44  | 0.974  | 0.974  | 0.974  | [0.932, 1.000]  | 1.000  | 0.789  | 0.882  | [0.792, 0.955]

Table 10: The class check against the settled labels on the gold answers: answers agreeing out of those coded, by setup.

| Label  | none_on  | none_on_repeat  | none_off  | full_on  | full_on_repeat  | full_off  | full_on_s5  | all

| Status  | 34/34  | 37/37  | 36/36  | 35/35  | 36/36  | 35/35  | 37/37  | 250/250

| No winner  | 32/34  | 34/37  | 35/36  | 30/35  | 34/36  | 32/35  | 31/37  | 228/250

| Source caveat  | 34/34  | 37/37  | 36/36  | 35/35  | 33/36  | 33/35  | 37/37  | 245/250

Table 11: Detectable change for a brand’s score from 20 questions, each asked once in each of the two runs compared, by level band with the band’s mean level: brand counts, MDC95 with its brand-bootstrap 95% interval, MDE80, and the difference two brands of one category must exceed when read on the same answers in one run (pairs, MDC95).

|   |   |   | Same list  | New lists  | Two brands

| Setup pair  | Level  | Brands  | MDC95  | MDE80  | MDC95  | MDE80  | Pairs  | MDC95

| Without instruction  | under 20% (mean 1.7%)  | 277  | 6.2 [4.6, 7.8]  | 8.8  | 8.6 [7.1, 10.0]  | 12.2  | 3,084  | 8.2 [6.8, 9.5]

| Without instruction  | 20–40% (mean 27.8%)  | 36  | 13.5 [10.3, 16.1]  | 19.3  | 27.9 [26.4, 29.3]  | 39.9  | 57  | 24.5 [21.3, 26.8]

| Without instruction  | 40–60% (mean 43.8%)  | 12  | 14.4 [13.9, 15.0]  | 20.6  | 31.0 [29.9, 32.0]  | 44.3  | 5  | 24.1 [13.5, 30.2]

| Without instruction  | 60–100% (mean 79.7%)  | 35  | 11.0 [8.8, 13.2]  | 15.7  | 24.5 [22.2, 26.7]  | 35.1  | 48  | 22.3 [19.8, 24.4]

| With instruction  | under 20% (mean 2.5%)  | 278  | 6.1 [5.0, 7.2]  | 8.8  | 9.2 [7.8, 10.3]  | 13.1  | 3,125  | 8.9 [7.6, 10.0]

| With instruction  | 20–40% (mean 29.1%)  | 36  | 18.1 [15.0, 20.9]  | 25.9  | 30.6 [29.1, 32.2]  | 43.8  | 79  | 23.5 [20.6, 25.7]

| With instruction  | 40–60% (mean 46.8%)  | 11  | 19.2 [13.7, 23.7]  | 27.4  | 33.2 [30.5, 35.7]  | 47.4  | 7  | 30.1 [18.0, 38.8]

| With instruction  | 60–100% (mean 83.7%)  | 35  | 15.4 [11.1, 19.6]  | 22.0  | 24.4 [21.2, 27.5]  | 34.9  | 48  | 22.1 [17.8, 25.7]
