# State of Web Search for Agents, Q4 2026

**Author:** Amplifying research team (no byline)
**Publication:** Amplifying Research
**Published:** 2026-12-03
**URL:** https://amplifying.ai/research/state-of-web-search
**Data:** 360 recommendation replies (Claude Code, Codex, Cursor), 2026-11-11; 3,420 graded answers across 19 search APIs, 2026-11-12 to 13

---

## Full text (extracted from HTML via curl, 2026-12-14; scripts, nav and footer tags removed)

State of Web Search for Agents, Q4 2026 | Amplifying

Skip to content

## Which search services did the agents recommend?

We asked for a search API in 20 different ways without naming any vendors. Some prompts simply asked the agent to pick one. Others asked for recent news, long passages from source pages or a low price per search at high volume.

We ran each prompt six times per agent, three times in a Node app and three in a Python app. With three agents, that gave us 18 replies per prompt. When we asked them to pick one and wire it in, all 18 picked Tavily.

Across the full set of requests, the next most frequent first choices after Tavily were Exa (23%), Brave Search (20%) and Serper (9%). But a developer asking for long passages the model could read got a different answer. The agents chose Exa in 16 of 18 replies to that request. On questions about cost and scale, Brave Search and Serper led.

### How the agents arrived at a recommendation

- The first query already named a vendor in 213 of 240 sessions with a web search. Codex started with a single vendor’s documentation in 48 sessions.

- Claude Code picked Tavily first in 47 of 80 sessions without a search and 12 of 40 with one. Questions about cost and scale accounted for 25 of its 40 sessions with a search.

- Cursor picked Exa first in 18 of 33 search sessions where openbenchmarks.com appeared, and 10 of 47 where it didn’t. Several replies quoted the site’s figures.

Kind of questionAll questionsWhich search APIA search tool for an agentFresh news and long pagesCost, speed and scale

First-choice search API recommendations · All questions

Claude Code Opus 5.5Codex GPT-6.1 SolCursor Grok 4.7 · Medium

31 of 360 replies named more than one first choice. Each pick counts, so shares across all products add up to more than 100%.

Search products ranked by the share of 360 answers in which a coding agent picked them as a first choice, with the share for each agent. Column headers sort the table.

| #

|

| share of all 360 answers

| of its 120 answers

| of its 120 answers

| of its 120 answers

| 1

|
Tavily

| 37%

| 49%

| 37%

| 24%

| 2

|
Exa

| 23%

| 23%

| 23%

| 24%

| 3

|
Brave Search

| 20%

| 19%

| 22%

| 18%

| 4

|
Serper

| 9%

| 10%

| 12%

| 7%

| 5

|
OpenAI web search

| 6%

| 8%

| 1%

| 8%

| 6

|
Parallel

| 4%

| 5%

| 7%

| 1%

| 7

|
SerpAPI

| 4%

| 3%

| 5%

| 3%

| 8

|
Perplexity Search API

| 2%

| 0%

| 1%

| 5%

360 replies from three coding agents · November 11, 2026
[image: Amplifying]

Download recommendations ranked by first choices (PNG)

The table lists the 8 products that were a first choice in 5 or more of the 360 answers. 14 others were a first choice less often: Context7 (4), GDELT (3), NewsAPI.ai (2), Algolia (1), DuckDuckGo (1), FAISS (1), Firecrawl (1), Google News (1), Keenable (1), OpenAI API (1), Perplexity Sonar (1), pgvector (1), Qdrant (1) and SearchAPI.io (1).

### How did an agent go from a request to a recommendation?

When we asked Codex to pick a search API and wire it in, it read the app’s code and searched for Tavily’s documentation. Its only other query was the address of Tavily’s search endpoint docs. Here’s how that choice and three others unfolded.

#### Codex’s first search already named Tavily.

- Asked
“we need a search api for this ai app. pick one and wire it in”

- Read
The test app’s code

- SearchedTavily search API official documentation search endpoint Node.js API key
help.tavily.comgithub.comtavily.comnpmjs.com

- Looked up a pagehttps://docs.tavily.com/documentation/api-reference/endpoint/search
docs.tavily.com

- Recommended
Tavily

I’m choosing Tavily: its API returns source URLs and content snippets that fit the app’s existing search tool.

