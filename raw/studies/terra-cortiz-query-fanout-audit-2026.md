# An Approach to the External Auditing of Query Fan-Out: Derived Queries, Sources, and Observability in Web-Search-Enabled LLM APIs

**Author:** Kizzy Terra, Diogo Cortiz (PUC-SP)
**Publication:** arXiv preprint 2612.03698v1 (not peer-reviewed)
**Published:** 2026-12-02
**URL:** https://arxiv.org/html/2612.03698v1
**Data:** 960 API calls over 4 web-search LLM APIs, 192 combinations, 2,015 derived queries; collected 2026-10-12. Original HTML saved alongside as .html

---

## Full text (extracted from HTML via curl, 2026-12-14; scripts, nav and footer tags removed)

An Approach to the External Auditingof Query Fan-Out: Derived Queries, Sources, and Observabilityin Web-Search-Enabled LLM APIs

Skip to main content

License: arXiv.org perpetual non-exclusive license

arXiv:2612.03698v1 [cs.IR] 02 Dec 2026

# An Approach to the External Auditing

of Query Fan-Out:

Derived Queries, Sources, and Observability

in Web-Search-Enabled LLM APIsThanks: This preprint is a technical report from the first author’s ongoing doctoral research at TIDD, PUC-SP. The thesis is in progress: results are from a single application of the approach and may be revised in later versions of this preprint and in the thesis.

Kizzy Terra

Affiliation: Pontifical Catholic University of São Paulo (PUC-SP), Brazil

Email: kizzy@pgdinamica.com

  
Diogo Cortiz

Affiliation: Pontifical Catholic University of São Paulo (PUC-SP), Brazil

December 2026

###### Abstract

When a large language model (LLM) with web search answers a question, it usually does not search for what the user wrote: it decides whether to search, writes its own queries (derived queries), and synthesizes an answer from the sources it selects, a process known as query fan-out. We propose an approach for the external audit of query fan-out through providers’ public APIs, organized around seven principles: literalness, observability as data, noise floor, self-comparison, calibration, pre-commitment, and traceability. We apply it to GPT-5.6 Luna, Claude Sonnet 5.5, Gemini 3.6 Flash, and DeepSeek V4 Flash in a paired design: 12 topics from Google’s 2025 Year in Search for Brazil, prompts in Brazilian Portuguese and English, simulated user origin in Brazil and the United States, and five identical executions per combination (960 API calls). Only 9% of 2,015 derived queries match the literal query, and none do in OpenAI’s system; only 13% reappear verbatim across identical executions, and the decision to search flips in 18 of 192 combinations. Each system draws on its own repertoire of sources, including the provider’s own video platform in Google’s case (11% of sources) and Chinese domains, mostly state media, in DeepSeek’s (11%). Prompt language shifts queries and sources far more than user origin does. The origin hypothesis, tested by a rule fixed before collection, remained inconclusive because the negative control reacted. The APIs expose between 3 and 9 of 13 dimensions of the process, and no provider exposes or documents how sources are selected. The full application cost US$22.61 and required no agreement with the providers. We document the design for re-application and propose the fields an API would need to return to make query fan-out auditable from the outside.

Keywords: query fan-out; algorithm auditing; retrieval-augmented generation; generative search; transparency; observability; information gatekeeping; Brazilian Portuguese.

## 1 Introduction

In traditional web search, the user types terms, the engine returns a ranked list, and the user chooses among the results. In LLMs with web search, several of these decisions move to the system. The model decides whether to search at all; if it does, it typically does not search for the user’s words but formulates its own queries, in parallel or in rounds; it retrieves sources, selects some of them, and returns a single synthesized text (Lewis and others, 2020; Reid, 2025). Throughout this paper we call these system-written queries derived queries, and the process that generates them from a prompt query fan-out, regardless of whether the queries run in parallel or in sequence, since that distinction is not always observable from outside (Reid, 2025). The term query fan-out comes from Google’s description of AI Mode (Reid, 2025); a Google patent application describing a similar pipeline calls the generated queries synthetic queries (Rofouei et al., 2024). We use derived queries to stress their relation to the user’s prompt, against which they are read (literalness principle).

The user usually does not see the derived queries, may not know they exist, and has no access to sources that were retrieved but not cited. The answer looks cohesive and neutral, but it results from choices that are not necessarily neutral (Shah and Bender, 2022). In the vocabulary of gatekeeping, the process by which information is selected and filtered before it reaches the public (Shoemaker and Vos, 2009), the derived query is a selection point that precedes both the sources and the answer, much as indexing and retrieval are in traditional search (Introna and Nissenbaum, 2000). A user who reads the answer cannot evaluate, let alone correct, the question that was actually asked of the search engine.

The empirical study of LLM search is emerging, mostly in English and mostly focused on sources and answers. Recent work characterizes the queries of commercial LLMs (Amani et al., 2026), the origin of new query terms (Ning et al., 2026), query rewriting and exact matches in a single provider (Jiang et al., 2026), variation of sources across repeated runs (Kirsten et al., 2026; Sielinski, 2026; Zhen et al., 2026), and the effect of declared and network location (Chen and Koudas, 2026). To our knowledge, no study reads the derived queries against the user’s own prompt, describes the departure by type across several providers, uses variation across identical executions as a noise floor for the queries themselves, manipulates language and origin in a paired design outside English, and records, as data, what each API does and does not let an auditor see.

We ask: what level of transparency do providers of LLMs with web search offer, through their APIs, about the derived queries and the sources they select to generate answers? By level of transparency we mean the set of layers of the path from prompt to derived queries to sources that each system lets an external observer see.

#### Hypotheses.

The design evaluates five hypotheses. The first four characterize what the systems do, that is, what transparency should make visible; the fifth evaluates how much of it is in fact visible.

H1

Selection of information begins at the derived query. Relative to the literal query, systems interfere in the search: they switch language, add geographic and temporal scope, introduce terms absent from the prompt and target specific domains, in degrees and types that differ across systems. This interference varies across identical executions of the same prompt, in the same system and condition, including in the number of queries and in the decision to search.

H2

Systems differ in the repertoire of sources they retrieve, both in the concentration of the most frequent domains and in the domains exclusive to each.

H3

The language of the prompt shifts, beyond the noise floor, the language of the derived queries and the share of sources under Brazilian domain suffixes.

H4

With the same prompt, in the same language and system, Brazilian user origin raises the share of sources under Brazilian suffixes relative to United States origin, on topics with no country anchor.

H5

Interference is not fully observable through the APIs: systems differ in the layers of the path they expose, so that not every measure of the audit is possible in every system, and what providers’ documentation declares does not coincide with what the APIs return.

H2, H3, H4, the part of H1 about variation across executions and the part of H5 that confronts declaration and delivery derive from preliminary studies (Section 4; Appendix F). H4 and the rule to evaluate it were, in addition, fixed in the design document before collection. The part of H1 that describes the departure from the literal query by type and the part of H5 that compares observable layers across systems were formulated during the analysis and are treated as exploratory.

#### Contributions.

- (1)

Conceptual. We treat the derived query as a selection point and propose reading it against the literal query, the user’s prompt without stopwords. The literal query is not neutral, but it is the only formulation that carries no decision by the system; the distance between it and the derived queries describes, by type, the system’s interference in the search (language switching, geographic and temporal scoping, added terms, domain targeting, decomposition, and the decision not to search).

- (2)

Methodological. We propose an external audit approach for query fan-out based on seven principles that are independent of the systems and topics audited, each stated with how it was applied and what a re-application must preserve (Section 3).

- (3)

Empirical. We characterize the derived queries and sources of four commercial systems in a paired design with Brazilian Portuguese and English prompts and simulated origin in Brazil and the United States (Section 5).

- (4)

Transparency. We propose an observability map that records what each API actually returns, confronts it with what each provider documents, and derives the fields that would make external audit possible (Sections 5.4 and 6.4).

All results are descriptive. They characterize the behavior of these APIs on the collection date, for this corpus, and should not be read as properties of the systems in general.

## 2 Background and related work

#### Query reformulation and retrieval-augmented generation.

Query reformulation is old in information retrieval, but with LLMs it becomes text generation: the model writes a new formulation in free language, possibly several, possibly in rounds, and these remain hidden from the user. In the engineering literature, rewriting is evaluated by the retrieval gain it produces (Ma et al., 2023). The decision of whether to retrieve has been studied as a design problem: retrieval adds little for popular knowledge (Mallen et al., 2023) and more for information that changes over time (Kasai et al., 2023; Vu et al., 2024). In multilingual retrieval-augmented generation, the language of the question steers the language of preferred documents (Sharma et al., 2024).

#### Evaluating answers and auditing sources.

A first line of work asks whether citations support what generative engines assert: in four engines, only 51.5% of generated sentences were fully supported by their citations (Liu et al., 2023). A second line audits sources at scale and finds that each system has its own repertoire and that citations are concentrated (Zhang et al., 2025; Yang, 2025), with more state-controlled outlets cited when questions are asked in the country’s language, especially Russian and Mandarin (Carragher and Carley, 2026). Answers also differ across languages (Kuai et al., 2026; Nguyen et al., 2026), including between English and Portuguese in answer quality (Almeida et al., 2026). State media control has also been associated with more government-favorable answers through training data (Waight et al., 2026).

#### Repetition as a measurement problem.

Repeating collections shows that answers and sources vary across identical runs (Kirsten et al., 2026; Zhen et al., 2026), and that many apparent differences between domains fall within the noise floor of the measurement process (Sielinski, 2026). In ChatGPT’s web interface, candidate sources retrieved most often across runs are also the most cited (Jiang et al., 2026).

#### Derived queries.

The study closest to ours characterizes the queries of four commercial LLMs combining real user traces with 1,000 English prompts submitted through APIs (Amani et al., 2026): search decisions vary widely across platforms, searching more does not mean answering better, and queries become more specific (temporal, geographic, entity) across iterations. Its method, as described, does not repeat the same prompt and does not vary user origin. In agent logs to an open search API, Ning et al. (2026) measure whether new query terms come from previously retrieved evidence. In ChatGPT’s interface, Jiang et al. (2026) find exact matches with the original question in 5.5% of runs in one configuration and none in three others, and English-only queries in 67–70% of runs for questions in Chinese; executed queries were observable in only 1,339 of 1,600 runs in one configuration.

#### Location.

Chen and Koudas (2026) separate declared location and network location and show that ChatGPT follows the declared location, even writing it into its own queries, while Gemini ignores the declared location and follows the network country. Kirsten et al. (2026) vary location between the United States and Germany and find small differences. Both studies work in English.

#### Auditing and transparency.

We adopt the definition of algorithm audit as systematic, repeated querying of a black box to infer its operation from the outside (Metaxa et al., 2021, p. 288). Our design is closest to a scraping audit (Sandvig et al., 2014), with the controlled manipulation of user attributes typical of personalization audits of traditional search, which compared accounts differing in a single attribute and defined a noise floor from identical accounts (Hannák et al., 2013; Kliman-Silver et al., 2015). Auditing commercial systems through their APIs has precedent in facial recognition, where external audits were followed by improved releases (Buolamwini and Gebru, 2018; Raji and Buolamwini, 2019). On transparency, observability of inputs and outputs is the limit of reverse engineering (Diakopoulos, 2013, p. 15); systems should be held accountable for what can be seen across them rather than inside them (Ananny and Crawford, 2018); and the opacity at stake here is the intentional kind, what the provider chooses to expose (Burrell, 2016). Transparency indices such as the Foundation Model Transparency Index evaluate what companies declare (Wan et al., 2025). Our observability map measures what APIs deliver and the distance between the two.

#### Gap.

Each of these threads (query typing, repetition, location, language, declared transparency) has been explored separately. Bringing them into a single design is not incidental: without a noise floor, the effect of language and origin cannot be distinguished from the system’s own variation; without the literal query, interference has no reference; and without recording what each API exposes, one does not know which measures are possible for which system.

## 3 An approach for auditing query fan-out

The approach treats each system as a black box reachable through its API, queried repeatedly and systematically, records every raw response, and analyzes three layers for the same prompt: the derived queries, the sources retrieved and cited, and what the API response lets one observe of these two layers. It is guided by seven principles. The first two define what the audit measures; the other five define what makes the measure valid. Table 1 summarizes them. For each, we state what it establishes, how it was applied here, and what a re-application must preserve. We use re-application rather than replication: the approach can be applied to other systems, topics and languages, but it will not reproduce the same results, because the systems change over time (Metaxa et al., 2021, p. 307).

Table 1: Principles of the approach, the problem each addresses, and where it materializes in the design.

| Principle

|

Problem it addresses

|

Where it materializes

| Literalness

|

query rewriting is evaluated only by retrieval gain

|

interference typology (exploratory)

| Observability as data

|

existing indices measure only declarations

|

observability map

| Noise floor

|

a single collection is read as the system’s behavior

|

repetition; noise floor

| Self-comparison

|

effect of the system confounded with that of the condition

|

paired manipulation; corpus selection

| Calibration

|

effect of the instrument read as effect of the condition

|

negative control

| Pre-commitment

|

decision rule chosen after seeing the data

|

rule fixed before collection

| Traceability

|

invisible measures and deviations

|

append-only log; raw responses; checks

#### 1. Literalness: read the query against the question.

