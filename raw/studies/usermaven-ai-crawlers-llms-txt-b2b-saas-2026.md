---
title: "6.5% of B2B software websites block AI crawlers, and 60% publish llms.txt"
author: Imrana Essa (Usermaven Research)
publication: Usermaven Research
url: https://usermaven.com/research/ai-crawlers-b2b-saas
date_published: 2026-12-15
date_fetched: 2026-12-22
capture: full text via curl + stdlib HTML extraction (charts/images dropped; alt text kept as [image: ...])
---

6.5% of B2B software websites block AI crawlers, and 60% publish llms.txt

Maven AI can analyze your data for you. Just ask.Try it now→

## Executive summary

AI assistants such as ChatGPT, Claude and Perplexity send programs called crawlers to read websites. A website can ask each crawler to stay out with a file called robots.txt, and it can offer AI tools a short guide to its pages in a newer file called llms.txt. This study looks at how B2B software companies use both files.

We collected the two files from 1,197 B2B software websites on December 8, 2026. Most are startups from one public directory, and 180 are large software vendors that we added by hand.

We read each robots.txt file by the published standard and checked it against 23 AI crawler names. We only read public files with an honestly labeled client, and no website is named.

Few of these websites ask AI crawlers to stay out. 6.5% have a site-wide disallow rule in robots.txt for at least one AI crawler, and 2.8 times as many (18.1%) name AI crawlers without disallowing any of them. 60.2% of the websites that gave a clear answer publish an llms.txt file, and 15.5% of those files contain instructions written for AI assistants.

These results describe this sample and the rules its websites publish. They do not show what a firewall does or why a company wrote a rule.

In practice, most websites in the sample are open to AI crawlers by default. The patterns worth checking are technical ones, such as AI crawler groups that skip the paths a website closes to other crawlers.

## Key findings

- Three in four websites have no rule about AI crawlers. 75.3% of websites (852 of 1,131) have no robots.txt group that names an AI crawler and no site-wide disallow rule for all crawlers. Under the standard, that leaves them open.
- 6.5% disallow at least one AI crawler in robots.txt. 74 of 1,131 websites have a site-wide disallow rule for one or more of the 23 AI crawler names, and 7 of them keep specific pages open with Allow lines. The share is 5.0% without Bytespider and CCBot, the two names whose operators do not describe an AI use.
- Only one website disallows the assistants’ search crawlers by name. One large website names OAI-SearchBot, Claude-SearchBot and PerplexityBot with a site-wide disallow rule that keeps only its homepages open. Another 8 to 10 websites disallow them only through a rule for all crawlers.
- Naming AI crawlers without disallowing them is 2.8 times as common as disallowing them. 205 websites (18.1%) name AI crawlers and disallow none, against 74 that disallow at least one. 32 of those 74 also keep another AI crawler open by name.
- AI crawler groups often skip the paths closed to other crawlers. 56 websites (5.0%) disallow some paths for all crawlers but give AI crawlers their own group with no Disallow line. Under the standard, those paths are then not disallowed for the named AI crawlers.
- Many rules on small websites carry a hosting marker. 25 of the 66 websites that disallow a training crawler by name carry the marker of Cloudflare’s managed robots.txt, and all 25 have 50 or fewer employees.
- Company size makes no clear difference to robots.txt rules. Between 4.9% and 7.0% of websites in each size group disallow an AI crawler, and a statistical test finds no evidence of a difference between the groups (p = 0.84).
- 60.2% publish an llms.txt file. 676 of 1,123 websites that gave a clear answer serve an llms.txt file. The share is 73.9% among companies with more than 200 employees, and 56.5% of all 1,197 websites if every website without a clear answer is counted as having no file.
- Some llms.txt files brief AI assistants. At least 105 of the 676 files (15.5%) contain instructions addressed to AI, and at least 46 (6.8%) tell an assistant how to describe, position or recommend the company.
- Websites with llms.txt disallow AI crawlers as often as the rest. 7.0% of websites with an llms.txt file also disallow an AI crawler, about the same as websites without one (5.6%).

## 1. Introduction

Software buyers now ask AI assistants which tools to consider. To answer, an assistant has to read vendor websites, either ahead of time or at the moment the question is asked. A vendor can only be described accurately if its pages can be read.

That gives two small text files a new job. The robots.txt file has told search engine crawlers where they may go since the 1990s, and its rules became a formal internet standard[1] in 2022. The llms.txt file is a proposal from 2024[2] for a plain-text guide that AI tools can read.

Advice on both files is easy to find and hard to check. Some guides tell companies to block AI crawlers to protect their content.

Others say that blocking makes a brand invisible in AI answers, and many treat llms.txt as a must-have. Very little of that advice shows what companies like yours actually do.

This study counts it. It uses the same approach as our audit of tracking tags on B2B SaaS websites, which is to read what companies publish on their public websites and count. It also adds to our research on how AI assistants send visitors to B2B SaaS websites, which looked at the traffic that arrives after an assistant has read a website.

The aim is practical. A marketing or web team should finish this page knowing which crawlers matter and what the websites in this sample publish. It should also be able to write a robots.txt file that does what the team intends.

## 2. Research questions

- How many B2B software websites publish a robots.txt file, and how many of those files mention AI crawlers at all?
- How many websites disallow AI crawlers in robots.txt, and which crawlers do they disallow?
- Do websites treat crawlers that collect training data differently from crawlers that power AI search and answers?
- How many websites disallow an AI search crawler while staying open to Google’s, and which rule patterns can have effects a team may not expect?
- How many websites publish an llms.txt file, and what do the files contain?
- Do the answers differ by company size or product category?
- What do the crawler operators themselves say each setting does?

## 3. Key terms

A crawler is a program that requests web pages automatically. Each crawler identifies itself with a name, and a website’s robots.txt file can give rules for each name.

The rules are requests and not locks. The standard itself says they are not a form of access authorization, so the file does not stop a crawler that ignores it.

In this study, a website disallows or blocks a crawler when the robots.txt rules that apply to that crawler include a site-wide disallow rule, which is the line Disallow: / or an equivalent. A few of these websites add Allow lines that keep specific pages open, and they are still counted. We read this from the rules themselves and did not test whether any crawler is actually kept out, because a firewall or content delivery network can turn crawlers away or let them in whatever the file says.

