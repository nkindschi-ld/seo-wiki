---
title: "Which part of your page does Gemini actually quote?"
author: Thaylise Nakamoto
publication: OtterlyAI Blog (AI Search Studies)
url: https://otterly.ai/blog/which-part-of-your-page-does-gemini-actually-quote/
date_published: 2026-12-11
date_fetched: 2026-12-16
capture: full text from a browser-saved HTML copy supplied by the user (curl got no connection to otterly.ai), stdlib HTML extraction; charts and screenshots dropped. Original HTML kept alongside as otterly-gemini-quoted-passage-position-2026.html.
---

# Which part of your page does Gemini actually quote?

Gemini mostly quotes the top of a page, and it often returns to the same sections. In our month-long study of Gemini answers, 58% of quoted passages started in the first third of the page. The wording it picked changed from day to day, but the sections it returned to were largely the same.

## Key takeaways

- Gemini tends to quote the top of the page. Most quoted passages start in the first third, while the bottom is rarely quoted.

- Most of a page’s content goes unquoted. On pages Gemini cited repeatedly, only about a fifth of the content was typically quoted over the month.

- Different passages, familiar sections. Gemini regularly picks different passages from the same page, but tends to return to the same sections.

- 10 links, 3 pages. The typical Gemini answer shows about 10 inline source links, but they lead to only about 3 different pages. Gemini adds a new link, with a different ending, every time it quotes another passage from the same page.

- Lists and tables are not a shortcut. We found no evidence that Gemini favors them over plain paragraphs. However, “best of” and comparison pages were more common among its sources.

Our research is based on 2,708 Gemini answers from 99 finance and insurance questions in the US during September 2026.

## Gemini quotes the top of the page

Gemini does something no other AI engine we track does: its source links often identify the exact passage being quoted.

A Gemini source link opened in a new Chrome tab. The part of the address after #:~:text= (boxed in red, cut off by the browser bar) carries the first and last words of the quoted passage, and the browser highlights that passage on the page. Screenshot taken on 10 December 2026.

When we tried this in Chrome, clicking a source inside Gemini opened the page as usual. But copying the link into a new browser tab took us directly to the highlighted passage. Other browsers may behave differently.

This allowed us to identify where on a page Gemini’s quotes came from.

Most of the passages Gemini quotes start near the top of the page, and they become less frequent further down.

If Gemini quoted evenly from across a page, every bar would reach the dashed line. Instead, we see a clear concentration near the top. Only 10% of quoted passages start in the last third of the page.

We don’t think this means Gemini has a rule that favors content at the top. Our interpretation is that Gemini quotes the parts that answer the question, and well-written pages tend to provide those answers early.

For content teams, this is a good reason to reconsider how their most important pages are structured. Look at the first third of each page. Can readers already find the definition, comparison, price or information they came for? If they have to scroll through several sections of background information first, consider bringing the answer higher up.

## The sentence changes every day, the section does not

When Gemini cites the same page on different days, it usually picks a different passage. On pages cited on five or more days, we found a typical 10 different passages over the month. Even the most frequently quoted passage accounted for only about a quarter of that page’s citations.

Yet these passages tend to come from a relatively small part of the page. Typically, just 21% of the content on those pages was quoted during the month. On long list pages, this can be a small portion of the content. On shorter pages dedicated to answering a question, it can be almost the entire page.

A Money.com article ranking home insurance companies illustrates this well. Gemini cited it on 28 of the 30 days, and almost every quoted passage started in the same part of the article: the key takeaways, the short list of picks and the four sections that each describe one company. All of that appears in roughly the first 40% of the page.

Almost nothing below it was quoted. The general guide to home insurance, the exclusions, the advice on how to choose, the methodology, the news and the FAQs were never quoted. Only the summary table at the very end was, three times.

This is one page, chosen as an illustration, but it shows the pattern we observed across the wider study.

Each row is a section of the article, from top to bottom, and taller rows are longer sections. The darker the row, the more often Gemini quoted it. The number next to each section shows how many of the 124 quoted passages we located come from that section. A passage can run across two sections, so the numbers add up to more than 124.

Our reading of this finding is that certain sections carry most of a page’s value as a source for Gemini. Rather than focusing on a particular sentence, we would pay more attention to the sections Gemini repeatedly draws from.

When reviewing your content, identify the sections that provide the most useful information. Give each a descriptive heading and make sure it can be understood independently. Check whether individual passages remain accurate and meaningful when quoted without the surrounding text.

We would also change what we monitor. Instead of tracking whether a particular sentence gets quoted, look at which sections Gemini returns to over time. You can investigate this using the source links, as described above.

## Ten links, three pages

How many different sources actually contribute to a Gemini answer?

In our data, a typical answer contained 10 inline source links pointing to just 3 different pages. Gemini creates a separate link for each passage it quotes, even when those passages come from the same article.

The links look different because the part of the address after #:~:text= identifies the first and last words of the quoted passage.

For example:

- example.com/best-business-accounts#:~:text=Chase offers,branch access

- example.com/best-business-accounts#:~:text=Novo is built,digital-first LLCs

Two links, one page.

Half of the Gemini answers we analyzed cite three different pages or fewer, even though a typical answer shows 10 source links.

More than 9 in 10 of the answers we analyzed drew on five or fewer different pages.

But Gemini doesn’t necessarily return to the same sources every day. Four in ten of the pages cited for a particular question appeared on just one day of the month. Very few appeared on most days.