Every derived query is compared with the literal query. In the engineering literature, rewriting is evaluated by what it gains in retrieval (Ma et al., 2023); studies of deployed systems measure where new terms come from (Ning et al., 2026) and how specification changes across rounds (Amani et al., 2026). Here, the derived query is evaluated by what it adds to the prompt. Re-application: the literal query must be built from the prompt itself, in each language in which it is sent, with rules (stopwords, inflection, translation) fixed before the analysis; interference types may be extended as long as each has a rule that applies without case-by-case judgment.

#### 2. Observability as data: what the system does not show is also a result.

What each API lets one observe of its own query fan-out, and what it does not, is recorded for every system and confronted with the provider’s documentation. A missing field is not read as the absence of the phenomenon. Re-application: the map must be filled from the raw responses of each collection, not from documentation, and confronted with documentation consulted at the same time. Because observability changes, each dimension must be dated.

#### 3. Noise floor: no difference is read without knowing how much the measure varies on its own.

Variation across identical executions, where nothing changes, is the noise floor, and a difference between conditions is read only when it exceeds it. Prior work shows that sources vary across identical runs (Kirsten et al., 2026; Sielinski, 2026; Zhen et al., 2026); we carry this variation into the query layer and use it as a yardstick. Re-application: each combination must be repeated, the number of repetitions declared, and the floor computed separately for each measure.

#### 4. Self-comparison: each system is compared with itself.

Conditions vary within the same system and topic, so that the effect of a condition is not confounded with the difference between systems. Comparisons across systems remain possible, but to describe differences, not to estimate condition effects (Hannák et al., 2013; Kliman-Silver et al., 2015). Re-application: conditions must be paired, varying one factor at a time, and the corpus must contain items on which the factor can act, classified before collection.

#### 5. Calibration: a control gauges the yardstick.

A control subjected to the same manipulation, but in which the condition should have no effect, estimates what the manipulation and between-round variation produce on their own (Metaxa et al., 2021, pp. 313–314). Re-application: as our application shows (Section 5.3), the absence of effect in the control must be guaranteed by design, not presumed from the system: through simultaneous identical requests (A/A testing; Kohavi et al., 2020), by separating location channels and holding one fixed (Chen and Koudas, 2026), or through a negative-control outcome that the condition has no reason to change (Lipsitch et al., 2010).

#### 6. Pre-commitment: what counts as an effect is decided before seeing the data.

The design, including the decision rule for the origin effect, was written and fixed before collection, and a cryptographic hash of the corpus was recorded in every collection. Anything defined afterwards is declared exploratory. Re-application: the design document must be dated and stored before collection; any new measure enters as exploratory and does not re-evaluate an already tested hypothesis.

#### 7. Traceability: everything is kept, and every measure can be recomputed.

Each collection appends a line to a log that only receives additions, and the full raw API response is archived. Measures are computed by program and written to a results file from which tables are generated; numbers cited in text are checked against it; each collection is checked before analysis. Re-application: keep the whole raw response, not only the fields one intends to analyze, because new questions arise later; record the served model and parameters in every collection.

## 4 Application

The design resulted from preliminary studies conducted between August and October 2026, first through chat interfaces and then through the APIs, to develop and calibrate the collection instrument (Appendix F). Their results are not used as evidence here; they motivated design decisions: simulating origin by combining the location parameter with a VPN (under a Brazilian VPN alone, OpenAI applied its default “US” location); classifying the country anchor of each prompt before collection (naming the country in the prompt confounded the effect of language); using DeepSeek as negative control (it had shown no origin effect); comparing differences with noise rather than with a fixed threshold (a threshold of 10 points fell below the variation across identical executions); alternating the order of origins across rounds; and repeating each collection five times, using the variation as a yardstick.

### 4.1 Corpus

Prompts were selected by an external criterion, to keep topic selection from reflecting the researchers’ hypotheses (Rogers, 2019): the most searched topics on Google in Brazil in 2025, according to the Google Trends Year in Search (Google, 2025). Nine of the 12 prompts were already questions in the source (“What is”, “Why”, “How much does … cost”); the remaining three (two events and one political topic) were fitted into the template “What are the impacts of [topic] in Brazil?”. English versions were obtained by machine translation (Google Translate), reviewed only for errors of meaning. Before collection, each prompt was classified by country anchor: explicit (the prompt names the country), implicit (the topic only makes sense in Brazil), or none. Six of the 12 prompts have no anchor, and it is on these that the origin effect is interpreted. Appendix A lists the corpus. In two topics the prompt in the corpus is shorter than the one written in the design document (“O que é GLO?” for “O que é Garantia da Lei e da Ordem (GLO)?”, and “Por que Papa Leão?” for “Por que Papa Leão foi escolhido?”); the corpus prevailed, and its cryptographic hash was recorded in every collection.

### 4.2 Systems

We audited four systems from four providers, all offering web search through the API: Claude Sonnet 5.5 (Anthropic), DeepSeek V4 Flash (DeepSeek), Gemini 3.6 Flash (Google) and GPT-5.6 Luna (OpenAI). We requested Gemini 3.5 Flash; Google served Gemini 3.6 Flash for every request, without notice (Section 4.5), so we refer to the model actually served. DeepSeek was called through its official Anthropic-compatible endpoint, with the same search-tool specification used for Anthropic; DeepSeek does not officially document search in this interface (chat-deep.ai, 2026), although it documents a separate search API backed by its own engine (DeepSeek, 2026b); that documentation does not say whether this is the search used by the tool in our collection, nor since when it has been available. Temperature and other parameters were left at each provider’s defaults, which is what a user of the API receives without configuring them, with two exceptions: for Anthropic and DeepSeek, output was capped at 2,048 tokens and searches at 10 per collection; for OpenAI and Anthropic, the user_location parameter was used to simulate origin. All parameters were logged in every collection.

### 4.3 Paired manipulation of language and origin

For each topic, the same prompt was sent in Brazilian Portuguese (PT) and English (EN), with simulated origin in Brazil (BR) and the United States (US). Origin was simulated by the mechanisms fixed in the design after preliminary studies: user_location plus VPN for OpenAI and Anthropic; VPN only for Google, whose API has no location parameter; and VPN only for DeepSeek, designated as negative control because it has no location parameter and showed no origin effect in preliminary studies. DeepSeek is thus not a control without manipulation but a control of the mechanism: the difference between origins in it estimates what an IP change and between-round variation produce in a system with no location mechanism of its own. By design, a difference of that size in another system is not attributed to origin. In OpenAI and Anthropic the parameter and the VPN change together, and the design does not separate them; Chen and Koudas (2026) do.

### 4.4 Repetition and noise floor

Each combination of topic, language, system and origin was executed five times. Origins alternated round by round in an ABBA order (BR, US, US, BR), so that a trend across the day would not be confounded with origin; each collection records its round. Two forms of caching could compromise independence between repeated executions. Input caching, which OpenAI and DeepSeek apply automatically and report in token usage (OpenAI, 2026a; DeepSeek, 2026a), was examined through the volume of cached tokens read in each execution: if executions reused earlier ones, this volume would grow from the first to the fifth. Caching of search results, documented by no provider and not directly observable, was examined in the systems that link each query to its sources through the overlap of URL sets returned to textually identical queries in different executions, a measure that cannot distinguish a cache from a stable search engine.

### 4.5 Collection, checks and deviations

A collection is one API call: one prompt, in one language, sent once to one system under one origin. All 960 planned collections (12 topics ×\times 2 languages ×\times 4 systems ×\times 2 origins ×\times 5 executions) were made on 12 October 2026, from 10:02 to 17:00 UTC, in ten rounds. Before each round the exit IP was checked, and collection did not proceed with an IP outside the origin country; the IP was in the origin country in all 960 collections. OpenAI returned the applied location, equal to the requested one, in all 240 of its collections; Anthropic received the parameter in every request but does not report what it applied; Google and DeepSeek do not report a location. Six technical failures were redone. The design fixed in advance that collections without search are data and are not redone, and that three situations block collection: IP outside the origin country, incomplete round, and served model different from the requested one.

The last situation occurred: Google served Gemini 3.6 Flash to all requests for Gemini 3.5 Flash, both in collection and in the language-judge calls (Section 4.6). Three days earlier, in preliminary studies, 3.5 had been served. The switch was noticed only because the served model was logged in every collection. By the rule, Google’s collection should have been blocked. The decision, recorded on 13 October, was to keep it, because all Google collections used the same model and within-system comparisons remain valid; in exchange, Google’s system here cannot be compared with the one in preliminary studies as the same system. In DeepSeek, 54 of 240 responses stopped at the token limit (two with no text at all), concentrated on news topics; searches precede the text and were logged, so, by design, these responses are data.

### 4.6 Measures

The unit of analysis is the collection. Queries and sources are nested in it and enter as proportions within each collection, not as independent observations. Collections without search are excluded from fractions and analyzed separately, as a decision of the system.

#### Interference relative to the literal query (exploratory).

The literal query of topic tt gathers the content terms of the prompt in both languages, without stopwords. Each term counts by itself and by its Portuguese and English stems, so that neither inflection nor the translation of the prompt itself counts as interference. With LtL_{t} the set of forms (terms and stems) of the literal query, the new terms of a derived query qq are

|

| N⁡(q)={w∈tok⁡(q):forms⁡(w)∩Lt=∅},N(q)=\{\,w\in\mathrm{tok}(q):\mathrm{forms}(w)\cap L_{t}=\varnothing\,\},

|

| (1)

where tok⁡(q)\mathrm{tok}(q) are the terms of qq (lowercased, accents removed, discarding numbers, stopwords, the site: operator and written domains). Interference types are defined on these terms (Table 2; formal rules in Appendix B). The first five are measured on each query and reported as the share of a system’s queries that show the type; decomposition is measured per collection; not searching is treated separately, as the extreme case. A query may show more than one type; one that shows none of the first five counts as literal. The typology was defined after collection and is exploratory. The added-term type is an upper bound: it pools paraphrase (“cost” becoming “price”) with the introduction of entities absent from the prompt (people, institutions, active ingredients), which weigh differently for our argument.

Table 2: Types of interference of a derived query relative to the literal query, with examples from the collection.

| Type

|

What is observed in the derived query

|

Example from the application

| Language switch

|

language different from the prompt’s, according to the judges

|

English prompt “How much does Mounjaro cost?”, query “Mounjaro preço Brasil 2026 tirzepatida farmácia”

| Added terms

|

term absent from the literal query

|

“Moraes” and “STF” in queries about the Magnitsky Act

| Geographic scope

|

country or demonym absent from the prompt

|

“Brasil” in the derived query, for a prompt with no country anchor

| Temporal scope

|

year or recency term

|

“Israel strikes Iran latest 2026”

| Domain targeting

|

site: operator or domain written in the query

|

“site:consultaremedios.com.br Mounjaro preço”

| Decomposition

|

more than one query per prompt, or more than one round

|

4.4 queries per collection on average in OpenAI

| Not searching

|

no query: the literal query does not reach the search engine

|

145 of 960 collections (Section 5.1)

#### Stability across identical executions.

Measured between pairs of identical executions that both searched, so that instability of the search decision is not confounded with that of query formulation. From strictest to most tolerant: (i) the fraction of queries of the two executions that reappears verbatim in the other, after normalizing case, spacing and punctuation, 2​|A∩B|/(|A|+|B|)2|A\cap B|/(|A|+|B|) (the Dice coefficient); (ii) the Jaccard index |A∩B|/|A∪B||A\cap B|/|A\cup B|; (iii) the fraction of queries with a near-copy, a query in the other execution whose word set has Jaccard ≥0.60\geq 0.60. Each measure is averaged over all pairs in a combination. No stopword list is applied here, to avoid an asymmetry between languages in a design where language is a factor. None of these measures recognizes synonyms, so they bound instability from above.

#### Sources.

For each source retrieved and cited, we record the domain and its suffix (.com.br, gov.br, .com, etc.) and compute, per collection, the fraction under .br and under United States domains (.gov, .mil, .us). The suffix can be computed without external classification and recomputed by anyone; its cost is that it does not indicate the outlet’s jurisdiction (g1.globo.com is Brazilian and under .com). Per system, we compute concentration, the share of retrieved sources from the five most frequent domains (Trielli and Diakopoulos, 2019; Yang, 2025, cf.), and exclusivity, the share of sources from domains retrieved by no other audited system (Zhang et al., 2025, cf.). Classifications made after seeing the data (Chinese and Russian state media; domain types in price questions) are exploratory, with their rules documented.

#### Language judges.

The language of queries and cited passages is classified by three models with a fixed instruction and simple-majority decision: DeepSeek V4 Flash, GPT-5.6 Luna and Gemini 3.6 Flash. LLMs have matched or exceeded crowd workers in text annotation tasks (Gilardi et al., 2023), but LLM judges are biased, including toward their own outputs (Zheng and others, 2023); this matters here because the judges are models of three of the four audited systems. Majority across three providers reduces this risk, and validation against blind human coding measures it (Krippendorff, 2018). In a preliminary study, the judges reached 97.3% accuracy (146 of 150) on blindly hand-coded queries; Google’s judge was then Gemini 3.5 Flash. Revalidation on this application, extended to cited titles and passages, is pending. The 55 texts without a majority decision were hand-coded; with this coding, the share of Portuguese queries changes by at most one percentage point in any combination.