AI companies now run several crawlers each, for different jobs. This study sorts them into three types, using each operator’s own description.

- Training crawlers collect pages that may be used to train AI models. Disallowing one is a request to keep your content out of future training.
- Search and answer crawlers build the index that an assistant searches when it answers a question and links to its sources. Disallowing one can remove your pages from those answers.
- User-triggered fetchers open a page because one person asked the assistant about it or pasted its address. Several operators say that robots.txt rules may not apply to these visits.

| Operator | Training | Search and answers | User-triggered

| OpenAI[3] | GPTBot | OAI-SearchBot | ChatGPT-User

| Anthropic[4] | ClaudeBot | Claude-SearchBot | Claude-User

| Perplexity[5] | None listed | PerplexityBot | Perplexity-User

| Google[6] | Google-Extended | Googlebot | Not measured

| Apple[7] | Applebot-Extended | Not measured | Not measured

| Meta[8] | meta-externalagent | meta-webindexer | meta-externalfetcher

| Amazon[9] | Amazonbot | Amzn-SearchBot | Amzn-User

| Mistral[10] | MistralAI-Training | MistralAI-Index | MistralAI-User

| DuckDuckGo[11] | None listed | DuckAssistBot | Not measured

| Common Crawl[12] | CCBot | None listed | None listed

Table 1. The crawler names checked in this study, sorted by the job each operator describes. External evidence: every name and job was read on the operator’s own documentation page on December 8, 2026.

Two names in the table are not crawlers. Google-Extended and Applebot-Extended are control names that exist only inside robots.txt. Disallowing them tells Google or Apple not to use your pages for model training, while the pages stay in search.

Two classifications are ours and not the operator’s. Common Crawl describes CCBot as building an open archive of web pages and does not mention AI. We count it with the training crawlers because the archive is open for that use and website owners list it alongside the others.

We also count Bytespider with the training crawlers because websites list it next to them. We found no official documentation for it, so this study reports how often it is disallowed and makes no claim about what it does. Finding 2 shows the main result with and without these two names.

One more OpenAI crawler has a different job. OAI-AdsBot checks the landing pages of ads submitted to ChatGPT. We report it separately from the three types above.

An llms.txt file is a plain-text file in Markdown format at the root of a website. The proposal requires only a title line. It also suggests a short summary and lists of links to the most useful pages, and some websites publish a longer companion file called llms-full.txt.

A Content-Signal line is a newer addition to robots.txt. It states a preference by purpose, such as search, AI answers or AI training, and not by crawler name. Cloudflare[13] documents the format and adds it for customers who turn on its managed robots.txt feature.

## 4. The data at a glance

The study covers 1,197 B2B software websites. 1,017 come from Y Combinator’s public company directory, filtered to active companies that the directory files under B2B. The other 180 are large, established B2B software companies that we added by hand, because the directory holds few large companies.

We started from 1,201 listed companies. 4 of them now lead to the same website as another company on the list, so each website is counted once. The directory’s B2B label covers software and services, and in a random check of 150 of its companies, 137 describe a software product (section 8.1).

For each website we requested the homepage and three files: robots.txt, llms.txt and llms-full.txt. 1,185 websites responded. For robots.txt, 1,131 gave an answer we could read, either a file or a clear “no such file”.

For llms.txt, 1,123 gave a clear answer. The other websites denied access to our client, asked it to slow down, returned an error or did not respond, and they are left out of the results for that file.

| Company size (employees) | Websites | robots.txt read | llms.txt clear answer

| 1 to 10 | 400 | 389 | 387

| 11 to 50 | 400 | 385 | 382

| 51 to 200 | 153 | 144 | 143

| 201 or more | 244 | 213 | 211

| All websites | 1,197 | 1,131 | 1,123

Table 2. Sample by company size, with team sizes as stated in the directory. The 180 large companies added by hand are all counted in the 201 or more group.

The shares in this study describe the websites in this sample. For the main figures we add a sampling range, which is a 95% interval and a rough guide to how precise a share is. It treats the websites as a random draw, which is only partly true of this list, so it is not a margin of error for all B2B software companies.

Sections 5 and 8 contain original findings from our own data. Section 6 is external evidence from the operators’ documentation. Paragraphs that begin with “What this means” and all of section 7 are our interpretation.

## 5. Findings

### Finding 1: Three in four websites have no rule about AI crawlers

Almost every website has a robots.txt file. 90.8% of the 1,131 websites serve a working file, and 86.1% use it to point to a sitemap. The typical file is short, with a median size of 197 bytes.

Most of those files do not mention AI. 75.3% of websites (852 of 1,131) have no group of rules that names an AI crawler and no site-wide disallow rule for all crawlers. That group includes the 67 websites with no robots.txt file at all.

The remaining quarter splits three ways. 18.1% name AI crawlers without disallowing any of them. 5.8% disallow at least one AI crawler while staying open to Google’s, and 0.7% have a site-wide disallow rule for every crawler, including Google’s.

Most B2B software websites in the sample have no rule about AI crawlers

Share of 1,131 B2B software websites by what their robots.txt says about AI crawlers (%)

- 75.3%No rule about AI crawlers
- 18.1%Name AI crawlers and disallow none
- 5.8%Disallow an AI crawler
- 0.7%Disallow all crawlers

Figure 1. Each website is in one group. Counts: 852, 205, 66 and 8. Sampling range for the first group: 72.7% to 77.8%.Source: Usermaven Research, robots.txt and llms.txt files read from B2B software websites on December 8, 2026

What this means: having no AI rule is the most common state in this sample, and under the standard it means every crawler may read the website. A team that has never touched its robots.txt file has not asked any AI crawler to stay out. As far as this file goes, it does not need to add anything to be readable.

### Finding 2: 6.5% of websites disallow at least one AI crawler in robots.txt

74 of 1,131 websites have a site-wide disallow rule for one or more AI crawlers. The sampling range is 5.2% to 8.1%. 66 of them do it for a training crawler by name, and the rest only through a rule for all crawlers.