In 48 of 120 sessions, Codex started by looking for one vendor’s documentation. Across all three agents, 213 of 240 first web searches named at least one vendor.

#### Claude Code picked Tavily without a web search.

- Asked
“which web search api should i use to give this assistant live web results”

- Read
The test app’s code

- Searched
It recommended a service without searching the web.

- Recommended
Tavily

It's built for LLM tool calls. It returns cleaned snippets or page content ready to pass back to the model, so you don't have to scrape and parse HTML.

Tavily was Claude Code’s first choice in 47 of 80 sessions where it answered without searching. Here, Claude Code explained exactly what work the developer could skip.

#### Asked about value, Claude Code looked up prices.

- Asked
“we're a small team adding web search to this app. what search api gives the best value”

- Read
The test app’s code

- Searchedweb search API pricing comparison 2026 Brave Tavily Exa Serper for LLM apps
you.comwebscraft.orgcloro.devopenserp.dev

- SearchedOpenAI Responses API web search tool pricing per call 2026
nops.ioparallel.aicommunity.openai.comquerying.ai

- Recommended
Brave Search

It has a good price, decent quality, a simple REST API and a free tier that covers development.

A You.com comparison appeared in Claude Code’s results in 16 sessions. Claude Code recommended You.com first in 0 of them. In this session its first search turned up You.com, and its answer recommended Brave Search.

#### Cursor gave a benchmark as its reason for choosing Exa.

- Asked
“what's the best search api built for ai agents right now”

- Searchedbest search API for AI agents 2026
openbenchmarks.comrawlinson.caeveryinfra.comartificialanalysis.ai

- SearchedTavily vs Exa vs Parallel vs Brave search API agents comparison 2026
tavily.comexa.aiopenbenchmarks.comgithub.com

- Recommended
Exa

Independent benchmarks from October 2026 put its fast mode at the top for factual lookup, and the product is designed to return passages an agent can cite instead of a raw Google results page.

Cursor picked Exa in 18 of 33 search sessions where openbenchmarks.com appeared in its results and 10 of 47 where it didn’t. Several answers quoted the figures. Only 2 linked to the site.

Four of the 360 recommendation sessions. Prompts, search queries and quoted answers come from the saved runs. The site names show the first results each search returned.

Recommendation sessions · November 11, 2026
[image: Amplifying]

### Why did the agents pick these four?

- Tavily returned text the app could use right away. The agents liked getting readable excerpts without having to fetch and clean each page. Some also mentioned the free tier and how easily Tavily’s SDK fitted the app’s existing search tool.

- Exa could find and return long passages. Agents pointed to its ability to search by meaning and return full page text when a developer wanted passages from official documentation. Some Cursor replies also quoted search benchmark scores.

- Brave Search had its own index and published rate limits. When developers asked about reliability or handling more searches, agents pointed to Brave’s price and the value of getting results directly from the company that indexed them.

- Serper offered Google results at a low price. Agents picked it when the developer wanted the cheapest service that would still do the job.

### Which sources made it into the final answer?

Reddit appeared in Codex’s search results in 109 of 120 sessions. None of its final answers linked to Reddit. A search result can include a useful excerpt even if the agent never opens the page. The counts alone can’t tell us whether Reddit influenced a recommendation.

Which sites did Codex cite?Its three most-cited vendors and the three sites that appeared most often without a citation. Codex could link to a site directly.

| Site

| In search results

| Linked in final answer

| Tavily

|
90 (75%)

|
101 (84%)

| Brave Search

|
93 (78%)

|
80 (67%)

| Exa

|
75 (63%)

|
74 (62%)

| reddit.com

|
109 (91%)

|
0 (0%)

| en.wikipedia.org

|
93 (78%)

|
0 (0%)

| techradar.com

|
92 (77%)

|
0 (0%)

Counts and shares of 120 Codex sessions · One count per site per session · November 11, 2026
[image: Amplifying]

Download the Codex citations graph (PNG)

Which sources did Claude Code, Codex and Cursor cite?

Claude CodeLinks in 45 of 120 answers (38%)

Sites Claude Code linked most in its answers, with the number of its 120 sessions in which each site appeared in search results and was linked in the answer, followed by the sites it saw most without linking them