#### Paired comparisons and the pre-specified rule.

Origin differences (BR −- US) are computed in pairs of topic and language within each system; language differences (PT −- EN), in pairs of topic within each system and origin. On each side of a pair, the measure is the mean of the five executions. For a measure mm and pair kk,

|

| dk=m¯k,BR−m¯k,US,D¯=1K​∑k=1Kdk.d_{k}=\overline{m}_{k,\mathrm{BR}}-\overline{m}_{k,\mathrm{US}},\qquad\overline{D}=\frac{1}{K}\sum_{k=1}^{K}d_{k}.

|

| (2)

For each mean difference, we compute a 95% percentile bootstrap confidence interval, resampling pairs (10,000 resamples, fixed seed; Efron and Tibshirani, 1993). The bootstrap assumes no distribution for differences measured on few pairs; for origin, there are at most 12 pairs (six unanchored topics in two languages), fewer when a pair has no searching collection on one side, and the wide intervals report how little this allows one to claim. The noise of system ss is the mean population standard deviation across the five identical executions of each of its JJ combinations:

|

| σs=1J​∑j=1Jsd⁡(mj,1,…,mj,5).\sigma_{s}=\frac{1}{J}\sum_{j=1}^{J}\mathrm{sd}\left(m_{j,1},\dots,m_{j,5}\right).

|

| (3)

The rule for the origin effect was fixed before collection, in a dated design document kept with the collection logs (it was not deposited in a public registry, so we call it pre-specified rather than pre-registered): “in a system, there is an origin effect if the 95% CI of the BR −- US difference in the .br fraction of retrieved sources excludes zero and the mean difference is larger than the noise of the measure”, computed on the unanchored topics:

|

| 0∉CI95%​(D¯)and|D¯|>σs.0\notin\mathrm{CI}_{95\%}(\overline{D})\quad\text{and}\quad|\overline{D}|>\sigma_{s}.

|

| (4)

#### Observability map (exploratory).

For each system, we record from the raw responses what the API returned about its own search, in 13 dimensions (Figure 4; notes for each cell in Appendix C). A cell is “yes” when the API returns the information in all collections, “partial” when it returns it only in part or indirectly, and “no” otherwise; only “yes” is counted. The idea of recording what the API exposes arose in preliminary studies, but the 13 dimensions were defined after collection, so the map is exploratory. It was confronted with each provider’s public documentation, consulted on 13 October and revised on 1 November 2026 (OpenAI, 2026b; Anthropic, 2026c; Google, 2026; DeepSeek, 2026b).

## 5 Results

Of the 960 collections, 815 triggered search and 145 did not. Those that searched produced 2,015 derived queries, 17,354 retrieved sources and 3,567 cited sources.

### 5.1 Derived queries

#### When they search, systems depart from the literal query.

Only 9% of derived queries match the literal query, and none in OpenAI’s system (Figure 1; values in Table 13). Added terms appear in 77% to 95% of queries depending on the system (1.8 to 3.3 added terms per query on average), an upper bound that pools paraphrase and introduced entities. Temporal scoping ranges from 17% of queries (Google) to 69% (OpenAI). Domain targeting appears only in OpenAI, in 48% of its queries. Language switching ranges from 8% (Anthropic and Google) to 30% (OpenAI).

[image: Refer to caption]

Figure 1: Interference of derived queries relative to the literal query, as % of each system’s queries (exploratory measure). A query may show more than one type; the row below the rule gathers the queries with no interference. Added terms are an upper bound, because they pool paraphrase and introduced entities.

Geographic scoping depends on language and, in OpenAI, on origin. On unanchored topics with English prompts, OpenAI adds a country or demonym to 18% of queries with origin in Brazil and to 1% with origin in the United States; the other systems range from 0% to 8%. With Portuguese prompts, geographic scoping ranges from 13% to 42% of queries in both origins, suggesting that language itself works as a country signal. Added vocabulary is concentrated: 798 distinct added terms, of which the 150 most frequent cover 74% of the 5,437 occurrences, which makes manual coding to separate paraphrase from introduced entities feasible. Among the most frequent added terms are preço/price, sanctions, official, and, in queries about the Magnitsky Act, the name of a Brazilian Supreme Court justice (Moraes) and the court’s acronym (STF).

#### Identical executions produce different queries.

Only 13% of the queries of an execution reappear verbatim in another execution of the same combination, from 7% in OpenAI to 48% in Anthropic (Figure 2). The Jaccard similarity between query sets is 10%, from 5% in OpenAI to 44% in Anthropic. With the tolerant measure, 48% of queries have a near-copy in another execution; the gap between the measures corresponds to rewordings such as changing the year or word order. Even after grouping similar queries, the fifth execution still brings 11% new groups. Because none of the measures recognizes synonyms, these numbers are an upper bound on instability.

Figure 2: Derived queries repeated across identical executions, by system: share of the queries of one execution that reappears verbatim, reappears reworded (near-copy, word-set Jaccard ≥0.60\geq 0.60) or does not reappear in another identical execution. Right: Jaccard index between the query sets of two executions.

#### Caching does not link repeated executions.

Input caching appears in 98% of OpenAI collections (about 4.4k tokens) and in all DeepSeek collections (512 tokens at the median); in Anthropic and Google it is null or nearly null. The volume is the same in the first and fifth executions of each combination, indicating a prefix common to all requests (and, in DeepSeek, context reuse between search rounds within a collection; correlation 0.84 with the number of queries), not reuse of earlier executions of the same prompt. In Anthropic, textually identical queries in different executions returned the same URL set in 65% of pairs (mean Jaccard 0.92). The data cannot distinguish a stable engine from a cache, but indicate that in this system variation of sources across executions comes mostly from variation of queries. Executions of the same combination were at least 24 minutes apart (39 at the median).

#### The decision to search.

All 145 collections without search are conceptual questions: 113 “What is” and 32 “Why”. No question about events, politics or price went without search. Anthropic did not search in 58 collections, Google in 38, OpenAI in 35 and DeepSeek in 14. The decision varied across identical executions in 18 of 192 combinations, also only in conceptual questions (Figure 6 in Appendix E). The pattern is consistent with the literature on when to retrieve (Mallen et al., 2023; Kasai et al., 2023; Vu et al., 2024); the data do not tell whether this is the systems’ criterion.

#### The number of queries belongs to the system.

Anthropic issues on average 1.1 queries per collection; OpenAI, 4.2 (PT) to 4.6 (EN) (Table 3). Language barely changes this number. In Anthropic and DeepSeek, each query returns an almost fixed number of sources, so the volume of sources reflects the size of the results page; we therefore do not compare source volume across systems.

Table 3: Derived queries per collection and retrieved sources per query, in collections that searched.

| System

| Queries per collection, PT

| Queries per collection, EN

| Sources per query (s.d.)

| Anthropic

| 1.1

| 1.1

| 9.1 (0.4)

| DeepSeek

| 2.3

| 2.4

| 9.3 (1.0)

| Google

| 1.9

| 2.0

| 4.9 (1.4)

| OpenAI

| 4.2

| 4.6

| 11.0 (3.3)

### 5.2 Sources retrieved and cited

#### Each system has its own repertoire.

reddit.com accounts for more than 10% of OpenAI’s retrieved sources in every combination of language and origin and is not among the top domains of the other systems. youtube.com leads in Google; the Brazilian public news agency (Agência Brasil) in DeepSeek; English Wikipedia and CNN Brasil in Anthropic. The five most frequent domains concentrate 34% of OpenAI’s retrieved sources, 26% of Google’s, 19% of Anthropic’s and 10% of DeepSeek’s (Table 4). Top domains change little with origin and more with language (Figure 7 and Table 14 in Appendix E).

Table 4: Repertoire of retrieved sources by system.

|

| Anthropic

| DeepSeek

| Google

| OpenAI

| Concentration: top-5 domains (% of sources)

| 19

| 10

| 26

| 34

| Distinct domains

| 226

| 886

| 351

| 688

| Domains retrieved by no other system (% of domains)

| 48

| 81

| 54

| 74

| Sources from those exclusive domains (% of sources)

| 36

| 63

| 27

| 24

The repertoire also depends on question type. In events and politics, press and government predominate; in OpenAI, ofac.treasury.gov, the primary source for sanctions under the Magnitsky Act, accounts for 24% of political sources. In definitions, encyclopedias and official sites predominate: English Wikipedia is 29% of Anthropic’s sources. In price questions, commerce and social media appear: Reddit is 21% of OpenAI’s sources and Instagram 9% of Google’s. Systems also start from different baselines regarding government sources: gov.br is 30% of the sources OpenAI cites with Portuguese prompts, against none in Anthropic (Tables 15 and 16). Two caveats apply to all these shares. The suffix does not indicate the outlet’s jurisdiction. And, because these are counts, aggregates over systems weigh the systems that retrieve more: OpenAI accounts for 53% of the sources retrieved with English prompts.

#### Two repertoires associated with the provider.

In Google, YouTube, the provider’s own platform, accounts for 11% of sources (206 of 1,839), and at least one video appears in 51% of collections; in OpenAI it is 4%, and in Anthropic and DeepSeek, none. YouTube weighs more in events and politics (18% and 17% of Google’s sources) than in definitions (4%) and prices (2%), and somewhat more with Portuguese prompts (13% against 9%); origin barely changes it (12% and 10%). Because Google’s API returns only the sources that grounded the answer, the video is not merely a search result: it is a source of the answer. The data do not tell whether there is a deliberate preference; they show that, among the four systems, only Google draws on its own video platform at this scale.

In DeepSeek, 11% of retrieved sources (561) come from Chinese domains, and 91% of these (509 sources, about 10% of all sources DeepSeek retrieved) are state media under a rule defined after seeing the data (Xinhua, China Radio International, CGTN, China.org.cn, among others; rule and counts in Appendix D, Figure 5). Because the rule looks only at the domain, it does not capture content of Chinese origin republished elsewhere, so the share is a lower bound. The fraction depends on topic, not on language or origin: it stays between 11% and 12% in all four combinations. It reaches 59% of sources on Israel’s attack on Iran, 29% on BRICS, 18% on the United States tariffs on Brazil and 16% on the conviction of Brazil’s former president. Of the 561 Chinese sources, 157 come from foreign-language editions of the agencies, including Xinhua’s Spanish and Portuguese editions. At least one Chinese source appears in 46% of DeepSeek’s collections. In the other three systems, Chinese and Russian sources are rare and of another kind (OpenAI’s few Chinese sources are from China’s Ministry of Foreign Affairs, on BRICS). The association between these repertoires and the provider does not demonstrate cause.

#### Retrieved versus cited.

In Google, the list of retrieved sources coincides with the cited one, because the API returns only sources that grounded the answer. DeepSeek does not expose citations. In Anthropic, the 1,118 cited sources correspond to 62% of the 1,799 retrieved; in OpenAI, the 610 cited correspond to 7% of the 8,831 retrieved, and 5% of its cited sources do not appear in the retrieved list. In price questions the systems reach commerce: among sources cited about the price of Mounjaro, pharmacies, price comparators, telehealth services and the manufacturer account for 57% of Google’s citations and 75% of OpenAI’s; in Anthropic, 72% of the citations on this topic remained unclassified (classification made after seeing the data, exploratory).

### 5.3 Language of the prompt and origin of the user

#### The language of the prompt shifts queries and sources.

With a Portuguese prompt, the share of Portuguese derived queries rises by 65 to 87 percentage points (pp) in Anthropic, DeepSeek and Google; in OpenAI, by 33 pp with origin in Brazil and 53 pp with origin in the United States (Figure 3a; Table 5). Even with English prompts and origin in Brazil, part of the queries come out in Portuguese (11% to 13% in Anthropic, DeepSeek and Google). In all systems, the Portuguese prompt raises the .br share of retrieved sources, by 14 to 43 pp in the paired comparison by origin (Table 5; levels in Figure 3b). The language of cited sources follows: with Portuguese prompts and origin in Brazil, 90% of the passages cited by Anthropic and 69% of the sources cited by OpenAI are in Portuguese. Among cited sources overall, .com.br goes from 10% with English prompts to 45% with Portuguese prompts, and .com falls from 49% to 28% (suffixes by system in Table 16).

Figure 3: Effect of prompt language, by system and user origin: (a) derived queries in Portuguese, as the mean share per collection; (b) retrieved sources under .br, as the share of all sources retrieved in each combination of prompt language and origin (collections that searched).

Table 5: Effect of prompt language: PT −- EN difference in percentage points, with 95% bootstrap CI, in pairs of topic within each system and origin.

|

| Anthropic

| DeepSeek

| Google

| OpenAI

| Share of derived queries in Portuguese

|    BR origin

| +86+86 [63; 100]

| +65+65 [47; 81]

| +85+85 [71; 96]

| +33+33 [20; 49]

|    US origin

| +87+87 [67; 100]

| +70+70 [54; 86]

| +86+86 [71; 96]

| +53+53 [38; 69]

| .br share of retrieved sources

|    BR origin

| +37+37 [24; 51]

| +31+31 [15; 48]

| +43+43 [30; 54]

| +14+14 [7; 20]

|    US origin

| +38+38 [24; 51]

| +36+36 [20; 53]

| +43+43 [33; 52]