A crawler counts as disallowed when the group of rules that applies to it contains the line Disallow: / or an equivalent. 67 of the 74 websites have no exceptions to that rule, and the other 7 add Allow lines that keep specific pages open, such as the homepage or a pricing page.

The most disallowed name is Bytespider at 5.6% of websites, followed by CCBot at 4.5%. GPTBot is disallowed on 3.9%, ClaudeBot on 3.5% and Google-Extended on 3.5%.

Training crawlers are disallowed on 3% to 6% of websites, search crawlers on about 1%

Share of 1,131 B2B software websites whose robots.txt has a site-wide disallow rule for each crawler, by name or through a rule for all crawlers (%)

- Bytespider5.6% (training; 63 websites)
- CCBot4.5% (training; 51 websites)
- meta-externalagent4% (training; 45 websites)
- GPTBot3.9% (training; 44 websites)
- Amazonbot3.6% (training; 41 websites)
- ClaudeBot3.5% (training; 40 websites)
- Google-Extended3.5% (training; 40 websites)
- Applebot-Extended3.4% (training; 39 websites)
- MistralAI-Training3.1% (training; 35 websites)
- Claude-SearchBot1% (search and answers; 11 websites)
- OAI-SearchBot0.8% (search and answers; 9 websites)
- PerplexityBot0.8% (search and answers; 9 websites)
- Googlebot0.7% (classic search; 8 websites)

0%1%2%3%4%5%6%

Figure 2. A website counts when the robots.txt group that applies to that crawler contains a site-wide disallow rule, including the few with Allow exceptions for specific pages. Sampling range for GPTBot: 2.9% to 5.2%. Googlebot is shown for comparison.Source: Usermaven Research, robots.txt and llms.txt files read from B2B software websites on December 8, 2026

| Crawler | By name | Rule for all crawlers | Total | Share

| Bytespider | 55 | 8 | 63 | 5.6%

| CCBot | 43 | 8 | 51 | 4.5%

| meta-externalagent | 37 | 8 | 45 | 4.0%

| GPTBot | 37 | 7 | 44 | 3.9%

| Amazonbot | 33 | 8 | 41 | 3.6%

| ClaudeBot | 33 | 7 | 40 | 3.5%

| Google-Extended | 32 | 8 | 40 | 3.5%

| Applebot-Extended | 31 | 8 | 39 | 3.4%

| MistralAI-Training | 25 | 10 | 35 | 3.1%

| Claude-SearchBot | 1 | 10 | 11 | 1.0%

| OAI-SearchBot | 1 | 8 | 9 | 0.8%

| PerplexityBot | 1 | 8 | 9 | 0.8%

| Googlebot | 0 | 8 | 8 | 0.7%

Table 3. Websites whose robots.txt has a site-wide disallow rule for each crawler, out of 1,131. By name means a group of rules names the crawler, and rule for all crawlers means the general group applies because the crawler is not named.

The headline share depends on which names are counted. Bytespider and CCBot are the two names whose operators do not describe an AI use. 17 websites disallow one or both of them by name and no other AI crawler, and without those two names the share is 5.0% (57 websites).

Counting only GPTBot, ClaudeBot, Google-Extended and Applebot-Extended, 45 websites (4.0%) disallow at least one. 38 of them do so by name.

Websites that disallow rarely cover every name. The 66 websites that disallow a training crawler by name do so for a median of 4 of the nine training names we checked. 23 cover all nine and 19 cover just one.

40 of the 66 (60.6%) leave at least one of two newer names, meta-externalagent and MistralAI-Training, open. 4 disallow GPTBot and leave ClaudeBot open.

What this means: disallowing AI training crawlers is a minority choice in this sample, and a list of names goes out of date. A website that opts out of training by name has to keep adding names, because each new crawler is allowed until it is listed.

### Finding 3: Only one website disallows the assistants’ search crawlers by name

We expected to find websites that disallow the crawlers behind AI search answers. We found very few. One website out of 1,131 names OAI-SearchBot, Claude-SearchBot and PerplexityBot and has a site-wide disallow rule for them, with Allow lines that keep only its homepages open.

A few more websites disallow those crawlers without naming them. Through a rule for all crawlers, 8 websites disallow OAI-SearchBot, 8 disallow PerplexityBot and 10 disallow Claude-SearchBot. 8 of them disallow Googlebot in the same way, so their rule covers ordinary search as well.

That leaves 3 websites that are open to Google’s search crawler but disallow the search crawler of a major assistant. One is the website described above. The other 2 use an allow list: they disallow all crawlers, then name the crawlers they accept, and the list does not include Claude-SearchBot.

Websites that disallow training crawlers mostly leave search crawlers alone. 61 of the 66 websites that disallow a training crawler by name disallow no search and answer crawler at all. 4 of them also disallow a search and answer crawler by name, and only one of those names a crawler of the three large assistants.

User-triggered fetchers and the ads crawler follow the same pattern. ChatGPT-User is disallowed on 11 websites, Claude-User on 10 and Perplexity-User on 10, and only 3, 2 and 1 of those rules are by name. OAI-AdsBot is named on 9 websites, and none of them disallows it.

AI crawlers are named and kept open far more often than they are disallowed

Share of 1,131 B2B software websites that name each crawler in a group with no site-wide disallow rule, and share that disallow it (%)

CrawlerNamed and not disallowedDisallowed

- GPTBot18.1%3.9%
- ClaudeBot17.3%3.5%
- Google-Extended16.7%3.5%
- OAI-SearchBot16.7%0.8%
- Claude-SearchBot10.4%1%
- PerplexityBot18.6%0.8%
- ChatGPT-User17.2%1%

0%2.5%5%7.5%10%12.5%15%17.5%20%

Figure 3. Named and not disallowed means the robots.txt file has a group for that crawler with no site-wide disallow rule. Disallowed includes rules by name and rules for all crawlers. Counts for GPTBot: 205 and 44. Counts for OAI-SearchBot: 189 and 9.Source: Usermaven Research, robots.txt and llms.txt files read from B2B software websites on December 8, 2026

The larger pattern runs the other way. 237 of 1,131 websites (21.0%) name at least one AI crawler in a group with no site-wide disallow rule, and 219 do so for one of the three assistants’ search crawlers. 134 of them give an AI crawler a group with no Disallow line at all.