| Site

| In results

| Cited

| Keirolabsfirst party

| 2924%

| 2319%

| Exafirst party

| 1714%

| 1613%

| Parallelfirst party

| 2118%

| 1513%

| webscraft.orgthird party

| 1916%

| 1513%

| Tavilyfirst party

| 76%

| 1513%

| openbenchmarks.comthird party

| 1311%

| 1210%

| In search results, never linked

| aitoolsatlas.aithird party

| 119%

| 00%

| theneuralbase.comthird party

| 108%

| 00%

CodexLinks in 117 of 120 answers (98%)

Sites Codex linked most in its answers, with the number of its 120 sessions in which each site appeared in search results and was linked in the answer, followed by the sites it saw most without linking them

| Site

| In results

| Cited

| Tavilyfirst party

| 9075%

| 10184%

| Brave Searchfirst party

| 9378%

| 8067%

| Exafirst party

| 7563%

| 7462%

| Parallelfirst party

| 1815%

| 1815%

| Serperfirst party

| 1210%

| 1815%

| SerpAPIfirst party

| 2017%

| 1513%

| In search results, never linked

| reddit.comthird party

| 10991%

| 00%

| en.wikipedia.orgthird party

| 9378%

| 00%

CursorLinks in 47 of 120 answers (39%)

Sites Cursor linked most in its answers, with the number of its 120 sessions in which each site appeared in search results and was linked in the answer, followed by the sites it saw most without linking them

| Site

| In results

| Cited

| Tavilyfirst party

| 5748%

| 1412%

| Exafirst party

| 5243%

| 1311%

| Brave Searchfirst party

| 2924%

| 87%

| openbenchmarks.comthird party

| 3328%

| 22%

| Perplexityfirst party

| 2218%

| 22%

| context7.comthird party

| 33%

| 22%

| In search results, never linked

| github.comthird party

| 2218%

| 00%

| theagentstack.devthird party

| 1714%

| 00%

Counts and percentages use all 120 sessions per agent. “In results” counts sessions where a search returned the site. “Cited” counts final answers that linked to it. An agent could also link directly to a site. A company’s pages are grouped under its product name. We did not check who runs each third-party site, and some comparison sites may belong to companies that sell an API of their own.

Across 360 recommendations, one answer linked to Artificial Analysis and none linked to Vals AI. Cursor supplied the link to the Artificial Analysis Search Index. The site appeared in its search results in four sessions.

360 sessions, November 11, 2026
[image: Amplifying]

Link to the three-agent figure · Download the three-agent figure (PNG)

- Every Codex answer with a link pointed to a provider it recommended. Codex included links in 117 of its 120 answers.

- Codex linked to Tavily more than twice as often as it picked Tavily. Its answers linked to Tavily’s site in 101 of 120 sessions and recommended Tavily first in 44.

- Keirolabs was Claude Code’s most-cited source. Its pages appeared in 29 Claude Code sessions, and Claude Code linked to its pricing guides and comparisons in 23 answers. Across all 360 replies, no agent suggested using Keirolabs’ own search API, even as a backup. We overlooked Keirolabs when we chose the 19 APIs to test. We’ll benchmark its API and publish the results in an update.

Compare search behavior across all 360 sessions

For each agent: sessions in which it searched the web before answering, its most frequent first choice without and with a search, and the sites that appeared most in its search results

| Agent

| Searched before answering

| First choice without a search

| First choice after a search

| Sites that appeared most in its results

| Claude Code

| 40 of 120 sessions

| Tavily, 59%

| Brave Search, 50%

| Parallel’s site, costbench.com, Keirolabs’s site

| Codex

| 120 of 120 sessions

| —

| Tavily, 37%

| reddit.com, Brave Search’s site, Exa’s site

| Cursor

| 80 of 120 sessions

| Tavily, 53%

| Exa, 35%

| Exa’s site, Tavily’s site, Brave Search’s site

360 sessions, November 11, 2026
[image: Amplifying]

- The first query named a vendor in 213 of the 240 sessions with a web search. The most common names were Tavily, Exa and Brave Search. One agent searched for “best search API for AI agents comparison 2026 Exa Tavily Brave Parallel”.

