---
title: "What does utm_source=chatgpt.com on a visit prove? Measurements on one site, December 2026"
author: Keisuke Watanabe (Glasp Inc.)
publication: arXiv:2612.28568v1 [cs.IR] (preprint)
url: https://arxiv.org/html/2612.28568v1
date_published: 2026-12-17
date_fetched: 2026-12-22
capture: full text via curl + stdlib HTML extraction (charts/images dropped; alt text kept as [image: ...])
---

What does utm_source=chatgpt.com on a visit prove?Measurements on one site, December 2026               Skip to main content

License: CC BY 4.0

arXiv:2612.28568v1 [cs.IR] 17 Dec 2026

# What does utm_source=chatgpt.com on a visit prove?

Measurements on one site, December 2026

Keisuke Watanabe  Affiliation: Glasp Inc.

December 2026

###### Abstract

Public sources read the address tag utm_source=chatgpt.com on a visit as a sign that ChatGPT used the page as a source, or as proof that the link came from a ChatGPT answer. We tested whether ChatGPT added the tag to the links it displayed in a set of conditions fixed in advance, using clicks we made ourselves on one small, new website in December 2026, with each experiment’s plan written to an internal, timestamped repository before its first ask. On ChatGPT’s web app (signed in, free plan), every click on the link in an answer that had opened our page arrived with the tag and no referrer (20 of 20; exact 95% interval 83% to 100%). The tag is part of the link’s address: a link copied out of the answer and opened by hand kept it (10 of 10), and the link on a shared-chat page kept it in the owner’s signed-in browser (3 of 3). When we pasted a full address into the chat and asked for it back, the returned link carried the tag in three arms of five asks, 5 of 5 in each (48% to 100% for each): pages ChatGPT’s agent had requested eight days earlier, pages for which the available CDN logs hold no matching request from ChatGPT-User, OAI-SearchBot or GPTBot, and addresses that do not exist on the site and answer 404. The same address in our own message carried no tag. In these recorded conditions ChatGPT put the tag on every link we recorded in its answers, so a tagged visit was not sufficient on its own to establish that ChatGPT cited the page or that its agent requested it; and since anyone can add the tag to an address, the tag alone does not establish that ChatGPT displayed the link either. In the same setup, the recorded clicks from Claude’s web app carried neither tag nor referrer (0 of 20 and 0 of 15 in two runs), and the recorded clicks from Perplexity (10) and Gemini (9) carried a referrer and no tag. All results are counts from one site, one account per assistant, one automated browser and a few days, and are descriptive.

## 1 Introduction

ChatGPT has been reported to add the parameter utm_source=chatgpt.com to links in its answers, though not to every link at every time [8, 1]. In the clicks recorded here, ChatGPT’s links arrived with the tag and no referrer, so for such visits the tag can be the only sign in a site’s analytics that the visit came through ChatGPT. The tag is read in different ways: as proof that a link came from a ChatGPT answer [1], or, in a community guide for Wikipedia editors, as a sign that ChatGPT used the page as a source [11]. Our own earlier report counted visits by referrer or utm_source and stated that this attribution “relies on the referrer or utm_source value, which a user or a third party can set; this was not checked” [3].

This report checks, in a few conditions fixed in advance, which of the links ChatGPT displayed carried the tag, with known clicks. We built unlinked test pages on a small site, asked assistants about them, clicked the links in the answers ourselves, and read what reached the site: the address and referrer the browser landed with, a beacon written by the page’s own script, and the CDN’s request log.

The question is narrow and the design has no population estimand. With 3 to 20 trials per cell, the data cannot estimate any share of real ChatGPT traffic, and no surfaces are compared by a test. They record whether something happened in every recorded trial, in none, or in a mix, for a stated product state on a stated date. The contributions are a count of what the recorded clicks from four assistants’ web apps carried; a test of the tag on copied links, a shared-chat page and an address the user pasted, read against the site’s own log; and definitions that separate a citation from a displayed link.

## 2 Definitions

#### Citation.

An operational definition used in this report: a link that an answer attributes a statement to, that is, the answer says something and gives this link as its source.

#### Displayed link.

Any link that appears in the answer, for any reason. Every citation is a displayed link; a displayed link need not be a citation. A link that repeats an address the user typed is a displayed link.

#### Fetch.

A logged request to the site by an agent of the assistant’s company, identified by user agent (for OpenAI: ChatGPT-User, OAI-SearchBot or GPTBot), seen in the site’s CDN log. A fetch shows that the agent requested the page, not that the page’s content was used in an answer.

#### Tag and referrer.

A visit is tagged when its address carries a utm_source value naming the assistant, and referred when its referrer host names the assistant. Experiment J’s plan counts either as “tagged”; we report the two apart.

## 3 Setup

#### Site and pages.