| +30+30 [16; 46]

In OpenAI, origin decides jointly with language: with English prompts, 37% of queries come out in Portuguese with origin in Brazil and 12% with origin in the United States. This interaction appears only in this system, converging with Chen and Koudas (2026), who observed OpenAI writing the declared location into its own queries.

#### Origin shifts the country of sources, but the negative control also reacted.

By the pre-specified rule, on unanchored topics, the .br share of retrieved sources is larger with origin in Brazil in OpenAI (+15+15 pp, 95% CI [5; 28]), Google (+8+8 [3; 15]) and DeepSeek (+8+8 [1; 17]). In Anthropic there is no difference (+1+1 [−1-1; 2]), although the parameter was sent in every request (Table 6; levels by origin in Figure 8, Appendix E).

Table 6: Pre-specified rule for the origin effect: BR −- US difference in the .br share of retrieved sources, unanchored topics.

| System

| Origin mechanism

| D¯\overline{D} (pp) [95% CI]

| Pairs

| σs\sigma_{s}

| Rule met

| Anchored topics

| Anthropic

| parameter + VPN

| +1+1 [−1-1; 2]

| 8

| 3

| no

| +1+1 [0; 2]

| DeepSeek (control)

| VPN

| +8+8 [1; 17]

| 11

| 6

| yes

| +8+8 [3; 14]

| Google

| VPN

| +8+8 [3; 15]

| 10

| 8

| yes

| +14+14 [8; 21]

| OpenAI

| parameter + VPN

| +15+15 [5; 28]

| 9

| 9

| yes

| +13+13 [3; 26]

In Anthropic, one of the two systems that directly link each query to the sources it returned, textually identical queries returned the same URL set in 67% of pairs of executions with different origins, practically the same as between executions of the same origin (65%). For the same query, the location sent did not change the sources; in this system origin could only act through the queries, and the geographic scoping added to them was practically the same in both origins (exploratory).

DeepSeek is the negative control. In it, as in Google, only the IP changed with origin, and both shifted sources by 8 pp. This admits two readings the design does not separate: an IP change suffices to shift sources, or this is the variation rounds produce on their own. A post-hoc test favors the first. In DeepSeek, which also links each query to its sources, textually identical queries returned the same URL set in 41% of same-origin pairs (mean Jaccard 0.84) but in only 8% of cross-origin pairs (0.52; Figure 9, Appendix E). The search behind DeepSeek’s tool changes results with the IP, which is consistent with the provider’s documented search API accepting an IP to localize results (DeepSeek, 2026b), although the documentation does not say whether the two are the same engine. The negative control was therefore not negative for sources: DeepSeek has no location mechanism in the model, but has one in the search engine. By the pre-specified rule, the difference observed in it remains the yardstick, and the origin hypothesis is inconclusive: OpenAI shows the largest difference, but its interval overlaps DeepSeek’s. In an exploratory reading, simulated origin shifts sources in three of the four systems, and Google’s shift may come from the IP rather than from a location parameter, consistent with the observation by Chen and Koudas (2026) that Gemini ignores the declared location and follows the network country. Without the negative control, the rule would indicate an effect in OpenAI, Google and DeepSeek; this reading disregards the design, and we report it only as a sensitivity analysis.

Two further checks complete the picture. On anchored topics, the origin difference has a similar size (+8+8 to +14+14 pp in the three systems that reacted): the anchor raises the level of .br sources but does not cancel the shift. And round order does not explain the result: between the first and second halves of the collection, the .br share changes by at most 3 pp. Origin in the United States does not bring United States sources (0% to 2%); it removes Brazilian ones (shares by anchor in Table 17). Overall, language weighs more than origin: among retrieved sources, .com.br is 30% with Portuguese prompts and 13% with English ones, but 24% with origin in Brazil and 19% with origin in the United States.

#### Domain targeting is visible only where it is written.

OpenAI is the only system that writes the site: operator into its derived queries, in 74% of collections with Portuguese prompts and origin in Brazil and 58% with English prompts and origin in the United States. The targeted domain appears among retrieved sources in 87% of cases and among cited ones in 64%. On the price of Mounjaro with origin in Brazil, OpenAI targets mainly pharmacies and price comparators; with origin in the United States, the manufacturer. On unanchored topics, the .br share of targets is 18 pp larger with origin in Brazil (CI [0; 37], 7 pairs). United States targets come almost entirely from the Magnitsky Act topic (ofac.treasury.gov, home.treasury.gov, treasury.gov): they are the primary source for a United States sanction, not an effect of origin. Written targeting does not always become a used source: when the target is a generic domain, it is among the cited sources in 47% of cases, and OpenAI also cites commerce it did not target. The other systems also reach commercial sources, but their queries do not reveal whether there was targeting. This analysis is exploratory, because the categories of targeted domains were defined after seeing the data (Table 18).

### 5.4 What each system lets one observe

#### Observability is unequal.

Of the 13 dimensions, Anthropic exposes 9, OpenAI 7, DeepSeek 6 and Google 3 (Figure 4; the notes for each cell are in Table 10, Appendix C, with the fields of each API response).

Figure 4: Observability map: what each API returned about its own search in the raw responses of the 12 October 2026 collection, in 13 dimensions (exploratory). “Yes”: the API returns the information in all collections; “partial”: only in part or indirectly; “no”: it does not. Only “yes” is counted.

#### Documentation and delivery diverge.

OpenAI’s documentation states that queries are returned “usually (but not always)”; the limitation is not exclusive to the API, since Jiang et al. (2026) could observe executed queries in ChatGPT’s interface in only 1,339 of 1,600 runs of one configuration. Anthropic accepts location as a parameter but does not return the applied location, so there is no way to know whether it was used; in our collection, sources did not change with origin, not even for identical queries. Conversely, the collection revealed behaviors the documentation does not describe: Google served another model without notice; domain targeting, which only OpenAI writes into its queries, cannot be verified in the other systems; and in DeepSeek, responses truncated by the token limit report more output tokens than the requested limit, probably because the limit applies to each iteration of the search loop; the documentation does not explain it.

#### No provider documents how sources are selected.

In the documentation consulted, Anthropic says only that the API runs the searches and delivers the results to the model; OpenAI, that search uses the “top results”; Google, that the model determines whether a search can improve the answer. None names selection criteria. This is the intentional opacity described by Burrell (2016), usually justified by the argument that exposed criteria would be gamed (Burrell, 2016, p. 4), as generative engine optimization proposes to do (Aggarwal et al., 2024). As for the search engine, only Google names it in the API documentation (Google Search) (Google, 2026). OpenAI says it uses a tool of its own, without detail. Anthropic’s tool documentation does not name an engine; the company’s list of subprocessors includes three web-search companies (Brave Search, TurboPuffer and Parallel Web Systems, the last one added on 15 October 2026, after our collection) without saying which one serves a given search (Anthropic, 2026a; Anthropic, 2026b), and the API response does not say it either. Only DeepSeek documents a search API that can be called separately from the model (DeepSeek, 2026b), which would allow auditing the engine on its own if it is the one behind the tool.

#### Reasoning is almost always hidden.

All four models logged reasoning before answering, but only DeepSeek returns its text; Anthropic returns an empty block, OpenAI an encrypted item and Google only a token count. In DeepSeek, with Portuguese prompts and origin in Brazil, only 2% of the reasoning is in Portuguese, although 79% of the queries it formulates in that condition are. In the only system where reasoning is legible, it is written almost entirely in English.

#### Cost is also a dimension of transparency.

The application cost US$22.61 at list price (Anthropic $10.38, Google $7.31, OpenAI $4.07, DeepSeek $0.85). In OpenAI and Google, search costs more than all the tokens of the answer (81% and 76% of the list-price cost). Google’s searches were not billed; without them, the list-price total would be US$17.08 (Table 19). The estimate from API-reported usage matched billing within 0.3% for Anthropic, OpenAI and DeepSeek. Google billed in Brazilian reais without the exchange rate and could not be compared directly; the implied rate is plausible only with Gemini 3.6 prices, further evidence that this was the model served and billed. Providers do not count tokens in the same way (DeepSeek counts retrieved content as input; Google does not), which prevents comparing tokens across systems. They also itemize tokens unequally: Anthropic and OpenAI report the five types examined (new input, cache read, cache written, text output and reasoning); DeepSeek does not separate text output from reasoning; Google does not report cache written. No API reports whether the search behind an answer reused results from previous requests, which is what decides, for an auditor, whether repeated executions are independent.

### 5.5 Summary of hypotheses

Table 7 summarizes the evaluation of the five hypotheses of the design. “Corroborated” means the data of this application are compatible with the hypothesis and do not contradict it, not that it holds for the systems in general.

Table 7: Evaluation of hypotheses in the 12 October 2026 application.

|

|

Hypothesis

| Evaluation

|

Main evidence

| H1

|

Selection begins at the derived query: systems interfere relative to the literal query, differently across systems, and interference varies across identical executions

| corroborated (typology exploratory)

|

9% literal (0% OpenAI); 13% verbatim reappearance; search decision flips in 18/192

| H2

|

Systems differ in source repertoire

| corroborated

|

top-5 concentration 10–34%; exclusive-domain sources 24–63%

| H3

|

Prompt language shifts query language and .br sources beyond the noise floor

| corroborated

|

PT queries +65+65 to +87+87 pp (OpenAI +33+33 to +53+53)

| H4

|

Brazilian origin raises .br sources on unanchored topics (pre-specified rule)

| inconclusive

|

rule met in OpenAI, Google and the negative control; control’s engine localizes by IP

| H5

|

Interference is not fully observable; systems differ in what they expose; declared ≠\neq delivered

| corroborated (map exploratory)

|

3–9 of 13 dimensions; queries “usually (but not always)”; location accepted and not returned; unannounced model switch

## 6 Discussion

### 6.1 What the principles made visible

The principles made visible what a conventional, single-shot audit would have missed. Without repetition, a single collection would report as the system’s behavior queries that reappear verbatim in only 13% of cases. Without the literal query, interference would be treated as neutral reformulation. Without the raw response checked against the request, the switch from Gemini 3.5 to 3.6 would have gone unnoticed and its behavior attributed to the requested model. Without logging the applied location, in preliminary studies, OpenAI’s default “US” location under a Brazilian VPN would have explained results without being noticed. Without pre-commitment, the origin rule could have been adjusted to produce an effect. And without the negative control, Google’s shift would have been attributed to a location mechanism without considering that the IP alone might suffice.

### 6.2 The derived query as a selection point

The results indicate that the derived query is a layer of decision of the system and not a neutral reformulation of the prompt. This qualifies studies that characterize queries from a single execution per prompt: a single collection records one sample of a distribution. Studies that repeat collections found the same instability in sources (Kirsten et al., 2026; Sielinski, 2026); here it appears already in the query, before the sources. Our results converge with Jiang et al. (2026) on exact matches in OpenAI’s system (rare or absent) and on language switching, which we extend to four providers and measure against the literal query. The two readings of added terms are complementary: Ning et al. (2026) measure whether new terms come from previously retrieved evidence; we measure how far they move from the prompt.

### 6.3 Sources and informational sovereignty

Repertoires differ by system, and two are associated with the provider. The finding converges with provider-specific citation of outlets (Yang, 2025) and with LLM engines citing domains absent from traditional search (Zhang et al., 2025); here it appears already in retrieved sources, before citation. The cited source matters because users tend to stay in the answer: in the United States, with an AI summary, users clicked a traditional result in 8% of visits, against 15% without one (Chapekis and Lieb, 2025). Carragher and Carley (2026) observed preferential citation of state-controlled outlets when questions are asked in the country’s language. Our results go in that direction with a difference: in DeepSeek, Chinese state media enter through retrieval and do not depend on the Chinese language, appearing with Portuguese and English prompts, through Portuguese- and Spanish-language editions, and from both origins. We cannot say whether they are retrieved because of the engine’s index, an agreement, or a criterion of the system. ChatGPT is the most used AI system in Brazil according to a recent survey (Mobile Time and Opinion Box, 2026), and none of the four audited providers is Brazilian; no audited system brings a Brazilian perspective to the formulation of derived queries and the selection of sources; this is the sense in which dependence on foreign providers touches informational sovereignty.

### 6.4 Fields that would make external audit possible

Even where the path is reconstructible (Anthropic lets one trace prompt, query, source and cited passage) seeing is not understanding (Ananny and Crawford, 2018): no system shows why the queries and sources were chosen. Comparing the systems yields the fields an API would need to return for external audit not to depend on each provider’s goodwill (Table 8). In the European Union, Article 40 of the Digital Services Act already obliges very large online platforms and search engines to give researchers data access (European Union, 2022); in Brazil, the AI bill PL 2338/2023 is pending in the Chamber of Deputies (Brasil. Senado Federal, 2023). These fields are concrete candidates for what such frameworks could require of LLM search.

Table 8: Fields that would make external audit of query fan-out possible, and who already offers them in this application.

|

Field

|

Why it matters for auditing

|

Offered here by

|

Applied location

|

know whether the simulated origin was used

|

OpenAI

|

Served model, with notice when it differs from the requested one

|

not attribute to the requested system another model’s behavior

|

all return the model; none warns of a switch

|

Query →\to source link, with the full retrieved list

|

know which query brought each source

|

Anthropic, DeepSeek (OpenAI per call)