We think this has important implications for how marketing teams measure Gemini visibility. A high number of citations can make your visibility look stronger than it is, especially when Gemini is repeatedly quoting the same page. And looking at an individual answer tells you little about how consistently your content appears.

When reporting on Gemini, focus on how many different pages are cited and how many days they appear. Review performance over several weeks rather than drawing conclusions from an individual answer.

Keep this distinction in mind when comparing Gemini with other AI engines, too. Its raw link counts are about three times higher for the same number of sources.

## Format is not the lever

A common recommendation in GEO is to use more bullet lists and tables because AI engines supposedly find them easier to quote. We investigated this within pages and across pages, but found no evidence of that advantage in Gemini.

Within the pages Gemini cited, lists made up about a quarter of the content and received a similar share of the quotes. Tables received a slightly smaller share of quotes than their share of the content.

Our initial analysis suggested that Gemini favored lists and tables. But a small number of unusually long quoted passages were influencing the results. For example, when a passage covered an entire table, every row was counted separately. When we adjusted our analysis to give each passage equal weight, regardless of its length, the preference for lists and tables disappeared. We therefore dropped that claim.

We also compared pages Gemini cited with pages cited by other AI engines for the same questions but never by Gemini. Both groups had similar numbers of headings relative to their length and similar use of lists when comparing the same types of pages. Gemini’s sources were somewhat longer.

The more interesting difference was the type of content. Among the pages Gemini cited, 39% had a “best of” or “top” style URL, compared with 23% in the other group. Company websites were also more common among Gemini’s sources, while government websites were less common.

This does not mean Gemini cites more listicle pages than every other engine. Counted engine by engine, Copilot’s share was higher (51%) and ChatGPT’s was the lowest (19%).

| What we compared

| Pages Gemini cited

| Pages only other AI engines cited

| What it tells us

| Headings per 1,000 words

| About 11

| About 11

| Same structure

| Share of words in lists

| 17%

| 16%

| Same use of lists

| Typical length

| 1,930 words

| 1,399 words

| Gemini’s pages are longer, but only by about 15% for the same type of page

| “Best of” or “top” style URL

| 39%

| 23%

| More common among the pages Gemini picks than among those it leaves out

| Company websites

| 54%

| 34%

| More common among Gemini’s sources

| Government websites

| 4%

| 12%

| Less common among Gemini’s sources

Pages cited by Gemini and those cited exclusively by other AI engines show similar formatting patterns. The more noticeable differences are in the types of pages cited.

In our view, the substance of the content deserves more attention than its format. Most of the questions we tracked asked for recommendations, so it makes sense that pages comparing specific options were more common among Gemini’s sources.

Changing a paragraph into a bullet list is relatively easy. Creating a useful comparison that genuinely answers a buyer’s question takes more work, but that’s where we would focus our efforts.

Keep lists and tables wherever they make information easier for readers to understand. If your buyers are asking AI engines to compare products or services, prioritize content that names the available options and explains their trade-offs.

## What we would do with this

If we had one afternoon to review our content based on these findings, here’s how we would spend it.

- Pick the five pages most relevant to the questions your buyers ask AI engines.

- Review the first third of each page. If the answer isn’t there, consider moving it higher up and providing the background afterward.

- Identify the two to five sections that contain the most valuable information. Give each a clear heading and make sure it makes sense independently.

- Check whether passages from those sections could be misleading when quoted without their original context.

- Keep lists and tables where they genuinely help readers, rather than changing the format for Gemini’s sake.

- Review which pages are cited and how often they appear over several weeks, instead of relying on link counts from individual answers.

There is, however, an important distinction between what we observed and what we recommend. We cannot promise that moving a paragraph higher up a page will make Gemini quote it. This study measured where Gemini’s quotes come from. We did not test what happens when we change the content or its position. That would be a useful next experiment.

## How we did this, and where it stops

The data. OtterlyAI tracked 99 finance and insurance prompts in the US every day from 1 to 30 September 2026. Of these, 82 asked for recommendations (“which is the best”, “where should I”). We collected 2,708 Gemini answers containing 28,222 inline source links to 1,951 different pages. Of those links, 95% carried the quoted passage.

For the comparison of page formats, we analyzed 1,367 pages cited by Gemini and 8,147 pages cited by other AI engines for the same questions but never by Gemini.

Finding the passages. Gemini’s links identify the first and last words of the passages being quoted. We crawled the cited pages, removed menus, footers and related links, and searched the main content for those words. We could read 70% of the pages and locate about 8 in 10 of the passages on them. In total, we located 17,077 passages and measured where each started on its source page.

Checking the numbers. We documented our definitions before the final analysis. Every number in this article was independently recalculated from the raw files using separate code. The independent analysis returned a headline figure of 58.0%, compared with our 58.4%.

Where it stops.

- One industry, one country, one month, one AI engine. Gemini is the only engine that shows the quoted passage, so we cannot say whether ChatGPT or Perplexity behave the same way.

- We could not read 30% of the cited pages, mostly large media sites and forums that block crawlers, such as Forbes, Bankrate and Reddit. Our findings about passage position and content format are therefore more representative of company sites and blogs than of large publishers. The “10 links, 3 pages” finding does not depend on reading the pages and covers all of them.

- The link identifies the passage an answer points to. It does not prove what the model read.

- We observed a pattern. We did not test whether changing a page changes what Gemini quotes.

- We read the pages about two months after Gemini cited them. Some will have changed in the meantime.

- When the first words of a quoted passage appeared more than once on a page, we used the first occurrence. Using a different rule (the shortest matching passage) gives 57% of passages starting in the first third of the page, compared with our 58%.