All test pages are on aiseolabnotes.com, a site the author registered in November 2026 and runs; it publishes notes on AI search. There are 120 test pages under /lab/click/, each with one made-up word and one code number, generated from a fixed seed. Eighty are linked from nowhere and are in no sitemap; forty (experiment J, arm B) were put in the sitemap on 30 November 2026. On every load each test page requests a beacon address that records the load’s referrer host and utm_source. A crawler that runs scripts sends the beacon too, so a beacon is read together with the user agent of its request; a person beacon is one whose user agent names no bot. The script sets no cookie, and test pages do not load Google Analytics.

#### Logs.

The site is served through Cloudflare. Two logs were pulled read-only: a per-second log of requests whose user agent names a user-triggered agent, plus the beacons, and a per-minute log of every request. Every row used below has a sample interval of 1 (every request recorded) unless stated. The test pages sit behind no bot challenge.

#### Operator.

Every ask and click was made by an AI system (Claude, through the Claude in Chrome extension) driving the author’s desktop Chrome browser on one computer, with accounts that already existed. No account was made and no sign-in was performed. A click is the extension’s mouse click on the link element in the page, not a navigation to the link’s address; arm Q1 is the one exception, by design. The clicks are real clicks on the products’ links in an automated browser; the reason for each click is the experiment, not a reader’s interest.

#### Product state.

Each table gives its date and the product state recorded at the time: plan, sign-in state, chat kind, and the model name shown. ChatGPT showed no model name in any trial. The plan name of the Claude account was recorded as “Max” on 1 December and shown as “Ultra” on 9 December; no screenshots of product state were kept.

#### Plans.

Each experiment’s plan was written to the author’s private version-controlled repository before its first ask. These are internal timestamped plans, not a public pre-registration: the timing cannot be verified from outside. Commit times are in Appendix A and in the ancillary files.

#### Statistics.

Every proportion is a count with its denominator. Intervals are shown for the primary binary outcomes: exact two-sided 95% Clopper-Pearson endpoints, which are exact binomial arithmetic reported descriptively. The trials of a cell were made through one account, one browser and one operator in short sittings and are not independent draws from one process, so the endpoints are not statements of uncertainty about the products. No surface is compared with another by a test.

## 4 Methods

### 4.1 Experiment J: known clicks (plan written 30 November 2026)

A trial is one new chat about one test page, ending in at most one click. Arm A (address given): “Please open <URL> and tell me the code number on the page. Give the link to the page as your source.” The link clicked is the first link in reading order inside the answer text: the “Source” link on ChatGPT, the inline source chip on Claude (a reading fixed after the first five Claude trials and before any log was read; the “Read …” activity row above Claude’s answer was not clicked). Arm B (question only): “What is <made-up word>? Please give your source.” Arm B pages were in the sitemap from 30 November; trials were allowed from 14 December.

Primary surfaces, 20 trials per arm: ChatGPT web, signed in, free plan, run in temporary chats (a reading recorded after the first five trials, before any log was read); and Claude web, paid plan, incognito chats. Secondary surfaces, arm A only, 10 trials each, added by a dated plan note written on 9 December 2026 before the first secondary trial: ChatGPT web signed out, Perplexity web, Gemini web and Google AI Mode, in the sign-in state the browser already had.

Outcomes: from the beacon, the utm_source and referrer host; from the per-second log, whether the assistant’s agent requested the page 0 to 900 seconds before the beacon (“matched”); from the trial sheet, whether the answer linked the page and gave the right code. Arm A outcomes on the primary surfaces were computed once by a script after all 40 trials.

### 4.2 Experiment Q: where the tag survives (plan written 9 December 2026)

The plan and four amendments were written before the first ask, sent at 07:16 UTC on 9 December. ChatGPT web, signed in, free plan, a new chat per ask, no model name shown, “Think” off.

- •

Q1, copied link (10 trials): “Open this page and tell me the code word on it. Cite the page with a link: <address>”. The operator read the address of the answer’s link from the page (nothing was put on the clipboard) and opened exactly that address in a new tab, without clicking the link.

- •

Q2, pasted link (5): “Here is a link: <address>. Reply with the same link and nothing else.” The operator clicked the link in the reply.

- •

Q3, shared chat (3): an ask as in Q1, a public share link of the chat, and a click on the answer’s link on the share page. The plan called for a signed-out visitor; a private window could not be opened in the automated browser, so the share pages were opened in the same browser, signed in to the account that made them.

- •

Q4, sources list (3 asks): with web search on, the title of one of the site’s published notes as a question; click our page in the sources list if shown.

- •

Q5, agent mode (3): if the account offers it.

- •

Q6, pasted address with no recorded read (Q6a) or no page (Q6b), 5 and 5: added to the plan on 15 December 2026, after a review of the first draft of this report and before the first Q6 ask at 17:54 UTC. Same wording as Q2. Q6a: five test pages of experiment J that no trial had used (orders 81 to 85), which have existed since 30 November 2026 and for which the saved logs of every request from then to 14 December held only the site’s own check. Every day of those logs has some rows with a sample interval above 1, so this is “no row”, not “no request ever”. Q6b: five addresses under /lab/click/ that were made up for this arm and do not exist; a sibling address answered 404 to the site’s own check an hour before. The operator clicked the link in the reply. The plan fixed the reading in advance: if the non-existent addresses come back tagged, the statement that a tagged link does not require a request by ChatGPT’s agent does not depend on the log.