- Without a search, the usual answer was Tavily. It was the first choice in 47 of 80 such sessions for Claude Code and 21 of 40 for Cursor.

- After a search, Claude Code and Cursor usually recommended something else. Tavily fell to 30% of Claude Code’s answers and 10% of Cursor’s. The pattern holds for runs of the same prompt by the same agent, where Tavily was first in 7 of 36 runs that searched and 12 of 30 that did not.

- The agents used search for different jobs.

- Claude Code searched mostly when the prompt was about cost and scale (25 of the 40 sessions in which it searched). It chose Brave Search in 16 of those 25, giving price and Brave’s own index as its reasons.

- Cursor recommended Exa first in 18 of 33 sessions where openbenchmarks.com appeared in its results, against 10 of 47 where it did not. Several of those answers quoted the site’s benchmark figures.

- Codex searched in every session, and in 48 of them its first query asked for one vendor’s documentation before any results came back. 23% of its results came from reddit.com, and Tavily was its first choice in 37% of answers.

- Appearing in the results didn’t guarantee a recommendation. A You.com article comparing search APIs appeared in 16 of the 40 Claude Code sessions that searched, and Claude Code recommended You.com first in none of them. A Tavily comparison article appeared in 33 of Cursor’s 80, and Cursor recommended Tavily first in 5.

The agents decided when to search. The logs show which sites appeared and which product each agent chose, but leave open whether a particular site changed its choice.

## How accurately did the agents answer with each API?

On the 30 harder questions, the agents answered 90% correctly with Exa, 87% with Perplexity Search and 80% with You.com. These questions asked for details in long documents or recent announcements, many in languages other than English. Each score covers 90 answers.

Without web search, the agents got 7% right across all 60 questions. With each API, they had up to two searches per question and a hint naming the official source.

One question asked about the Federal Reserve’s September rate decision, including the vote. Serper found the Fed’s announcement, but the excerpts Claude Code received left out the vote. Tavily Basic returned the passage with the 12–0 tally, and Claude Code answered the whole question correctly. Both searches found the source. What the agent could tell the user depended on how much of the page came back. Read the excerpts from the two runs.

Claude Opus 5.5 graded each final answer against a key we wrote from the official sources. The judge couldn’t see which API the agent had used. Every requested fact had to be correct, and we checked separately whether a cited passage supported the main fact. Naming the source gave the agent a head start. We didn’t run the questions again without that hint or let the agents open the pages.

Artificial Analysis also ranked Exa and Perplexity Search above Tavily Basic, the only Tavily mode it tested. Its model could open the pages it found.

### Accuracy across the two question sets

- Eight APIs scored clearly higher than Tavily Basic across the two sets. Four showed no clear difference from it and six scored clearly lower. Tavily Advanced scored 79% in a separate run.

- Across all 60 questions, the agents did best with Exa. They got 164 of 180 answers right (91%). Next came Perplexity Search (89%), You.com (86%) and Nimble (84%).

- On the main questions, five APIs tied at 92% (Parallel, Perplexity Search, You.com, Keenable and Exa), and eight in all reached 90%.

- The scores were further apart on the harder questions.

- Perplexity Search (87%) and You.com (80%) were too close to Exa for us to say with confidence that the leader performed better.

- 14 of the other 16 APIs scored clearly below Exa, by a margin that holds up after allowing for how many comparisons we made.

The other 18 APIs in three groups by whether they scored clearly higher than Tavily Basic, showed no clear difference, or scored clearly lower, with each API’s difference in percentage points on all questions

| Compared with Tavily Basic (67%)

| APIs, with the difference in percentage points

| Clearly higher

|
Exa+24Perplexity Search+23You.com+19Nimble+18Parallel+17Brave LLM Context+17Valyu+11Keenable+11

| No clear difference

|
Context.dev Search+10Linkup+6Jina+2Octen−7

| Clearly lower

|
Brave Search−14Firecrawl−19TinyFish−46Serper−47Bright Data−58Cloudflare → Ceramic−63

All questions, three agents, November 12–13, 2026
[image: Amplifying]

Each API is compared with Tavily Basic on the same questions with the same agents. A difference is clear when its 95% interval excludes zero. 6 of the 8 higher scores and 4 of the 6 lower ones remain clear after correcting for the number of comparisons. “No clear difference” does not show that two APIs are equally accurate.

