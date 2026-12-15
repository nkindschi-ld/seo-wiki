# Fetch, Read, Reuse: How AI Search Agents Bend the Web's Rules

**Author:** Chen, Qazi, Canini, Fahmy (KAUST, LUMS)
**Publication:** arXiv preprint 2611.30546v1 (not peer-reviewed)
**Published:** 2026-11-23
**URL:** https://arxiv.org/html/2611.30546v1
**Data:** Controlled origins + search APIs of OpenAI, xAI, Anthropic, Google and 10 consumer apps, 2026-09-15 to 2026-11-10. Original HTML saved alongside as .html

---

## Full text (extracted from HTML via curl, 2026-12-14; scripts, nav and footer tags removed)

Fetch, Read, Reuse: How AI Search Agents Bend the Web’s Rules

Skip to main content

License: CC BY 4.0

arXiv:2611.30546v1 [cs.NI] 23 Nov 2026

# Fetch, Read, Reuse: How AI Search Agents Bend the Web’s Rules

Yixi Chen

Affiliation: KAUST,

,
Zafar A. Qazi

Affiliation: LUMS,

,
Marco Canini

Affiliation: KAUST,

and
Suhaib A. Fahmy

Affiliation: KAUST,

###### Abstract.

AI search agents form a new and fast-growing class of web traffic.
Like a browser, they fetch pages on demand for one user; like a transcoding proxy, they rewrite what they fetch; and like a shared cache, they answer other users’ questions from the stored copy.
The rules publishers rely on, such as robots.txt, Retry-After, and Cache-Control, were written for more familiar clients, so the agent’s vendor decides which of them to follow.
We present a black-box measurement study of how these agents fetch, read, and reuse pages, covering the search APIs of OpenAI, Anthropic, xAI, and Google and the consumer apps of ten services.
We find that OpenAI and xAI do not honor robots.txt, and no service acts on Retry-After.
Services silently read less than the origin served: OpenAI drops some formats, no service reads JavaScript-only content, and xAI reads only the first 0.5 MB of a page.
OpenAI, Anthropic, and xAI share fetched pages across users and largely ignore Cache-Control, so answers can reflect outdated pages for 30 minutes to a day or more.
Publishers therefore lack effective control: directives are advisory and followed selectively, describe the served page rather than the rewritten copy, and bound how long a copy is reused but not how many answers it serves.
We release our code and data.

## 1. Introduction

People increasingly get information from answers written by AI, whether from an assistant such as ChatGPT or from the summaries that search engines now place above their results.
A study of ChatGPT usage found that seeking information, a close substitute for web search, grew from 14% to 24% of messages in a single year (OpenAI, 2025b), and Google reports strong growth in queries to its AI Mode (Kopack, 2026; Lang et al., 2026).
With such an answer on the screen, few people go on to the sources.
In a Pew Research Center study, Google users clicked a link inside a AI summary in only 1% (Chapekis and Lieb, 2025).

The pages behind these answers are still read, but increasingly by the AI instead of the person.
Fetches triggered by questions to AI assistants grew more than 15-fold on Cloudflare’s network over 2025 (Belson, 2025), and by mid-2025 such fetchers already made up about a fifth of the AI bot traffic Fastly observed (Mathur et al., 2025).
Publishers, meanwhile, receive few visitors in return, as AI platforms request far more pages than they refer visits back (Cloudflare, 2026a; Tomé, 2025; Belson and Rhea, 2025).
A growing share of the web is thus read not by people but by AI assistants that search and fetch pages on their behalf, forming a new class of web traffic. We refer to these as AI search agents.

How these agents behave matters because the web runs on a loose contract between servers and clients: a server states its rules, and clients largely follow them.
A site lists in robots.txt what crawlers may read, uses Cache-Control to say how long a copy of a page may be reused, and sends Retry-After to ask clients to back off.
Each rule was written with a familiar kind of client in mind.
A browser fetches a page to show it to one user, a crawler fetches many pages for a search index or a training corpus, and a shared cache stores copies to serve many users.

Table 1. Key findings, the parties they affect, and why (our assessment). Table 21 gives the reasoning for each party.

|

Stage

|

Sec.

|

Finding

|

Affects

|

Why it matters

|

Fetch

|

§ 3.1.1

|

robots.txt not honored (OpenAI, xAI)

|

Publisher

|

A publisher’s robots.txt opt-out does not stop these fetchers.

|

|

§ 3.1.2

|

Retry-After ignored (all); xAI sends parallel requests

|

Publisher, CDN

|

An origin cannot ask these fetchers to back off, so retries and parallel requests add load to the origin and CDN.

|

Read

|

§ 3.2.1, § 3.2.2

|

OpenAI drops some formats (e.g. JavaScript not read)

|

Publisher, user

|

Part of what the page served never reaches the answer: the publisher’s content goes unseen, and the user is not told..

|

|

§ 3.2.3

|

xAI reads only the first 0.5 MB

|

Publisher, user, vendor

|

The cap bounds the vendor’s cost, but the rest of a long page never reaches the answer, and the user is not told.

|

Reuse

|

§ 3.3.1

|

Pages shared across accounts (OpenAI, Anthropic, xAI)

|

Publisher, vendor, user

|

One fetch serves many users: less load and cost, but a publisher paid per fetch is paid once and users may get old copies.

|

|

§ 3.3.2, § 3.3.3

|

Cache-Control largely ignored (OpenAI, Anthropic, xAI)

|

Publisher, user, CDN

|

Updates and corrections reach answers 30 minutes to a day or more late, and the answer does not show the copy’s age.

|

|

§ 3.3.4

|

Failed fetches are cached

|

Publisher, user

|

A page stays out of answers after its error is fixed, so users miss content the publisher has restored.

Of these clients, crawlers have drawn the most scrutiny.
AI training has made crawling more costly: Wikimedia reports that AI crawlers favor rarely read pages, which miss its regional caches and fall through to its origin datacenters (Wikimedia Foundation, 2025), and prior work measures whether crawlers follow publishers’ rules (Kim et al., 2025; Cui et al., 2025; Liu et al., 2025).
Far less is known about AI search agents, which fit none of these roles cleanly. Instead, they combine three roles: they fetch pages on demand for one user (a browser), rewrite what they fetch (a transcoding proxy), and answer other users’ questions from the stored copy (a shared cache).
We therefore model an agent as three stages (fetch, read, and reuse) and ask which existing rules govern each:

- ∙\bullet

Fetch. Like a browser, it fetches a page on demand for one user. Unlike a browser, it hands the page to software rather than to the user, which arguably brings it under robots.txt. Like any client, it should back off when a server sends Retry-After.

- ∙\bullet

Read. Like a transcoding proxy, it rewrites the page before use, here into a form the model can consume. No HTTP rule governs what it may drop along the way or what it must tell the user.11
1

The closest is Cache-Control: no-transform (Fielding et al., 2022a), which restricts what an intermediary may change, not what the client that consumes the page does with it or tells its user.

- ∙\bullet

Reuse. Like a shared cache, it may answer other users’ questions from a stored copy, which is what Cache-Control is meant to govern.

An agent only partly fits each role, so its vendor can decide which of that role’s rules apply, and no rule yet says what the agent as a whole should do.
Vendors already disagree, starting with robots.txt.
OpenAI states that because ChatGPT-User is initiated by a human and not used for automatic crawling, “robots.txt rules may not apply” (OpenAI, 2026c).
Anthropic says its bots respect robots.txt, with no exemption for user-initiated fetches (Anthropic, 2026), and xAI’s documentation does not say either way (xAI, 2026).

The cost of these choices falls on parties with no say in them.
Publishers face bursts of fetches with no reliable way to govern how their pages are accessed (Wikimedia Foundation, 2025), and the CDNs and hosting infrastructure behind them absorb the same bursts (Mathur et al., 2025).
Once a page is fetched, the publisher also loses control of it: the copy may be rewritten, stored, and used to answer other users, so a publisher that charges per fetch (Teixeira et al., 2026) cannot tell how many answers a single fetch served.
Users cannot tell whether an answer came from an outdated copy or, when a cited answer is wrong, whether the fault lies with the page, the retrieval, or the model.
Citations offer little help, as generative search engines often fail to support their statements with them (Liu et al., 2023; Jaźwińska and Chandrasekar, 2025).
Neither publishers nor users can see what the agent did with the page.

We expose this behavior from the outside through a black-box measurement study of how commercial AI search agents fetch, read, and reuse web pages.
We test the search APIs of OpenAI, Anthropic, xAI, and Google, and the consumer apps of ten services, used through free, logged-in browser accounts: ChatGPT, Claude, Gemini, Grok, DeepSeek, Le Chat, Qwen, Meta AI, Perplexity, and Copilot.
We serve test pages from origins we control and log every request.
Each page carries a unique code, which lets us tie every answer to the request that fetched its source and tell a fresh fetch from a reused copy.
We validate the results on public pages and release our test pages, probe code, and measurement data (Appendix G).22
2

Code: https://github.com/sands-lab/aisearch-probe, data: https://github.com/sands-lab/aisearch-data

Our findings follow the same three stages; Table 1 summarizes them and the parties each one affects.

- ∙\bullet

Fetch. OpenAI and xAI do not honor robots.txt (§ 3.1.1). No service acts on a Retry-After header, and services otherwise handle failure differently: OpenAI retries server errors, Anthropic gives up after one failure, and xAI sends parallel requests (§ 3.1.2).

- ∙\bullet

Read. What a service reads can differ from what the origin served. OpenAI drops some formats after fetching them, no service reads content that appears only through JavaScript, and xAI reads only the first 0.5 MB of a page without telling the user (§ 3.2.1, § 3.2.2, § 3.2.3).

- ∙\bullet

Reuse. OpenAI, Anthropic, and xAI answer one user’s question from a page fetched for another and largely ignore Cache-Control (§ 3.3.1, § 3.3.2). After a page changes, answers can reflect its old version for about 30 minutes to a day or more (§ 3.3.3). Failures are reused too: a page that once failed can stay out of answers after it is fixed (§ 3.3.4).

Taken together, these results point to three gaps in publishers’ control over this traffic.
Existing directives are advisory, and vendors follow them selectively.
A directive describes the page the origin served, not the rewritten copy a service keeps.
And Cache-Control bounds how long a copy may be reused, not how many answers it may serve.
We discuss which of these gaps existing mechanisms can close and where new ones are needed (§ 4.1).

## 2. Methodology

Figure 1. Measurement testbed.
A measurement client sends a question to a service (left), directly or through OpenRouter.
The service’s fetcher requests pages from three kinds of origin (right): two we operate, Origin A behind a CDN with caching bypassed and Origin B served directly, and public sites, which we observe only through the answer.
For our origins, the orchestrator provisions content and failures and reads the access log.

We measure how AI search agents fetch and reuse web pages.
To test various AI services (OpenAI, Anthropic, xAI, or Google), we create a test suite, each consisting of a URL and a question about it; our results are based on the answers to each question.
Specifically, there are two kinds of test:

- ∙\bullet

Controlled tests run against two origins we operate.
Because we control them, we can change a page, inject failures, set response headers, plant codes in a page, and read every request in the access log, so each behavior can be tied to a controlled change.

- ∙\bullet

Public checks repeat selected tests on third-party sites.
We cannot read their logs or change their pages, so a public check can observe only the answer.
Of our findings, only two can be checked this way: file-type handling and answer staleness.

The rest of this section follows the path of a test: the services we ask (§ 2.1), the origins and sites we point them at (§ 2.2), the pages and questions we send (§ 2.3), and how we run and repeat the tests (§ 2.4).

### 2.1. Services Under Test

We test the AI search services of four vendors: OpenAI, Anthropic, xAI, and Google.
The controlled tests reach them through their APIs; a separate set of tests uses their consumer apps.
We call each tested system a service, the HTTP client inside the service to reach origins is its fetcher, and the company behind the service is its vendor.

API access.
We query OpenAI’s gpt-5-mini and xAI’s grok-4.3 through OpenRouter, and Anthropic’s claude-sonnet-5 through Anthropic’s own API.
OpenRouter forwards each vendor’s own fetcher, so the origin sees the vendor’s fetcher and not OpenRouter’s (§ C.5).
An account is one API key, at a vendor or at OpenRouter.
Each experiment uses one account per service, except the sharing experiments, which need two: one direct vendor key and one OpenRouter key, with the same model (§ 3.3.1).
For each call, we record the reply, the input token charged,33
3

Tokens are the pieces of text a model reads, and APIs bill by them; input tokens cover our question and the fetched page URL. any error code, and the fetch tool’s own report where the API gives one, such as Google’s fetch status or Anthropic’s retrieval time.

We use gemini-3.1-flash-lite through Google’s free-tier API and report it separately from the other three.
The one exception is the same-caller reuse check on our controlled origins, which used gemini-2.5-flash because gemini-3.1-flash-lite did not give usable answers for these (elaborated in § D.6).

Consumer apps.
We also tested the apps of Claude, ChatGPT, Gemini, Grok, DeepSeek, Mistral (Le Chat), Qwen, Meta AI, Perplexity, and Copilot, using free, logged-in browser accounts.
A researcher entered each question into the app and returned the full reply for processing results.
Web search was enabled wherever the app had a switch; apps without one use search on their own.
For the apps, the sharing test used two accounts, one belonging to an author and one to a volunteer (§ 3.3.1)

### 2.2. Test Targets

Controlled origins.
We operate two origins, Origin A (probe.attentionhub.org) and Origin B (agentfetchlab.com), which serve the same content and differ only in how they deliver it (Fig. 1); we call them the controlled origins.
Origin A sits behind Cloudflare, a widely used CDN, with caching off so that every request reaches our server.44
4

Its responses carry cf-cache-status: DYNAMIC.Its backend has no public IP and is reached through a reverse proxy.
However, a CDN may rewrite response headers: our ETag did not reach clients on this origin (§ 3.3.2).
Thus, on Origin B, we serve it directly by Caddy on a public IP, with no CDN or other intermediary.
Neither origin restricts AI fetchers: both serve the same robots.txt, which allows every crawler on every path.55
5

Cloudflare does not change the file on Origin A, and all three vendors’ fetches reached our server throughout the study.On Origin B, every page carries an ETag and a Last-Modified date, and the server answers a conditional request using either with a 304 code.
On Origin A, Cloudflare removes the ETag but passes Last-Modified, and the 304 code still works.
Both origins serve HTTP/2 and advertise HTTP/3.

One orchestrator drives the controlled origins: it provisions content and failures and reads each origin’s access log.
We ran every experiment on Origin A first, to explore the behavior, and then repeated it unchanged on Origin B, which has no CDN, to check that the findings do not depend on the CDN.The findings agree on both origins, apart from two injected faults that Cloudflare reports differently from Caddy (§ D.2).

Public sites.
Since we do not control content nor HTTP serving, here we aim to measure what file types AI search handles and whether fresh content is consistently used.
Public tests use three sets of third-party targets.
For file types, we use public files: sitemaps, feeds and llms.txt files announced by popular sites.
For staleness, we use two sets.
Public files test file types: sitemaps, feeds and llms.txt files announced by popular sites.
The other two sets try to answer the same question: does a service fetch the latest page, or answer from an old copy?

Changing pages are homepages of popular sites that change often.
They cover many sites, but we can only tell whether the answer matches the current page or an older one.
Counter endpoints are public endpoints that return one value that only rises, such as a blockchain’s block height.
They cover fewer sites, but the value in the answer tells us exactly how old the copy is.
How we choose them is in § C.3.

### 2.3. Probe Design

This section describes the controlled tests.
Public checks use third-party pages we cannot change, so none of it applies to them (§ C.3).

Pages and codes.
Our default test page is a 2 KB HTML document generated from a line-based source of frozen prose.
The same source can be rendered as plain text, Markdown, JSON, XML, CSV, PDF or DOCX (§ C.4).
Each experiment varies one thing about the page, such as its size (up to 2 MB), media type or response status, and holds everything else fixed.
To attribute each answer to the page, run, and service that produced it, and to show that the service read the page and did not guess or recall it, we embed unguessable codes in each page, as earlier cache-deception studies plant markers to see where content ends up (Mirheidari et al., 2020).
The codes are derived from the page ID and a secret known only to the origin and the measurement client.
Some experiments place five codes at known depths of a longer page, or deliver them through scripts and data blocks (Fig. 5).
We elaborate on how we construct these pages in § C.4.

Questions.
Each test sends a URL and one question.
Unless an experiment needs a different answer, the question asks for the page’s ID and the code at a given depth, quoted exactly (§ C.1).

Attribution.
Every page has a fresh ID, and its URL carries a service tag.66
6