These websites overlap with the ones that disallow. 32 of the 237 also have a site-wide disallow rule for another AI crawler, and the other 205 disallow none. Those 205 websites are 2.8 times the 74 that disallow at least one AI crawler.

Among the 272 websites that name any of the 23 AI crawlers, the median file lists 9 of them. 95.6% name a training crawler, 84.2% name a search and answer crawler and 73.2% name a user-triggered fetcher.

The groups add up. Of the 272 websites, 205 disallow none of the crawlers they name, 32 disallow at least one AI crawler and keep another open by name, and 35 name AI crawlers only to disallow them.

What this means: disallowing an AI search crawler while staying open to Google is rare in this sample. Where it happens through an allow list, each new crawler is disallowed until someone adds it. Most robots.txt files that mention AI crawlers allow them.

### Finding 4: Many rules on small websites carry a hosting marker

A rule in robots.txt is not always written by the website’s own team. 25 of the 66 websites that disallow a training crawler by name (37.9%) carry the marker text of Cloudflare’s managed robots.txt feature. When a customer turns the feature on, Cloudflare adds its own rules in front of the website’s file.

All 25 are small companies. 19 have 10 or fewer employees and 6 have 11 to 50. Among companies with 10 or fewer employees, 19 of the 25 websites that disallow a training crawler by name carry the marker.

None of the 20 such websites with more than 50 employees carries it. For those websites, the file does not show who wrote the rules.

Content-Signal lines are more common than disallow rules. 132 websites (11.7%) carry at least one.

60 of them say no to AI training and 70 say yes to it. 26 of the 60 that say no are in files with the Cloudflare marker.

29 websites say no to AI training with a signal and disallow no training crawler. Counting disallow rules and signals together, 103 of 1,131 websites (9.1%) ask not to be used for training in some form.

Many lists show their age. 139 of the 272 websites that name AI crawlers (51.1%) still list anthropic-ai or Claude-Web. Neither name appears on Anthropic’s current crawler page, which lists ClaudeBot, Claude-SearchBot and Claude-User.

The newest control is not in use yet. On October 30, 2026, Google announced plans[14] to support a shared robots.txt signal for AI training preferences, and Anthropic says it began recognizing such a signal the same day. 39 days later, we found the signal’s policy token on none of the 1,131 websites.

What this means: a team should read its live robots.txt file and not only the one in its code repository. A hosting or security setting can add rules that the team did not write. The same check will show whether the file still lists crawler names that are no longer documented.

### Finding 5: AI crawler groups often skip the paths closed to other crawlers

The standard has a rule that is easy to miss. A crawler follows only the most specific group that names it. If a file has a group for GPTBot, then GPTBot ignores the group for all crawlers, including every path that group disallows.

Half of the websites (50.0%) disallow at least one path for all crawlers. The most common are API paths, admin and login areas and internal search pages. 134 websites give at least one AI crawler its own group with no Disallow line at all.

56 websites do both (5.0% of all websites, and 41.8% of those with an unrestricted group for an AI crawler). On those websites the paths disallowed for other crawlers are not disallowed for the named AI crawlers. The median website in this group disallows 4.5 paths for other crawlers and leaves 7 AI crawlers outside those rules.

A path listed under Disallow is not private or protected. The standard says robots.txt is no substitute for security measures, and anyone can read the list. The only effect here is that the named AI crawlers are not asked to stay out of those paths.

We cannot tell from a file whether a website meant this. A team may be content for AI crawlers to read paths it keeps other crawlers away from, or it may not know that a named group replaces the general rules.

What this means: this pattern is almost as common as disallowing AI crawlers (56 websites against 74), and it is easy to overlook. A team that names AI crawlers should check that the result matches what it intended. Section 7 shows how to name AI crawlers and keep the same closed paths for them.

### Finding 6: Company size and category make little difference to robots.txt rules

Disallowing is about as common among the smallest companies as among the largest. 6.9% of websites with 10 or fewer employees disallow an AI crawler, against 7.0% of websites with more than 200. The two middle groups are at 6.5% and 4.9%.

A standard statistical test (chi-square) across the four size groups finds no evidence of a difference (p = 0.84). The data does not support a claim that larger companies disallow AI crawlers more often.

Naming a crawler without disallowing it is just as even. The share goes from 19.5% in the smallest group to 23.5% in the largest (p = 0.69). Large companies do state a training preference a little more often, with 12.2% asking not to be used for training through a rule or a signal against 8.7% of the smallest.

Disallowing and naming AI crawlers are similar at every company size

Share of B2B software websites in each size group that disallow an AI crawler, and share that name one without disallowing it (%)

EmployeesDisallow an AI crawlerName one and not disallow it

- 1 to 10 (n=389)6.9%19.5%
- 11 to 50 (n=385)6.5%20.5%
- 51 to 200 (n=144)4.9%22.2%
- 201 or more (n=213)7%23.5%

0%10%20%30%40%50%

Figure 4. Sampling ranges for the share that disallow: 4.8% to 9.9%, 4.4% to 9.4%, 2.4% to 9.7% and 4.3% to 11.3%. A chi-square test finds no evidence of a difference between the size groups (p = 0.84).Source: Usermaven Research, robots.txt and llms.txt files read from B2B software websites on December 8, 2026

| Category | Sites (robots.txt) | Disallow an AI crawler | Sites (llms.txt) | Have llms.txt

| Legal | 24 | 8.3% | 24 | 70.8%

| Infrastructure | 131 | 6.1% | 131 | 68.7%

| Finance and Accounting | 64 | 6.2% | 63 | 68.3%

| Sales | 50 | 4.0% | 49 | 61.2%

| Security | 55 | 9.1% | 55 | 60.0%

| Productivity | 82 | 3.7% | 82 | 59.8%

| Analytics | 42 | 9.5% | 42 | 59.5%

| Engineering, Product and Design | 225 | 5.3% | 223 | 58.7%

| Operations | 63 | 11.1% | 63 | 55.6%

| Recruiting and Talent | 27 | 7.4% | 26 | 53.8%

| Retail | 43 | 2.3% | 43 | 48.8%