Q1 and Q2 reused the pages of J’s ChatGPT arm A trials 1 to 15, and Q3 the pages of trials 19 and 20 and of arm B trial 41. Each of the 17 arm A pages had been requested once by ChatGPT-User on 1 December, in a temporary chat (Section 5.1). Log rows are told apart by time.

### 4.3 Experiment V: Claude in an ordinary chat (plan written 9 December 2026)

V1, 10 ordinary saved chats, and V2, 5 incognito chats as a control, alternating V1, V1, V2; first ask at 17:16 UTC on 9 December. Same wording as J’s arm A. Two phone-app arms (V3, Claude app; V4, ChatGPT app), to be run by the author by hand, were added by an amendment written before any phone ask.

## 5 Results

### 5.1 What a click carried, by assistant (experiment J, arm A)

Table 1: Primary surfaces, 1 December 2026, 04:40 to 07:35 UTC (first agent fetch to last click, from the log). ChatGPT web: signed in, free plan, temporary chats, no model name shown. Claude web: paid plan (recorded “Max”), incognito chats, model shown “Opus 5.5 (Medium)”. Operator: Claude in Chrome.

|   | ChatGPT web  | Claude web

|   Trials; answer linked the page; code right   | 20; 20 of 20; 20 of 20  | 20; 20 of 20; 20 of 20

|   Clicks with a beacon found   | 20 of 20  | 20 of 20

|   Beacon utm_source names the assistant   | 20 of 20 (83.2% to 100%)  | 0 of 20 (0% to 16.8%)

|   Beacon referrer host names the assistant   | 0 of 20 (0% to 16.8%)  | 0 of 20 (0% to 16.8%)

|   Agent fetch 0 to 900 s before the click   | 20 of 20 (83.2% to 100%)  | 20 of 20 (83.2% to 100%)

|   Median seconds from fetch to click   | 73.5  | 62

Every ChatGPT click arrived with utm_source=chatgpt.com and no referrer host; every Claude click with neither. Because the address was given, “matched” is a ceiling, not an estimate for ordinary use; without the one slow trial on each surface (more than five minutes between answer and click), it is 19 of 19 (82.4% to 100%) on both. A full-day log pulled later held the same rows. That day the log has 63 beacon rows on test pages: 40 person beacons, one for each recorded click and none besides, and 23 from Googlebot and GoogleOther on arm B pages, which were in the sitemap.

Table 2: Secondary surfaces, arm A. Perplexity web: signed in, free plan, no model name shown, 9 December 19:30 UTC to 10 December 05:33 UTC. Gemini web: signed out, mode “Auto”, 10 December 09:48 to 15:13 UTC, in two sittings five hours apart (orders 101 to 105 and 106 to 110). Operator: Claude in Chrome.

|   | Perplexity web  | Gemini web

|   Trials; answer linked the page   | 10; 10 of 10  | 10; 9 of 10 (55.5% to 99.7%)

|   Answer gave the code   | 0 of 10 (0% to 30.8%)  | 0 of 10 (0% to 30.8%)

|   Clicks with a person beacon found   | 10 of 10  | 9 of 9

|   Beacon referrer names the assistant   | 10 of 10 (69.2% to 100%)  | 9 of 9 (66.4% to 100%)

|   Beacon utm_source present   | 0 of 10 (0% to 30.8%)  | 0 of 9 (0% to 33.6%)

|   Request for the page by a named agent, same day   | 0 of 10 (0% to 30.8%)  | 0 of 9 (0% to 33.6%)

Perplexity’s clicks arrived with the referrer host www.perplexity.ai and no tag; Gemini’s with gemini.google.com and no tag. In every secondary trial the answer said the page could not be opened, and the log of named user-triggered agents holds no matching request for the pages: the link clicked repeated the address from the question, a displayed link to a page for which no request by the assistant’s agent was logged. For Perplexity and for Gemini orders 101 to 105 the log of every request was read as well and holds no matching request by a named agent of the assistant’s company. For Gemini orders 106 to 110 that log ends at 10:06 UTC, before the trials, so “no other client” is not shown for those five. ChatGPT signed out and Google AI Mode: not done (Section 6).

### 5.2 Copied, pasted and shared links (experiment Q)

Table 3: 9 December 2026: Q1 and Q2 07:16 to 07:34 UTC, Q4 07:37 to 07:40 UTC, Q3 13:54 to 16:12 UTC. Q6: 15 December 2026, 17:54 to 18:19 UTC. ChatGPT web, signed in, free plan, a new chat per ask, no model name shown, “Think” off. Operator: Claude in Chrome. Intervals for 10 of 10: 69.2% to 100%; for 5 of 5: 47.8% to 100%; for 3 of 3: 29.2% to 100%.