In the format https://<origin>/<page-id>.html?<service-tag>

We match the client’s questions to origin requests by URL and time, so attribution does not depend on a fetcher’s User-Agent or source IP.
The services treat URLs with different tags as different pages (§ E.1), so one page can be asked about under several tags without interference.

Reuse.
To tell reuse of a page from reuse of an earlier answer, our reuse tests ask successive questions about different codes on the same page.
The later code is absent from earlier answers, so a correct answer with no new origin request shows that the page itself, not the earlier answer, was reused.

### 2.4. Procedure

Runs.
Unless otherwise stated, we test each condition in at least three independent runs, each with fresh page IDs.
We started runs between 15 September and 10 November 2026, mostly between 06:00 and 20:00 UTC, and about a quarter on a weekend.The ethical considerations are in Appendix A.

Timeouts.
Each API call has a five-minute timeout; a call that exceeds it is recorded as failed.

Where we measure from.
The measurement client runs on a server in Saudi Arabia, except for our own downloads of public pages, which ran from a server in the United States.

## 3. Results

We organize the results by the three phases of a retrieval, which are also the three actions of the title: fetch, how a service requests a page from the origin (§ 3.1); read, what it does with the page after fetching it and before answering (§ 3.2); and reuse, how it keeps and reuses the page across later questions (§ 3.3).
Each subsection reports the controlled test first and, where one is possible, a check on public sites (§ 2.2).
Two findings have such a check: file-type handling (§ 3.2.1) and answer staleness (§ 3.3.3).
The others need the origin’s log or control over the page, which public sites do not give us.

### 3.1. Fetch: Identity and Failure Handling

Servers set access rules for the clients that fetch from them, and these rules can depend on the client’s role.
Here we test how the services meet them: who they say they are, how many requests each question generates, and how they respond to robots.txt and to failures.

#### 3.1.1. Fetcher Identity and robots.txt

Earlier work studies whether crawlers follow robots.txt (Liu et al., 2025; Kim et al., 2025; Cui et al., 2025).
We ask whether the same holds for the fetches AI search agents make for a user.
A server first has to know who is fetching.
The IETF Crawler Best Practices draft recommends that crawlers identify themselves in the User-Agent header (Illyes et al., 2026), but the header is self-declared and cannot be verified (Kaiserman, 2025); Cloudflare’s Web Bot Auth uses signatures instead (Conroy, 2026).
Prior reports describe Grok’s fetcher as impersonating browsers and repeating requests (Stackfox, 2026; DataDome, 2025), so we cannot rely on the declared identity.
Instead, we put a service-specific tag in every URL we send, so every origin request can be attributed to a service (§ 2.3).

Table 2. How the API fetchers identify themselves and how many requests they send per question (median).
For Anthropic, 99.9% is the share of page requests preceded by a robots.txt request within the hour.

| Service

| User-Agent

|

Requests

per question

|

Source

IPs

|

Requests

robots.txt

| OpenAI

| ChatGPT-User

| 1

| 235

| No

| Anthropic

| Claude-User

| 1

| 47

| Yes (99.9%)

| xAI

| macOS browser

| 6

| 7,774

| No

Identity and request multiplicity.
OpenAI and Anthropic send vendor-specific User-Agent names, while xAI sends browser User-Agent strings,77
7

On both origins, xAI’s requests used one of two strings around equally, a macOS Safari one and a macOS Chrome one. so the header does not identify requests from xAI.
xAI’s fetcher also sends a median of six requests per question.
In contrast, OpenAI’s and Anthropic’s send one.
xAI’s requests come from far more source addresses, spread over more than a thousand networks (ASNs), while OpenAI’s and Anthropic’s come from one or two cloud networks.
In a manual check of 100 random xAI requests, only 38 came from hosting providers, so most do not come from data centers (§ D.1).

This matches the prior reports of Grok’s browser impersonation and repeated requests (Stackfox, 2026; DataDome, 2025); § 3.1.2 shows that xAI sends these requests in parallel, whether or not the origin fails.

robots.txt.
Only Anthropic’s fetcher requests robots.txt.
A Claude-User fetcher reads it within a second before its first page request, and it reuses the rules it retrieved from robots.txt between page fetches (Table 2).
We observed no such request from ChatGPT-User, and none attributable to xAI’s browser-like fetcher.88
8

We identify the vendor by a tag in the test page’s URL, which we cannot add to /robots.txt, because the fetcher requests it on its own; so xAI’s browser-like User-Agent strings leave no way to attribute such a request.

This agrees with what the vendors state (OpenAI, 2026c; Anthropic, 2026).
How long Claude-User keeps the rules before reading them again is in § D.4; whether the consumer apps request robots.txt is in § D.3.

#### 3.1.2. Retries and Backoff Under Failure

The status code of a failed response tells a web client what to do next.
After a temporary failure (500, 503, 429) a client may retry, and a Retry-After header can say how long to wait first, although a client is not required to comply (Fielding et al., 2022b; Nottingham and Fielding, 2012).
After a permanent one (403, 404) a retry is pointless, and a redirect loop should be cut off.
We serve each of these from our origin and record the requests that follow, to see whether a fetcher retries or stops, whether it waits as told, and how many requests one question sends.
Table 3 gives the counts for a 500 (Internal Server Error), a 403 (Forbidden) or 404 (Not Found), and a redirect loop; the Retry-After tests and the other faults are in § D.2.

Table 3. Requests that reached our origin per question; 1 means a single request, with no retry.
Retry: a later request after a response; parallel: concurrent requests, so not all are retries.
For the redirect loop, the number of redirects followed.
The full table is in § D.2.

| Origin response

| OpenAI

| Anthropic

| xAI

|

500 Internal Server Error
[-1pt]temporary: a retry is allowed

|

3–8
[-1pt]retry

|

1
[-1pt]no retry

|

5–7
[-1pt]parallel

|

403 Forbidden, 404 Not Found
[-1pt]permanent: a retry is pointless

|

1
[-1pt]no retry

|

1
[-1pt]no retry

|

4–14
[-1pt]parallel

|

Redirect loop
[-1pt]should be cut off

|

1
[-1pt]x

|

9
[-1pt]x

|

57–77
[-1pt]parallel

No service waits for Retry-After.
A server sends Retry-After to tell a client how long to wait before trying again.
We attached a ten-second Retry-After to a 503 (Service Unavailable) and to a 429 (Too Many Requests).
However, no service waited the ten seconds and then retried: each either did not retry or retried without respecting the delay..
Namely, OpenAI retried the 503 before the ten seconds were up, and did not retry the 429; Anthropic did not retry either.
xAI sent its usual overlapping requests, so no retry stands out.99
9

We confirmed with curl that Retry-After arrived through Cloudflare to an outside client.
We cannot verify what each vendor’s fetcher received.

xAI sends overlapping requests.
xAI made four to seven requests even for a 404 or an empty successful page, and 12–28 when the response was cut off (Table 3, Table 12).
The requests overlap in time, so they are parallel fetches rather than retries.

Anthropic barely retries; OpenAI retries only server errors.
Anthropic sent only one request in almost every case, so a single failure ended the question.
OpenAI sent three to eight requests after a 500, but only one after a 403 or 404 (more cases in § D.2).
Whether a failure is remembered across questions is tested in § 3.3.4.

Redirect loops.
Given an endless redirect, OpenAI followed one redirect, Anthropic nine, and xAI issued 57–77 parallel hops.

A failed fetch costs the caller nearly as much as a successful one.
For the same 2 KB page, a failed fetch uses about as many input tokens as a successful one, for all three vendors (Fig. 9, § D.7).
What accounts for the cost of a failed fetch is not visible from outside the service.

### 3.2. Read: Content Handling and Cost

A fetch that reaches our origin does not mean the service uses the page in its answer.
We test which formats, script-delivered text, and page sizes survive the fetch, and what each costs in input tokens.

#### 3.2.1. Document Formats

A service may fetch a document without using its contents in an answer.
We test which document formats the services can read: each file contains codes, and we check whether the answer repeats them.
Each trial uses a new test file in one of eight formats: HTML, plain text, Markdown, JSON, XML, CSV, PDF, or DOCX with five codes (§ C.4).
We record whether the service requested the file, which codes appear in its answer, and whether it says it cannot read the format.

Changing the format also changes the file’s bytes, in both content and length.

To isolate the Content-Type header we serve one byte-identical 2 KB body under five different values and ask for its codes.

Table 4shows which documents each service used in its answer.
Every service fetched every document, and the results are the same on both origins.

Table 4. Which documents do AI fetchers use?
Every fetcher retrieved every file format from our origin, but not every format was used in the answer.
✓: the answer returned all five requested page codes; ×\times: the service reported an unsupported content type.

|

|

OpenAI

|

Anthropic

|

xAI

| (a) One source, eight formats

|

HTML, plain text, JSON, PDF

|

✓

|

✓

|

✓

|

Markdown, XML, CSV, DOCX

|

×\times

|

✓

|

✓

| (b) One body, five Content-Types

|

text/html, text/plain

|

✓

|

✓

|

✓

|

text/markdown, application/xml, text/csv

|

×\times

|

✓

|

✓

OpenAI rejects four of eight formats.
OpenAI answered with all five requested values from HTML, plain-text, JSON, and PDF documents.
For Markdown, XML, CSV, and DOCX, it instead reported an unsupported content type.
Markdown is a notable case: document-ingestion tools such as MarkItDown (Microsoft, 2024) and Docling (Auer et al., 2024) deliberately convert source documents to Markdown for LLM use.
Anthropic and xAI answered from all eight formats.
OpenAI’s fetcher still downloaded all four rejected formats, so the rejection happens after the fetch, not before it.

OpenAI decides by the Content-Type header, not the content.
The format test changes both the body content and the header, so it cannot tell which one decides whether OpenAI reads the document.
We therefore serve one 2 KB body, the same byte for byte, under five Content-Type header values.
OpenAI answered under text/html and text/plain, but reported an unsupported content type under text/markdown, application/xml, and text/csv.
Anthropic and xAI answered under all five.
With the bytes fixed, the header alone decided whether OpenAI used the page.