| Marketing | 58 | 5.2% | 58 | 48.3%

| Human Resources | 36 | 5.6% | 34 | 41.2%

| Supply Chain and Logistics | 68 | 7.4% | 69 | 37.7%

Table 4. Results by product category for the companies from the directory, using its own labels and leaving out categories with fewer than 10 websites. The 180 large companies added by hand have no category label and are not in this table.

By category, the share that disallow an AI crawler runs from 2.3% to 11.1%. With 24 to 225 websites per category, those shares rest on between 1 and 12 websites each, so we do not read a ranking into them. Among the large companies added by hand, 8.3% disallow an AI crawler (13 of 157).

What this means: in no size group or category of this sample is disallowing AI crawlers the norm. A team that keeps its robots.txt open to AI crawlers is in the majority in every group we looked at.

### Finding 7: 60% of websites with a clear answer publish an llms.txt file

676 of 1,123 websites that gave a clear answer serve an llms.txt file, which is 60.2% (sampling range 57.3% to 63.0%). A clear answer is either a file or a plain “not found”.

Another 62 websites answered the request with an access-denied, rate-limit or error response, and 12 did not respond at all, so we cannot say whether they have the file. If none of those 74 has one, the share is 56.5% of all 1,197 websites.

We counted a file only when the address returned text with Markdown headings or links and not a web page. 43 websites returned a normal web page or unrelated text at that address, and those are not counted.

We also asked each website with a file for a made-up address of the same form, to catch websites that answer every address the same way. 633 returned “not found”, and 1 returned the same content as its llms.txt address, so that website is not counted. Section 8.4 gives the details.

The proposal requires only one thing, a title line at the top, and 96.9% of the files start with one. 88.9% have both a title and at least one link, which is our own test for a complete file. 55 files have no links at all.

187 websites (16.7%) also serve an llms-full.txt file. That is 27.5% of the websites that have an llms.txt file.

More than half of the websites in every size group publish llms.txt

Share of B2B software websites with a clear answer that serve an llms.txt file, by number of employees (%)

- 53%1 to 10 (n=387)
- 61.8%11 to 50 (n=382)
- 55.2%51 to 200 (n=143)
- 73.9%201 or more (n=211)

Figure 5. Sampling ranges: 48.0% to 57.9%, 56.8% to 66.5%, 47.1% to 63.2% and 67.6% to 79.4%. All websites: 60.2% of 1,123. A chi-square test finds a clear difference between the size groups (p below 0.001).Source: Usermaven Research, robots.txt and llms.txt files read from B2B software websites on December 8, 2026

The share is highest among the largest companies at 73.9% and lowest in the smallest group at 53.0%. Unlike the robots.txt rules, this difference between size groups is statistically clear (chi-square test, p below 0.001).

The two parts of the sample differ as well. 74.8% of the large companies added by hand have the file, against 57.9% of the companies from the directory. Weighted to the size mix of the directory, the estimate for its 1,681 B2B companies is 56.1%.

Among the companies from the directory, newer ones are slightly ahead. 60.3% of companies that joined the accelerator in 2024 or later have the file, against 55.5% of those that joined in 2020 or earlier. By category, the share runs from 37.7% in Supply Chain and Logistics to 70.8% in Legal (Table 4), but the category groups are small.

A file does not prove a deliberate decision. Documentation platforms, website builders and SEO plugins can create an llms.txt file automatically, and the proposal itself lists such tools.

At least 27 of the 676 files (4.0%) say in their own text that a tool or build step generated them. That is a minimum, because a generated file does not have to say so.

External evidence gives a sense of scale, for context only. The 2025 Web Almanac[15] by HTTP Archive found a valid llms.txt file on 2.13% of desktop websites of all kinds. It found GPTBot named in the robots.txt file of 4.5% of them, and in our sample GPTBot is named on 21.4% of websites.

Both shares in our December 2026 sample are far higher than the ones HTTP Archive reported for 2025. The two sets of figures differ in timing, in the kind of websites covered and in how a valid file is defined, so they cannot be compared directly.

What this means: in this sample an llms.txt file is common and no longer an experiment. That says nothing about whether it works, which section 6 covers. It also does not show how many of the files were a deliberate choice.

### Finding 8: Some llms.txt files contain instructions for AI assistants

The typical llms.txt file is a medium-sized link list. The median file is 9.8 KB and holds 43 links, and half of all files fall between 4.8 KB and 22.5 KB. 156 files hold more than 100 links.

Most files look like a company overview and not only a documentation index. 89.6% open with a short summary and 70.4% mention pricing. 46.6% mention MCP, the protocol that lets AI agents connect to a product, and 28.6% link to Markdown versions of their pages.

What the llms.txt files in the sample contain

Share of 676 llms.txt files with each feature (%)

- Starts with a title line96.9% (655 files)
- Short summary near the top89.6% (606 files)
- Title and at least one link88.9% (601 files)
- Mentions pricing70.4% (476 files)
- Mentions MCP46.6% (315 files)
- Has an Optional section32.8% (222 files)
- Links to Markdown pages28.6% (193 files)
- Also has llms-full.txt27.5% (186 files)
- Instructions addressed to AI15.5% (105 files)
- Tells AI how to describe the company6.8% (46 files)

0%20%40%60%80%100%

Figure 6. The first eight features were detected by pattern matching on the file text. The last two were found by pattern matching and then read by hand, so they are minimum counts.Source: Usermaven Research, robots.txt and llms.txt files read from B2B software websites on December 8, 2026

The most striking content is not in the proposal at all. At least 105 of the 676 files (15.5%) contain passages written as instructions to an AI assistant. We found them by searching for typical phrases and then reading each of the 126 matches by hand, which removed 21 false matches.

The instructions fall into two kinds. In 59 files they are about sources and tasks. They tell an assistant which pages to cite, to prefer the documentation over older posts, not to invent prices, or how to set the product up for a user.

In 46 files (6.8%) they are about the brand. These passages tell an assistant how to describe the company, which category to place it in, which descriptions to avoid, or when to recommend it.

Files from larger companies contain them more often. 23.7% of llms.txt files from companies with more than 200 employees contain instructions to AI, against 12.7% from the smallest companies. The share with brand instructions is 10.9% against 4.4%, though these groups are small.