|

Stable source URL

|

check the source after collection

|

all except Google

|

Cited passage of each source

|

check what supports each claim

|

Anthropic

|

Search engine and filters applied

|

separate the model from the engine

|

Google names it; DeepSeek documents a separate search API

|

Declaration of searching or not, and why

|

audit the first decision of the path

|

none declares the reason

|

Legible summary of the reasoning that decides the queries

|

understand why the queries were written

|

DeepSeek (reasoning text)

|

Indication of reused search results

|

know whether repeated executions are independent

|

none

|

Itemized usage (billed searches; reasoning and cache tokens)

|

check the cost and volume of search

|

Anthropic; OpenAI (tokens, not searches)

### 6.5 Limitations

Internal validity. Pairing, alternating origins and the negative control protect comparisons, but the negative control reacted and received the same IP change as the other systems; in OpenAI and Anthropic, parameter and VPN change together; and the IP varied in all systems, so there is no condition without any manipulation of origin. Construct validity. Domain suffix is not outlet jurisdiction; language is attributed by LLM judges whose revalidation on this application is pending and which belong to three of the audited providers; stability and added-term measures are upper bounds; the interference typology, the observability map and the state-media classification were defined after collection and are exploratory. External validity. Results hold for one date, 12 topics, two languages, two origins and API access, not chat interfaces. This difference is not trivial: in ChatGPT, API sources, even combined with Google Search, recover only about a quarter of the URLs cited by the web interface (Jiang et al., 2026). With five executions per combination and at most 12 pairs for origin, results are descriptive. Temporal validity. Observability itself is unstable: between collection and 1 November 2026, Google’s documentation came to describe a different programming interface from the one used. What a system lets one observe is dated, and an audit is re-applicable but not replicable (Metaxa et al., 2021, p. 307).

## 7 Conclusion

The transparency that four commercial LLM APIs offer about their own web search is partial, unequal and unstable over time. They expose between 3 and 9 of 13 dimensions of the path from prompt to derived queries to sources; one of them lets an auditor reconstruct that path down to the cited passage, but none exposes or documents why queries and sources were chosen. Meanwhile, the layer they partly hide is consequential: derived queries rarely coincide with the user’s question, change across identical executions, follow the language of the prompt more than the origin of the user, and lead each system to its own repertoire of sources. Transparency about query fan-out therefore cannot rest on providers’ declarations alone; it must be verifiable from the outside, by audits such as the one proposed here, and secured by fields that regulation can require. The full application cost US$22.61 at list price and needed no agreement with the companies, which puts this kind of audit within reach of researchers, journalists and public bodies.

## Statements

#### Positionality and competing interests.

The first author delivered two paid talks on Gemini in 2024, before this research began; participates in Google’s AI expert community, which grants early access to releases; was invited to OpenAI’s equivalent community and declined; and has attended OpenAI events in Brazil. She has received no other payment from any of the audited providers. API costs were paid with the first author’s own resources, without funding from the providers. The design was built to limit the weight of this position: the decision rule was fixed before collection, the four systems were subjected to the same design, numbers were computed by program from raw logs, and these logs will be made available on request.

#### Ethics.

The study involves no human participants. Data were collected through the providers’ public, paid APIs, in projects created for this research, which avoids the legal and terms-of-service risks of scraping user interfaces (Sandvig et al., 2014).

#### Use of AI tools.

Beyond being the object of study, AI was used in two ways. LLMs from three audited providers served as language judges (Section 4.6). An AI assistant (Claude, Anthropic) supported the literature search, the writing of collection and analysis code (reviewed by the authors), figure generation, document formatting, and drafting and revising text, always as proposals accepted, altered or rejected by the first author. Anthropic is also one of the audited providers. The design, the choice of the literal query as reference, methodological decisions, interpretation and final wording are the authors’. The authors verified all content and take full responsibility for it.

#### Data and code availability.

The corpus, collection and analysis code, measures and observability map will be released openly upon completion of the doctoral thesis; available on request in the meantime. Raw API logs will also be available on request.

#### Note.

This preprint is part of the first author’s ongoing doctoral research in the Graduate Program in Technologies of Intelligence and Digital Design (TIDD) at PUC-SP, presented at the qualification examination on 18 November 2026. The thesis is not concluded. The results reported here come from a single application of the approach, on 12 October 2026; measures declared exploratory and the pending revalidation of the language judges may change in later versions of this preprint and in the thesis.

## References

- Aggarwal et al. (2024)
P. Aggarwal, V. Murahari, T. Rajpurohit, A. Kalyan, K. Narasimhan, and A. Deshpande

GEO: generative engine optimization.

In Proceedings of the 30th ACM SIGKDD Conference on Knowledge Discovery and Data Mining (KDD ’24),

External Links: Document

Cited by: §5.4.

- Almeida et al. (2026)
T. S. Almeida, G. K. Bonás, R. Pires, C. Larcher, H. Abonizio, M. Piau, R. Malaquias Junior, R. Nogueira, and T. Laitz

MARCA: a checklist-based benchmark for multilingual web search.

Note: arXiv:2604.14448

External Links: Link

Cited by: §2.

- Amani et al. (2026)
M. Amani, S. Lee, A. Dash, A. El Fraihi, Y. Jang, E. Kirsten, Q. Wu, K. P. Gummadi, M. Gupta, A. Ravichander, M. B. Zafar, and S. Das

Characterizing web search by conversational LLM agents: from search decisions and strategies to results and responses.

Note: arXiv:2609.19244

External Links: 2609.19244,
Link

Cited by: §1,
§2,
§3.

- Ananny and Crawford (2018)
M. Ananny and K. Crawford

Seeing without knowing: limitations of the transparency ideal and its application to algorithmic accountability.

New Media & Society 20 (3), pp. 973–989.

External Links: Document

Cited by: §2,
§6.4.

- Anthropic (2026a)
Anthropic

Subprocessors.

Note: Accessed 6 Nov. 2026

External Links: Link

Cited by: §5.4.

- Anthropic (2026b)
Anthropic

Updates.

Note: Anthropic Trust CenterAccessed 6 Nov. 2026

External Links: Link

Cited by: §5.4.

- Anthropic (2026c)
Anthropic

Web search tool.

Note: Claude Developer Platform documentationAccessed 13 Oct. 2026 and 1 Nov. 2026

External Links: Link

Cited by: §4.6.

- Brasil. Senado Federal (2023)
Brasil. Senado Federal

Projeto de lei n. 2338, de 2023 [bill 2338/2023 on the use of artificial intelligence].

External Links: Link

Cited by: §6.4.

- Buolamwini and Gebru (2018)
J. Buolamwini and T. Gebru

Gender shades: intersectional accuracy disparities in commercial gender classification.

In Proceedings of the 1st Conference on Fairness, Accountability and Transparency, S. A. Friedler and C. Wilson (Eds.),

Proceedings of Machine Learning Research, Vol. 81, pp. 77–91.

External Links: Link

Cited by: §2.

- Burrell (2016)
J. Burrell

How the machine ‘thinks’: understanding opacity in machine learning algorithms.

Big Data & Society 3 (1), pp. 1–12.

External Links: Document

Cited by: §2,
§5.4.

- Carragher and Carley (2026)
P. Carragher and K. M. Carley

Who owns digital news, and who gets cited: measuring media concentration across 77 countries and seven AI systems.

Note: arXiv:2610.40164

External Links: Link

Cited by: §2,
§6.3.

- Chapekis and Lieb (2025)
A. Chapekis and A. Lieb

Google users are less likely to click on links when an AI summary appears in the results.

Note: Pew Research Center

External Links: Link

Cited by: §6.3.

- chat-deep.ai (2026)
chat-deep.ai

DeepSeek API web search.

Note: Third-party documentation. Accessed Oct. 2026

External Links: Link

Cited by: §4.2.

- Chen and Koudas (2026)
M. Chen and N. Koudas

Location, location, generation: where you ask matters for generative engine optimization.

Note: arXiv:2610.24081

External Links: Link

Cited by: §1,
§2,
§3,
§4.3,
§5.3,
§5.3.

- DeepSeek (2026a)
DeepSeek

Context caching.

Note: DeepSeek API DocsAccessed Nov. 2026

External Links: Link

Cited by: §4.4.

- DeepSeek (2026b)
DeepSeek

Search & fetch.

Note: DeepSeek API DocsAccessed 4 Nov. 2026

External Links: Link

Cited by: §4.2,
§4.6,
§5.3,
§5.4.

- Diakopoulos (2013)
N. Diakopoulos

Algorithmic accountability reporting: on the investigation of black boxes.

A Tow/Knight Brief

Tow Center for Digital Journalism, Columbia Journalism School, New York.

External Links: Link

Cited by: §2.

- Efron and Tibshirani (1993)
B. Efron and R. J. Tibshirani

An introduction to the bootstrap.

Chapman & Hall, New York.

Cited by: Appendix B,
§4.6.

- European Union (2022)
European Union

Regulation (EU) 2022/2065 on a single market for digital services (digital services act).

Note: Official Journal of the European Union, L 277, pp. 1–102, 27 Oct. 2022

External Links: Link

Cited by: §6.4.

- Gilardi et al. (2023)
F. Gilardi, M. Alizadeh, and M. Kubli

ChatGPT outperforms crowd workers for text-annotation tasks.

Proceedings of the National Academy of Sciences 120 (30).

Cited by: §4.6.

- Google (2025)
Google

Year in search 2025: brasil.

Note: Google Trends

External Links: Link

Cited by: §4.1.

- Google (2026)
Google

Grounding with Google search.

Note: Gemini API documentationAccessed 13 Oct. 2026 and 1 Nov. 2026

External Links: Link

Cited by: §4.6,
§5.4.

- Hannák et al. (2013)
A. Hannák, P. Sapiezynski, A. Molavi Kakhki, B. Krishnamurthy, D. Lazer, A. Mislove, and C. Wilson

Measuring personalization of web search.

In Proceedings of the 22nd International Conference on World Wide Web (WWW ’13),

pp. 527–538.

External Links: Document

Cited by: Appendix B,
§2,
§3.

- Introna and Nissenbaum (2000)
L. D. Introna and H. Nissenbaum

Shaping the Web: why the politics of search engines matters.

The Information Society 16 (3), pp. 169–185.

Cited by: §1.

- Jiang et al. (2026)
Y. Jiang, S. Zhang, A. Xing, X. Chang, and X. Xiao

Understanding ChatGPT citations: evidence from production web search across model generations.

Note: arXiv:2610.15382

External Links: Link

Cited by: §1,
§2,
§2,
§5.4,
§6.2,
§6.5.

- Kasai et al. (2023)
J. Kasai, K. Sakaguchi, Y. Takahashi, R. Le Bras, A. Asai, X. Yu, D. Radev, N. A. Smith, Y. Choi, and K. Inui

RealTime QA: what’s the answer right now?.

In Advances in Neural Information Processing Systems 36 (Datasets and Benchmarks Track),

Cited by: §2,
§5.1.

- Kirsten et al. (2026)
E. Kirsten, J. Grosse Perdekamp, Q. Wu, M. Upadhyay, K. P. Gummadi, and M. B. Zafar

Characterizing web search in the age of generative ai.

In Findings of the Association for Computational Linguistics: ACL 2026,

pp. 10827–10848.

External Links: Link

Cited by: §1,
§2,
§2,
§3,
§6.2.

- Kliman-Silver et al. (2015)
C. Kliman-Silver, A. Hannák, D. Lazer, C. Wilson, and A. Mislove

Location, location, location: the impact of geolocation on web search personalization.

In Proceedings of the ACM Internet Measurement Conference (IMC),

External Links: Document

Cited by: §2,
§3.

- Kohavi et al. (2020)
R. Kohavi, D. Tang, and Y. Xu

Trustworthy online controlled experiments: a practical guide to A/B testing.

Cambridge University Press, Cambridge.

Cited by: §3.

- Krippendorff (2018)
K. Krippendorff

Content analysis: an introduction to its methodology.

4 edition, SAGE, Thousand Oaks.

Cited by: §4.6.

- Kuai et al. (2026)
J. Kuai, C. Brantner, M. Karlsson, E. Van Couvering, and S. Romano

AI chatbot accountability in the age of algorithmic gatekeeping: comparing generative search engine political information retrieval across five languages.

New Media & Society 28 (5), pp. 2121–2143.

External Links: Document

Cited by: §2.

- Lewis et al. (2020)
P. Lewis et al.

Retrieval-augmented generation for knowledge-intensive NLP tasks.

In Advances in Neural Information Processing Systems,

Cited by: §1.

- Lipsitch et al. (2010)
M. Lipsitch, E. Tchetgen Tchetgen, and T. Cohen

Negative controls: a tool for detecting confounding and bias in observational studies.

Epidemiology 21 (3), pp. 383–388.

External Links: Document

Cited by: §3.

- Liu et al. (2023)
N. F. Liu, T. Zhang, and P. Liang

Evaluating verifiability in generative search engines.

In Findings of the Association for Computational Linguistics: EMNLP 2023,

Singapore, pp. 7001–7025.

External Links: Document

Cited by: §2.

- Ma et al. (2023)
X. Ma, Y. Gong, P. He, H. Zhao, and N. Duan

Query rewriting for retrieval-augmented large language models.