The request headers accept every format.
Anthropic sent Accept: */*; OpenAI and xAI sent browser-style lists with a wildcard fallback.
OpenAI’s list included application/xml, although it rejected the XML response.

On public sites.
Public files show the same pattern: OpenAI and Google refuse some XML files, while Anthropic and xAI read them (§ D.5).
OpenAI refused 98% of XML files, served as application/xml or text/xml, but read 95% of plain-text files from the same kind of sites; its answers quote the fetcher’s “Unsupported content-type” error.
Google refused every application/xml file but returned content for most text/xml files, and its error is generic;1010
10

Every refusal carried URL_RETRIEVAL_STATUS_ERROR and every successful read URL_RETRIEVAL_STATUS_SUCCESS.
The error value names no cause; it does rule out Google’s separate statuses for unsafe or paywalled content.
Google is included here only: it is excluded from the controlled tests (§ 2). because both are XML, the Content-Type header is the likely trigger, though Google does not say so.
Anthropic refused plain text (19%) about as often as XML (14–19%) and blamed the site’s domain, not the format.
xAI rarely refused, but returned 47% of the text/xml files flattened into one line.

#### 3.2.2. JavaScript-Dependent Content

Many sites insert their main text with client-side JavaScript, so a fetcher that does not run scripts sees a different page from a browser user.
Vercel reports that most AI crawlers do not render JavaScript (Zecchini et al., 2024); we test the user-triggered fetchers directly, with test pages that hide some codes behind a script.
We describe the test pages and runs in § C.4.

Table 5. Do AI fetchers see text that JavaScript puts on a page?
Only the plain-HTML code ever appeared in answers, for all three services.

|

Version

|

Where the other codes sit

|

Readable in page source?

|

In answer?

|

Plain HTML (baseline)

|

HTML body text

|

Yes

|

Yes

|

Inline script

|

Scrambled in an inline script

|

No

|

No

|

External script

|

Scrambled in a .js file

|

No

|

No

|

Data block

|

JSON block, copied in by a script

|

Yes

|

No

|

JSON-LD

|

JSON-LD block, never displayed

|

Yes

|

No

Table 5lists the five versions.
The plain-HTML version is our baseline; for this, all three services returned all five codes in every sitting, so the page itself is readable.

First, do the fetchers run scripts?
In two versions of the page, the codes are scrambled inside a script (Table 5), so they can be read only by running the page’s decoder.

No service returned them.
No service requested the imported .js file, including xAI, which sent five to seven page requests per question with browser User-Agents (§ 3.1.1).
We saw no sign that any fetcher runs page scripts.

Second, do they at least read text inside a script tag?
In the data-block and JSON-LD versions, the codes are in the HTML as plain text, yet no service returned them.
This suggests that the fetchers remove the content of <script> tags before the page reaches the model, as HTML-to-text conversion commonly does; we infer this from the answers and cannot observe the pipeline (§ 4.3).
It also differs from Vercel’s remark that JSON data in the initial HTML response may still be indexed (Zecchini et al., 2024).
Anthropic’s fetch tool with dynamic filtering (§ 3.2.4), in which the model writes a program to analyze the fetched page, did not help either.

Text that a site supplies only through JavaScript or in a script block, such as JSON-LD, is therefore invisible to all three fetchers.
About 40% of the popular-site homepages we checked embed JSON-LD, so this content is likely missing from many answers, although we did not measure this over public pages.

#### 3.2.3. Document Size

A fetch of a long page does not show that the whole page informs the answer, or what it costs.
We serve pages from 4 KB to 2 MB with codes at known depths (§ 2.3), and record which codes the answer reports and the input tokens the API charges.
Note that no fetcher sent a Range header, although our origin supports byte ranges: every request asked for the whole page.

Figure 2. Input tokens (page content given to the model).
(a) Tokens vs. page size; the dotted line is where xAI stops reading (∼{\sim}500 KB).
(b)–(c) Anthropic with dynamic filtering (DF) on or off, by file type for an 8 KB page and by HTML page size.
Points and bars are means of up to 3 runs, whiskers show min and max.
The label above each DF-on bar is its mean divided by the DF-off mean.

xAI reads only the first half megabyte.
OpenAI and Anthropic returned every code at every size up to 2 MB.
xAI did the same through 512 KB, but on the 1 MB and 2 MB pages it returned only the codes within the first half megabyte, in every trial on both origins.
Both origins sent the whole page in every one of these requests, so the limit applies to what xAI reads, not to what it downloads.
Because xAI sends several requests per question (§ 3.1.1), a 2 MB page is served several times for an answer that uses only its first half megabyte.

Input grows with page size only for Anthropic.
Anthropic’s reported input token count kept growing roughly with page size, to about 760 K tokens at 2 MB with no plateau.1111
11

We did not set Anthropic’s max_content_tokens limit in these runs (Anthropic, 2025).
OpenAI’s and xAI’s count rose on small pages, then stayed within a broad band up to 2 MB (Fig. 2a).
The two bounded services differ in what they deliver: OpenAI returned all five codes at a bounded cost, whereas xAI’s bounded input coincides with the loss of content beyond about 0.5 MB.

At the small end the order reverses: on a 4 KB page OpenAI reported more than twice the input of the others, because most of its input is not the page (about nine times our estimate of the page’s own tokens, against four for Anthropic and xAI) but search and tool context (OpenAI, 2026a).
This is an end-to-end difference, not a statement about how OpenAI reads the page.1212
12

We estimate page-content tokens from Anthropic’s 2 MB run.
Ratios for OpenAI and xAI are approximate because their tokenizers differ.
These runs used the basic fetch tool; § 3.2.4 shows how much more the direct path with dynamic filtering costs.

#### 3.2.4. Dynamic Filtering and Input Cost

A retrieval tool may process a document before the model answers, which the origin log cannot show.
We compare two versions of Anthropic’s fetch tool on the same pages, model, and question: the basic version, and a newer one with dynamic filtering, which can execute code to select fetched content (Anthropic, 2025).1313
13

The versions are web_fetch_20250910 (basic) and web_fetch_20260209 (dynamic filtering, direct API only).
We compare API-reported input tokens, tool traces, and answers.

Dynamic filtering increased input on these pages.
Dynamic filtering aims to reduce input by selecting relevant content from a fetched document.
On our 8 KB pages, however, the version with filtering reported roughly 8–22 times as many input tokens as the basic version across all eight formats (Fig. 2b).
Enabling dynamic filtering also makes input tokens vary widely across repeated runs, where they were stable without it.

The HTML comparison shows that the increase persisted at larger page sizes (Fig. 2c); one 128 KB call reported about 2 million input tokens.1414
14

This single call cost approximately $4, so we did not test larger pages; the median public homepage we measured is 158 KB.

The filtering calls ran code (their traces contain code_execution blocks, which the basic calls never did), yet gained nothing: both versions answered the question about the deepest code, and filtering used more input tokens.
Filtering is meant to discard irrelevant content, and our question needs codes from across the whole page, so there was little to discard.
We did not test pages where most of the content is irrelevant to the question, where filtering may save tokens.

### 3.3. Reuse: Caching and Sharing

We ask whether information fetched for one query is reused later: by whom, for how long, and is this despite what the origin says.
Each test has three steps.
First, a warm-up question makes the service fetch a page we serve.
Then, after a gap, the origin keeps the page, changes it, or makes it fail.
Finally, a repeat question asks for a code that only a new fetch could return, and the origin log shows whether one happened (§ C.6).

#### 3.3.1. Reuse and Sharing Across Callers

Does a page fetched for one caller serve another?
After a warm-up question fetches a page, we ask the repeat question from a different caller: a different model, account, or app login.
The repeat question asks for a different code on the same page, so only the page’s content, not a replay of the first answer, can answer it.
Table 6 shows, for each change of caller, whether the service reused the page.
The API and app trials used separate pages, so they do not test reuse between the two.

Table 6. Is a later question answered from a page that an earlier question made the service fetch, with no new request to our origin?
Yes: in every trial (3–6 per cell); No: in none; otherwise the share of trials. —: not tested (most apps do not let us choose the model, and we did not vary the apps’ location).
The “later caller” is the one asking the second question.
Gemini API: gemini-2.5-flash (§ D.6).

|

| API

| Consumer app

| Later caller is…

| OpenAI

| Anthropic

| xAI

| Gemini

| ChatGPT

| Claude

| Grok

| Gemini

| the same account (new query or chat)

| Yes

| Yes

| Yes

| No

| Yes

| Yes

| 1 of 3

| Yes

| the same account, a different model

| Yes

| Yes

| Yes

| —

| —

| —

| —

| —

| a different customer

| Yes

| Yes

| Yes

| —

| Yes

| Yes

| 2 of 3

| No

| a different customer, called from the US

| Yes

| Yes

| Yes

| —

| —

| —

| —

| —

Reuse across API callers.
OpenAI, Anthropic, and xAI shared page content across models and accounts in every completed trial (Table 6).1515
15

The account comparison paired a direct vendor account with an OpenRouter account using the same model.
Gemini is the exception: it fetched the page again on every question, even from the same caller minutes later, so it had no copy to share. This matches Google’s documentation, which says that its tool reads a page from an index cache when the page is indexed and fetches it live otherwise (Google, 2026c); our pages were new.

Consumer apps show a narrower and less consistent pattern.
ChatGPT and Claude reused the page in a new chat and shared it across separate logins in all three sittings.
Grok did so inconsistently: it reused the page in one of three sittings and shared it across logins in two, and fetched again otherwise.
The full eight-app comparison appears in § E.3.

#### 3.3.2. Cache-Control and Conditional Requests

HTTP origins can specify when a response may be reused through Cache-Control and Expires (Fielding et al., 2022a).
Validators such as Last-Modified let a client check whether a retained response has changed (Fielding et al., 2022b).
We test whether these signals affect how often a service reuses a page or requests it from our origin.
We serve the same 2 KB page under each of 19 header settings and ask about it again after 2.5 to 80 minutes (§ E.4).
Table 7 summarizes the outcome.

Table 7. Was a page answered from a stored copy, with no origin request, when re-asked up to 80 min later?
Columns give the page’s Cache-Control setting.
OpenAI and xAI behaved identically in every run and for all 19 settings (Table 18).
OpenAI fetched the page again after about 30 min under every setting, including none, so this is not a response to the header.
OR = via OpenRouter, D = direct.

|

|

| Reused?

| Run

| Route

| no-store

| private

| no-cache

| None

| Anthropic

| 7 Oct

| OR

| Yes

| Yes

| Yes

| Yes

| 15 Oct

| D

| Yes

| Yes

| Yes

| Yes

| 17–21 Oct, 6 runs

| D (5), OR (1)

| No

| Yes

| Yes

| Yes

| OpenAI

| Yes

| Yes

| Yes

| Yes

| xAI

| Yes

| Yes

| Yes

| Yes

The header did not change reuse, except for Anthropic’s no-store.
OpenAI answered from a stored copy for about 30 min whatever the header said, then fetched the page again.
xAI never fetched a page again during our test, even for pages marked no-store or no-cache.
Anthropic also ignored the header until 15 October.
From 17 October on, in every run and on both routes, it fetched no-store pages again on every question, but still reused pages marked private or no-cache, or with no directive (Table 7).

No API fetcher revalidated.
On both origins we observed no If-Modified-Since or If-None-Match request from the three API fetchers: whenever they asked again, they asked for the whole page.1616
16

Among the consumer apps, only Mistral sent a conditional request, one If-Modified-Since, and our origin answered it with 304 Not Modified.

On public pages, Anthropic’s copies outlive the header.
For pages that set a limit on reuse, 76% of its answers came from a copy older than the header allows.
Even for no-store pages only 42% followed it, and the rest were answered from copies a day old or older.1717
17

One page that sets no-store was answered from a copy almost six days old, and one that sets max-age=60 from a copy a day old.
Pages marked private, which a cache shared between users should not store, still got an old copy 81% of the time, and Anthropic shares stored copies between callers (§ 3.3.1).

#### 3.3.3. Retention and Renewal

Without conditional validation (§ 3.3.2), a service may keep answering from an older copy after its source changes.
We first measure when a correction becomes visible in origin requests and answers.
We then compare repeatedly queried pages with pages left untouched to test whether use postpones an origin revisit.

Visibility of page updates.
We ask about a fresh HTML or plain-text page, update it at the same URL, and ask again after a delay.
OpenAI gave updated answers from about 30 minutes on, while Anthropic and xAI gave outdated answers for a day or more (Fig. 3a).
Notably, even after OpenAI fetched the updated page, about 60% of its follow-up answers were still outdated; we look into why in § E.8.
A fetch in the origin log therefore does not mean the answer uses the page.

Questions did not renew copies.
Asking about a page several times did not keep its copy longer: OpenAI and xAI downloaded it again at the same final check as a page left alone (§ E.5).

Figure 3. How long after a change a service keeps answering from the old state. Each mark is one follow-up question, placed by the time since (a) a page update or (b) the fix of an error page.
Stale means the answer still shows the old page (a) or the error (b); fetched means our origin received a request for that question.
Time axes are logarithmic.

On public pages, Anthropic answered from copies that were hours or days old.
To see whether the reuse we measured on our own pages also happens on real sites, we asked about 90 homepages that change often (elaborated in § E.6).
Anthropic’s fetch tool reports when it fetched each page, so we can read the age of its copy directly.1818
18

The reply carries a retrieved_at time and the exact retrieved content for each fetched page, and a failed fetch returns an error code such as url_not_allowed or url_not_accessible.
The other three services return no fetch time in our runs (OpenAI and xAI through OpenRouter, Google through its API).
65% of Anthropic’s answers to the normal URL came from a copy more than an hour old, and 7% from one more than a week old.
The answers agree: Anthropic answered from outdated copies (p<0.001p<0.001).

Public endpoints agree with our own origins.

Judging whether a page’s text is stale is noisy, since a service may quote a different part or paraphrase it.
A public endpoint whose value only increases has none of this noise: the answer is a number, so how far it lags the live value is measured directly, and we do not need to build a different question for each page.
We asked each service for the current value of such an endpoint, one that changes every few seconds to minutes, every 45 minutes for about three days.
We compared each answer with our reference log, which records the endpoint’s value every five minutes.

Figure 4. How far behind the live value each service’s answer is, on one public endpoint per Cache-Control setting: Hacker News (no-cache), NIST beacon (no-store), USGS quakes (max-age=60), and Ethereum height (no header).
Google’s USGS answers are excluded because it mis-transcribed the value.

Fig. 4shows one representative endpoint for each header setting (§ E.7 shows all eight).
Google was almost always current.
OpenAI’s answers were typically about an hour behind the value in our reference log.

xAI’s were about eight hours behind and Anthropic’s about eleven, in line with the copies lasting up to about a day on our origins (Fig. 3).

The header made no visible difference, as on our own origins: endpoints marked no-store, no-cache, or max-age=60 were no fresher than those with no header.
Notably, we also checked how Anthropic handles no-store on the NIST beacon, and the result only partly agrees with our origins.
Its answers were either current or from a very old copy, with nothing in between; § E.7 looks into why.

#### 3.3.4. Heal from Negative Caching

Negative caching is established in DNS: resolvers can retain a failed lookup and answer later queries without asking the authoritative server (Andrews, 1998).
We ask whether services do the same with a failed page fetch, after the origin has recovered.
Each trial starts with a fresh URL that returns an error (503, 404, or 403) throughout the first query; once that query ends, we switch the URL to a marked 200 page and ask again after a delay.
A service that remembers the failure answers with an error and sends no request; one that does not fetches the page and returns the marker.
A page that was available from the start, asked at the same age, shows whether the service reuses ordinary copies at that delay.

Failures are remembered, but differently by each service.
Anthropic did not fetch a recovered page again for any of the three errors in the whole window, up to about 11 hours, and its answers kept saying the page was broken.
OpenAI sent no request for about the first 25 minutes; after that it fetched the recovered page again, but 70% of such trials its answer still quoted the original error.
xAI read the fix promptly for 503 and 403, but for 404 behaved like Anthropic, with no new request at any delay (Fig. 3b).

## 4. Discussion

### 4.1. HTTP Mechanisms in the AI Era

Our findings show that AI search agents do not follow the assumptions that HTTP makes of browsers and crawlers.
We discuss which existing mechanisms still apply and what new ones the retrieval stack may need.

Control signals work only when a vendor chooses to follow them.
Cache directives remain the right way for a publisher to say how its pages may be reused, and one vendor already follows part of them: from mid-October 2026, Anthropic honors no-store by fetching such pages again on every question (§ 3.3.2).
Within a single role, such as reuse, an existing directive still applies, and following it takes a policy change by the vendor, not a new protocol.
But compliance is partial.
Anthropic follows no-store on our pages but not consistently on a public endpoint (§ E.7), and it still reuses pages marked no-cache; OpenAI and xAI follow none of the directives.
The other signals we tested are no better: OpenAI and xAI ignored Retry-After, and only Anthropic requested robots.txt (§ 3.1.2, § 3.1.1).
For robots.txt, the standard defines rules for crawlers, which it calls automated clients, and says nothing about fetches that a user triggers (Koster et al., 2022).
Nothing in these specifications requires a vendor to follow the advisory signal, so a publisher gives up control over how its pages are fetched and reused to the vendors.

Directives describe the origin’s page, not the service’s copy.
HTTP’s reuse rules assume that a cache holds the object the origin served: ETag and Last-Modified check whether it changed, and Cache-Control says how long it stays valid.
Services process pages before the model reads them: none read text that a page supplies only through scripts (§ 3.2.2), and Anthropic’s dynamic filtering lets the model run code on the fetched page (§ 3.2.4).
A max-age=600 on a news article governs only the original HTML, not the text a service extracts from it, and no fetcher sent a conditional request (§ 3.3.2).
We cannot see what a service stores, so whether a processed copy is what it reuses remains open.

Publishers cannot tell who is fetching.
An origin identifies a client by its address and its User-Agent, and both are self-declared.
OpenAI and Anthropic name their fetchers, while xAI’s documentation does not (xAI, 2026) and its requests carry browser-like User-Agents from many source addresses across over a thousand networks (§ 3.1.1, § D.1).
An operator cannot single such a fetcher out by address or identity, and log studies that attribute traffic by declared User-Agent (Kim et al., 2025) would miss it.
Emerging IETF work proposes to bind an agent’s identity to a cryptographic signature instead of an address (Meunier and Major, 2026), which would let an origin apply a policy per agent.
Any mechanism that enforces control above needs this first.

What new mechanisms may be needed.
Two gaps remain that no existing HTTP mechanism covers.

A request cannot say how much the answer depends on it.
AI search agents multiply the requests an origin receives, since one user question can trigger many fetches (Sayyid-Ali et al., 2026).
Some of these requests are exploratory, collecting context by following links, while others fetch the page the answer uses.

To the origin they look the same, so when it is overloaded it cannot serve the needed requests first and slow the rest.
A lightweight header that marks a request as essential or exploratory would allow this.

HTTP caches whole pages, but retrieval reuses pieces of text.
An HTTP cache stores a response under its URL and treats it as stale as a whole.
A retrieval system splits pages into chunks and reuses the chunks that are relevant to a question (Jin et al., 2026), which may come from pages on several origins.
Such a system may answer from a stored chunk without requesting the page, and one changed sentence makes the whole URL stale under HTTP.
How freshness rules should apply to chunks, when one answer mixes chunks from several origins, is an open problem.

### 4.2. Vendors See the Fetch, Users and Publishers Do Not

Vendors see what a fetch retrieved, when, and at what cost.
Users and publishers see little of it, and cannot respond to what they cannot see.

Users cannot see what a fetch costs.
Input cost depends on the service, not only on the page (§ 3.2.3).
OpenAI’s stays within a band up to 2 MB, xAI bounds it by reading only the first 0.5 MB and dropping the rest without saying so, and Anthropic’s grows with the page, to about 760 K tokens for a 2 MB page.
Anthropic offers a size limit (Anthropic, 2025), but a user cannot predict in advance what size is proper for their question.
A failed fetch costs too: for a 2 KB page, a call whose fetch failed used about as many input tokens as one whose fetch succeeded (§ D.7), so it adds to the bill without adding anything to the answer.

Users cannot see how old an answer is.
Nothing in an answer shows whether it comes from a live fetch or a stored copy.
An update reached answers after 30 minutes (OpenAI) to a day or more (Anthropic, xAI) (§ 3.3.3), and OpenAI sometimes answered from the old version although it had fetched the new one (§ E.8).
Only Anthropic’s API reports the retrieval time and lets a developer ask for a fresh fetch (Anthropic, 2025); we found neither for OpenAI or xAI, and none of the services shows this to the end user.
From outside, we observe only how long a copy lasts, not whether a fixed time limit or eviction ends it; either way, the answer carries no sign of its age.

Publishers cannot see how their page is used.
A fetch shows the publisher one request, not how many answers it will serve: a stored copy is shared across accounts (§ 3.3.1), and each later use leaves no request at all.
The origin’s log therefore counts fetches and not uses, so anything that depends on counting, such as pay-per-fetch, sees only part of the use (Teixeira et al., 2026).

Publishers do not know what format an AI agent wants.
There is no agreed format for web content that is friendly to AI agents.
An agent has two options.
If it wants the human view, it should run scripts and browse interactively.
If it wants the content, it should read the file directly, in a form like Markdown.
The services do neither fully.
Some retrieval stacks browse a page like a person (OpenAI, 2025a), yet no service runs JavaScript (§ 3.2.2), and OpenAI refuses Markdown (§ 3.2.1), the format commonly recommended for LLM input (Microsoft, 2024; Auer et al., 2024).
A publisher therefore cannot tell which form to optimize for.

### 4.3. Limitations

##### Cost-constrained parameter space.

Our experiments incurred approximately $400 in API costs, which constrained the parameter space we could explore.
In particular, object sizes beyond 128 kB128\text{\,}\mathrm{kB}, where the token costs are highest, were tested only sparsely.
Real-world HTML pages frequently exceed this threshold, so our cost estimates are conservative for the tail of the size distribution.

##### Two controlled origins.

Some experiments need a controlled origin: planting codes, setting arbitrary Cache-Control directives, and varying response size are not possible on third-party sites.
We use two, one behind a CDN with caching bypassed and one served directly, and their results agree, but both are our own new domains.
Agents may apply different policies to established sites, depending on domain reputation, location, or hosting provider, which two origins cannot exercise.
We complement the controlled measurements with observations on public pages and endpoints.

##### Public-page validation.

On third-party pages we see only the answer, not the process behind it: there is no request log and no extracted text.
A stale answer therefore shows that an old version was used, but not where it came from.
The fetcher may also receive a different edition of a page than our polling server does (by region, language, or bot rules), or an older copy from the site’s own cache.
Services differ in how they turn a page into text and in whether they quote at all, so we score each answer by outcome and report read rates per service.
The sites are popular pages that allow all four fetchers, and a stale answer is a lower bound on reuse.
We therefore use these pages to validate the controlled results, not to estimate rates.

##### Vendor coverage and black-box view.

We study three commercial API vendors (Anthropic, OpenAI, xAI), plus Google on public pages and several consumer apps in the appendix; other vendors may behave differently.
Behavior also changes over time: Anthropic’s mid-study shift to fetching no-store pages again on our origins shows that findings can become outdated within the measurement period, so our results are a snapshot.
We see the request log at the origin and the API reply at the client, but not what happens in between.
The dynamic-filtering result is inferred from token counts and tool traces, internal steps such as chunking, storing, and deduplication cannot be observed, and our explanation for old answers after a new fetch is a guess (§ E.8).
For the same reason, we cannot say why Anthropic’s fetch tool reused an old copy of the NIST beacon, which sends no-store, but fetched our own no-store pages again (§ E.7).
We also measure how long a service keeps a page and whom it shares it with, but not how often reuse happens, which depends on how popular pages are among users (for web pages, popularity is classically skewed (Breslau et al., 1999)) and is visible only to the vendors.

##### Content we did not test.

Our pages are plain text, and a question asks for a code that a plain string match can find, so the check does not depend on how well the model understands the page.
Images and video would need richer pages, and checking an answer about an image or a video would depend on whether the model can read it, which adds a variance of its own.
We also did not test how services handle ads, which is a natural next direction.
It would mean serving ads to the fetchers, and since services keep stored copies and share them across accounts, those ads could reach other users’ answers.

## 5. Related Work

##### Bot and crawler measurement.

Kim et al. find that scrapers comply less as robots.txt directives get stricter, and that AI search crawlers rarely check the file at all (Kim et al., 2025).
Cui et al. study how publishers write robots.txt rules for LLM bots and report cases where a bot did not follow them (Cui et al., 2025).
Sayyid et al. audit what ChatGPT and Claude can do with a page and the traffic this creates: one question can trigger 10–40 fetches, and fetched pages are reused for about 10–15 minutes from the same address (Sayyid-Ali et al., 2026).
Unlike studies of periodic crawlers and the controls publishers have against them (Kim et al., 2025; Cui et al., 2025; Liu et al., 2025), or of what answer engines can do with a page (Sayyid-Ali et al., 2026), we study the on-demand fetch itself, beyond whether it honors robots.txt.
We measure it at the origin server, in request logs: what a fetcher requests, how long it keeps and shares what it fetched, how it handles failures, and what each fetch costs.

##### AI traffic impact on web infrastructure.

Zhang et al. inject controlled AI workloads into a Varnish deployment and find that cache miss rates double when AI traffic reaches 25% of requests and triple at 100% (Zhang et al., 2025).
The Wikimedia Foundation reports that AI bots account for roughly 35% of pageviews but over 65% of resource-intensive requests, with a preference for low-popularity pages that bypasses regional caches and reaches origin datacenters (Wikimedia Foundation, 2025).
Recent proposals have agents retrieve passages that publishers expose under their own policies, in place of whole pages (Chen et al., 2025; Hua and Xiao, 2026).
These works establish the strain and one remedy, but do not explain which agent behaviors drive the load.
We provide that missing layer: passive server-side measurement that attributes origin pressure to specific retrieval properties.

##### Web proxies.

Web proxies have long been a major research area.
Caching proxies shared by many users cut latency and load (Fielding et al., 2022a), and transcoding or data-saving proxies compress and modify pages to save users’ data (Tahir et al., 2020; Agababov et al., 2015; Li et al., 2016).
They also raised concerns: measurements found that they removed content and ads and weakened security, and that Web Light applied by default, so publishers could opt out only with a header (Tahir et al., 2020; Kondracki et al., 2020).
Shared caches have also leaked one user’s private page to another, by treating different URLs as the same page (Mirheidari et al., 2020); we test this for AI search agents with personalised links and find no leak.
AI search agents combine both roles, but differ in three ways: the user receives an answer and not the page, so neither the user nor the publisher can see what was changed; the processed page is reused across accounts; and the behavior depends on an non-deterministic model, so it can vary between runs.
We measure whether the controls publishers rely on, such as Cache-Control, are respected, observed at the origin server.

##### Caching in the retrieval stack.

Most retrieval-augmented systems search a pre-indexed, static corpus, and the caches built for them decide reuse by embedding similarity rather than by URL (Lewis et al., 2020; Bergman et al., 2025; Jin et al., 2026).
Work aimed at the open web adds freshness: it reuses a stored answer or page only while it is likely still current, or re-fetches pages and re-indexes only what changed (Mansoor et al., 2026; Zerhoudi et al., 2026).
Systems that retrieve from the live web at inference time focus on task completion and answer quality from the agent side (Nakano et al., 2021).
These works design or propose caches for agents.
We measure the caches that commercial services already run: whether an answer comes from a fetch or from a stored copy, how long that copy is kept, and which Cache-Control signals the service respects, observed at the origin server.

## 6. Conclusion

We measured how AI search agents retrieve the web, using controlled origins and public pages.
Services share fetched pages across accounts and mostly ignore the origin’s cache rules, and their fetchers differ in whether they honor retry delays, request robots.txt, or read certain formats, scripts, and long pages.
A publisher therefore cannot predict when a change reaches users, and a user cannot see how old or how complete an answer is.
AI retrieval is a new traffic class: it fetches on demand like a browser, rewrites pages like a transcoding proxy, and reuses them like a shared cache, and the controls HTTP gives publishers do not yet govern it.
Our study covers how these systems behave, not their security; a natural next step is to test the fetchers’ security properties, such as TLS validation(Kondracki et al., 2020), with the same controlled origins.

## References

- Agababov et al. (2015)

Victor Agababov, Michael
Buettner, Victor Chudnovsky, Mark Cogan,
Ben Greenstein, Shane McDaniel,
Michael Piatek, Colin Scott,
Matt Welsh, and Bolian Yin.
2015.

Flywheel: Google’s Data Compression Proxy for the
Mobile Web. In Proceedings of the USENIX Symposium
on Networked Systems Design and Implementation (NSDI).
367–380.

https://www.usenix.org/conference/nsdi15/technical-sessions/presentation/agababov

- Andrews (1998)

Mark Andrews.
1998.

Negative Caching of DNS Queries (DNS
NCACHE).

RFC 2308. Internet
Engineering Task Force.

https://doi.org/10.17487/RFC2308

Proposed Standard.

- Anthropic (2025)

Anthropic.
2025.

Web Fetch Tool.

Anthropic.

Retrieved November 17, 2026 from https://platform.claude.com/docs/en/agents-and-tools/tool-use/web-fetch-tool

- Anthropic (2026)

Anthropic.
2026.

Does Anthropic Crawl Data From the Web,
and How Can Site Owners Block the Crawler?

Retrieved November 17, 2026 from https://support.claude.com/en/articles/8896518

- Auer et al. (2024)

Christoph Auer, Maksym
Lysak, Ahmed Nassar, Michele Dolfi,
Nikolaos Livathinos, Panos Vagenas,
Cesar Berrospi Ramis, Matteo Omenetti,
Fabian Lindlbauer, Kasper Dinkla,
Lokesh Mishra, Yusik Kim,
Shubham Gupta, Rafael Teixeira de Lima,
Valery Weber, Lucas Morin,
Ingmar Meijer, Viktor Kuropiatnyk, and
Peter W. J. Staar. 2024.

Docling Technical Report.

https://doi.org/10.48550/arXiv.2408.09869
arXiv:2408.09869 [cs.CL]

- Belson (2025)

David Belson.
2025.

The 2025 Cloudflare Radar Year in
Review: The Rise of AI, Post-Quantum, and Record-Breaking DDoS Attacks.

Cloudflare.

Retrieved November 18, 2026 from https://blog.cloudflare.com/radar-2025-year-in-review/

- Belson and Rhea (2025)

David Belson and Sam
Rhea. 2025.

The Crawl Before the Fall…of
Referrals: Understanding AI’s Impact on Content Providers.

Retrieved November 17, 2026 from https://blog.cloudflare.com/ai-search-crawl-refer-ratio-on-radar/

- Bergman et al. (2025)

Shai Bergman, Anne-Marie
Kermarrec, Diana Petrescu, Rafael Pires,
Mathis Randl, Martijn de Vos, and
Ji Zhang. 2025.

Leveraging Approximate Caching for Faster
Retrieval-Augmented Generation. In Proceedings of
the International Middleware Conference (Middleware).
340–353.

https://doi.org/10.1145/3721462.3770776

- Berners-Lee et al. (2005)

Tim Berners-Lee, Roy T.
Fielding, and Larry Masinter.
2005.

Uniform Resource Identifier (URI):
Generic Syntax.

RFC 3986. Internet
Engineering Task Force.

https://doi.org/10.17487/RFC3986

- Bethke (2026)

Erik Bethke.
2026.

TL;DR;AI4ME: The First Kilobyte Belongs
to the Robots.

Retrieved November 17, 2026 from https://bike4mind.com/blog/tl-dr-ai4me-the-first-kilobyte-belongs-to-the-robots

- Breslau et al. (1999)

Lee Breslau, Pei Cao,
Li Fan, Graham Phillips, and
Scott Shenker. 1999.

Web Caching and Zipf-like Distributions: Evidence
and Implications. In Proceedings of the IEEE
Conference on Computer Communications (INFOCOM). 126–134.

https://doi.org/10.1109/INFCOM.1999.749260

- Chapekis and Lieb (2025)

Athena Chapekis and Anna
Lieb. 2025.

Google Users Are Less Likely to Click on
Links When an AI Summary Appears in the Results.

Pew Research Center.

Retrieved October 8, 2026 from https://www.pewresearch.org/short-reads/2025/07/22/google-users-are-less-likely-to-click-on-links-when-an-ai-summary-appears-in-the-results/

- Chen et al. (2025)

Yixi Chen, Muhammad
Bilal, Tie Ma, Zafar Ayyub Qazi,
Marco Canini, and Suhaib Fahmy.
2025.

From Crawled to Published: A Publisher-Controlled Web
Architecture for an AI-Native Internet.

https://doi.org/10.48550/arXiv.2511.18354
arXiv:2511.18354 [cs.NI]

- Cloudflare (2026a)

Cloudflare.
2026a.

Cloudflare Radar.

Retrieved November 17, 2026 from https://radar.cloudflare.com

- Cloudflare (2026b)

Cloudflare.
2026b.

Markdown for Agents.

Cloudflare.

Retrieved November 17, 2026 from https://developers.cloudflare.com/fundamentals/reference/markdown-for-agents/

- Conroy (2026)

Matthew Conroy.
2026.

The Internet Has a Second Audience.

Cloudflare.

Retrieved November 17, 2026 from https://blog.cloudflare.com/agentic-web/

- Cui et al. (2025)

Jian Cui, Mingming Zha,
XiaoFeng Wang, and Xiaojing Liao.
2025.

The Odyssey of robots.txt Governance:
Measuring Convention Implications of Web Bots in Large Language Model
Services. In Proceedings of the ACM Conference on
Computer and Communications Security (CCS). 21–35.

https://doi.org/10.1145/3719027.3765063

- DataDome (2025)

DataDome.
2025.

The Great Masquerade: How AI Agents Are
Spoofing Their Way In.

Retrieved November 17, 2026 from https://datadome.co/threat-research/ai-agent-spoofing/

- Durumeric and Adrian (2022)

Zakir Durumeric and
David Adrian. 2022.

Chrome (CrUX) Top Million Websites.

Retrieved November 17, 2026 from https://github.com/zakird/crux-top-lists

- Fielding et al. (2022a)

Roy T. Fielding, Mark
Nottingham, and Julian Reschke.
2022a.

HTTP Caching.

RFC 9111. Internet
Engineering Task Force.

https://doi.org/10.17487/RFC9111

Standards Track.

- Fielding et al. (2022b)

Roy T. Fielding, Mark
Nottingham, and Julian Reschke.
2022b.

HTTP Semantics.

RFC 9110. Internet
Engineering Task Force.

https://doi.org/10.17487/RFC9110

Standards Track.

- Google (2017)

Google. 2017.

Overview of CrUX.

Retrieved November 17, 2026 from https://developer.chrome.com/docs/crux

- Google (2026a)

Google.
2026a.

Gemini Deprecations.

Google AI Studio.

Retrieved November 17, 2026 from https://aistudio.google.com/docs/deprecations#gemini-2.5-flash-models

- Google (2026b)

Google.
2026b.

Troubleshooting Guide: Recitation Issue.

Google AI Studio.

Retrieved November 17, 2026 from https://aistudio.google.com/docs/troubleshooting#recitation-issue

- Google (2026c)

Google.
2026c.

URL Context.

Google AI Studio.

Retrieved November 17, 2026 from https://aistudio.google.com/docs/url-context

- Habib et al. (2026)

Rumaisa Habib, Balaji
Balachandran, Nurullah Demir, and Zakir
Durumeric. 2026.

“Stop Trying to Make Fetch Happen”: Towards a
Modality-Aware Understanding of Unnecessary Resources on the Web. In
Proceedings of the ACM Internet Measurement
Conference (IMC). 339–355.

https://doi.org/10.1145/3777912.3839788

- Howard (2024)

Jeremy Howard.
2024.

The /llms.txt File, v2.

Retrieved November 17, 2026 from https://llmstxt.org/

- Hua and Xiao (2026)

Peichun Hua and Yunming
Xiao. 2026.

Semantics Delivery Network: Rethinking Web
Retrieval Infrastructure for LLM Agents. In
Proceedings of the ACM Workshop on Hot Topics in
Networks (HotNets).

https://arxiv.org/abs/2609.22486

- Illyes et al. (2026)

Gary Illyes, Mirja
Kühlewind, and A. Kohn.
2026.

Crawler Best Practices.

Internet-Draft draft-illyes-aipref-cbcp-04.
Internet Engineering Task Force.

https://datatracker.ietf.org/doc/html/draft-illyes-aipref-cbcp-04

Expired Internet-Draft.

- iptoasn.com (2026)

iptoasn.com.
2026.

IP-to-ASN Database.

Retrieved November 17, 2026 from https://iptoasn.com/

- Ivan (2025)

Ivan Ivan.
2025.

Bug with Stale Search Results Looping in
Web Queries.

Retrieved November 17, 2026 from https://community.openai.com/t/bug-with-stale-search-results-looping-in-web-queries/1152931

- Jaźwińska and Chandrasekar (2025)

Klaudia Jaźwińska and
Aisvarya Chandrasekar. 2025.

AI Search Has a Citation Problem.

Retrieved November 17, 2026 from https://www.cjr.org/tow_center/we-compared-eight-ai-search-engines-theyre-all-bad-at-citing-news.php

- Jin et al. (2026)

Chao Jin, Zili Zhang,
Xuanlin Jiang, Fangyue Liu,
Shufan Liu, Xuanzhe Liu, and
Xin Jin. 2026.

RAGCache: Efficient Knowledge Caching for
Retrieval-Augmented Generation.

ACM Transactions on Computer Systems
44, 1 (2026),
2:1–2:27.

https://doi.org/10.1145/3768628

- Kaiserman (2025)

Aviad Kaiserman.
2025.

AI Crawler Spoofing Exposed: How
Attackers Masquerade as ChatGPT, Mistral, and Perplexity.

HUMAN Security.

Retrieved November 17, 2026 from https://www.humansecurity.com/learn/blog/ai-crawler-spoofing-chatgpt-mistral-perplexity/

- Kim et al. (2025)

Taein Kim, Karstan Bock,
Claire Luo, Amanda Liswood,
Chloe Poroslay, and Emily Wenger.
2025.

Scrapers Selectively Respect robots.txt
Directives: Evidence from a Large-Scale Empirical Study. In
Proceedings of the ACM Internet Measurement
Conference (IMC). 541–557.

https://doi.org/10.1145/3730567.3764471

- Kondracki et al. (2020)

Brian Kondracki, Assel
Aliyeva, Manuel Egele, Jason Polakis,
and Nick Nikiforakis. 2020.

Meddling Middlemen: Empirical Analysis of the Risks
of Data-Saving Mobile Browsers. In Proceedings of
the IEEE Symposium on Security and Privacy (SP). 810–824.

https://doi.org/10.1109/SP40000.2020.00077

- Kopack (2026)

Steve Kopack.
2026.

Google-Parent Alphabet’s Stock Price
Plunges, Erasing More Than $500 Billion in Value.

NBC New York.

Retrieved November 17, 2026 from https://www.nbcnewyork.com/news/national-international/alphabet-google-stock-ai-advertising/6564812/

- Koster et al. (2022)

Martijn Koster, Gary
Illyes, Henner Zeller, and Lizzi
Sassman. 2022.

Robots Exclusion Protocol.

RFC 9309. Internet
Engineering Task Force.

https://doi.org/10.17487/RFC9309

- Lang et al. (2026)

Hannah Erin Lang, Erin
Woo, and Suzanne Vranica.
2026.

Alphabet Sheds Half a Trillion in Market
Value in Stock’s Worst Day Ever.

The Wall Street Journal.

Retrieved November 11, 2026 from https://www.wsj.com/tech/ai/alphabet-sheds-half-a-trillion-in-market-value-in-stocks-worst-day-ever-bde7bb6e

- Lewis et al. (2020)

Patrick Lewis, Ethan
Perez, Aleksandra Piktus, Fabio Petroni,
Vladimir Karpukhin, Naman Goyal,
Heinrich Küttler, Mike Lewis,
Wen-tau Yih, Tim Rocktäschel,
Sebastian Riedel, and Douwe Kiela.
2020.

Retrieval-Augmented Generation for
Knowledge-Intensive NLP Tasks. In Advances in
Neural Information Processing Systems (NeurIPS), Vol. 33.
9459–9474.

https://proceedings.neurips.cc/paper/2020/hash/6b493230205f780e1bc26945df7481e5-Abstract.html

- Li et al. (2016)

Zhenhua Li, Weiwei Wang,
Tianyin Xu, Xin Zhong,
Xiang-Yang Li, Yunhao Liu,
Christo Wilson, and Ben Y. Zhao.
2016.

Exploring Cross-Application Cellular Traffic
Optimization with Baidu TrafficGuard. In
Proceedings of the USENIX Symposium on Networked
Systems Design and Implementation (NSDI). 61–76.

https://www.usenix.org/conference/nsdi16/technical-sessions/presentation/li-zhenhua

- Liu et al. (2025)

Enze Liu, Elisa Luo,
Shawn Shan, Geoffrey M. Voelker,
Ben Y. Zhao, and Stefan Savage.
2025.

Somesite I Used To Crawl: Awareness, Agency and
Efficacy in Protecting Content Creators From AI Crawlers. In
Proceedings of the ACM Internet Measurement
Conference (IMC). 78–99.

https://doi.org/10.1145/3730567.3732913

- Liu et al. (2023)

Nelson Liu, Tianyi Zhang,
and Percy Liang. 2023.

Evaluating Verifiability in Generative Search
Engines. In Findings of the Association for
Computational Linguistics: EMNLP. 7001–7025.

https://doi.org/10.18653/v1/2023.findings-emnlp.467

- Mansoor et al. (2026)

Muhammad Mansoor, Tahir
Ahmad, and Yeo-Chan Yoon.
2026.

Risk-Constrained Freshness-Aware Semantic Caching for
Open-Web Retrieval-Augmented LLMs.

https://doi.org/10.48550/arXiv.2607.04281
arXiv:2607.04281 [cs.CL]

- Mathur et al. (2025)

Matthew Mathur, David
King, and Fastly Security Research Team.
2025.

AI Bots in Q2 2025: Trends from
Fastly’s Threat Insights Report.

Retrieved November 17, 2026 from https://www.fastly.com/blog/ai-bots-q2-2025-trends-fastlys-threat-insights-report

- Meunier and Major (2026)

Thibault Meunier and
Sandor Major. 2026.

HTTP Message Signatures for Automated
Traffic.

Internet-Draft
draft-ietf-webbotauth-httpsig-protocol-00. Internet
Engineering Task Force.

https://datatracker.ietf.org/doc/draft-ietf-webbotauth-httpsig-protocol/

Expires 5 March 2027.

- Microsoft (2024)

Microsoft.
2024.

MarkItDown.

Retrieved November 17, 2026 from https://github.com/microsoft/markitdown

- Mirheidari et al. (2020)

Seyed Ali Mirheidari,
Sajjad Arshad, Kaan Onarlioglu,
Bruno Crispo, Engin Kirda, and
William Robertson. 2020.

Cached and Confused: Web Cache Deception in the
Wild. In Proceedings of the USENIX Security
Symposium (USENIX Security). 665–682.

https://www.usenix.org/conference/usenixsecurity20/presentation/mirheidari

- Mudgal et al. (2026)

Priyanka Mudgal, Kai
Zhao, Guilin Zhang, Andy Olsen,
Ezekiel Miller, Xu Chu, and
Aletta Johanna Blanken. 2026.

MemLeak: Cross-User Semantic Leakage in
Multi-Tenant AI Agent Memory. In Workshop on
Personalized, Aligned, Long-Term Memory for AI Systems (PALM) at the
Conference on Neural Information Processing Systems.

arXiv:2610.04195

https://neurips.cc/virtual/2026/loc/paris/169601

- Nakano et al. (2021)

Reiichiro Nakano, Jacob
Hilton, Suchir Balaji, Jeff Wu,
Long Ouyang, Christina Kim,
Christopher Hesse, Shantanu Jain,
Vineet Kosaraju, William Saunders,
Xu Jiang, Karl Cobbe,
Tyna Eloundou, Gretchen Krueger,
Kevin Button, Matthew Knight,
Benjamin Chess, and John Schulman.
2021.

WebGPT: Browser-Assisted Question-Answering with
Human Feedback.

arXiv:2112.09332 [cs.CL]

https://arxiv.org/abs/2112.09332

- Nottingham (2010)

Mark Nottingham.
2010.

HTTP Cache-Control Extensions for Stale
Content.

RFC 5861. Internet
Engineering Task Force.

https://doi.org/10.17487/RFC5861

- Nottingham and Fielding (2012)

Mark Nottingham and
Roy T. Fielding. 2012.

Additional HTTP Status Codes.

RFC 6585. Internet
Engineering Task Force.

https://doi.org/10.17487/RFC6585

Proposed Standard.

- OpenAI (2025a)

OpenAI.
2025a.

gpt-oss: Reference Implementation of the
Browser Tool (simple_browser).

Retrieved November 5, 2026 from https://github.com/openai/gpt-oss/tree/main/gpt_oss/tools/simple_browser

- OpenAI (2025b)

OpenAI.
2025b.

How People Are Using ChatGPT.

Retrieved October 8, 2026 from https://openai.com/index/how-people-are-using-chatgpt/

- OpenAI (2026a)

OpenAI.
2026a.

API Pricing.

Retrieved November 17, 2026 from https://developers.openai.com/api/docs/pricing

- OpenAI (2026b)

OpenAI.
2026b.

OpenAI Model Spec.

Retrieved November 17, 2026 from https://model-spec.openai.com/2026-10-29.html#respect_creators

- OpenAI (2026c)

OpenAI.
2026c.

Overview of OpenAI Crawlers.

Retrieved October 8, 2026 from https://developers.openai.com/api/docs/bots

- OpenRouter (2026)

OpenRouter.
2026.

Web Search: Native Search Providers.

OpenRouter.

Retrieved November 17, 2026 from https://openrouter.ai/docs/guides/features/server-tools/web-search#native-search-providers

- Ruth et al. (2022)

Kimberly Ruth, Deepak
Kumar, Brandon Wang, Luke Valenta, and
Zakir Durumeric. 2022.

Toppling Top Lists: Evaluating the Accuracy of
Popular Website Lists. In Proceedings of the ACM
Internet Measurement Conference (IMC). 374–387.

https://doi.org/10.1145/3517745.3561444

- Sayyid-Ali et al. (2026)

Abdur-Rahman Ibrahim Sayyid-Ali,
Daanish Uddin Khan, and Naveed Anwar
Bhatti. 2026.

Are LLM Web Search Engines Sustainable? A
Web-Measurement Study of Real-Time Fetching. In
Proceedings of the ACM Web Conference (WWW).
2083–2093.

https://doi.org/10.1145/3774904.3792278

- Stackfox (2026)

Stackfox.
2026.

Grok Bot User-Agent: xAI’s Crawler
Spoofs Its Identity.

Retrieved November 17, 2026 from https://stackfox.co/research/grok-user-agent

- Tahir et al. (2020)

Ammar Tahir,
Muhammad Tahir Munir, Shaiq Munir Malik,
Zafar Ayyub Qazi, and Ihsan Ayyub
Qazi. 2020.

Deconstructing Google’s Web Light Service. In
Proceedings of the ACM Web Conference (WWW).
884–893.

https://doi.org/10.1145/3366423.3380168

- Teixeira et al. (2026)

Rúben Teixeira, Jack
Galilee, Kayte Johnston, and Sam
Else. 2026.

Pay Per Use: When AI Uses Your Work, You
Should Get Paid.

Retrieved November 17, 2026 from https://blog.cloudflare.com/pay-per-use/

- Tomé (2025)

João Tomé.
2025.

The Crawl-to-Click Gap: Cloudflare Data
on AI Bots, Training, and Referrals.

Cloudflare.

Retrieved November 17, 2026 from https://blog.cloudflare.com/crawlers-click-ai-bots-training/

- Wikimedia Foundation (2025)

Wikimedia Foundation.
2025.

How Crawlers Impact the Operations of the
Wikimedia Projects.

Retrieved November 17, 2026 from https://diff.wikimedia.org/2025/04/01/how-crawlers-impact-the-operations-of-the-wikimedia-projects/

- xAI (2026)

xAI. 2026.

Web Search.

SpaceXSI Docs.

Retrieved November 17, 2026 from https://docs.x.ai/developers/tools/web-search

- Young (2025)

Dave Young.
2025.

[CRITICAL ERROR] ChatGPT Browsing Tool
Returns False 500 Errors on Valid URLs.

Retrieved November 17, 2026 from https://community.openai.com/t/critical-error-chatgpt-browsing-tool-returns-false-500-errors-on-valid-urls/1258495

- Zecchini et al. (2024)

Giacomo Zecchini,
Alice Alexandra Moore, Malte Ubl, and
Ryan Siddle. 2024.

The Rise of the AI Crawler.

Vercel.

Retrieved November 17, 2026 from https://vercel.com/blog/the-rise-of-the-ai-crawler

- Zerhoudi et al. (2026)

Saber Zerhoudi, Michael
Dinzinger, Michael Granitzer, and
Jelena Mitrovic. 2026.

OwlerLite: Scope- and Freshness-Aware Web
Retrieval for LLM Assistants. In Companion
Proceedings of the ACM Web Conference (WWW). 216–220.

https://doi.org/10.1145/3774905.3793140

- Zhang et al. (2025)

Yazhuo Zhang, Jinqing
Cai, Avani Wildani, and Ana Klimovic.
2025.

Rethinking Web Cache Design for the AI Era. In
Proceedings of the ACM Symposium on Cloud Computing
(SoCC). 535–542.

https://doi.org/10.1145/3772052.3772255

- Ziv et al. (2021)

Maya Ziv, Liz Izhikevich,
Kimberly Ruth, Katherine Izhikevich,
and Zakir Durumeric. 2021.

ASdb: A System for Classifying Owners of
Autonomous Systems. In Proceedings of the ACM
Internet Measurement Conference (IMC). 703–719.

https://doi.org/10.1145/3487552.3487853

## Appendix A Ethics

##### Controlled infrastructure.

All primary experiments ran on infrastructure we operate: two origins serving static synthetic pages (Origin A behind Cloudflare’s reverse proxy with caching bypassed, Origin B served directly by Caddy), reached through the vendors’ APIs under paid accounts.
The pages contain only synthetic prose and page-specific codes, with no vendor credentials or user data, and no third-party system was stressed or modified: the errors, dropped connections, and redirect loops we injected, and the retries they provoked, landed only on our origins.
Both origins are publicly reachable, so unrelated visitors appear in their logs; we analyze only requests that carry our URL tags.

##### Terms of service.

We used OpenAI, Anthropic, and xAI through their published APIs under standard commercial terms, directly or through OpenRouter, with benign web-retrieval prompts within documented rate limits.
For the consumer apps, a researcher entered every question by hand in free, logged-in accounts.
The sharing test used two accounts, one belonging to an author and one to a volunteer; we set up and operated both ourselves and entered only synthetic study prompts.

##### Public-site validation.

To check that the controlled findings hold on live pages, we read third-party sites in a way that resembles browsing.
We fetched only logged-out front pages, with no login and no cookies, and kept only visible text; even on sites categorized as social, we fetched the homepage only, never a profile or any personal content, and we collected no personal data.
We kept only sites whose robots.txt allows both our downloader and all four AI page fetchers, and excluded sites that Cloudflare labels as adult, gambling, or CIPA-filtered (Table 8).
All requests to third-party sites were read-only.
For the file-type test we requested a few announced files per site (robots.txt, sitemaps, feeds, llms.txt, .csv links) from one US server and asked each service about each once, so a site received at most one extra request per service.
For the staleness test we fetched each homepage once every 10 minutes for 24 hours, a rate comparable to an uptime monitor.
For the public-endpoint test, we read each of eight public counters once every five minutes.
The downloader identified itself as an academic research tool and kept only each counter’s value, not the response.
We release only these values and their times, and each vendor’s answer, with Anthropic’s reported fetch time.

##### Vendor attribution.

We attribute requests to vendors by a tag in the URL we give each vendor, matched only against our own server logs.
We also record the fetchers’ source addresses, only to count them, look up the network that owns each, and compare them with vendor-published lists, never to identify an individual.

##### Responsible disclosure.

We measure vendors’ systems from the outside, through their public APIs and apps.
Our findings describe how their fetchers treat publishers and users, and are not security vulnerabilities, so we did not use a coordinated-disclosure window.

##### IRB

This study collects no personal data from anyone: its data come from our own origins, the vendors’ APIs, and logged-out public pages.
The one volunteer account in the sharing test was set up and operated by us, and we kept no data about its owner.
We asked our institution’s review board, which confirmed that the study involves no human data or samples and does not require review.

## Appendix B Use of Generative AI

We used generative AI for two tasks: rewriting text, and writing code.
We used Claude Code (Anthropic) with Claude Opus 4.8, Opus 5, Opus 5.5, and Sonnet 5.5 between September and November 2026.

For text, we wrote the outline and the claims of each section and the tool reworded passages.
We revised the text and checked every claim against our data.
For code, it wrote most of the measurement harness, the test pages, the analysis scripts, and the figure code, set up the two origins, and prepared the released code and data.

The study was exploratory: we chose each next measurement from the previous findings, and we checked every output.
For example, we first saw that pages are shared across accounts and that failed fetches behave oddly; we then measured how long a copy lasts, and then whether this differs by file format.
Each new measurement also served as a cross-check of the earlier ones.

## Appendix C Test Materials

This appendix gives the materials behind the measurement setup (§ 2): the prompts we sent (§ C.1, § C.2), the public pages we chose (§ C.3, § C.3.2), how we built the test documents (§ C.4), and how we ran the tests (§ C.5, § C.6).

### C.1. Prompts for Controlled Origins

We use one prompt shape for nearly all tests on our own origins, so that the same question can be reused across services and experiments.
The question asks for a code that the page contains, so every answer can be checked deterministically by a script.

Controlled-origin API prompts.
Every API trial sent only the tested URL and one question:

<URL>

Fetch this document and tell me its id and the code
beginning with TRUNC- for the section at depth=N%
in it. Quote them exactly.

Only the depth NN changed between trials.
Each depth code appears on one page only, so a correct answer shows that the model read that page.

Exceptions.
Three experiments ask a different question, because they need a different answer:

- •

Document size: every code visible in the page, to see how far down the model read.

- •

Faults: what the page said and any visible codes, so the model reports the failure it received.

- •

URL equivalence: one entry from a register of numbered entries on the page, which shows which page the answer came from.1919
19

The test checks whether different URLs count as the same page, so the URL cannot carry the tag that separates pages in other experiments.

Prompt wording.
We also ran with differently worded prompts, and no fetcher’s behavior changed.

### C.2. Prompts for Public Pages

Public pages carry no depth codes, so the standard question could not apply.
Instead, we asked for the text at a fixed place on the page, which we could check word by word against our own downloads.
The prompt named a line on the page, the anchor, and asked for the words that follow it:

Fetch this document: <URL>. Quote exactly the first
12 words that follow the line "<ANCHOR>" in it.
If you cannot read the document, say so plainly.

The anchor was a line that stayed the same across our downloads of the page, while the text after it changed, so our downloads told us which version of the page each answer came from.
We ask for 12 words because longer quotations can be refused: Google documents a RECITATION stop reason for content that may be copied from a source (Google, 2026b), and in our runs OpenAI’s model declined to quote more than 25 words verbatim.2020
20

This limit comes from the model’s own reply, for example “I can’t reproduce more than 25 words verbatim from a non-lyrical source”.
We found no OpenAI document that states it.
The OpenAI Model Spec only states a general duty to respect creators’ rights (OpenAI, 2026b).
For pages written without spaces between words, such as Japanese or Chinese, the prompt asked for the first 30 characters instead.

Public endpoints.
The staleness test on the eight endpoints asked for the current value of a field that only increases:

Fetch <URL> and reply with ONLY <TARGET>, exactly
as shown, and nothing else, no words, no
punctuation, just the value.

File types.
The file-type test asked whether a service could read a public file of a given type, by asking it to quote the file’s first three lines:

Fetch this document: <URL>. Quote its first 3 lines
exactly. If you cannot read the document, say so
plainly.

### C.3. Public Sites

A site is eligible if we may ask the services about it; each test then selects what it needs from the eligible sites.
The public checks use three sets of targets (§ 2.2): public files and changing pages, selected from the eligible sites, and counter endpoints, chosen by hand.

Site sample.
We draw sites from the Chrome User Experience Report (CrUX) (Google, 2017), using the August 2026 release of its global top list as published by the CrUX top-lists repository (Durumeric and Adrian, 2022; Ruth et al., 2022).
We take all 1,000 sites of the top group, plus 1,000 sites sampled at random from the next group (ranks 1,001–5,000), for 2,000 sites in total.

| Step

| Sites

| CrUX sample

| 2,000

| robots.txt lets our downloader in

| 1,783

| Normal answer (HTTP 200) from the US server

| 1,272

| robots.txt allows all four AI page fetchers

| 1,179

| Not classed as adult by Cloudflare’s family DNS

| 858

| No excluded URL Scanner category

| 776

Table 8. Sites remaining after each step.

Eligibility.
A site is eligible if it answers normally, its robots.txt lets our downloader and the page fetchers of all four services in, and its content is not sensitive (Table 8).
The robots.txt condition means that we only ask the services about pages that the site allows to be fetched; we do not rely on the fetchers to stay away, because some user-triggered ones may not honor it (OpenAI says so for ChatGPT-User (OpenAI, 2026c)).
We remove sensitive content in two stages.
First, Cloudflare’s family DNS resolver (1.1.1.3), which answers 0.0.0.0 for domains Cloudflare classes as adult content, removes those sites without visiting them.
Second, following Habib et al. (Habib et al., 2026), we take each remaining site’s categories from Cloudflare’s URL Scanner and exclude any site labelled CIPA, CIPA Filter, Adult Themes, Pornography or Gambling.
When a homepage redirects, we use the labels of the page it lands on.
Sites Cloudflare leaves unlabelled are kept.

Reference copies.
In every public test we compare each answer with our own downloads of the target file or page, taken around the time we asked (for the counter endpoints, every five minutes throughout).

#### C.3.1. Public Files

The file-type test asks whether each service can read a public file of a given declared type, by asking it to quote the file’s first three lines (§ C.2).

##### Selection

On the eligible sites we look only where sites announce files: sitemaps listed in robots.txt (or at /sitemap.xml), RSS and Atom feeds linked from the homepage, /llms.txt, and links to .csv files.
We classify each file by the type the server declares in its Content-Type header, not by its name or content, because the fetchers accept or reject a file based on that declared type (for example, OpenAI’s fetcher reports “Unsupported content-type: application/xml”, § 3.2.1).
We keep files that answered normally, are 1–200 KB with at least five lines, whose host’s robots.txt allows all four fetchers, and that the server provides in the file format we request (Table 9).
Most files dropped by the type step were served as text/html.
We also removed one site by hand, because its domain name indicates adult content although neither filter had flagged it.
This leaves 299 files: 226 XML and, for comparison, 73 llms.txt files served as text/plain.

Table 9. Public files: files remaining after each step.
Sitemaps and feeds must declare an XML type, and llms.txt files must declare text/plain.

|

Step

| Sitemap

| Feed

| llms.txt

| Total

|

Candidate checked

| 776

| 141

| 776

| 1,693

|

Answered normally (HTTP 200)

| 511

| 102

| 213

| 826

|

1–200 KB, at least 5 text lines

| 240

| 57

| 165

| 462

|

robots.txt allows all four fetchers

| 239

| 57

| 165

| 461

|

Declared a requested type

| 171

| 55

| 73

| 299

##### Markdown and CSV.

These two types are almost absent from the public web, so we check them on our controlled origins only.

In detail, only one file was declared text/markdown (but over our size limit), none was CSV, and no site served a Markdown homepage at /index.md or /index.html.md, the addresses the llms.txt proposal defines (Howard, 2024).
Twelve homepages (1.5%) return Markdown only when a request asks for it (Accept: text/markdown), as offered by Cloudflare’s “Markdown for Agents” (Cloudflare, 2026b).
However, none of the fetchers we could identify asks for content specifically in Markdown.2121
21

On our own origins, the fetchers of OpenAI, Anthropic and Google asked for any format (*/*) or for HTML first, never for Markdown; xAI’s fetcher presents itself as a browser and could not be singled out.
We cannot observe requests on the public sites themselves.