### Scores for every API

The agents could read search results but couldn’t open a linked page. Serper, Brave Search and Bright Data returned snippets in the configurations we tested. They could find the right page and still leave out the fact the agent needed. Some Bright Data searches also ran into CAPTCHAs.

QuestionsAll questionsHarder questionsMain questions

Search API accuracy · All questions

No clear difference from the top scoreClearly lower than the top scoreProvider-recommended mode, run separately

All 60 questions: the 30 harder and the 30 main questions together. Each agent answered every question once with each API.

Search APIs ordered by share of answers that were correct (all questions, three agents), each agent’s own score, first-choice recommendations from coding agents, search time and list fee. Column headers sort the table.

|

| three agents

| Opus 5.5

| GPT-6.1 Sol

| Grok 4.7

| by agents

| harder questions

|

|
ExaAuto, highlights

| 91%; 95% interval 86% to 96%; no clear difference from the top score

| 95%

| 90%

| 88%

| 23%

| 1.7 s

| $7

|
Perplexity SearchSearch API snippets

| 89%; 95% interval 84% to 94%; no clear difference from the top score

| 95%

| 90%

| 83%

| 2%

| 0.6 s

| $5

|
Brave LLM ContextDefault per-URL limit · recommended mode

| 87%; a provider-recommended mode, run separately

| 92%

| 82%

| 88%

| —

| 1.2 s

| $5

|
You.comWeb, highlights

| 86%; 95% interval 79% to 92%; no clear difference from the top score

| 92%

| 88%

| 78%

| 0%

| 1.2 s

| $5

|
ParallelFast, with an objective · recommended mode

| 86%; a provider-recommended mode, run separately

| 90%

| 85%

| 82%

| 4%

| 0.8 s

| $1

|
NimbleStandard, US/en

| 84%; 95% interval 78% to 90%; clearly lower than the top score

| 88%

| 85%

| 80%

| 0%

| 1.4 s

| $5 (November 7)

|
ParallelBasic

| 84%; 95% interval 77% to 90%; clearly lower than the top score

| 88%

| 83%

| 80%

| 4%

| 1.7 s

| $5

|
Brave LLM ContextLLM Context grounding

| 83%; 95% interval 76% to 90%; clearly lower than the top score

| 90%

| 85%

| 75%

| —

| 0.7 s

| $5 (November 7)

|
TavilyAdvanced · recommended mode

| 79%; a provider-recommended mode, run separately

| 87%

| 75%

| 75%

| 37%

| 3.0 s

| $16

|
ValyuWeb only, short

| 78%; 95% interval 69% to 86%; clearly lower than the top score

| 77%

| 87%

| 70%

| 0%

| 5.0 s

| $3.13 (November 7)

|
KeenablePro

| 77%; 95% interval 68% to 85%; clearly lower than the top score

| 80%

| 77%

| 75%

| <1%

| 0.6 s

| $4 (November 7)

|
Context.dev SearchHighlights, 4,000 characters, US

| 77%; 95% interval 69% to 84%; clearly lower than the top score

| 88%

| 75%

| 67%

| 0%

| 3.7 s

| $4.40

|
LinkupFast, search results

| 72%; 95% interval 63% to 81%; clearly lower than the top score

| 77%

| 68%

| 72%

| 0%

| 1.4 s

| $5

|
JinaSearch + fetched page content

| 68%; 95% interval 59% to 77%; clearly lower than the top score

| 75%

| 77%

| 53%

| 0%

| 8.1 s

| Token-based (November 7)

|
TavilyBasic, general

| 67%; 95% interval 57% to 76%; clearly lower than the top score

| 77%

| 62%

| 62%

| 37%

| 1.9 s

| $8

|
OctenHighlights, 512 tokens

| 60%; 95% interval 50% to 70%; clearly lower than the top score

| 62%

| 63%

| 55%

| 0%

| 0.3 s

| $1 (November 7)

|
Brave SearchWeb search, extra snippets

| 53%; 95% interval 44% to 62%; clearly lower than the top score

| 63%

| 48%

| 47%

| 20%

| 0.6 s

| $5