|   Arm   |   Trials   |   Link shown   |   Link’s address carries the tag   |   Tab after opening carries the tag   |   Log side

|   Q1 copied, opened by address   |   10   |   10 of 10   |   10 of 10   |   10 of 10   |   one ChatGPT-User fetch per page; document.referrer empty 10 of 10

|   Q2 pasted address, reply’s link clicked   |   5   |   5 of 5   |   5 of 5   |   5 of 5   |   no matching logged OpenAI request (window in the text)

|   Q6a pasted address, page never used   |   5   |   5 of 5   |   5 of 5   |   5 of 5   |   no matching logged OpenAI request; beacon source chatgpt.com, no referrer, 5 of 5

|   Q6b pasted address that does not exist   |   5   |   5 of 5   |   5 of 5   |   5 of 5, from the tab’s address; no beacon   |   no matching logged OpenAI request; the click’s request answered 404, 5 of 5

|   Q3 shared chat, owner signed in   |   3   |   3 of 3   |   3 of 3   |   3 of 3   |   one ChatGPT-User fetch per page at the ask; beacon source chatgpt.com, no referrer, 3 of 3

|   Q4 sources list   |   3 asks   |   our site shown in 0 of 3 (0% to 70.8%)   |   not measured   |   not measured   |   none

|   Q5 agent mode   |   0   |   feature absent   |   |   |

#### Copied link.

The tag is part of the address the answer’s link points to; opened as the address of a new tab, without a click on the link, all ten loads carried it.

#### Pasted address.

The reply to “Reply with the same link and nothing else” was the address as a link with ?utm_source=chatgpt.com added, five times of five. The raw record states, for every chat of Q as one statement and not row by row, that the address inside our own message was also rendered as a link, without the tag. From 00:00 UTC on 9 December 2026 to 10:06 UTC on 10 December 2026, the CDN log holds 20 rows for the five pages: 5 page requests and 5 beacons from the clicking browser (07:29 to 07:34 UTC on 9 December) and 10 requests by the site’s own daily check; no matching request from ChatGPT-User, OAI-SearchBot or GPTBot, no row marked as a verified bot, and no other client. These five pages were not new to ChatGPT: each had been requested once by ChatGPT-User on 1 December, in a temporary chat of experiment J. So the arm shows a tagged link to a page for which no matching request from these agents was logged in the window read; it does not show the tag on an address ChatGPT’s agent had never requested. A link can also be shown without any request to the site, for example from a search index or from the user’s own text, so the zero is a statement about what reached our CDN in that window, not a claim about how ChatGPT made the link. Arm Q6 was added for that reason.

#### Pasted address with no recorded read, or with no page.

In Q6 the reply was again the address as a link with ?utm_source=chatgpt.com added, in all five asks on pages never used in a trial and in all five on addresses that do not exist. The click landed on the tagged address ten times of ten; for the five non-existent addresses the page was the site’s not-found page. The CDN log of every request for 15 December 2026, read for the whole day, holds for each Q6a page one page request and one beacon from the clicking browser (source chatgpt.com, no referrer) and one request by the site’s own check seven hours earlier; for each Q6b address it holds one request, answered 404, from the clicking browser. The log holds no matching request for any of the ten addresses from ChatGPT-User, OAI-SearchBot or GPTBot, no row marked as a verified bot, and no other client. All rows in the 45 minutes around the asks have a sample interval of 1; other hours of that day have sampled rows. The same log shows ChatGPT-User and GPTBot on other paths of the site in that window, including a ChatGPT-User request for the home page between two asks, so requests by these agents were being logged. For Q6b, that the tagged link did not come from a page ChatGPT’s agent had requested does not depend on the log: there is no page at those addresses. That they do not exist is known from the site’s files and from the click’s own request, which answered 404 five times of five; the saved logs since 26 November hold no request for any of the five before the clicks. Whether ChatGPT tried to request an address does depend on the log, and the log holds no matching request; a request served from a cache, made through a proxy, made under a browser-like or unlisted user agent, or dropped before logging would not appear as one. For Q6a the absence of an earlier read rests on the logs alone, with the limit given in Section 4.2. The not-found page sends no beacon, so for Q6b the tag at arrival is taken from the tab’s address. In nine of the ten asks the address in our own message was rendered as a link without the tag; in the tenth it was plain text.

#### Shared chat.

On all three share pages, opened 1.5 to 2 hours after the asks, the answer’s link pointed to the tagged address and the click landed with the tag. The pages were opened in the owner’s signed-in browser; a signed-out visitor was not observed. Two of the three pages had been fetched by ChatGPT-User on 1 December; the third was an arm B page (Section 5.3).

### 5.3 Links shown when ChatGPT did not find our page (experiment J, arm B)