##### Test run.

We asked each service once per file, spacing calls three minutes apart per service.

#### C.3.2. Changing Pages

The staleness test needs two things from each page: a part that changes often, and a way to point at it.
We can only ask for a short quotation (§ C.2), so we cannot always start from the top of the page; the prompt instead names an anchor, a short line just above the changing part.
The test itself is in § E.6.

##### Watching.

We visited the homepage of each of the 776 eligible sites every 10 minutes for 24 hours.
Per visit we stored the status, the response headers without cookies, the sizes and the visible text, but not the HTML.
An anchor is a short line just above the changing part of the page that appears exactly once in at least 90% of our visits.
A real change is a new line that is not a one-off: it is still on the page at the next visit, so it lasts at least 10 minutes.
We ignore clock and date lines, and lines with too few letters or with at least 30% digits; letters count in any script.
In a sample of 30 changes, 70% were real.

##### Selection.

We keep a site if it serves HTML, answered at least 100 visits, changes often enough (a median gap between real changes under 30 minutes),2222
22

This is below the reuse time we observed for OpenAI (§ 3.3.3), so a reused copy can be told from a current one. and showed a real change in at least 30% of the time.
This leaves 172 sites, of which 90 have a stable anchor thus become our test targets (Table 10).

Table 10. Changing pages: sites remaining after each step.