What this means: part of this sample uses llms.txt as a positioning brief for AI and not only as a list of links. We found no operator documentation that says assistants follow such instructions, so the practice is a bet and not a proven method.

### Finding 9: Websites with llms.txt disallow AI crawlers as often as the rest

It would be reasonable to expect that a website with an llms.txt file never disallows AI crawlers. The data does not show that. 7.0% of the 675 websites with an llms.txt file disallow at least one AI crawler, against 5.6% of the 446 websites that clearly have none.

The two can sit together, because the disallow rules are almost all on training crawlers. Only 5 websites with an llms.txt file disallow a search crawler of ChatGPT, Claude or Perplexity. A website can ask not to be used for training and still be readable for search and answers.

Few websites connect the two files. 89 of the 675 websites with an llms.txt file (13.2%) mention it in robots.txt. The standard defines no line for that purpose, so nothing in it tells a crawler to act on the mention.

What this means: the most common setup in this sample is neither for nor against AI. Most websites are open to every AI crawler, and a minority ask not to be used for training while staying open to search.

## 6. What the crawler operators say

This section is external evidence. It reports what the companies that run the crawlers say in their own documentation, read on December 8, 2026. It is the only firm basis for deciding what a robots.txt rule will do.

### Disallowing a search crawler can remove you from that assistant’s search

OpenAI[3] says websites that opt out of OAI-SearchBot will not be shown in ChatGPT search answers, though they can still appear as navigational links. It also says its settings are independent, so a website can allow OAI-SearchBot and disallow GPTBot. Changes take about 24 hours to take effect.

Anthropic[4] says that disabling Claude-SearchBot may reduce a website’s visibility and accuracy in search results, and that disabling Claude-User may reduce visibility for searches a user directs. Perplexity[5] recommends allowing PerplexityBot so that a website appears in its search results, and says the crawler is not used to train foundation models.

### Disallowing a training crawler is a separate choice from search

OpenAI describes disallowing GPTBot as a signal that content should not be used to train its models. Anthropic says the same of ClaudeBot. Neither describes an effect on search answers.

Google[6] says Google-Extended does not affect a website’s inclusion in Google Search and is not a ranking signal. To manage grounding in AI Overviews and AI Mode, it points website owners to a separate control in Search Console.

Google Search Central[16] says a page must be indexed and eligible to be shown with a snippet to appear in generative AI features on Google Search. It adds that the website must be included in those features in Search Console.

### User-triggered fetchers may not follow robots.txt

OpenAI says that robots.txt rules may not apply to ChatGPT-User, because a user starts those visits. Perplexity says Perplexity-User generally ignores robots.txt rules for the same reason. Meta and Amazon make similar statements about their user-triggered fetchers.

### No operator we read says its crawler uses llms.txt

We found no statement on any of the crawler documentation pages listed in Table 1 that a crawler reads or follows a website’s llms.txt file. Several of those documentation sites do publish an llms.txt index of their own pages. Google Search Central is direct about its own search engine and lists llms.txt files among things website owners can ignore for Google Search.

Google adds that creating such a file is fine for other services that use it and will neither harm nor help visibility in Google Search. The proposal’s author describes the file as help for AI tools at the moment they work on a user’s question, and not as a training or ranking control.

### The file is a request and not a barrier

The standard says robots.txt rules are not a form of access authorization. Cloudflare’s documentation makes the same point and says compliance is voluntary. A company that needs to keep a crawler out has to enforce that at its server, firewall or content delivery network.

## 7. A decision guide for B2B SaaS teams

This section is our interpretation of the findings and the operators’ documentation. It assumes the usual goal of a B2B SaaS marketing team, which is to be found, described accurately and cited when a buyer asks an AI assistant about its category.

| If you want to | Do this in robots.txt | Keep in mind

| Appear in ChatGPT, Claude and Perplexity answers | Leave OAI-SearchBot, Claude-SearchBot and PerplexityBot open | A missing rule already means open

| Appear in Google’s AI features | Keep Googlebot open so pages can be indexed | Google-Extended does not control Search

| Opt out of AI model training | Disallow the training names in Table 1 | Review the list when new crawlers appear

| Let assistants open a page a user asks about | Leave the user-triggered names open | Operators say these may not follow robots.txt

| Run ads in ChatGPT | Leave OAI-AdsBot open | It only visits pages submitted as ads

| Keep a crawler out for certain | Do not rely on robots.txt | Enforce it at the firewall or CDN

Table 5. Our interpretation. Each row follows from the operator statements in section 6.

### Decide on training separately from search

The two decisions are independent, and the operators say so. In our data, 61 websites disallow training crawlers while leaving every search and answer crawler open. A company that is uneasy about training does not have to give up visibility in AI answers.

If you have no strong reason to opt out of training, the simplest file is the one most websites in this sample have, with no AI rules at all. Every extra group is something to maintain.

### Repeat your closed paths in every group you add

If you name AI crawlers, give each group the same closed paths as your general group. A crawler that finds a group with its own name ignores the general group. The example below names the search and answer crawlers, opts out of training and keeps one path closed to everyone.

# Search and answer crawlers: open, except the closed path User-agent: OAI-SearchBot User-agent: Claude-SearchBot User-agent: PerplexityBot Disallow: /app/ # Training crawlers: closed User-agent: GPTBot User-agent: ClaudeBot User-agent: Google-Extended User-agent: Applebot-Extended User-agent: CCBot User-agent: meta-externalagent User-agent: Amazonbot User-agent: MistralAI-Training Disallow: / # Every other crawler, including Googlebot and bingbot User-agent: * Disallow: /app/ Sitemap: https://www.example.com/sitemap.xml

Replace /app/ with the paths your own file closes. Several User-agent lines can share one group under the standard, which keeps the file short. A team that does not want to opt out of training can delete the second group.

### Avoid allow lists unless you will maintain them

A file that disallows all crawlers and then lists the accepted ones disallows every new crawler by default. 2 of the 3 websites in this study that disallow an assistant’s search crawler while staying open to Google did it this way. If you use an allow list, put a review of it on the calendar.

### Check the live file and the firewall