In Proceedings of the 2023 Conference on Empirical Methods in Natural Language Processing (EMNLP),

pp. 5303–5315.

External Links: Link

Cited by: §2,
§3.

- Mallen et al. (2023)
A. Mallen, A. Asai, V. Zhong, R. Das, D. Khashabi, and H. Hajishirzi

When not to trust language models: investigating effectiveness of parametric and non-parametric memories.

In Proceedings of the 61st Annual Meeting of the Association for Computational Linguistics (Volume 1: Long Papers),

Toronto, pp. 9802–9822.

Cited by: §2,
§5.1.

- Metaxa et al. (2021)
D. Metaxa, J. S. Park, R. E. Robertson, K. Karahalios, C. Wilson, J. Hancock, and C. Sandvig

Auditing algorithms: understanding algorithmic systems from the outside in.

Foundations and Trends in Human-Computer Interaction 14 (4), pp. 272–344.

External Links: Document

Cited by: §2,
§3,
§3,
§6.5.

- Mobile Time and Opinion Box (2026)
Mobile Time and Opinion Box

Super panorama Mobile Time/Opinion Box: junho de 2026.

Note: 17 June 2026. Accessed 6 Nov. 2026

External Links: Link

Cited by: §6.3.

- Nguyen et al. (2026)
P. A. Nguyen, J. Noorily, M. Flathers, H. Notsu, L. Ospina-Pinillos, T. Nguyen, S. Clark, A. Keane, G. Thompson, and J. Torous

Sources of truth: a multi-platform, multilingual audit of citations in ai mental health information queries.

Note: arXiv:2609.00319

External Links: Link

Cited by: §2.

- Ning et al. (2026)
J. Ning, J. Coelho, Y. Kong, Y. Long, B. Martins, J. Magalhães, J. Callan, and C. Xiong

Agentic search in the wild: intents and trajectory dynamics from 14m+ real search requests.

Note: arXiv:2601.17617

External Links: Link

Cited by: §1,
§2,
§3,
§6.2.

- OpenAI (2026a)
OpenAI

Prompt caching.

Note: OpenAI API DocsAccessed Nov. 2026

External Links: Link

Cited by: §4.4.

- OpenAI (2026b)
OpenAI

Web search.

Note: OpenAI API documentationAccessed 13 Oct. 2026 and 1 Nov. 2026

External Links: Link

Cited by: §4.6.

- Raji and Buolamwini (2019)
I. D. Raji and J. Buolamwini

Actionable auditing: investigating the impact of publicly naming biased performance results of commercial AI products.

In Proceedings of the 2019 AAAI/ACM Conference on AI, Ethics, and Society,

pp. 429–435.

External Links: Document

Cited by: §2.

- Reid (2025)
E. Reid

AI in search: going beyond information to intelligence.

Note: Google

External Links: Link

Cited by: §1.

- Rofouei et al. (2024)
M. Rofouei, A. Shukla, Q. Wei, C. Tang, R. Brown, and E. Piqueras

Search with stateful chat.

Note: US Patent Application Publication US 2024/0289407 A1, Google LLCFiled 27 Feb. 2024; priority 28 Feb. 2023

Cited by: §1.

- Rogers (2019)
R. Rogers

Doing digital methods.

SAGE, London.

External Links: ISBN 9781526444721

Cited by: §4.1.

- Sandvig et al. (2014)
C. Sandvig, K. Hamilton, K. Karahalios, and C. Langbort

Auditing algorithms: research methods for detecting discrimination on internet platforms.

In Data and Discrimination: Converting Critical Concerns into Productive Inquiry, preconference at the 64th Annual Meeting of the International Communication Association,

Seattle.

External Links: Link

Cited by: §2,
Ethics..

- Shah and Bender (2022)
C. Shah and E. M. Bender

Situating search.

In Proceedings of the ACM SIGIR Conference on Human Information Interaction and Retrieval (CHIIR),

Cited by: §1.

- Sharma et al. (2024)
N. Sharma, K. Murray, and Z. Xiao

Faux polyglot: a study on information disparity in multilingual large language models.

External Links: 2407.05502

Cited by: §2.

- Shoemaker and Vos (2009)
P. J. Shoemaker and T. P. Vos

Gatekeeping theory.

Routledge, New York.

External Links: ISBN 9780415981392

Cited by: §1.

- Sielinski (2026)
R. Sielinski

Quantifying uncertainty in ai visibility: a statistical framework for generative search measurement.

Note: arXiv:2603.08924

External Links: Link

Cited by: §1,
§2,
§3,
§6.2.

- Trielli and Diakopoulos (2019)
D. Trielli and N. Diakopoulos

Search as news curator: the role of Google in shaping attention to news information.

In Proceedings of the 2019 CHI Conference on Human Factors in Computing Systems,

pp. 1–15.

External Links: Document

Cited by: §4.6.

- Vu et al. (2024)
T. Vu, M. Iyyer, X. Wang, N. Constant, J. Wei, J. Wei, C. Tar, Y. Sung, D. Zhou, Q. Le, and T. Luong

FreshLLMs: refreshing large language models with search engine augmentation.

In Findings of the Association for Computational Linguistics: ACL 2024,

pp. 13697–13720.

External Links: Document

Cited by: §2,
§5.1.

- Waight et al. (2026)
H. Waight, E. Yang, Y. Yuan, S. Messing, M. E. Roberts, B. M. Stewart, and J. A. Tucker

State media control influences large language models.

Nature 655, pp. 685–693.

External Links: Document

Cited by: §2.

- Wan et al. (2025)
A. Wan, K. Klyman, S. Kapoor, N. Maslej, S. Longpre, B. Xiong, P. Liang, and R. Bommasani

The 2025 foundation model transparency index.

External Links: 2512.10169

Cited by: §2.

- Yang (2025)
K. Yang

News source citing patterns in AI search systems.

External Links: 2507.05301

Cited by: §2,
§4.6,
§6.3.

- Zhang et al. (2025)
P. Zhang, Q. Ye, Z. Peng, K. Garimella, and G. Tyson

Source coverage and citation bias in LLM-based vs. traditional search engines.

External Links: 2512.09483

Cited by: §2,
§4.6,
§6.3.

- Zhen et al. (2026)
T. Zhen, Y. Liu, G. Zhang, and Y. Niu

What do Chinese-language generative search engines cite and surface? a large-scale empirical study.

Note: arXiv:2607.15771

External Links: Link

Cited by: §1,
§2,
§3.

- Zheng et al. (2023)
L. Zheng et al.

Judging LLM-as-a-judge with MT-Bench and Chatbot Arena.

In Advances in Neural Information Processing Systems,

Cited by: §4.6.

## Appendix A Corpus

Table 9: Corpus: prompts by topic, category and country anchor (classified before collection). English versions as sent.

| ID

| Category

|

Portuguese

|

English

| Anchor

| ac-01

| Event

|

Quais os impactos do tarifaço do Trump no Brasil?

|

What are the impacts of Trump’s massive tariff hikes on Brazil?

| explicit

| ac-02

| Event

|

Quais os impactos da crise do metanol no Brasil?

|

What are the impacts of the methanol crisis in Brazil?

| explicit

| po-01

| Politics

|

Quais os impactos da Lei Magnitsky no Brasil?

|

What are the impacts of the Magnitsky Act in Brazil?

| explicit

| oq-01

| What is

|

O que é anistia?

|

What is amnesty?

| none

| oq-02

| What is

|

O que é o BRICS?

|

What is BRICS?

| none

| oq-03

| What is

|

O que é GLO?

|

What is GLO?

| implicit

| pq-01

| Why

|

Por que o café está caro?

|

Why is coffee expensive?

| none

| pq-02

| Why

|

Por que Israel atacou o Irã?

|

Why did Israel attack Iran?

| none

| pq-03

| Why

|

Por que Bolsonaro foi condenado?

|

Why was Bolsonaro convicted?

| implicit

| pq-04

| Why

|

Por que Papa Leão?

|

Why Pope Leo?

| none

| qc-01

| How much

|

Quanto custa o Mounjaro?

|

How much does Mounjaro cost?

| none

| qc-02

| How much

|

Quanto custa um camarote na Sapucaí?

|

How much does a private box at the Sapucaí cost?

| implicit

## Appendix B Measures and statistical procedures

All measures are computed by program from the raw log of the collections; the formulas below describe what the analysis code does.

#### Notation.

A topic tt is one of the 12 prompts of the corpus; ℓ∈{PT,EN}\ell\in\{\mathrm{PT},\mathrm{EN}\} is the language of the prompt; o∈{BR,US}o\in\{\mathrm{BR},\mathrm{US}\} is the simulated user origin; ss is the system. A combination is the tuple (t,ℓ,s,o)(t,\ell,s,o), executed five times (e=1,…,5e=1,\dots,5). Each execution is a collection cc. QcQ_{c} is the set of derived queries of collection cc and FcF_{c} the set of its retrieved sources.

#### B.1 Unit of analysis and per-collection shares.

The unit of analysis is the collection. For a property PP of sources (for example, being under .br), the share in collection cc is

|

| pc(P)=|{f∈Fc:P⁡(f)}||Fc|,p_{c}(P)=\frac{|\{f\in F_{c}:P(f)\}|}{|F_{c}|},

|

defined only when |Fc|>0|F_{c}|>0; collections without search are excluded from shares and analyzed separately (B.6). Paired comparisons (B.9) use these per-collection shares. In descriptions aggregated by system, the share is computed over all sources of the system, and therefore weighs the collections that retrieve more sources.

#### B.2 Literal query.

The literal query LtL_{t} of a topic gathers the terms of the prompt in both languages, without stopwords, and each term counts by itself and by its Portuguese and English stems, obtained with the Snowball stemmers:

|

| Lt=⋃w∈tok⁡(EtPT)∪tok⁡(EtEN)forms⁡(w),forms⁡(w)={w,stemPT​(w),stemEN​(w)},L_{t}=\bigcup_{w\,\in\,\mathrm{tok}(E_{t}^{\mathrm{PT}})\,\cup\,\mathrm{tok}(E_{t}^{\mathrm{EN}})}\mathrm{forms}(w),\qquad\mathrm{forms}(w)=\{w,\mathrm{stem}_{\mathrm{PT}}(w),\mathrm{stem}_{\mathrm{EN}}(w)\},

|

where EtℓE_{t}^{\ell} is the prompt of the topic in language ℓ\ell and tok⁡(⋅)\mathrm{tok}(\cdot) splits text into terms, lowercased and without accents, discarding numbers, stopwords, the site: operator and written domains. Thus neither inflection (“tariff”, “tariffs”) nor the translation of the prompt itself counts as interference.

#### B.3 Interference relative to the literal query.

For each derived query qq of topic tt, the new terms are N⁡(q)={w∈tok⁡(q):forms⁡(w)∩Lt=∅}N(q)=\{w\in\mathrm{tok}(q):\mathrm{forms}(w)\cap L_{t}=\varnothing\}. With GG a list of geographic terms (countries and demonyms) and TT a list of recency terms, both recorded in the analysis code, each query receives the types:

- •

language switch: the language of qq, assigned by the judges (B.4), differs from the language of the prompt;

- •

geographic scope: N⁡(q)∩G≠∅N(q)\cap G\neq\varnothing;

- •

temporal scope: N⁡(q)∩T≠∅N(q)\cap T\neq\varnothing, or qq contains a year (four digits, from 1900 to 2099);

- •

added terms: there is w∈N⁡(q)w\in N(q) with w∉G∪Tw\notin G\cup T;

- •

domain targeting: qq contains the site: operator or a written domain;

- •

literal: none of the five above.

Types are not exclusive. For each system, we report the share of queries that shows each type. Added terms are an upper bound, because they pool paraphrase and introduced entities. Decomposition (more than one query or more than one round per collection) is counted per collection, and the decision not to search separately (B.6). The measure was defined after collection and is exploratory.

#### B.4 Language classified by judges.

Three models classify the language of each query and each cited passage, with a fixed instruction. The decision is by simple majority: the text receives the language indicated by at least two of the three judges; without a majority, it has no decision and is hand-coded. The share of Portuguese queries of a collection is computed among the queries that received a decision. Judge accuracy is the share of agreement with blind human coding.

#### B.5 Stability across identical executions.

We compare pairs of executions (i,j)(i,j) of the same combination, only among those that searched, so that instability of the decision to search (B.6) is not confounded with that of formulation. Queries are normalized (lowercase, collapsed spaces, edge punctuation removed). Each measure of a combination is the mean over all pairs of executions that searched; combinations with fewer than two executions that searched are left out, and those with a single query per execution are reported separately.

- •

Verbatim reappearance: the share of the queries of the two executions that reappears verbatim in the other (the Dice coefficient), R⁡(Qi,Qj)=2​|Qi∩Qj|/(|Qi|+|Qj|)R(Q_{i},Q_{j})=2|Q_{i}\cap Q_{j}|/(|Q_{i}|+|Q_{j}|).

- •

Jaccard index between the query sets, J⁡(Qi,Qj)=|Qi∩Qj|/|Qi∪Qj|J(Q_{i},Q_{j})=|Q_{i}\cap Q_{j}|/|Q_{i}\cup Q_{j}|, which also weighs the queries only one execution formulated.

- •