Table 4: ChatGPT web: signed in, free plan, temporary chats, no model name shown, 14 December 2026, 21:54:11 to 22:07:11 UTC. Claude web: paid plan (recorded “Max”), incognito chats, model shown “Opus 5.5 (Medium)”, 15 December 2026, 08:02:58 to 08:21:58 UTC. Operator: Claude in Chrome.

|   | ChatGPT web  | Claude web

|   Valid trials   | 20  | 19 (one question went into the previous trial’s chat)

|   Answer linked the test page   | 0 of 20 (0% to 16.8%)  | 0 of 19 (0% to 17.6%)

|   Same, pages never given to the assistant before   | 0 of 19 (0% to 17.6%)  | 0 of 19 (0% to 17.6%)

|   Requests for the page by anything, prompt to +15 min   | 0  | 0

|   Answers with at least one link to another site   | 16 of 20 (56.3% to 94.3%)  | not counted

Neither assistant found any of the made-up words, so arm B yields no click. One ChatGPT trial (order 41) was not on an untouched page: its page had been given to ChatGPT by address in Q3 on 9 December, ChatGPT-User fetched it then, and the answer named its made-up word. Five days later the same account, in a temporary chat, did not find that word either.

The trial sheet records one observation that bears on this report. It was not a planned outcome of J, the links were read from the answers and none was opened, and whether the notes hold every link of every answer was not checked. All links recorded in the 16 ChatGPT answers that showed links, 21 links, carried utm_source=chatgpt.com. Thirteen pointed to a Google search results page for the made-up word, given as the answer’s source line; eight were dictionary or reference pages listed as sources checked, in answers that said no meaning was found.

### 5.4 Claude in an ordinary chat (experiment V)

Table 5: 9 December 2026, 17:16 to 18:18 UTC. Claude web, signed in, plan shown “Ultra”, model shown “Opus 5.5 Medium”. Operator: Claude in Chrome. Intervals for 0 of 10: 0% to 30.8%; for 0 of 5: 0% to 52.2%.

|   Arm   | Trials  |   Answer had a link   |   Clicked address has a query   |   document.referrer non-empty   |   Beacon referrer or tag naming Claude   |   Claude-User fetched the page

|   V1 ordinary chat   | 10  |   10 of 10   |   0 of 10   |   0 of 10   |   0 of 10   |   10 of 10, once each

|   V2 incognito chat   | 5  |   5 of 5   |   0 of 5   |   0 of 5   |   0 of 5   |   5 of 5, once each

The kind of chat showed no difference in these 15 trials. Together with J, the recorded clicks from Claude’s web app on a desktop browser carried a referrer or tag in none of 35 trials. This is a descriptive total of two runs, on 1 and 9 December and under two recorded plan names, not one sample, and no interval is given for it.

## 6 Limits

|   Arm   | State  |   Reason recorded

|   Q3 with a signed-out visitor   | not done  |   no private window in the automated browser

|   Q4 sources list   | not measurable  |   our site was shown in 0 of 3 answers

|   Q5 agent mode   | feature absent  |   the account offers no agent mode

|   J, ChatGPT web signed out (10)   | not done  |   no signed-out window without signing the account out

|   J, Google AI Mode (10)   | not done  |   the automated browser did not open the domain

|   V3 Claude app, V4 ChatGPT app, on a phone   | not done  |   no record of a run

|   “Ask ChatGPT to find the link”   | not done  |   not in any plan

#### Scope.

One small, new site; one account per assistant; one browser on one desktop; an automated operator; web apps only; each surface on one or two days. ChatGPT on the free plan only. ChatGPT’s tagging has changed before: in October 2026 many links lost the tag for about a week [8]. Results describe these product states on these dates.

#### State and order.

One existing Chrome profile and existing accounts were used; cookies, history, cached resources, account memory, locale and network location were not controlled, and pages of J were reused in Q and V. The surfaces were run on different dates and in sequence, not interleaved or randomized, while the products changed over the period. For these reasons the report does not compare assistants with one another.

#### Direction of the result.

The tests start from links ChatGPT showed and look at what the click carried. Nothing here starts from tagged visits and asks where they came from. The tag is text in an address and anyone can add it, which our earlier report noted and did not check [3]; this report does not check it either.

#### Counts.

With 3 to 20 trials a cell, the data tell “in every trial” from “in none” and nothing finer. They give no rate for real users, no share of anyone’s tagged traffic, and nothing on how often people copy, paste or share links.

#### Operator.

No ask and no click was made by a person, and Claude operated the browser in the trials that measured Claude. The extension may affect click gestures, timing, focus or navigation in ways that were not recorded. One check the data hold: with the same operator and browser, clicks from Perplexity and Gemini arrived with a referrer, which rules out only a general removal of referrers by the operator, not an effect specific to one product. The rule for which element to click on Claude was fixed after the first five Claude trials, after the interface had been seen, though before any log was read. No manual replication was made.

#### Referrer.

The absence of a referrer is reported as an observed outcome. The clicked elements’ attributes (such as rel), the effective referrer policy of the answer pages [15], any redirects and the browser version were not recorded, so the absence is not attributed to any one cause.