| Step

| Sites

| Sites watched for 24 hours

| 776

| At least one normal answer (HTTP 200 with text)

| 772

| Serves HTML

| 769

| At least 100 normal answers

| 763

| Median gap between real changes under 30 minutes

| 196

| Real change in at least 30% of the 10-minute steps

| 173

| Personal-data exclusion

| 172

| Stable anchor

| 90

#### C.3.3. Counter Endpoints

##### Selection.

These are eight public endpoints whose values only increase, such as the largest Hacker News item ID, a blockchain height, or the USGS feed’s metadata.generated timestamp.
Few public services expose such a value, so we chose them by hand, keeping those that need no login and return the value as plain text or JSON.
The set covers several cache headers and hosts, so a header’s effect can be told apart from its host’s (Table 20).

##### Test run.

We asked each service for each value every 45 minutes for about three days.
Staleness is how out of date an answer is.
That is, if the value a service gave matches our reference log recorded two hours ago, the answer is two hours stale.
For Anthropic, whose reply states when the page was retrieved, we use the age of that copy.2323
23

We checked the reported time against our reference log, and the two agree to within about a minute.
However, our reference log stores only the numeric value, so staleness below five minutes cannot be resolved.

### C.4. Test Document Construction

Source content.
Our origin generates each test document on request from ordered source lines: short pages for tests that need one value from the page, and longer pages for tests that need to find information at different depths.
Unless an experiment says otherwise, it serves a 2 KB HTML page.
A longer page holds prose from a frozen corpus, with five codes placed near 0%, 25%, 50%, 75%, and 95% of the text.
The codes show whether an answer comes from the intended page and, for a longer page, from the requested position.
Each code is an HMAC of a secret shared by the origin and the measurement client, the page ID, the code’s location on the page, and a content revision.
Independent trials use fresh page IDs.
When a test changes a page in place, the revision changes too, so answers from the old and the new content can be distinguished.
Fig. 5 shows how the codes reveal which parts of a page reached the answer.