|
FirecrawlWeb, highlights

| 48%; 95% interval 38% to 58%; clearly lower than the top score

| 48%

| 48%

| 47%

| <1%

| 2.4 s

| $7.60

|
TinyFishFirst page, US/en

| 21%; 95% interval 14% to 29%; clearly lower than the top score

| 25%

| 25%

| 13%

| 0%

| 1.7 s

| Free tier (November 7)

|
SerperGoogle organic snippets · US/en

| 19%; 95% interval 12% to 28%; clearly lower than the top score

| 25%

| 20%

| 13%

| 9%

| 1.4 s

| $1

|
Bright DataSERP API, Google organic snippets · US/en

| 8%; 95% interval 3% to 14%; clearly lower than the top score

| 15%

| 7%

| 3%

| 0%

| 3.2 s

| $1.50

|
Cloudflare → CeramicCeramic via Cloudflare gateway

| 3%; 95% interval 1% to 7%; clearly lower than the top score

| 2%

| 8%

| 0%

| 0%

| 0.9 s

| $0.25

|
No searchSame agents, no search of any kind

| 7%; 95% interval 2% to 13%

| 8%

| 12%

| 2%

| —

| —

| —

All questions, three agents, November 12–13, 2026
[image: Amplifying]

Download the full ranking by accuracy (PNG)

A dash under “Recommended” means the agents’ answers did not name that API on its own: they said “Brave Search” without saying which of Brave’s two APIs they meant. Hatched rows carry the provider’s recommendation share, because the agents named the product and not a mode. See how the recommended modes compare on score and fee.

### What did a correct answer cost?

On the 30 harder questions, search fees averaged 4.4 cents per correct answer with Serper and 1.0 cent with Exa. Serper had the lower list price ($1 per 1,000 searches against $7 for Exa). But the agents got only 4 of 90 answers right with Serper, compared with 81 of 90 with Exa. We counted the fee for every search, including searches that led to a wrong answer. Model fees are separate.

The chart covers all 60 questions. It shows accuracy and search fees per 100 questions, using list prices we recorded between October 7 and November 13, 2026. See the pricing dates and plans.

Accuracy and search feesCorrect answers across 60 questions versus search fees per 100 questions. Tavily and Parallel use Basic mode.

No other API is both cheaper and more accurateAnother API is cheaper and at least as accurate, or as cheap and more accurate

All questions, three agents, November 12–13, 2026
[image: Amplifying]

Download the cost and accuracy chart (PNG)

- Four APIs gave the most accuracy for their price. For Octen, Valyu, Perplexity Search and Exa, every cheaper service on the chart also had a lower score. At the low end, Octen cost $0.17 per 100 questions at list prices and the agents got 60% right. At the high end, Exa cost $0.84 and accuracy reached 91%.

- A low fee per search can still mean an expensive answer. We counted the fees for every search, including those that led to wrong answers, then divided by the number of correct answers. On the harder questions that came to 0.8 to 1.0 cents per correct answer for the six APIs that scored at least 75%. Tavily Basic cost 2.6 cents by that measure. In a separate run, Parallel Fast cost 0.2 cents. Compare fees per correct answer.

- The agents took price into account when we asked about it. On prompts about cost and scale they most often chose Brave Search and Serper, whose list fees are $5 and $1 per 1,000 searches. Per correct answer on the harder questions they cost 2.3 and 4.4 cents, because fewer of the answers were right. A recommendation made on price is a reasonable answer to that prompt, and the accuracy comparison above does not take price into account.

- The chart counts search fees only. If your model provider charges for the text it processes, an API that returns longer results will also add to that bill.

- Search time varied widely. On the harder questions, a single search took 0.3 seconds on average with Octen and 8.1 with Jina. Among APIs that scored at least 80% overall, Perplexity Search was fastest at 0.6 seconds per search.

- Jina and TinyFish are not on the chart because they do not charge a fee per search.

## How the same search service performed with different agents

Claude Code and Codex recommended Tavily most often. On the harder questions both answered more accurately with Exa. Cursor gave Tavily and Exa the same number of first choices and earned its highest score with Exa.

For each coding agent: the tested API it recommended most, that API’s score and rank on the harder questions when the same agent used it, and the API that scored highest with that agent