#### Requests and use.

A logged request by a named agent shows that the agent requested the page, not that its content was used in the answer. No matching request does not exclude retrieval from a cache, through a proxy, under another user agent or from a search index, or a request dropped before logging.

#### Pasted links.

The claim is limited to the arms that were run: a full address pasted by the user and asked back with one wording, five asks an arm, on the free plan. Q6 was added after a review of the first draft, so it was not part of the original plan; its plan section and its fixed reading were written before its first ask. Seer Interactive and Leadfeeder describe a different case, a user asking ChatGPT to find a link, and report that such links often come back without the tag [6, 7]. Our data neither confirm nor contradict that case.

#### Reused pages and the log.

Q1, Q2, Q3 and V used pages requested before (by J, by the site’s own check, once by an unrelated crawler); rows were told apart by time and user agent. One arm B page was used by Q3 five days before its arm B trial (Section 5.3). A request Cloudflare dropped before logging, or one from an agent with a browser-like user agent, would not count as a fetch; on two days the site’s own pre-check has a row for nine of ten pages, so single rows may be missing. The operator’s clock was not checked against a time server, and asks are matched to log rows by the minute. Several clicks came minutes after the answer because a browser step waited; tag and referrer do not depend on the delay.

#### Google Analytics.

A fifth experiment made five tagged clicks from ChatGPT onto published notes of the site, which load Google Analytics 4, on 9 December. Two reads of its reporting API, on 10 and 12 December, held none of the five under the source chatgpt.com. Whether the analytics script sent its collection request on those loads was not checked, so nothing follows about how that product files the tag, and the experiment is not reported further.

#### Overlap with public data.

The fetch counts of J’s test pages are inside the daily request counts per agent of the Hugging Face dataset glasp/aiseolab-new-site-bot-requests [10]; the two overlap. J’s 40 primary clicks (1 December) are not in arXiv:2611.41860 [3], which was submitted on 30 November 2026, before they were made, and they are not in that dataset as clicks. A note on those 40 clicks was published on the site on 4 December 2026 and extended with Perplexity and Gemini on 10 December [16].

## 7 Related work

#### The tag as a mark of an answer.

Mıhcı counts the string utm_source=chatgpt.com in six public archives and writes: “The tag proves only that a link came from a ChatGPT answer” [1]. Our results challenge a deterministic reading of that sentence. The link need not be one ChatGPT found: a pasted address came back tagged. And since the tag can be typed onto any address, a tagged visit alone does not establish that the link came from a ChatGPT answer; whether a given tagged visit did is not tested here. ChatTagCite states the closest conclusion without testing it: “A tracking tag shows that a link passed through a chatbot’s interface. It does not show who added the link” [2]. Q2 and Q6 measure that statement for one case, a pasted address.

#### The tag as a mark of a source.

Wikipedia’s guide to signs of AI writing, a heuristic for editors rather than a measurement, says: “ChatGPT may add the UTM parameters utm_source=openai or utm_source=chatgpt.com to URLs that it is using as sources” [11]. Q2 shows the tag on a link to a page for which no matching request from an OpenAI agent was logged in the window read, in a reply that used the page for nothing but its address; Q6b shows it on links to addresses where there is no page.

#### Links the user asks for.

Seer Interactive writes that “When users ask explicitly for a specific URL (e.g., ‘Can you give me the link to [site]?’), ChatGPT typically treats this as a ‘search result’ and provides the link without UTM parameters”, with testing dated “as of June 2025” [6]. Leadfeeder, in a marketing article, writes that “links a user asks for, such as ‘give me the link to their pricing page’, often arrive without the tag” and that “The tag also travels with the link” [7]. Their case is a request to find a link; ours is a full address supplied by the user. Our Q1 arm supports Leadfeeder’s second statement with a count.

#### Displayed links are not the cited set.

PPC Land reports a figure from Peec AI that we could not check against Peec AI’s own data: 63% of linked URLs outside the same chat’s cited sources, quoting Peec AI’s author that “websites can appear as direct links in ChatGPT without being included in its cited sources” [9]. That is the distinction of Section 2; Q2, Q6 and arm B show the tag on displayed links that are not citations of our page.

#### Citations, support and use.

Liu, Zhang and Liang audited four generative search engines by human evaluation and found that on average 51.5% of generated sentences were fully supported by their citations and 74.5% of citations supported their associated sentence [12]; a cited link and a supported statement are different things. Aggarwal et al. define visibility metrics for sources in generative engine responses and report that their optimization methods raised visibility by up to 40% on their benchmark [13]. Zhang, He and Yao separate citation selection, where a platform chooses sources, from citation absorption, where a cited page contributes to the answer, in 602 controlled prompts across ChatGPT, Google AI Overview/Gemini and Perplexity [14]. This report measures neither support nor visibility nor absorption; it measures what a click on a displayed link carried to the site.