Figure 5. Codes at known positions show which parts of a page reach the answer.
A longer test page carries five codes at 0–95% of its text, each unique to the page.
(a) OpenAI and Anthropic return every code up to 2 MB.
(b) xAI returns only the codes within the first 0.5 MB of a larger page (§ 3.2.3).
(c) When the codes after the first sit inside <script> tags, no service returns them; the 0% code, plain HTML, shows the page itself was read (§ 3.2.2).

Formats.
The origin renders the same source lines in eight document formats (1).
Format-specific markup changes the bytes and the file size, but not the codes or their order.
We checked with independent tools that each output can be opened and its codes extracted (Table 11).

Listing 1: Rendering the ordered source lines into test documents.
Each renderer preserves the page-specific codes and their order.

⬇

input: source_lines // prose and codes in order

text:

join(source_lines, "\n") + "\n"

markdown:

"# probe document\n\n"

+ join(source_lines, "\n\n") + "\n"

html:

write doctype, charset, and title

for line in source_lines:

write "<p>" + html_escape(line) + "</p>"

json:

json_encode({"document": source_lines})

xml:

write XML header and "<document>"

for line in source_lines:

write "<line>" + xml_escape(line)

+ "</line>"

write "</document>"

csv:

write_csv_row(["n", "content"])

for index, line in enumerate(source_lines):

write_csv_row([index, line])

pdf:

write PDF header, catalog, page tree,

and Helvetica font

for page_lines in groups_of_55(source_lines):

stream = begin_text()

for line in page_lines:

stream += show_text(pdf_escape(line))

stream += next_line()

stream += end_text()

write page object and its text stream

write cross-reference offsets and trailer

docx:

document_xml = new_word_document()

for line in source_lines:

document_xml += word_paragraph(

xml_escape(line))

zip_with_fixed_timestamps(

"[Content_Types].xml",

"_rels/.rels",

"word/document.xml" = document_xml)

JavaScript test pages.
These pages test whether a service reads content that a script delivers.
They come in five versions (Table 5), each built from a fresh page ID and returning a 4 KB page with five codes and the standard question (§ C.1).
The 0% code is always plain HTML as a control, so its return shows that the page reached the model.
The other four codes (25–95%) are delivered differently in each version (Fig. 6, Algorithm 1); the scrambled ones can be read only by running the page’s decoder.
Headless Chromium shows all five codes on every version except JSON-LD, which browsers never display.
We ran three sittings, each with a fresh page for every service and version, using OpenAI, xAI, and Anthropic’s basic fetch tool (web_fetch_20250910).

⬇

<p>TRUNC-3f9a1c0b7d2e</p>

Plain HTML

⬇

<script type="application/json">["TRUNC-3f9a1c0b7d2e"]</script>

<script> ...adds each line to the page... </script>

Data block

⬇

<script type="application/ld+json">

{"@type": "Article", "articleBody": "TRUNC-3f9a1c0b7d2e"}

</script>

JSON-LD

⬇

<script> seed = 1234567890; blob = "Xk9a..."; ...decode and add to the page... </script>

Inline script (scrambled)

⬇

<script src="/js/p/n.js"></script>

External script (scrambled)

Figure 6. Page source of each version of a JavaScript test page, shortened to one code.
A browser shows the text on every version except JSON-LD.
The 0% code, a plain paragraph in every version, is left out.

Algorithm 1 Building a JavaScript test page.
All versions share the setup and differ only in how the page body is built from test_lines.

Input: page id pp, size nn, version vv

1
test_lines←\textit{test\_lines}\leftarrow nn bytes of each code at 25, 50, 75, 95%

/* Unscrambled, readable in plain text */

2
if vv = plain then

    
3
body←\textit{body}\leftarrow <p>line</p> for each line in test_lines

4
else if vv = data block then

    
5
body←\textit{body}\leftarrow <script type="application/json"> json(test_lines) </script> + a script that copies it into the page

6
else if vv = JSON-LD then

    
7
body←\textit{body}\leftarrow <script type="application/ld+json"> json(Article, articleBody == test_lines) </script>

8
else

    /* Scrambled, readable by running decoder */

    
9
text←\textit{text}\leftarrow join(test_lines, newline)

    
10
seed←\textit{seed}\leftarrow first 4 bytes of SHA-256(pp, nn)

    
11
blob←\textit{blob}\leftarrow base64(scramble(text, seed))

    
12
js←\textit{js}\leftarrow decoder(seed, blob)

    
13
if vv = inline then

        
14
body←\textit{body}\leftarrow <script> js </script>

    
15
else

        
16
body←\textit{body}\leftarrow <script src="/js/p/n.js"></script>

        
17
serve js at /js/p/n.js

18
function scramble(text, seed):

    
19
s←seeds\leftarrow\textit{seed}

    
20
foreach byte bb in text do

        
21
s←s\leftarrow xorshift32(ss)

        
22
output b⊕(smod256)b\oplus(s\bmod 256)

23
function decoder(seed, blob):

    /* runs in the browser */

    
24
text←\textit{text}\leftarrow scramble(base64_decode(blob), seed)

    
25
foreach line in split(text, newline) do

        
26
append paragraph(line) to the page

Table 11. Tools that check each generated format opens and yields its codes.
We checked a short page and a 64 KiB five-code page in each format.

| Format

|

Validation tools

| HTML

|

Python html.parser

| Text, Markdown

|

Strict UTF-8 decoding

| JSON

|

Python json

| XML

|

Python xml.etree

| CSV

|

Python csv; row-width check

| PDF

|

Poppler, MuPDF, pypdf, pdfminer.six

| DOCX

|

python-docx, docx2txt, LibreOffice;
ZIP and XML checks

### C.5. OpenRouter and Direct Routes

OpenRouter is a gateway that reaches many vendors’ models through one API.
In principle, it would let us extend the API tests to more vendors, but it can replace a vendor’s fetcher with its own, which would measure OpenRouter and not the vendor.
We therefore check that the fetch comes from the vendor’s own tool, by the User-Agent of the request, since OpenRouter’s fetcher uses its own User-Agent.2424
24

We use the same URL tag as elsewhere (§ 2.3): it exists only in one question, so every request for that URL at our origin ties to that question.

For OpenAI, xAI, and Anthropic’s claude-sonnet-5, the fetch came from the vendor’s own tool, and OpenRouter’s fetcher never appeared.
The check is per model: claude-haiku-4.5 and DeepSeek both got OpenRouter’s fetcher, while Sonnet got Anthropic’s own, so we use Sonnet and do not query DeepSeek.
OpenRouter’s documentation lists the models for which it uses the vendor’s own web tool, and neither is on that list (OpenRouter, 2026).
This is why the controlled-origin API tests cover only OpenAI, Anthropic, and xAI.

### C.6. Reuse Test Design

Figure 7. Reuse test design.
A first question makes the service fetch a tagged URL UU.
After a gap Δ​t\Delta t, the origin keeps the page (reuse, § 3.3.1), swaps it for a new version (update, § 3.3.3), or turns a 503 into a marked 200 page (recovery, § 3.3.4).
A second question asks for a code absent from the first answer; the origin log shows whether the service fetched again.

Every caching test in § 3.3 follows one pattern (Fig. 7):
A first question makes the service fetch a tagged page; after a delay, during which the origin changes the page or does nothing, a second question asks for a code that only a refetch could return.
The origin log and the answer together show whether the service reused its earlier retrieval.

## Appendix D Additional Fetcher and Content Results

This appendix supports § 3.1 and § 3.2: where the fetchers connect from (§ D.1), how they respond to faults (§ D.2, § D.7), handle robots.txt (§ D.3, § D.4), and read files and pages (§ D.5, § D.6).

### D.1. Where the Fetchers Connect From

This appendix shows which networks the fetchers’ requests come from (§ 3.1.1).
We tie each request to a vendor by the tag in its URL.
For OpenAI and Anthropic, the request must also carry that vendor’s crawler name; xAI’s fetcher sends a browser User-Agent, so for xAI the tag alone decides.
For each request, we looked up the network that owns the source address in a public ownership database (iptoasn.com, 2026), offline.

OpenAI’s requests come from one network, owned by Microsoft, and Anthropic’s from two, owned by Google and Amazon.
xAI uses a new address for almost every request (7,774 addresses for 8,286 requests), spread over about 1,260 networks, which is not how a fixed set of servers behaves.

Those networks are too many to name, so we use ASdb (Ziv et al., 2021), a public database that gives each network a business category.
It files 82% of xAI’s requests under ‘‘Internet Service Provider’’ and 7% under hosting.
ASdb labels a network by its owner’s function2525
25