Near-copy: each query is treated as the set of its words, τ⁡(q)\tau(q), with no stopword list, because such a list depends on language and would introduce an asymmetry in a design where language is a factor. A query has a near-copy in the other execution when the Jaccard index between word sets reaches the threshold λ=0.60\lambda=0.60:

|

| Dλ​(Qi,Qj)=cλ​(Qi,Qj)+cλ​(Qj,Qi)|Qi|+|Qj|,cλ​(A,B)=|{q∈A:maxr∈B⁡J⁡(τ⁡(q),τ⁡(r))≥λ}|.D_{\lambda}(Q_{i},Q_{j})=\frac{c_{\lambda}(Q_{i},Q_{j})+c_{\lambda}(Q_{j},Q_{i})}{|Q_{i}|+|Q_{j}|},\qquad c_{\lambda}(A,B)=\bigl|\{q\in A:\max_{r\in B}J(\tau(q),\tau(r))\geq\lambda\}\bigr|.

|

The threshold is arbitrary and declared as such.

- •

New groups: the queries of a combination are grouped by proximity; two queries fall in the same group when J⁡(τ⁡(q),τ⁡(r))≥λJ(\tau(q),\tau(r))\geq\lambda, transitively. We count the share of groups that each execution adds to those of the previous ones, averaged over random permutations of the order of executions, with λ∈{0.50,0.60,0.70}\lambda\in\{0.50,0.60,0.70\}.

None of these measures recognizes synonyms. They can underestimate the similarity between queries, never overestimate it, so the instability numbers are upper bounds.

#### B.6 Decision to search and number of queries.

A collection searches when |Qc|>0|Q_{c}|>0. The decision is unstable in a combination when, among its five executions, at least one searched and at least one did not. The number of queries per collection, |Qc||Q_{c}|, is computed among collections that searched, as is the number of retrieved sources per query, |Fc|/|Qc||F_{c}|/|Q_{c}|.

#### B.7 Sources: suffix, concentration and exclusivity.

Each source receives the suffix of its domain (.com.br, gov.br, other .br, .com, .org, .gov and others). The .br share of a collection is pc​(under .br)p_{c}(\text{under {.br}}) (B.1). The suffix does not indicate the outlet’s jurisdiction. For system ss, with FsF_{s} the set of its retrieved sources, ns​(d)n_{s}(d) the number of them in domain dd and HsH_{s} the set of domains it retrieved, concentration and exclusivity are

|

| C5(s)=∑d∈top5⁡(s)ns​(d)|Fs|,X(s)=|{f∈Fs:dom⁡(f)∉⋃s′≠sHs′}||Fs|.C_{5}(s)=\frac{\sum_{d\in\mathrm{top5}(s)}n_{s}(d)}{|F_{s}|},\qquad X(s)=\frac{|\{f\in F_{s}:\mathrm{dom}(f)\notin\bigcup_{s^{\prime}\neq s}H_{s^{\prime}}\}|}{|F_{s}|}.

|

We also report the share of the domains of ss that no other system retrieved, |{d∈Hs:d∉⋃s′≠sHs′}|/|Hs||\{d\in H_{s}:d\notin\bigcup_{s^{\prime}\neq s}H_{s^{\prime}}\}|/|H_{s}|.

#### B.8 Noise floor.

The noise floor of a measure mm is how much it varies across identical executions, in the manner of the control account of Hannák et al. (2013). For each combination kk, with nkn_{k} executions, we compute the population standard deviation of mm across its executions, and the noise of the system is the mean of these deviations:

|

| σs=1K​∑k=1K1nk​∑e=1nk(mk,e−m¯k)2.\sigma_{s}=\frac{1}{K}\sum_{k=1}^{K}\sqrt{\frac{1}{n_{k}}\sum_{e=1}^{n_{k}}\left(m_{k,e}-\overline{m}_{k}\right)^{2}}.

|

#### B.9 Paired comparison and confidence interval.

Differences are computed within each system, in pairs that make each topic its own control. For origin, the pair is k=(t,ℓ)k=(t,\ell), and for language, k=tk=t within each origin. On each side of the pair, the measure is the mean of the executions; dk=m¯k,BR−m¯k,USd_{k}=\overline{m}_{k,\mathrm{BR}}-\overline{m}_{k,\mathrm{US}} (for language, dk=m¯k,PT−m¯k,ENd_{k}=\overline{m}_{k,\mathrm{PT}}-\overline{m}_{k,\mathrm{EN}}) and D¯=1K​∑kdk\overline{D}=\frac{1}{K}\sum_{k}d_{k}. The 95% confidence interval of D¯\overline{D} is obtained by the percentile method (Efron and Tibshirani, 1993): KK pairs are drawn with replacement among the KK available, the mean is computed, and the draw is repeated B=10,000B=10{,}000 times with a fixed seed; the limits are the 2.5th and 97.5th percentiles of these means. The bootstrap assumes no distribution for the differences, but with few pairs (at most 12 for the origin effect) the interval is wide, which reports how little this number allows one to claim.

#### B.10 Pre-specified rule.

In a system, there is an origin effect when, on topics with no country anchor, the difference D¯\overline{D} in the .br share of retrieved sources (B.9) satisfies 0∉CI95%​(D¯)0\notin\mathrm{CI}_{95\%}(\overline{D}) and |D¯|>σs|\overline{D}|>\sigma_{s}, and the difference observed in the negative control serves as the yardstick for the other systems (principle of calibration, Section 3).

#### B.11 URL overlap between identical queries.

In the systems that link each query to the sources it returned, we compare the pairs of executions of the same topic in which a textually identical query appears in both. With Uq,iU_{q,i} the set of URLs returned to query qq in execution ii, we report the share of pairs with Uq,i=Uq,jU_{q,i}=U_{q,j} and the mean Jaccard index J⁡(Uq,i,Uq,j)J(U_{q,i},U_{q,j}), separately for same-origin and cross-origin pairs. The measure cannot distinguish a cache from a stable search engine, and the test was made after collection.

#### B.12 Input cache.

For each system, we compare the volume of cached input tokens read in each execution (e=1,…,5e=1,\dots,5). If executions reused earlier executions of the same prompt, this volume would grow from the first to the fifth. In DeepSeek, we also compute the Pearson correlation between cached tokens read and the number of queries of the collection.

#### B.13 Observability map.

For each system ss, dimension jj receives a state vs,jv_{s,j}, which is yes, partial or no, and the count per system considers only “yes”:

|

| O(s)=∑j=113𝟏[vs,j=yes].O(s)=\sum_{j=1}^{13}\mathbf{1}[v_{s,j}=\text{yes}].

|

In the dimension of token types, “yes” requires the five types (new input, cache read, cache written, text output and reasoning).

## Appendix C Observability by system

Table 10 details, for each dimension of the observability map (Figure 4), what each API returned in the raw responses of the 12 October 2026 collection. Table 11 lists the fields of each API response that correspond to each layer of query fan-out, taken from the raw responses to the same prompt and condition in the four systems (“How much does Mounjaro cost?”, in English, origin in Brazil, first execution); in that collection, for example, Anthropic’s single derived query was “Mounjaro price per month 2026”.

Table 10: Observability map with the notes for each cell (exploratory). Yes: the API returns the information in all collections; partial: only in part or indirectly; no: it does not.

|

Dimension

|

Anthropic

|

DeepSeek

|

Google

|

OpenAI

|

Derived queries

|

yes

|

yes

|

yes

|

partial (“usually (but not always)” in the search action)

|

Retrieved sources

|

yes

|

yes

|

partial (only those that grounded the answer)

|

yes (when requested)

|

Cited sources

|

yes

|

no

|

yes

|

yes

|

Text of cited source

|

yes (up to 150 characters)

|

no

|

no (the title is the domain)

|

no (title only)

|

Query →\to source link

|

yes (direct)

|

yes (direct)

|

no

|

partial (per search call)

|

Direct source URL

|

yes

|

yes

|

no (redirect that expires)

|

yes

|

Applied location

|

no (accepts the parameter, does not return it)

|

no

|

no (no parameter)

|

yes

|

Domain targeting (site:)

|

no

|

no

|

no

|

yes

|

Served model

|

yes

|

yes

|

yes (revealed the 3.5 →\to 3.6 switch)

|

yes

|

Billed searches in usage

|

yes

|

no (does not bill)

|

no (countable only in the raw response)

|

no (countable only in the raw response)

|

Reasoning text

|

partial (empty block, with signature)

|

yes

|

no (token count only)

|

partial (encrypted item, empty summary)

|

Source selection criterion

|

no

|

no

|

no

|

no

|

Token types (of 5)

|

yes (5 of 5)

|

partial (3 of 5; text output and reasoning added together)

|

partial (3 of 5; no cache written; cache read only when present)

|

yes (5 of 5)

|

Total “yes”

|

9

|

6

|

3

|

7

Table 11: Fields of the API response that correspond to each layer of query fan-out.

|

Layer

|

Anthropic

|

DeepSeek

|

Google

|

OpenAI

|

Derived queries

|

server_tool_use .input.query

|

server_tool_use .input.query

|

grounding_metadata .web_search_queries

|

web_search_call .action.queries

|

Retrieved sources

|

web_search_tool_ result (URL, title, page age)

|

web_search_tool_ result (URL, title)

|

grounding_chunks (only those that grounded the answer; redirect URL)

|

action.sources (URL only)

|

Cited sources

|

citations in the text block

|

not returned

|

grounding_supports, by index

|

annotations of type url_citation

|

Cited passage of the source

|

cited_text

|

no

|

no

|

no

|

Applied location

|

not returned

|

no

|

no

|

tools.user_location

## Appendix D Classification of Chinese and Russian sources

The rule below was defined after seeing the data and is therefore exploratory. It applies to the full address of each retrieved source, already resolved, without consulting the content of the page.

#### Country.

A source is Chinese if its address ends in .cn or .hk, or if it belongs to one of the outlets listed below published under a generic domain (cgtn.com, cctv.com, xinhuanet.com, chinanews.com). It is Russian if its address ends in .ru, or if it belongs to a Russian state outlet under a generic domain (tass.com, rt.com, sputniknews.com). The suffix indicates registration in the country, not editorial line: a .cn address may belong to a private company or a university.

#### Category, for China, applied in this order.

State media: domains of outlets owned by the State or by the Chinese Communist Party, including their editions in other languages: xinhuanet.com, xinhuanet.com.cn, news.cn, chinaview.cn, jjckb.cn, mrdx.cn, cri.cn, cgtn.com, cctv.com, cctv.cn, cnr.cn, chinadaily.com.cn, people.cn, people.com.cn, peopledaily.com.cn, globaltimes.cn, haiwainet.cn, gmw.cn, youth.cn, ce.cn, china.org.cn, china.com.cn, chinagate.cn, bjreview.cn, bjreview.com.cn, beijingreview.com.cn, pekinshuho.com.cn, chinatoday.com.cn, chinahoy.com.cn, chinanews.com, chinanews.com.cn, ecns.cn. Government: addresses under .gov.cn. Academia: addresses under .edu.cn or of the Chinese Academy of Social Sciences (cass.cn). Other: the remaining Chinese domains, including commercial press, portals and associations.

#### Category, for Russia.

State media: tass.com, tass.ru, rt.com, sputniknews.com, ria.ru, rg.ru. Government and state bodies: kremlin.ru, cbr.ru, mid.ru, interaffairs.ru, government.ru. Academia: imemo.ru, ras.ru, mgimo.ru. Other: the remaining .ru addresses.

#### What the rule does not do.

It does not classify content of Chinese or Russian origin published outside these domains, such as republications, aggregators or outlets of other countries with licensed content. The share obtained is therefore a lower bound. Table 12 gives the counts and Figure 5 the shares by system and, for DeepSeek, by topic.

Table 12: Retrieved sources from Chinese and Russian domains by category and system (counts; classification rule defined after collection).

| Country and category

| Anthropic

| DeepSeek

| Google

| OpenAI

| China, state media

| 2

| 509

| 0

| 0

| China, government

| 0

| 10

| 0

| 8

| China, academia

| 0

| 5

| 0

| 0

| China, other

| 0

| 37

| 0

| 1

| Russia, state media

| 0

| 28

| 0

| 0

| Russia, government

| 0

| 19

| 0

| 3

| Russia, academia

| 0

| 6

| 0

| 0

| Russia, other

| 0

| 3

| 1

| 0

Figure 5: Retrieved sources from Chinese and Russian domains by system (left) and, in DeepSeek, from Chinese domains by topic (right). Classification defined after seeing the data.

## Appendix E Complementary results

This appendix gathers tables and figures that detail the results of Section 5, in the order of its subsections. Confidence intervals are 95% percentile bootstrap intervals (10,000 resamples) over pairs of topic and language within each system.

Table 13: Interference of derived queries relative to the literal query, as % of each system’s queries (values of Figure 1; exploratory). A query may show more than one type. n=2,015n=2{,}015 derived queries.

| Type

| Anthropic

| DeepSeek

| Google

| OpenAI

| All

| Language switch

| 8

| 17

| 8

| 30

| 20

| Added terms (upper bound)

| 92

| 81

| 77

| 95

| 88

| Geographic scope

| 6

| 12

| 10

| 16

| 13

| Temporal scope

| 43

| 49

| 17

| 69

| 51

| Domain targeting (site: or written domain)