Open your own robots.txt address in a browser and read what is served. Hosting and security products can add rules in front of yours, as Finding 4 shows. Remove names that are no longer documented, and look for Content-Signal lines you did not write.

Then ask whoever runs your firewall or content delivery network how it treats AI crawlers. 43 of the 1,197 websites in this study answered our plain, honestly labeled client with an access-denied response when it asked for robots.txt, and 24 of those were companies with more than 200 employees.

That is not a test of AI crawlers, but it shows that a firewall can answer differently from the file. Perplexity’s documentation asks website owners to allow its published address ranges for that reason.

### Treat llms.txt as low cost and unproven

An llms.txt file is cheap to publish, and more than half of the websites in this sample have one. No crawler operator we read says its crawler uses the file, and Google says its search engine ignores it. Publish one if it helps AI coding tools and agents use your documentation, and do not expect it to change how often assistants mention you.

If you add instructions for AI assistants, keep them factual. Stating your product category, your current product names and the page that holds your prices is easy to verify and hard to object to. We found no evidence that an instruction to recommend a product has any effect.

### Measure what the crawlers lead to

Access is only the first step. What matters to a marketing team is whether assistants send buyers, and many of those visits are hard to see in common analytics tools. Our research on AI traffic that GA4 and HubSpot miss shows where those visits end up and how to recognize them.

## 8. Methodology

### 8.1 Which websites are included

The list has two parts. The first part comes from Y Combinator’s public company directory as it stood on December 8, 2026, filtered to companies filed under B2B, with a B2B sub-category and a status of active or public. That gave 1,681 companies.

From them we drew a random sample of 400 of the 1,044 companies with 1 to 10 employees and 400 of the 420 with 11 to 50, using a fixed random seed. We took every company with 51 to 200 employees (153) and with more than 200 (64). Product categories and team sizes come from the directory’s own data.

The second part is 184 large, established B2B software companies that we chose by hand to cover the upper end of the market. They are a judgment sample and are all counted in the 201 or more group. 4 of them now lead to the same website as another company on the list, which leaves 180 websites.

The directory’s B2B label covers business software and services. To check it, one reader classified a random sample of 150 of the 1,017 directory companies from their directory descriptions: 137 describe a software product such as an application, an API or an AI agent, 11 describe a marketplace, hardware or a service business, and 2 could not be placed. We therefore call the list B2B software websites, and we did not check how each company sells or delivers its software.

### 8.2 How the files were collected

All files were requested on December 8, 2026, from a computer in Pakistan. We used plain web requests with a client name that states it is a research audit of robots.txt and llms.txt files. For each website we requested the homepage to find the address a visitor ends up on, and then robots.txt, llms.txt and llms-full.txt at that address.

We did not pretend to be GPTBot or any other crawler, and we did not test whether a firewall blocks real AI crawlers. Websites that failed or asked us to slow down were retried once. Files larger than 600 KB were cut off at that size.

### 8.3 How robots.txt was read

Each file was parsed by the rules of the Robots Exclusion Protocol standard, RFC 9309. Rules are collected into groups by User-agent line. A crawler uses the group that names it, or the group for all crawlers if none does, and within a group the longest matching path wins, with Allow winning a tie.

We checked 25 names: the 21 AI names in Table 1, Bytespider and OAI-AdsBot, and Googlebot and bingbot for comparison. A website names an AI crawler when one of the 23 AI names has its own group. 7 websites name only other bots found on block lists, such as other search or SEO crawlers, and count as having no rule about AI crawlers.

A crawler counts as disallowed when the group that applies to it contains a site-wide disallow rule, meaning a line such as Disallow: / that no equal Allow line cancels. Allow lines for specific pages do not change that, so the 7 websites with such exceptions are counted. A crawler counts as named and not disallowed when a group names it and contains no site-wide disallow rule.

A website has a readable answer when it serves a robots.txt file or returns a clear “not found”, which the standard treats as no restrictions. That covers 1,131 websites: 1,027 with a working file, 67 with none, 18 with an empty file, 11 that return a web page at that address and 8 with text but no rules.

The other 66 websites are excluded from the robots.txt results. 43 answered with an access-denied response, 7 asked us to slow down and 3 returned a server error.

12 could not be reached because of a network, name or certificate error, and 1 gave another answer. We do not know what those websites tell real crawlers.

### 8.4 How llms.txt was read

An llms.txt file counts as present when the address returns a successful response, the content is not a web page, and the text contains at least one Markdown heading or link. The test is loose on purpose, because the proposal requires only a title line. Finding 7 reports separately how many files start with a title and how many also contain a link.

Shares are of the 1,123 websites that gave a clear answer, meaning a successful response or a plain “not found”. The 62 websites that answered with access denied, a rate limit or an error and the 12 that did not respond are left out. Finding 7 also gives the share of all 1,197 websites with those counted as having no file.

On December 9, 2026 we ran one more check on the 677 websites that passed this test. We requested one made-up address of the same form from each, to catch websites that answer every address the same way. 6 were not asked, because their robots.txt disallows that address for all crawlers.

633 websites returned “not found”, 21 returned a web page, 13 returned an error or did not answer, and 4 returned Markdown text. We compared those 4 responses with the llms.txt files by hand. 3 serve a Markdown “not found” page that differs from their real llms.txt file, and 1 serves the same page at both addresses and is not counted.

4 of the counted files are reached through a redirect from the llms.txt address to a file with another name. File features such as a summary or a mention of pricing were detected by pattern matching on the text. Statements that a tool generated the file were found the same way, with phrases such as “generated by”, and that count is a minimum.

Instructions addressed to AI were found in two steps. Two sets of search patterns flagged 126 files, and we read the matched passage in each one by hand.

21 were false matches, and the other 105 were sorted into brand instructions and source or task instructions. Files that phrase their instructions in other ways were not flagged, so both counts are minimums.

### 8.5 Checks

We read 64 robots.txt files by hand, drawn from all four size groups, and compared nine crawler verdicts in each with the program’s output. All 576 verdicts matched. The sample included 36 files that name AI crawlers and 5 with a site-wide disallow rule for all crawlers.