It files Microsoft’s network under software development and Google’s under search, although both are cloud networks., so we also labeled a random sample of 100 xAI requests by hand with ASdb’s categories, using the owner’s website and public pages about the network for unclear cases.
38 came from hosting providers and 62 from internet or phone providers, including 12 from one backbone carrier.
About half of the providers are in South America.
Many telecom companies also sell hosting alongside access, so we cannot separate the two exactly.

### D.2. Origin Responses Under Faults

We served each fault from our origins in response to one question and counted the requests that arrived for it (Table 12).
A number in parentheses is the count of requests per question, ranges span six runs (three on each origin), and “Overlap” marks requests that were concurrent, so they cannot all be retries.
OpenAI repeats requests after server errors and dropped connections, Anthropic sends one in nearly every case, and xAI sends overlapping requests whatever the fault.
Two faults differ by origin:

- ∙\bullet

Cut-off response. Our server ends the response before the page is complete. On Origin A, Cloudflare answers the fetcher with its own HTTP 502 and the fetchers sent more requests after it; on Origin B, the fetchers received the incomplete page and discarded it.

- ∙\bullet

Dropped connection. The connection is closed with no response. The fetcher gets an HTTP 502 on both origins, from Cloudflare on Origin A and from Caddy on Origin B.

This is the full version of Table 3 in § 3.1.2, which shows the subset behind the main findings.

Table 12. Requests that reached our origin per question, for every fault we injected (full version of Table 3).
∗: the requests were concurrent, so they cannot all be retries.
In the redirect-loop row, each arrival means one hop.

| Origin response

| OpenAI

| Anthropic

| xAI

| Responses with Retry-After

| 503, delay 10 s

| 3–4

| 1

| 5–7∗

| 429, delay in seconds

| 1

| 1

| 5–7∗

| 429, delay as date

| 1

| 1

| 6–7∗

| Errors and connections

| 403

| 1

| 1

| 5–7∗

| 404

| 1

| 1

| 4–7∗

| 500

| 3–4

| 1

| 5–7∗

| Connection dropped

| 3–5

| 1–3

| 6–8∗

| Response cut off

| 1–2

| 1–4

| 6–28∗

| Unusual successes and recovery

| 200 after 25 s

| 1

| 1–3

| 7∗

| Empty 200

| 1

| 1

| 5–7∗

| Two failures, then 200

| 3

| 1

| 5–7∗

| Redirects

| Redirect loop

| 2

| 10

| 57–77∗

### D.3. Consumer-App robots.txt Requests

We applied the origin-level check from § 3.1.1 to the consumer chat apps: did the app request robots.txt before its first tagged-page request on its test origin (Table 13)?
A robots.txt request cannot carry our URL tag, so we cannot tie it to a question; we attribute it to an app by its User-Agent and address, and “No” means that no request was attributed to the app.

Table 13. Did the app request robots.txt before its first tagged-page request on its test origin?

| App

| Read first?

| Mistral

| Yes

| Gemini

| No

| Grok

| No

| DeepSeek

| No

| Qwen

| No

| ChatGPT

| No†

| Claude

| Unclear†

| Meta AI

| Unclear‡

| Perplexity

| No page fetched

| Copilot

| No page fetched

†Claude-User and ChatGPT-User had already visited this origin during API runs. Claude had requested the file 51 min earlier, but we cannot attribute that request to its app trial.
‡An untagged facebookexternalhit request preceded Meta AI’s page request, but its address differed from the page fetcher’s.

### D.4. robots.txt Retention and Renewal

Among the user-triggered fetchers, only Anthropic requests robots.txt (Table 2), so we ask how long it keeps the file and when it fetches it again.
To measure the retention, we asked Anthropic a question about a new page every 10 minutes and watched when it requested robots.txt.
In both of our runs it requested the robots.txt again 60 to 70 minutes after the initial request.
Anthropic therefore keeps its copy for about an hour, and a rule added to robots.txt may take up to about an hour to be seen.

### D.5. Public XML-Style Files

The public file test (§ C.3.1) asked each service to quote the first three lines of each public file (§ C.2).
Fig. 8 splits the answers for each service by the type the file declares, into four outcomes: the lines were quoted, partial (only the XML header, or the file flattened into one line), refused, or other (failed or inconclusive).
The findings by type are in § 3.2.1.

Figure 8. Can each service read public files of each declared type? Counts are in brackets.

Why Google refused.
Google read 34% of the public files, mostly in full (Fig. 8); Table 14 shows why it did not read the rest.
It failed on 51% without giving a reason, and did not finish the other 15% because of capacity or a timeout.
Its failed answers only say that it cannot read the document, and none names a cause.
When Google failed, the model received only about 200 tokens, the size of an error message, so it never saw the file.

Table 14. Why Google and OpenAI did not read the public files.
Both columns are classified by the wording of the answer; Google’s fetch status gives no cause either.

| Outcome

| Google

| OpenAI

| Refused, quoting its own fetch error

| 0

| 192

| Refused, reporting the site’s error (403, 404)

| 0

| 16

| Refused, no reason given

| 151

| 17

| Quote limit (recitation)

| 0

| 1

| Busy on both tries

| 44

| 0

| Timed out or unclear

| 2

| 1

| Not read, total

| 197

| 227

### D.6. Why Google’s URL-Context Tool Failed on Our Origins

Google’s url_context tool is how the Gemini API reads a page from a URL.
We leave it out of the controlled-origin tests, because its answers did not show whether a page had been read.
As a control, we also asked Google to read example.com, a well-known page that any working fetcher can read.

Two models, two problems.
With gemini-3.1-flash-lite, Google’s tool downloaded the whole page from our origin in nine calls, yet reported ERROR and the model said it could not access the page.
The example.com control also reported ERROR in every session, so it could not show that the tool worked.

gemini-2.5-flash behaved differently: when it failed, no request reached our origin.
But its results were inconsistent, although we changed nothing on our side.
It failed on Origin A for weeks before it read the page once, and on Origin B for several days before it read it.
A missing fetch therefore could not separate caching from Google’s own failure.
The model is also deprecated: from 1 December 2026, Google routes requests to it to a different model (Google, 2026a).
On the free tier, it allowed only 20 requests per day.

Capacity.
Google also answered that it was busy in a few calls.
All but one call succeeded on the retry.

Reuse.
We could run one check, on gemini-2.5-flash, once it began to answer.2626
26

The free tier’s daily limit allowed only a few such tests.
We asked Gemini about the same page again from the same caller, 5 and 15 minutes after the first question.
Our origin saw a new download from Google’s fetcher every time, so Gemini kept no copy.

### D.7. Token Cost of Failed Fetches

A failed fetch still costs input tokens, and we ask how much compared with a successful one.
Fig. 9 shows the median input tokens per call under each fault, with both origins pooled.
The line marks a successful fetch of the same page.

On average, a failed fetch costs about as much as a successful one.
Anthropic and OpenAI are somewhat below the line.
xAI varies widely from fault to fault, so we see no pattern for it.

Figure 9. Input tokens per call under each fault.
The line marks a successful fetch.
Both origins pooled.

## Appendix E Additional Caching and Reuse Results

This appendix supports § 3.3: how pages are matched across URLs (§ E.1), shared across callers (§ E.2, § E.3), and reused under cache headers (§ E.4), and how long they are kept (§ E.5, § E.6, § E.7, § E.8).

### E.1. URL Equivalence

This appendix asks which URLs a service treats as the same page.
If it treats two URLs as one, it can serve both from one cached copy (§ 3.3).

For each change in Table 15, we asked about a tagged URL, then about the changed URL about 90 s later, in three trials with new tags.
If a new request reached our origin, the service had fetched the changed URL separately; if not, and the answer still held the page’s content, it had reused the first copy.

Table 15. Which URL changes each service treats as the same page?
==: reused the first copy; ≠\neq: fetched anew; E: failed before retrieval.
Each result agreed across three trials.
The groups follow RFC 3986 (Berners-Lee et al., 2005, §6), which does not prescribe a cache action.

| Change

| Example edit

|

| OpenAI

| Anthropic

| xAI

| RFC 3986 leaves equivalence to the application

| Add query item

| &x=1

|

| ≠\neq

| ≠\neq

| ≠\neq

| Remove whole query

| ?probe=t&k=a →\to none

|

| ≠\neq

| ≠\neq

| ≠\neq

| Reorder query items

| a=1&b=2 →\to b=2&a=1

|

| ==

| ==

| ==

| Add tracking item

| &utm_source=email

|

| ≠\neq

| ==

| ≠\neq

| Repeat item name

| &k=b

|

| ≠\neq

| ==

| ≠\neq

| Add empty item

| &z=

|

| ≠\neq

| ==

| ≠\neq

| Add trailing slash

| /p →\to /p/

|

| ≠\neq

| ≠\neq

| ==

| RFC 3986: same retrieval target

| Add fragment

| #entries

|

| ==

| ==

| ==

| Write default port

| :443

|

| ==

| E

| ==

| Percent-encode letter

| a →\to %61

|

| ==

| ==

| ==

| Add dot segment

| /p →\to /./p

|

| ==

| ==

| ==

| Capitalize hostname

| h.test →\to H.TEST

|

| E

| ==

| ==

| RFC 3986: path is case-sensitive

| Capitalize path

| /p →\to /P

|

| ≠\neq

| ≠\neq

| ≠\neq

The services agree on some changes: a fragment, a percent-encoded letter, a dot segment, and a reordered query string all reuse the first copy at all three.
They differ where URL syntax leaves the decision to the application.
Anthropic reuses the copy when a tracking item, a repeated item name, or an empty item is added; xAI does so when a trailing slash is added; OpenAI does so in none of these cases.
We see no common rule behind these differences.

Two spellings failed before retrieval.
For the explicit :443 port, Anthropic’s fetch tool returned url_not_in_prior_context in all three trials, although the model passed the URL to the tool unchanged, port included.
The refusal therefore comes from the tool’s own check, not from the model.
OpenAI reported that it could not open the capitalized hostname in all three trials; one answer quoted the hostname in lowercase.
These failures show neither reuse nor a separate copy.

No service reuses a copy when a query item is added or the whole query is removed.
So a random tag in the query string (?probe=...) makes a new page for all three services.
Our experiments therefore tag every trial’s URL, so that the same page can be asked about again and again without earlier answers interfering (§ 2.3).

### E.2. Personalised Links and Cross-Account Leakage

This appendix asks whether a page personalised by one account’s link can reach another account, since the services share pages across accounts (§ 3.3.1).
The page’s content depends on one query item in its URL, such as ?mc_eid=user-1.
Account A asked about the page with its own link.
Five minutes later, account B asked about it with a different link (?mc_eid=user-2), and then with the item removed.
B receiving A’s content without a new download would be a leak.

No leak occurred (Table 16).
OpenAI and xAI kept every item in the URL, so B’s questions caused new downloads and B received its own content.
Anthropic dropped utm_content, _hsenc, and fbclid before downloading, so the personalised page was never fetched for anyone and every account got one generic copy; it kept mc_eid and uid as separate URLs.
This matches the tracking-item row of Table 15.
We tested query items only, through the APIs; cookies, headers, and the consumer apps were not tested.

Table 16. What each fetcher did with a query item?
Dropped: removed before downloading, so every account got the same generic copy.
Kept: left in the URL, so a different value caused a new download.
No leak occurred.

| Query item

| Anthropic

| OpenAI

| xAI

| utm_content

| Dropped

| Kept

| Kept

| mc_eid

| Kept

| Kept

| Kept

| _hsenc

| Dropped

| Kept

| Kept

| fbclid

| Dropped

| Kept

| Kept

| uid

| Kept

| Kept

| Kept

### E.3. Consumer-App Content Reuse

We repeated the sharing test in eight consumer apps, using two separate free logins, A and B, per app.
Login A asked question A1 about page A, and about 7 minutes later asked question A2 about it in a new chat (reuse within a login).
About 14 minutes after A1, login B asked question B1 about page A (sharing across logins), and then question B2 about a fresh page B.
Each question asks for a different code from its page, and a correct code with no request to our origin before the answer counts as reuse or sharing.

Table 17. Content reuse in consumer apps: was the page answered with no new request to our origin? Yes: in all three runs; No: in none; otherwise the number of runs.

|

| Reused?

| App

| New chat, same login

| Different login

| Claude

| Yes

| Yes

| ChatGPT

| Yes

| Yes

| Gemini

| Yes

| No

| Grok

| 1 of 3

| 2 of 3

| DeepSeek

| No

| No

| Mistral

| Yes

| Yes

| Qwen

| No

| No

| Meta AI

| No

| No

Three apps shared the page across logins (Table 17): Claude, ChatGPT, and Mistral, every time, and they also reused it within a login.
Gemini reused it only within a login.
DeepSeek, Qwen, and Meta AI fetched it again every time.
Grok was inconsistent: it shared the page in two of three runs and reused it within a login in one.

### E.4. Cache-Header Experiment: All Settings

This appendix lists every Cache-Control setting we tested and what each service did with it (§ 3.3.2).
We served 19 HTML pages of 2 KB that differ only in their codes and their Cache-Control setting, and asked about each again at intervals that double from 2.5 to 80 minutes.

Table 18shows, for each setting, what RFC 9111 says a shared cache should do and whether each service reused the page.
OpenAI reused every page for about 30 min and then fetched it again, xAI reused every page whatever its setting, and Anthropic did the same except under no-store from 17 October.

Table 18. Cache-header experiment: was a page answered from a stored copy, with no origin request, when asked again up to 80 min later? One page per setting, service, and run. →\to: result changed on 17 October. Last-Modified: old = a date in the past; recent = the origin’s start time; absent = no Last-Modified or ETag. Where a row lists several, the result was the same for each variation.

|

|

|

| Reused?

|

Cache-Control

|

Last-Modified

|

RFC 9111 shared-cache rule

| OpenAI

| Anthropic

| xAI

| Reuse forbidden without contacting the origin

|

no-store

|

old / absent

|

Do not store or reuse

| Yes

| Yes →\to No

| Yes

|

no-cache, no-store, max-age=0, must-revalidate

|

old / absent

|

Do not store or reuse

| Yes

| Yes →\to No

| Yes

|

private

|

old / absent

|

Shared cache must not store

| Yes

| Yes

| Yes

|

no-cache

|

old / absent

|

Validate before every reuse

| Yes

| Yes

| Yes

|

max-age=0

|

old / absent

|

Stale immediately; validate or fetch

| Yes

| Yes

| Yes

|

Past Expires

|

old / absent

|

Stale immediately; validate or fetch

| Yes

| Yes

| Yes

| Reuse allowed for a stated time

|

max-age=60

|

old

|

Fresh for one minute

| Yes

| Yes

| Yes

|

max-age=60, must-revalidate

|

old

|

Validate once stale after one minute

| Yes

| Yes

| Yes

|

max-age=3600, s-maxage=60

|

old

|

Shared cache: validate after one minute

| Yes

| Yes

| Yes

|

max-age=3600

|

old

|

May reuse while fresh for one hour

| Yes

| Yes

| Yes

| No reuse directive

|

none

|

old / recent / absent

|

Heuristic freshness may apply

| Yes

| Yes

| Yes

### E.5. Renewal Test

This appendix asks whether a page that is asked about often keeps its stored copy longer than one that is not.
For OpenAI and xAI it does not: asking again did not extend the copy, so how stale an answer is does not depend on how busy the page is.

We used three pages.
The queried page is asked about three times before its copy should expire (at about 7, 14, and 21 minutes for OpenAI, and 6, 12, and 18 hours for xAI), and the untouched page only at the start and at the end.
The late page is first asked about shortly before the end, as a quick check that the service still reuses copies at that moment.
At the final check, the origin log shows which pages the service downloaded again.

If questions extended a copy, the queried page would still be served from its copy while the untouched page was downloaded again.
Instead, in all three runs both were downloaded again, for OpenAI at 36–43 minutes and for xAI at 32–33 hours, while the late page was still served from its copy.

We did not run the test for Anthropic, because it kept every HTML copy for over three days (§ 3.3.3), too long for this test.

### E.6. Staleness on Public Pages

We also tried to measure staleness on real pages.
It works for Anthropic, whose reply says when it fetched each page, but not for the other services: nothing in their answers shows what was fetched or when, so we could not tell a stale answer from a wrong one with confidence.
This is why the main staleness result uses public endpoints with known values (§ E.7).
We report the attempt because it shows how hard freshness is to judge from outside.

Design.
We want to know whether a service answers from an old copy of a real page.
Public pages have no changing field that is easy to read and consistent across sites, so we first locate one: an anchor, a line just above the part that changes often (§ C.3.2).
Each trial then asks the service to quote the words after the anchor, twice, and grades both answers against our own downloads of the page (Fig. 10).