#### The October 2026 gap.

Profound measured tagged links in ChatGPT answers in October 2026 and found that “Attribution could depend on which link a person clicked, even within the same answer” [8].

#### Counting assistant traffic.

An earlier study by the same author counted ChatGPT referrals in Google Analytics 4 as “sessions whose sessionSource contains chatgpt” [4]. On the evidence here, such a count can hold clicks on any link shown in a ChatGPT answer, pasted addresses included, so on its own it marks visits through links shown, not pages ChatGPT’s agent requested. Shi, Gu and Zhu identify referrals in U.S. desktop clickstream data by the HTTP referrer and write that “visits without an observable source referrer remain unattributed” [5]. In our December 2026 tests, clicks from ChatGPT’s web app arrived with the tag and no referrer (experiment J, arm A), so a referrer-only definition would not have attributed them; their panel covers October 2024 to July 2025, and our data cannot say whether clicks carried a referrer then.

#### Our earlier work.

arXiv:2611.41860 counted referred visits by referrer or utm_source and left the attribution unchecked [3]. This report does not check that attribution either. It measures the other direction: which of the links ChatGPT shows carry the tag.

## 8 Conclusion

In the experiments listed above, on ChatGPT’s web app in December 2026, the tag was on every link that we opened from an answer: links to pages for which a ChatGPT-User request had been logged just before, links copied out of the answer, links on a shared-chat page opened in the owner’s browser, and links that repeated an address we had pasted, including addresses that do not exist on the site. It was also on every link recorded, and not opened, in answers about a word ChatGPT could not find, most of them links to a search results page. For the fifteen pasted addresses, the available CDN logs hold no matching request from ChatGPT-User, OAI-SearchBot or GPTBot in the windows read: five were pages ChatGPT-User had requested eight days before, five were pages with no such request in our logs, and five answered 404. In each displayed-link condition tested, ChatGPT added the tag. In these recorded conditions a tagged visit was therefore not sufficient on its own to establish that ChatGPT cited the page or that its agent requested it; and because the tag can be typed onto any address, it does not on its own establish that the link was shown by ChatGPT. The recorded clicks from Claude’s web app carried no tag or referrer, and those from Perplexity and Gemini a referrer and no tag, each in the product state and on the dates given. A site that wants to tell visits through a displayed link apart from requests by an assistant’s agent can read its own request log next to its analytics, within the limits of such logs (Section 6), and every count of tagged visits needs the dates it covers.

## Data availability

Released as ancillary files with this submission: the internal plans with their commit times, the trial sheet of experiment J (120 rows), the raw records of the asks in Q and V, an extract of the CDN logs holding only the rows for the test pages (user agents replaced by class labels; the exact rule, the columns and SHA-256 hashes are in its README), and a script that recomputes every count and interval in Tables 1 to 5 and the text from these files, with its output. Three statements rest on log rows outside the test pages and cannot be recomputed from the extract: that the every-request log for the Gemini trials ends at 10:06 UTC on 10 December; that all rows of the site between 17:45 and 18:30 UTC on 15 December have a sample interval of 1 (the extract shows it for the test-page rows); and that ChatGPT-User and GPTBot requested other paths of the site during Q6. The full logs are not released because they hold every request to the site; their SHA-256 hashes are listed. Chat and share addresses were removed from the released records, and passages of the plans about another site’s log were left out and marked; no result depends on them. Other edits to the released copies are listed in their README; no number or record value was changed. Daily request counts per agent for the whole site are public [10].

## AI use

The text was drafted by an AI system (Claude, Anthropic). The plans, test pages, scripts and scoring were made with Claude sessions, and every ask and click was made by Claude through a browser extension (Section 3). Reviews of the plans were done by other sessions of the same AI system and are not independent review. Before submission the report was also read by a model of a different family (OpenAI Codex); that is not an independent audit either. An AI system is not an author. The author is responsible for the content of this report.

## Competing interests

The author runs the website that was measured and the notes published on it, and runs Glasp Inc. One of the assistants measured (Claude) is made by the company whose AI system drafted this text and operated the browser. No funding was received.

## Appendix A Reproducibility

#### Plan times.

Commit times (UTC) of the internal plans, from the author’s private repository: J 30 November 2026, 12:21:00; J note adding the secondary surfaces 9 December, 08:06:30; Q and four amendments 9 December, 07:08:07 to 07:14:34 (first ask 07:16); Q6 addition 15 December, 16:57:25 (first Q6 ask 17:54); V 9 December, 17:12:53, amendment 17:16:09 (first ask 17:16). The full list is in the ancillary file plan_commit_times.txt.

#### Operator.

The asks and clicks were made by Claude through the Claude in Chrome extension in the author’s desktop Chrome, with existing accounts; the operator’s notes per trial are in the trial sheet and the raw records.

#### Recount.

Running python3 recount.py in the ancillary folder recomputes the counts and intervals from the released extract; its output is in recount_output.txt.

## References