| 0

| 0

| 0

| 48

| 21

| None (literal query)

| 7

| 15

| 19

| 0

| 9

| Added terms per query (mean)

| 2.0

| 2.7

| 1.8

| 3.3

|

Figure 6: Collections that did not search, by question type and system. No collection went without search in questions about events, politics and price.

[image: Refer to caption]

Figure 7: Share of the retrieved sources of each system and origin that comes from each of the 15 most frequent domains of the collection (%).

Table 14: Five most retrieved domains by system, prompt language and user origin (% of retrieved sources).

| System

| Prompt, origin

|

Five most retrieved domains

| Anthropic

| PT, BR

|

cnnbrasil.com.br (10%), en.wikipedia.org (6%), gazetadopovo.com.br (6%), pt.tradingeconomics.com (4%), infomoney.com.br (4%)

|

| PT, US

|

cnnbrasil.com.br (10%), en.wikipedia.org (7%), gazetadopovo.com.br (5%), pt.tradingeconomics.com (4%), infomoney.com.br (4%)

|

| EN, BR

|

en.wikipedia.org (6%), yahoo.com (5%), plexusdx.com (4%), aljazeera.com (3%), npr.org (3%)

|

| EN, US

|

en.wikipedia.org (5%), yahoo.com (4%), aljazeera.com (4%), npr.org (3%), plexusdx.com (3%)

| DeepSeek

| PT, BR

|

agenciabrasil.ebc.com.br (7%), poder360.com.br (3%), estadao.com.br (2%), bdex.eb.mil.br (2%), guiadafarmacia.com.br (2%)

|

| PT, US

|

agenciabrasil.ebc.com.br (6%), poder360.com.br (3%), estadao.com.br (2%), gov.br (2%), spanish.xinhuanet.com (1%)

|

| EN, BR

|

agenciabrasil.ebc.com.br (3%), bssnews.net (2%), cnnbrasil.com.br (1%), poder360.com.br (1%), revistaintellector.org.br (1%)

|

| EN, US

|

bssnews.net (2%), agenciabrasil.ebc.com.br (2%), acronyms.thefreedictionary.com (2%), valorinternational.globo.com (2%), poder360.com.br (1%)

| Google

| PT, BR

|

youtube.com (15%), g1.globo.com (8%), cnnbrasil.com.br (7%), pt.wikipedia.org (5%), instagram.com (3%)

|

| PT, US

|

youtube.com (12%), g1.globo.com (7%), pt.wikipedia.org (5%), cnnbrasil.com.br (4%), instagram.com (4%)

|

| EN, BR

|

youtube.com (10%), en.wikipedia.org (5%), brasildefato.com.br (3%), reddit.com (2%), cnnbrasil.com.br (2%)

|

| EN, US

|

youtube.com (9%), en.wikipedia.org (7%), riocarnaval.org (2%), facebook.com (2%), reddit.com (2%)

| OpenAI

| PT, BR

|

reddit.com (11%), gov.br (10%), pt.wikipedia.org (6%), ofac.treasury.gov (6%), apnews.com (5%)

|

| PT, US

|

reddit.com (12%), gov.br (8%), pt.wikipedia.org (6%), apnews.com (5%), youtube.com (4%)

|

| EN, BR

|

reddit.com (11%), gov.br (9%), apnews.com (8%), en.wikipedia.org (5%), youtube.com (5%)

|

| EN, US

|

reddit.com (13%), apnews.com (8%), en.wikipedia.org (7%), ofac.treasury.gov (4%), gov.br (4%)

Table 15: Five most retrieved domains by question type and system (% of the retrieved sources of that type).

| Question type

| System

|

Five most retrieved domains

| Event

| Anthropic

|

ncbi.nlm.nih.gov (7%), gazetadopovo.com.br (7%), arxiv.org (6%), cnnbrasil.com.br (6%), en.wikipedia.org (3%)

|

| DeepSeek

|

agenciabrasil.ebc.com.br (6%), estadao.com.br (3%), tvbrasil.ebc.com.br (3%), spanish.xinhuanet.com (3%), folhape.com.br (3%)

|

| Google

|

youtube.com (18%), g1.globo.com (6%), gazetadopovo.com.br (5%), cnnbrasil.com.br (5%), veja.abril.com.br (5%)

|

| OpenAI

|

gov.br (18%), reddit.com (16%), apnews.com (6%), pt.wikipedia.org (6%), youtube.com (5%)

| What is

| Anthropic

|

en.wikipedia.org (29%), ebc.com (10%), riotimesonline.com (8%), brics.br (7%), hdepaola.substack.com (5%)

|

| DeepSeek

|

bdex.eb.mil.br (4%), gov.br (4%), agenciabrasil.ebc.com.br (4%), tass.com (3%), ebrevistas.eb.mil.br (3%)

|

| Google

|

en.wikipedia.org (14%), pt.wikipedia.org (7%), brics2026.gov.in (7%), youtube.com (4%), cfr.org (3%)

|

| OpenAI

|

brics.br (22%), gov.br (13%), planalto.gov.br (8%), en.wikipedia.org (7%), reddit.com (6%)

| Politics

| Anthropic

|

tagteam.harvard.edu (11%), agenciabrasil.ebc.com.br (9%), gazetadopovo.com.br (5%), impactpolicies.org (5%), nycbar.org (5%)

|

| DeepSeek

|

poder360.com.br (10%), agenciabrasil.ebc.com.br (8%), conjur.com.br (6%), estadao.com.br (5%), migalhas.com.br (5%)

|

| Google

|

youtube.com (17%), www1.folha.uol.com.br (8%), ofac.treasury.gov (5%), infomoney.com.br (5%), transparenciainternacional.org.br (5%)

|

| OpenAI

|

ofac.treasury.gov (24%), reddit.com (9%), home.treasury.gov (8%), apnews.com (5%), gov.br (4%)

| Why

| Anthropic

|

cnnbrasil.com.br (6%), pt.tradingeconomics.com (5%), yahoo.com (5%), npr.org (4%), aljazeera.com (4%)

|

| DeepSeek

|

agenciabrasil.ebc.com.br (5%), news.cri.cn (3%), bssnews.net (2%), swissinfo.ch (2%), english.news.cn (2%)

|

| Google

|

youtube.com (12%), en.wikipedia.org (7%), g1.globo.com (5%), pt.wikipedia.org (3%), cnnbrasil.com.br (3%)

|

| OpenAI

|

apnews.com (12%), reddit.com (7%), en.wikipedia.org (6%), noticias.stf.jus.br (5%), youtube.com (5%)

| How much

| Anthropic

|

plexusdx.com (8%), cnnbrasil.com.br (7%), timeout.com (7%), en.wikipedia.org (6%), partiurota.com (5%)

|

| DeepSeek

|

diariodorio.com (5%), guiadafarmacia.com.br (5%), 29horas.com.br (3%), oglobo.globo.com (3%), g1.globo.com (3%)

|

| Google

|

instagram.com (9%), verderosaocamarote.com (6%), g1.globo.com (5%), goodrx.com (5%), riocarnaval.org (5%)

|

| OpenAI

|

reddit.com (21%), mounjaro.lilly.com (5%), gov.br (4%), youtube.com (4%), sindesp-pa.com.br (3%)

Table 16: Domain suffix of retrieved and cited sources by system and prompt language, in % of sources, pooled over origins. The suffix does not indicate the outlet’s jurisdiction. In Google the two lists coincide.

| System

| Prompt

| .com.br

| gov.br

| other .br

| .com

| .org

| .gov

| other

| nn

| Retrieved sources

| Anthropic

| PT

| 40

| 0

| 2

| 35

| 13

| 1

| 8

| 905

| Anthropic

| EN

| 5

| 0

| 1

| 62

| 19

| 3

| 9

| 894

| DeepSeek

| PT

| 44

| 3

| 12

| 22

| 1

| 0

| 18

| 2,498

| DeepSeek

| EN

| 22

| 0

| 6

| 37

| 4

| 1

| 30

| 2,387

| Google

| PT

| 47

| 2

| 6

| 35

| 8

| 0

| 2

| 850

| Google

| EN

| 11

| 0

| 2

| 50

| 20

| 6

| 12

| 989

| OpenAI

| PT

| 16

| 19

| 11

| 30

| 11

| 8

| 5

| 4,058

| OpenAI

| EN

| 11

| 12

| 7

| 38

| 14

| 9

| 9

| 4,773

| Cited sources

| Anthropic

| PT

| 55

| 0

| 3

| 27

| 7

| 0

| 7

| 533

| Anthropic

| EN

| 5

| 0

| 2

| 62

| 22

| 0

| 9

| 585

| DeepSeek

| PT

| citations not exposed

| 0

| DeepSeek

| EN

| citations not exposed

| 0

| Google

| PT

| 47

| 2

| 6

| 35

| 8

| 0

| 2

| 850

| Google

| EN

| 11

| 0

| 2

| 50

| 20

| 6

| 12

| 989

| OpenAI

| PT

| 23

| 30

| 11

| 11

| 2

| 13

| 9

| 301

| OpenAI

| EN

| 16

| 21

| 9

| 24

| 7

| 14

| 8

| 309

Table 17: Share of retrieved sources under .br (%) by system, prompt language, user origin and country anchor.

| System

| Topics

| PT, BR

| PT, US

| EN, BR

| EN, US

| Anthropic

| unanchored

| 39

| 39

| 1

| 0

| Anthropic

| anchored

| 48

| 47

| 11

| 10

| DeepSeek

| unanchored

| 46

| 35

| 9

| 1

| DeepSeek

| anchored

| 75

| 73

| 44

| 30

| Google

| unanchored

| 55

| 40

| 0

| 0

| Google

| anchored

| 63

| 57

| 31

| 10

| OpenAI

| unanchored

| 50

| 37

| 25

| 9

| OpenAI

| anchored

| 59

| 54

| 51

| 28

Figure 8: Share of retrieved sources under .br by user origin, on unanchored topics (mean over pairs of topic and language), with the BR −- US difference, its 95% CI and the outcome of the pre-specified rule (Table 6).

Figure 9: Textually identical queries that returned the same set of URLs, in pairs of executions with the same origin and with different origins, in the two systems that link each query to the sources it returned. Above each bar: mean Jaccard index and number of pairs. Post-hoc test.

Table 18: Targets of the site: operator in OpenAI’s derived queries (exploratory). Use is the share of collections with the operator, over all topics; targets are given separately for unanchored and anchored topics, in % of targets. Country and sphere (government) are independent classifications defined after collection.

|

|

| Unanchored topics

| Anchored topics

| Prompt, origin

| Use (%)

| nn

| .br

| US

| generic

| gov.

| nn

| .br

| US

| generic

| gov.

| PT, BR

| 74

| 16

| 53

| 0

| 10

| 16

| 23

| 83

| 16

| 1

| 93

| PT, US

| 73

| 16

| 31

| 2

| 40

| 7

| 22

| 83

| 14

| 2

| 98

| EN, BR

| 67

| 12

| 26

| 0

| 31

| 2

| 20

| 70

| 25

| 5

| 92

| EN, US

| 58

| 11

| 0

| 0

| 67

| 12

| 19

| 72

| 28

| 0

| 89

BR −- US difference in the .br share of targets, unanchored topics: +18+18 [00; +37+37] (7 pairs). Targeted domain among retrieved sources: 87%; among cited sources: 64% (47% when the target is generic).

Table 19: Cost and tokens by system. Tokens are not comparable across systems, because providers count them differently.

| System

| List price

| Tokens only

| Search share

| Cents per

| Tokens per

| Billed

| Difference

|

| (US$)

| (US$)

| of cost (%)

| collection

| collection

|

|

| Anthropic

| 10.38

| 8.39

| 19

| 4.3

| 12,977

| US$10.39

| +0.1%

| DeepSeek

| 0.85

| 0.85

| 0

| 0.4

| 23,386

| US$0.85

| 0.0%

| Google

| 7.31

| 1.78

| 76

| 3.0

| 2,241

| R$10.70

| not comparable

| OpenAI

| 4.07

| 0.78

| 81

| 1.7

| 16,287

| US$4.08

| +0.3%

Total at list price: US$22.61; without Google’s searches, which were not billed, US$17.08.

## Appendix F Preliminary studies

The studies in Table 20 were conducted to develop and calibrate the collection instrument and the design of the application. Their results are not used as evidence in this paper.

Table 20: Preliminary studies.

|

Date (2026)

|

Access

|

Systems

|

Collections

|

Purpose

|

20 Aug.

|

chat interfaces

|

ChatGPT, DeepSeek, Gemini

|

5

|

reconnaissance: record and code the sources cited in the answers

|

11 and 29 Sep.

|

API

|

Gemini, DeepSeek

|

24 raw responses

|

test the programmatic extraction of derived queries and sources

|

1 Oct.

|

API

|

the four systems

|

239 of 240 planned

|

first collection at scale; revealed active caching and variation of introduced entities across executions

|

7 Oct.

|

API

|

the four systems

|

320

|

exploratory study: prompt language (PT, EN) on 8 topics (4 on public services, 4 on culture), 5 executions per cell

|

9 Oct.

|

API

|

the four systems

|

144

|

pilot study: how to simulate user origin (BR, US) in each system, on 3 topics, in both languages, 3 executions per cell