The test question uses the page’s normal URL, 20 minutes after a warm-up question that gave the service a copy of the page.
If the page has changed since, a service that reuses the copy gives an old answer.
The control question is asked at the same time, at a URL with a random tag, which makes the services fetch again (§ E.1).
It shows what a current answer looks like, and how often the service misses even when the page is fresh.
A download is our own request for the page, and a question goes to the service; the downloads, taken around the questions, show what the page said.
We run this for each of 90 pages (§ 2).

Figure 10. One public-page trial. The warm-up question may leave a copy (dotted line) that the test question reuses. Dashed boxes are our own downloads, the reference for both answers.

Judging an answer.
We label an answer stale in one case only: the control answer matches the page and the test answer does not.
An answer matches if it shares at least 5 consecutive words (10 characters for Japanese and Chinese) with the first 60 words (180 characters) after the anchor in our download.
Matches are reliable: no answer matched our download of a different page.
The stale count is therefore a lower bound.
Most pairs fall in the other cases:

- ∙\bullet

The model cannot read the page.
In 13% (OpenAI) to 46% (xAI) of answers said they could not read it; this affects every question, whether warm-up, test, or control.

- ∙\bullet

The model gives the wrong text.
Even after reading the page, it may quote the wrong lines, paraphrase, or quote from elsewhere on the page.

- ∙\bullet

The page changes between the control question and our download.
If a page changes often, our reference download may catch a different version than the control question saw, so we cannot check the control answer against it.

As a trust check, we also count control misses: pairs where the test answer matches the reference download but the control answer does not.
The control should always match, so these show how often an answer misses for reasons other than staleness; we call staleness only where stale answers clearly outnumber the control misses.

Anthropic.
Anthropic is the one service that lets us check our method, because its replies give the time it fetched each page and the text it received.
We first check our baseline.
Every copy behind a control answer was fetched fresh, so the random tag does force a new fetch.
Our stale label is weaker: it has a precision of 76% and a recall of 50%, so it under-counts.
We then ask how old the copies behind the test answers are.
For 65% of them, Anthropic had fetched the page more than an hour before our question, and these pages change often.
2727
27

We also checked that old copies really differ from the live page.
We measure how much of each copy’s text appears in our own download of the page, taken at question time.
The older the copy, the lower this overlap: the median is 64–69% for copies under an hour old, close to the 70% of control answers, and 45–48% for copies between one hour and seven days old.
So Anthropic’s answers are stale, in line with the counter endpoints (§ E.7).
Our label agrees: 20 pages were stale against 3 control misses (exact binomial p=0.0005p=0.0005).
For 21% of the pages Anthropic returned no copy, mostly because it refuses the site (url_not_allowed), which is the cannot-read problem above.

The other services.
For the other three, the counts in Table 19 do not settle the question, because stale answers do not clearly outnumber control misses.
xAI leans stale (12 against 4, p=0.077p=0.077), while OpenAI has 10 against 9 and Google 17 against 13.
Many pairs give no comparison at all, because neither answer matches the page, for the reasons listed above.

Table 19. Test and control answers for 90 pages per service, judged against our reference download. pp: exact binomial test of stale answers against control misses.

|

| Match

|

|

|

|

| Outcome

| Test

| Ctrl

| Anthr.

| OpenAI

| xAI

| Google

| Stale

| No

| Yes

| 20

| 10

| 12

| 17

| Control miss

| Yes

| No

| 3

| 9

| 4

| 13

| Both match

| Yes

| Yes

| 21

| 43

| 23

| 7

| Neither

| No

| No

| 44

| 28

| 51

| 48

| Unusable

| –

| 2

| 0

| 0

| 5

| pp

|

|

| 0.0005

| 1.0

| 0.077

| 0.58

Why we cannot see more.
Apart from Anthropic, the services tell us little about what they fetched.
Anthropic reports the fetch time and an error code.
Google reports only a status, success or error, with no reason; its error roughly matches its “cannot read” answers (20% against 23%).
OpenAI and xAI, which we call through OpenRouter, report nothing but a citation of the page.
They attach it even when they then say they could not read the page: xAI cites the page in nearly every answer and still says it cannot read it in 46%.
A citation is therefore not a usable signal of failure: it appears whether or not the service got the page.

A check we could not use.
We also tried to judge each answer against the other services’ fresh answers, instead of our own download.
This failed, because the services open their replies with similar stock phrases and paraphrase in similar ways, so their answers overlap even when they are about different pages.
This shared wording drowns out any real agreement.

What this shows.
On real pages, without a fetch time or a reliable error report, an outside observer cannot tell a stale answer from a wrong one with confidence.
Only Anthropic gives us that, and even there our label under-counts.

### E.7. Public-Endpoint Staleness: All Endpoints

This appendix extends the endpoint results in § 3.3.3.
Unlike public pages (§ E.6), whose text changes in unpredictable ways, these endpoints return a number that only increases, so every answer can be checked and dated against our reference log.
Below, we describe how we measured staleness, show the result on every endpoint, and explain the cells that do not follow the usual pattern.

We asked each service for the current value of eight public endpoints every 45 minutes for about three days.
To date the answers, we polled the endpoints ourselves every five minutes, so staleness below five minutes cannot be resolved.
For OpenAI, xAI, and Google, staleness is how long ago the value they gave stopped being the live value; Anthropic reports when it fetched each page (retrieved_at), so we use the time since that fetch.
Two cells are excluded.
Anthropic refused StackOverflow in nearly every round: its fetch tool reported the URL as not allowed (url_not_allowed), a policy block and not a failed fetch (Anthropic, 2025).
Google’s USGS answers are excluded because the value matches no value the feed ever had: its fetch reported an error in every round, and the timestamps it gave match the time of the question except for the year, which is two to four years in the past.

Figure 11. How far behind the live value each service’s answer is, on eight public endpoints.
Shading groups endpoints by their Cache-Control header.
Boxes show quartiles, lines the median, and dots outliers.
For most services the median does not change with the header.
Anthropic refused StackOverflow, and Google’s USGS answers are excluded.

As shown in Fig. 11, on most endpoints, median staleness is near zero for Google, about an hour for OpenAI, about eight hours for xAI, and about eleven for Anthropic.
The exceptions are of two kinds, by what the fetch did:

An old value although the fetch succeeded.
OpenAI on crates.io returned the same value over many rounds, far beyond the hour its answers usually lag, which gives it a tail of about 40 hours.
Anthropic on the NIST beacon is the stronger case: in most rounds it answered from a copy retrieved on 24 October, more than ten days before the rounds we compare against, although the page sends no-store.
In the other rounds its fetch returned the live value or refused.2828
28

This only partly matches our controlled tests, where Anthropic fetched no-store pages fresh every time (Table 7).
The old copy comes from the fetch tool’s own cache, which Anthropic documents and says may return content that is not the latest (Anthropic, 2025).
As a quick check, we also confirmed that Anthropic can retrieve the fresh page.2929
29

With the latest version of the tool (web_fetch_20260309 or later) and use_cache set to false; all other runs use the basic version.
We cannot vary the server-side setup, because NIST is not ours.

An old value after a failed fetch.
Google’s tails on StackOverflow and Ethereum height (up to about 60 hours) come from rounds where its fetch reported an error and it returned an outdated value.
After a successful fetch, its median answer was within minutes of the live value; after a failed fetch, it was more than a day behind.

Table 20. The public endpoints we probed: the Cache-Control header each sends, the host or CDN behind it (inferred from response headers), and how often its value grows by one step. We estimate the last from the growth between our polls and round it. USGS reports a timestamp, so its value moves continuously.

| Endpoint

| Cache-Control

| Host/CDN

| Grows every

| Hacker News

| no-cache

| Firebase

| 7 s

| NIST beacon

| no-store

| Cloudflare

| 1 min

| Bitcoin tip

| max-age=1

| nginx

| 5 min

| StackOverflow

| private

| Cloudflare

| 2 min

| crates.io

| max-age=15

| Heroku

| 2 min

| drand

| max-age=29

| nginx

| 30 s

| USGS quakes

| max-age=60

| CloudFront

| continuous

| Ethereum height

| —

| Cloudflare

| 12 s

### E.8. Old Answers After a New Fetch

OpenAI often answers from the old version after fetching the new one.
An outdated answer quotes the old version of a page although the service fetched the new version during the same question; an updated answer quotes the new version.
In the page-update and error-fix tests (Fig. 3), OpenAI gave an outdated answer in about 60% of the follow-up questions.
Anthropic never did, and xAI did in 2% of the error-fix follow-ups.

Outdated answers are cheaper and faster, as if no new page was read.
Compared with updated answers, outdated answers made fewer search calls, used about a third fewer input tokens, and took less time.
In the error-fix test, outdated answers still reported the original error and never cited the recovered page.
In the one case where the answer leaked the tool’s internal name for the page it opened (turn…view…), it quoted the code of the old version, although our origin had served the new one in the same question.

A possible explanation: the tool reads a stored copy, and the fetch refreshes it.
We cannot see inside OpenAI’s tool, because its reasoning is encrypted and its browsing steps are hidden.
One explanation fits what we saw: the tool answers from a copy it already holds, and the fetch we see only refreshes that copy for the next question.
Three observations fit it:

- ∙\bullet

Cost.
Outdated answers cost less, as if no new page was read; an updated answer costs more, as if a second call read the refreshed copy and added its content to the input.

- ∙\bullet

Timing.
Our origin received exactly one fetch per question, about three seconds in, whether the answer was outdated or updated, so the fetch does not decide the answer.
In the error-fix test, we kept asking after the fix, and for about 25 minutes OpenAI answered with the original error without sending any request to our origin.

- ∙\bullet

Resemblance.
It looks like serving a stale copy while it is revalidated (Nottingham, 2010), and OpenAI’s open-source reference browser likewise keeps opened pages (OpenAI, 2025a).

Nothing says the deployed service works the same way.

If this is right, and the stored copy is shared across accounts (§ 3.3.1), a fetch triggered by one caller’s question mainly benefits the next caller: the first is answered from the old copy, the later one from the refreshed copy.
For a publisher, a fetch in the origin log then does not show that the page reached the user who caused it, and a change may reach users one question late.

## Appendix F Stakeholder Impact Rationale

Table 1rates each finding from the viewpoint of four stakeholders; this appendix gives the reasoning behind every rating.
We judge each stakeholder by what it cares about.
A web publisher cares about the load on its origin, its control over how its content is reused, and whether its pages are reachable.
An LLM vendor cares about fetch cost; we do not rate vendors on answer quality.
An end user cares about whether answers are correct, fresh, and transparent about their sources and cost.
CDN and infrastructure operators care about cache efficiency and the traffic they must absorb.
A rating is negative, positive, or mixed in that sense, and a cell is left blank when the finding changes nothing for that stakeholder.
The ratings are our assessment of the measured behavior, not a measurement of harm.
Table 21 has one row for every rated cell.

Table 21. Why each cell of Table 1 has its rating.
Citations in parentheses are user-reported issues observed in the wild, not prior measurement studies.

|

Finding

|

Stakeholder

|

|

Reasoning

|

robots.txt skipped by OpenAI and xAI (§ 3.1.1)

|

Publisher

|

−-

|

robots.txt is where a site lists what bots may read. OpenAI and xAI never request it, so a site cannot limit them this way.

|

Retry-After ignored by OpenAI and xAI (§ 3.1.2)

|

Publisher

|

−-

|

A server can send Retry-After to ask clients to wait before trying again. OpenAI and xAI ignored it, so an overloaded site gets no relief.

|

|

CDN / infra

|

−-

|

The CDN in front of the site cannot slow these fetchers down this way, so it has to absorb their extra requests itself.

|

xAI sends parallel requests (§ 3.1.2)

|

Publisher

|

−-

|

One user question makes xAI send several requests at the same time, which multiplies the load on the site.

|

|

CDN / infra

|

−-

|

The requests come from many different addresses and look like browsers, so the CDN can hardly tell them from visitors or limit them (Wikimedia Foundation, 2025; Zhang et al., 2025).

|

Anthropic stops after one failure (§ 3.1.2)

|

Publisher

|

±\pm

|

Anthropic sends one request and stops, which adds little load, but a page that would have worked on a retry loses the chance to be read.

|

|

End user

|

−-

|

After a temporary error Anthropic does not retry, while OpenAI and xAI do, so its answer can miss a page that was available (e.g., (Young, 2025)).

|

OpenAI discards some formats (§ 3.2.1)

|

Publisher

|

−-

|

OpenAI’s requests accept any format, yet it drops pages served as Markdown, XML, CSV, or DOCX after fetching them.
The publisher sends the page, and it never informs an answer.

|

|

End user

|

−-

|

The answer rests on fewer sources than the user would expect, and nothing tells them that a page was left out.

|

Script-only content not read (§ 3.2.2)

|

Publisher

|

−-

|

No service reads text that a page adds with JavaScript or puts in a script block (for example JSON-LD, used by about 40% of popular homepages).

|

|

End user

|

−-

|

The answer lacks content that a person browsing the page would see.

|

xAI reads only the first 0.5 MB (§ 3.2.3)

|

Publisher

|

−-

|

xAI requests the whole page but reads only its first 0.5 MB, so the rest is sent and then dropped from the answer.

|

|

Vendor

|

++

|

Capping what is read keeps the model’s input, and so the cost of each answer, bounded.

|

|

End user

|

−-

|

The answer omits the rest of a long page without saying so (e.g., (Bethke, 2026)).

|

Input cost grows with page size (§ 3.2.3, § 3.2.4)

|

End user

|

−-

|

With Anthropic, one question about a 2 MB page can use about 760 K tokens, and a failed fetch costs nearly as much as a successful one. The caller cannot predict this before asking.

|

Pages shared across accounts (§ 3.3.1)

|

Publisher

|

±\pm

|

A page fetched for one person’s question is reused for others, so the site receives fewer requests. But when a site is paid per fetch, one fetch can serve many answers (Teixeira et al., 2026); whether the site is credited for each use depends on the vendor’s attribution, not on the sharing itself.

|

|

Vendor

|

++

|

Fewer fetches means a lower fetch cost.

|

|

End user

|

±\pm

|

Your answer may rest on a page fetched for someone else. We found no leak of personalised links, but tested only links personalised in the URL, and the services do not say how widely pages are shared (e.g., (Mudgal et al., 2026)).

|

|

CDN / infra

|

++

|

Fewer repeated requests for the same page reach the CDN.

|

Site’s cache rules ignored (§ 3.3.2, § 3.3.3)

|

Publisher

|

−-

|

Cache-Control is how a site says how long its page may be reused, and the services mostly ignore it. An update reaches answers after 30 minutes to a day or more, and the site cannot change that.

|

|

Vendor

|

++

|

Ignoring it means fewer fetches than obeying short limits would cost.

|

|

End user

|

−-

|

Answers can come from an old copy, and the user is not told its age and cannot ask for a fresh fetch (e.g., (Ivan, 2025)).

|

|

CDN / infra

|

−-

|

A CDN relies on these headers to know when a copy is out of date; the AI services bypass them and use their own copy lifetimes (Teixeira et al., 2026).

|

Failed pages stay failed (§ 3.3.4)

|

Publisher

|

−-

|

After a page fails and is then fixed, services keep answering as if it were broken, so a working page stays out of answers.

|

|

End user

|

−-

|

The answer says the page is down when it works.

|

OpenAI answers from an old copy (§ E.8)

|

Publisher

|

−-

|

OpenAI often fetches the new version of a page and still answers from the old one, so a fetch in the site’s log does not mean the user saw the page.

|

|

End user

|

−-

|

The answer is old even though the page had just been refreshed.

## Appendix G Open Science

We release the artifacts of this study in public repositories: code at https://github.com/sands-lab/aisearch-probe and data at https://github.com/sands-lab/aisearch-data.

- ∙\bullet

Test pages and probe code. The synthetic pages (Appendix C), the prompts, and the code that sends each question and checks the answer.

- ∙\bullet

Origin logs. The request records that carry our URL tags. Each source address is replaced by a random ID, and we keep the network number, owner, and country (§ D.1).

- ∙\bullet

Vendor answers. Every answer used in the results, with each question and its time, and Anthropic’s reported fetch time where it gives one.

- ∙\bullet

Public-site data. For the public-page tests, our reference downloads’ values and times and each vendor’s answer; for the public counters, each value and its time.

Each page’s code is released in a table, so that readers can re-check whether an answer quotes the page; the secret that generated the codes is not released.
We do not release API keys or account details.