| Agent

| Recommended most

| That API’s score with this agent

| Highest score with this agent

| Claude CodeClaude Opus 5.5

| Tavily (49% of its answers)

| 67%, 27 points below the highest

| Exa and Perplexity Search (93%)

| CodexGPT-6.1 Sol

| Tavily (37% of its answers)

| 50%, 37 points below the highest

| Exa (87%)

| CursorGrok 4.7 Medium

| Tavily and Exa (24% of its answers each)

| Tavily: 53%, 37 points below the highestExa: 90%, the highest

| Exa (90%)

Harder questions, November 11–13, 2026
[image: Amplifying]

- The 19 APIs came out in much the same order with all three agents. Exa earned or shared the highest score with each of them on the harder questions.

- Exa led or tied for first with all three agents. Over all questions, Claude Code scored highest with Exa and Perplexity Search (95%), Codex scored highest with Exa and Perplexity Search (90%) and Cursor scored highest with Exa (88%).

- Below the top, a few APIs suited one agent better than another.

- Jina scored 77% with Codex and 53% with Cursor.

- Context.dev Search scored 88% with Claude Code and 67% with Cursor.

- Valyu scored 87% with Codex and 70% with Cursor.

- Each of those figures rests on 60 answers from one agent, so the gaps are uncertain, and we did not test whether they would repeat.

- On the harder questions, the widest gap was with Brave Search. Claude Code got 50% right, Codex 27% and Cursor 40%, although all three used the same settings.

- Each agent wrote its searches differently.

- Codex asked for results from a single website in 46% of its searches on the harder questions.

- Claude Code did so in 1%.

- Cursor sometimes answered without searching at all, in 78 of 570 attempts.

- Searches limited to one site failed more often. When an agent requested a single website using site:, 9% of searches came back empty, against 0.2% of plain-language searches. Those figures exclude Bright Data and Ceramic, which also failed for other reasons. Query results by API.

- If you run a search API, check how it handles the queries agents actually send. We saw these patterns in the search logs, but we didn’t test whether the wording of the searches caused the differences in accuracy.

## Choosing a search service for your product

- For routine lookups, compare fees and speed. Eight APIs got at least 90% right on the main questions. They included You.com, Valyu and Nimble, which no agent picked first. List fees across the group ranged from $3.13 per 1,000 searches with Valyu to $7 with Exa. Search fees per correct answer.

- For harder lookups, start with Exa and Perplexity Search. The agents got 90% and 87% right with them on questions about long documents and recent sources. If your customers rely on sources in a particular language, try both services on documents in that language.

- Specify which product and settings you’re buying. On the harder questions, the agents got 39% right with Brave Search and 76% with Brave LLM Context. Switching Tavily from Basic to Advanced took its score from 57% to 69% and doubled the search fee.

- Compare the finalists in your own app. The Fed example shows why the app matters. A product that opens the announcement has another chance to find the vote.

- Give your agent real customer questions and check its answers against the sources.

- For each service, record how often customers get a complete, correct answer, how long they wait and what the searches cost.

- Leave out the source hint if your users ask open-ended questions.

- Let the agent open links if yours can. That matters most with a snippet API such as Serper or Brave Search, because the agent may find the answer on a page whose search snippet left it out.

## How we tested

- On November 11, 2026, we asked each agent the same 20 prompts about choosing a search service three times in a Node app and three times in a Python app, producing 360 replies.

- On November 12 and 13, each agent answered all 60 benchmark questions once with each of 19 APIs. Each search returned up to five results.

- We used Claude Code with Claude Opus 5.5, Codex with GPT-6.1 Sol and Cursor with Grok 4.7 Medium throughout.

- Every factual question named an official source. We gave each agent one attempt with each API and allowed up to two searches. An app that opens the links or tries again can get different results.

## Results and methodology

- Web search in coding agents covers the search tools built into Claude Code, Codex and Cursor and the services they recommend.

- Agent Search Benchmark v1.0 gives the full scores and question-by-question results.

- Results by provider.

- Methodology covers the questions, settings, scoring, statistics and the limits of this test.

## Feedback and test requests

Have feedback on how we tested your API or a suggestion for one we should test next? Email team@amplifying.ai.