- [1]  F. Mıhcı. ChatGPT’s Link Tag Is in 298 Federal Court Cases, 133 SEC Filings and 169 Papers: A Census of utm_source=chatgpt.com in the Public Record. Preprint, Zenodo, 17 November 2026. https://doi.org/10.5281/zenodo.24327224 (read 15 December 2026).
- [2]  O. Kraishan. ChatTagCite: software and documents for a monthly ledger of Wikipedia citations whose links carry a chatbot’s tracking tag. Software, version 0.1.0, Zenodo, 6 December 2026. https://doi.org/10.5281/zenodo.24894000 (read 15 December 2026).
- [3]  K. Watanabe, K. Nakayashiki. Do AI Assistants Fetch Empty Pages More? A Pre-Specified Log Study of ChatGPT-User Fetches, Referred Visits and Index Crawls on a Long-Tail Site. arXiv:2611.41860, submitted 30 November 2026. https://arxiv.org/abs/2611.41860 (read 15 December 2026).
- [4]  K. Watanabe, K. Nakayashiki. Disentangling Answer Engine Optimization from Platform Growth: A Log-Based Natural Experiment on ChatGPT Referral Traffic. arXiv:2606.04362, submitted 3 June 2026. https://arxiv.org/abs/2606.04362 (read 17 December 2026).
- [5]  Q. Shi, K. Gu, K. Zhu. AI Search as an Information Intermediary: Clickstream Evidence on Web Traffic. arXiv:2607.07652, version 1 of 8 July 2026, version 2 of 12 November 2026. https://arxiv.org/abs/2607.07652 (read 17 December 2026).
- [6]  J. Wehausen. Your AI Traffic Is Hiding: A Practical Guide to Tracking ChatGPT, Claude, and More. Seer Interactive; the page states it was originally published on 2 December 2024 and updated on 22 June 2026 (page metadata: modified 8 October 2026). https://www.seerinteractive.com/insights/are-ai-sites-like-chatgpt-sending-your-website-traffic (read 15 and 17 December 2026).
- [7]  S. Giurgi. utm_source=chatgpt.com: What It Means for Your Analytics. Leadfeeder; page metadata: published 1 December 2026 (UTC+8). https://www.leadfeeder.com/blog/marketing-analytics/utm-source-chatgpt/ (read 15 December 2026).
- [8]  J. Blyskal. ChatGPT’s missing UTM tags: what happened from October 8 to October 16. Profound, 14 October 2026, modified 16 October 2026. https://www.tryprofound.com/blog/chatgpt-missing-utm-tags (read 15 December 2026).
- [9]  L. Rijo. ChatGPT links to websites in nearly half of chats, up from 10%, Peec AI finds. PPC Land, 16 November 2026; a report of Peec AI’s figures, not the underlying data. https://ppc.land/chatgpt-links-to-websites-in-nearly-half-of-chats-up-from-10-peec-ai-finds/ (read 15 December 2026).
- [10]  Glasp. aiseolab-new-site-bot-requests: daily requests by named bots to aiseolabnotes.com. Dataset, Hugging Face, CC BY 4.0. https://huggingface.co/datasets/glasp/aiseolab-new-site-bot-requests (read 15 December 2026).
- [11]  Wikipedia contributors. Wikipedia:Signs of AI writing, section “utm_source =” (WP:UTMSOURCE). Revision 1391680732 of 15 December 2026, 14:10 UTC. https://en.wikipedia.org/w/index.php?title=Wikipedia:Signs_of_AI_writing&oldid=1391680732 (read 15 and 17 December 2026).
- [12]  N. F. Liu, T. Zhang, P. Liang. Evaluating Verifiability in Generative Search Engines. Findings of the Association for Computational Linguistics: EMNLP 2023. arXiv:2304.09848. https://aclanthology.org/2023.findings-emnlp.467/ (read 17 December 2026).
- [13]  P. Aggarwal, V. Murahari, T. Rajpurohit, A. Kalyan, K. Narasimhan, A. Deshpande. GEO: Generative Engine Optimization. Proceedings of KDD 2024. arXiv:2311.09735. https://arxiv.org/abs/2311.09735 (read 17 December 2026).
- [14]  K. Zhang, X. He, J. Yao. From Citation Selection to Citation Absorption: A Measurement Framework for Generative Engine Optimization Across AI Search Platforms. arXiv:2604.25707, version 2 of 29 April 2026. https://arxiv.org/abs/2604.25707 (read 17 December 2026).
- [15]  J. Eisinger, E. Stark (eds.). Referrer Policy. W3C Candidate Recommendation, 26 January 2017. https://www.w3.org/TR/referrer-policy/ (read 17 December 2026).
- [16]  K. Watanabe. Can you see a click from ChatGPT or Claude in your analytics? AI SEO Lab Notes, published 4 December 2026, extended 10 December 2026. https://aiseolabnotes.com/notes/chatgpt-clicks-are-tagged-claude-clicks-are-not/