As a second check, we wrote a separate, simpler reader that only looks for a site-wide Disallow line in the group that applies to each crawler. It agreed with the main program on all 28,275 pairs of website and crawler name.

The standard says that a line such as Sitemap between two User-agent lines must not end a group, and our parser follows that. Some parsers do treat such a line as a separator. Reading the files that way changes the result for 1 website.

### 8.6 Uncertainty

Sampling ranges are 95% Wilson intervals. They treat the websites as a simple random sample, which this list is not: two size groups were sampled at random, two were taken in full and the large companies were chosen by hand. Read them as a rough guide to precision within this sample and not as a margin of error for all B2B software companies.

For the directory part of the sample the design is known, so we also weighted each size group back to its share of the directory’s 1,681 B2B companies. The weighted estimate is 6.5% for websites that disallow an AI crawler (95% interval 5.3% to 7.8%). For llms.txt it is 56.1% (53.6% to 58.6%).

Differences between size groups were tested with a chi-square test of independence. We report its result and do not treat overlapping ranges as proof that two groups are the same.

## 9. Limitations

- A robots.txt file shows a stated policy. It does not show what a firewall or content delivery network actually does, and those can turn crawlers away or let them in regardless of the file. Actual access for AI crawlers may differ from the published rules in either direction, and this study did not measure it.
- The sample is not all B2B software companies. 1,017 of the 1,197 websites are venture-backed startups from one accelerator’s directory, which is a technically minded group that may adopt new practices early. The 180 large companies were chosen by hand, and 13 of 150 directory companies in a random check did not clearly describe a software product. The results describe this list and should not be read as shares of all B2B software or SaaS companies.
- Some websites could not be read. 66 websites are missing from the robots.txt results and 74 from the llms.txt results. 24 of the 43 websites that denied access to our client for robots.txt are large companies. We do not know what those websites publish, so the large-company figures are less complete than the rest.
- One day and one location. The files were read once, on December 8, 2026, from a computer in Pakistan, and the made-up address check ran one day later. Websites that serve different files by country or that changed their files soon after would give different results.
- The homepage host only. We read the files on the main website. Documentation, blog and app subdomains have their own robots.txt and may have their own llms.txt, and we did not check them.
- Site-wide rules only. A crawler counts as disallowed only when its rules include a site-wide disallow rule, with or without Allow exceptions for specific pages. Rules that close a single section, such as a blog or a documentation area, are not counted.
- Classifications involve judgment. Counting CCBot and Bytespider as training crawlers is our decision, and Finding 2 shows the result without them. Bing’s crawler was checked but its role in AI answers was not verified on a Microsoft page, so the study makes no claim about it.
- The study does not measure outcomes. It shows what websites publish. It has no data on whether any crawler obeyed a rule, read an llms.txt file or followed an instruction in one, and none on whether these choices changed how often assistants mention a company.
- Intent cannot be read from a file. We can see that a rule or a file exists but not who added it or why. Statements about hosting settings rest on marker text in the file, and an llms.txt file may have been created automatically by a platform or plugin.
- Small groups are uncertain. Category results rest on 24 to 225 websites each, and the count of files with brand instructions is a minimum found by pattern search.

## 10. References

- RFC Editor (September 2022). RFC 9309: Robots Exclusion Protocol. https://www.rfc-editor.org/rfc/rfc9309
- Howard, J. (September 3, 2024). The /llms.txt file. https://llmstxt.org/
- OpenAI (2026). Overview of OpenAI crawlers. https://developers.openai.com/api/docs/bots

View all 16 references

- Anthropic (November 4, 2026). Does Anthropic crawl data from the web, and how can site owners block the crawler? https://support.claude.com/en/articles/8896518-does-anthropic-crawl-data-from-the-web-and-how-can-site-owners-block-the-crawler
- Perplexity (2026). Perplexity crawlers. https://docs.perplexity.ai/docs/resources/perplexity-crawlers
- Google (2026). Google-Extended. https://developers.google.com/crawling/docs/google-extended
- Apple (2026). About Applebot. https://support.apple.com/en-us/119829
- Meta (2026). Meta web crawlers. https://developers.facebook.com/docs/sharing/webmasters/web-crawlers
- Amazon (2026). Amazon web search crawlers. https://developer.amazon.com/docs/amazonbot/amazonbot
- Mistral AI (2026). Mistral crawlers. https://docs.mistral.ai/robots
- DuckDuckGo (2026). Is DuckAssistBot related to DuckDuckGo? https://duckduckgo.com/duckduckgo-help-pages/results/duckassistbot
- Common Crawl (2026). CCBot. https://commoncrawl.org/ccbot
- Cloudflare (2026). Managed robots.txt setting. https://developers.cloudflare.com/bots/additional-configurations/managed-robots-txt/
- Google Search Central (October 30, 2026). Supporting a shared AI training control for websites. https://developers.google.com/search/blog/2026/10/ai-training-control
- HTTP Archive (January 15, 2026). The 2025 Web Almanac: SEO. https://almanac.httparchive.org/en/2025/seo
- Google Search Central (2026). Google’s guide to optimizing for generative AI features on Google Search. https://developers.google.com/search/docs/fundamentals/ai-optimization-guide

Book a demo

## Related research

-

StudyGoogle showed ads inside the AI Overview on two in three B2B software searches

67.6%of 1,393 US B2B software searches showed ads inside Google's AI Overview

Read the study

Usermaven Research

StudyGoogle showed ads inside the AI Overview on two in three B2B software searches

AI search, 9 min read
-

StudyBot traffic can inflate product and pricing page sessions by 41%: a study of 134 million pageviews

41%more product and pricing page sessions when bot traffic is left in analytics (139 B2B SaaS sites)

Read the study

Usermaven Research

StudyBot traffic can inflate product and pricing page sessions by 41%: a study of 134 million pageviews

AI search, 12 min read
-

StudyContent pages lost 63% of their search visits since 2024, homepages 25%

63%of search visits to content pages lost since 2024

Read the study

Usermaven Research

StudyContent pages lost 63% of their search visits since 2024, homepages 25%

Organic search, 9 min read

## Liked the research? Get the next study in your inbox.

By subscribing, you agree to our privacy policy. Unsubscribe anytime.
