---
title: "How to Get Cited by ChatGPT (Based on Our Data)"
author: Louise Linehan
publication: Ahrefs Blog
url: https://ahrefs.com/blog/how-to-get-cited-by-chatgpt/
date_published: 2026-12-08
date_fetched: 2026-12-16
capture: full text via curl + stdlib HTML extraction (charts/images dropped)
---

# How to Get Cited by ChatGPT (Based on Our Data)

A link in a ChatGPT answer puts your page in front of people right as they're looking for an answer.

But getting cited can feel like a bit of a lottery, because ChatGPT is a black box.

Even OpenAI's Business Hub, the closest thing ChatGPT has to Search Console, only shows totals for your whole site: how often you're cited, and how many people click through.

Image from Search Engine Journal

It doesn't tell you which of your pages got cited, or which prompts they showed up for, so, all-in-all it can be pretty hard to tell which tactics actually work.

In this guide, we'll walk through the two things that need to happen for ChatGPT to cite you.

First, ChatGPT has to be able to find your page.

Then, it has to choose your page over the other pages it found.

For each step, we'll share what our own research and tests show, and what you can do about it.

Sidenote

A citation is a link to your page as a source. A brand mention is your brand named in the answer. ChatGPT can cite your page without naming your brand, and it can name your brand without citing you. This article is about citations. For brand mentions and recommendations, read our guide to ranking on ChatGPT.

Contents

- How ChatGPT cites pages

- Part 1: How to get found by ChatGPT

- Check your pages are in ChatGPT's index

- Let OAI-SearchBot crawl your site

- Write for the searches ChatGPT actually runs

- Don't bother with llms.txt

- Part 2: How to get cited by ChatGPT

- Avoid serving answers via JavaScript

- Answer the question directly

- Make your title relevant to the query

- Write BLUF for readers

- Keep the page current, and say so in the title

- Own the answer to questions about your brand

- Use schema—but don't expect it to work overnight

- Track your citations over time

- Final thoughts

## How ChatGPT cites pages

ChatGPT cites pages it has looked up before writing its answer.

When ChatGPT judges that a question needs fresh information, or when you tell it to search, it looks things up on the web first and links to some of the sources it finds.

This process is called retrieval-augmented generation (RAG).

During RAG, ChatGPT doesn't search for your question as you typed it.

Instead, it "typically rewrites your query into one or more targeted queries", according to OpenAI.

These rewritten searches are called query fan-outs. Here's a detailed view of how they work.

Most of the pages ChatGPT finds don't make it into the final answer.

Although it pulls in dozens of URLs for a single question, in our research we found it only cites around half of them.

Similar studies found much lower rates of between 3% and 7%.

That means your page has two hurdles to clear.

Getting found: ChatGPT has to come across your page when it searches, which may depend on whether OpenAI's crawler can reach it and add it to its index.

Getting cited: your page then has to beat the other pages ChatGPT found, which mostly depends on what's on the page.

Here's how to tackle both of those steps...

## Part 1: How to get found by ChatGPT

ChatGPT can only cite a page it has found, so start by making sure it can crawl and read yours.

### Check your pages are in ChatGPT's index

If ChatGPT isn't already citing your pages, start by checking whether they're in its index.

In October 2026, OpenAI confirmed ChatGPT has its own index in a joint project with Cloudflare.

“[This joint pilot] has enabled OpenAI to discover and index hundreds of millions of new web pages, helping people discover more useful content and get more questions answered through ChatGPT.”

That index is OpenAI's own searchable record of the web, like Google's index—only much smaller.

For instance, we studied ~770 sites using Ahrefs Bot Analytics, and found that Googlebot made about 10x as many requests as OAI-SearchBot between April and October 2026 (862M vs 83M).

Even counting all three of OpenAI's bots together, Googlebot still crawled about 2.9x as much.

Crawling is how pages get into an index, so a bot that crawls a tenth as much is likely to know about far fewer pages.

Sidenote

These figures count requests, not unique pages, so they measure crawling, not index size. Still, a tenfold gap on the same sites suggests OpenAI covers far less of the web. They also only include Googlebot, not Google's other crawlers.

On free accounts, most of the pages ChatGPT finds when it searches come from OpenAI's own index, according to research from SEO consultancy Resoneo.

That covers almost everyone, since only 50M of ChatGPT's 900M weekly users were paying subscribers as of February.

So if you want ChatGPT to reference you, you need to make sure you're in that index.

Here are three ways to do just that:

#### 1. Check OpenAI's crawler has visited your pages

In Ahrefs Bot Analytics, add a bot filter for OAI-SearchBot and a page URL filter for your page, then set the date range to start from when your page was published.

For example, for my blog on "How does Google get its information?" I can see in Bot Analytics that OAI-SearchBot found our page the same day it went live.

You can connect to Bot Analytics if you use Cloudflare, Vercel, Amazon CloudFront or Fastly—but bear in mind, it only shows you data from the day you connected.

If you need to look back further than this, you can search your server logs for OAI-SearchBot and your page's URL. Each match shows the date and time of a visit.

If your important pages aren't appearing, OpenAI's crawler hasn't visited them, so they're unlikely to be in its index.

#### 2. Manually check indexed pages using ChatGPT and bot logs

This tip comes from Jérome Salomon: in an incognito window without logging in, search for your exact page title plus site:yourdomain.com and tell ChatGPT not to open any pages.

You can use this exact prompt, but fill in the gaps for your own site.

Search the web for: "Enter your exact page title" site:yoursite.com

List the results with their URLs. Don't open any page.

If your URL appears and Bot Analytics shows no ChatGPT-User or OAI-SearchBot visit to that page in the hour you ran it, it likely came from ChatGPT’s stored copy.

Run this a couple of times, because, as we've covered, ChatGPT typically rewrites your query before searching, so each run can search slightly differently.

This is a quick way to check whether your content is in ChatGPT's index, but it isn't foolproof.

There’s no actual switch you can flick to tell ChatGPT not to open a page. You can only make a request in your prompt, and it may or may not be listened to.

#### 3. Automatically check indexed pages through OpenAI's API

This one also comes from Jérôme Salomon.

His index check helps you search for multiple pages through OpenAI's API.

The check turns off live web access, so the search can only return pages OpenAI has already indexed.

Here's how to run it on a whole list of pages at once—even if you don't know how to code.

Paste your URLs into the tool below, and it'll edit the code Jérome provided to include all of your pages.

Then just paste it into Google Colab, a free Google tool that runs code in your browser.

ChatGPT index checker

If you see "IN INDEX" next to your page, that means ChatGPT can find your page.

"NOT FOUND" means your page didn't come up in two searches for its own title—usually because it isn't indexed.

I ran the test on three recent blog posts. Mine and SQ's had made it into the index, but Mateusz's wasn't showing up yet.

These three processes will help you diagnose whether you're missing out on citations because your pages aren't in OpenAI's index.

If they aren't, the next thing to check is whether that's because you're accidentally blocking OpenAI's crawler.

### Let OAI-SearchBot crawl your site

First and foremost, make sure you aren't blocking OAI-SearchBot.

OpenAI says sites that block it won't be shown in ChatGPT's search answers.

And it's easy to make that mistake.

When we analyzed robots.txt files across ~140 million websites, we found that 5.54% blocked OAI-SearchBot.

Cloudflare can also turn the bot away before it reaches your robots.txt.

So check two places.

First, open yoursite.com/robots.txt and make sure nothing disallows OAI-SearchBot.

Then look through your CDN and firewall bot rules.

For instance, if you use Cloudflare, head to Settings > AI crawler and agent access policies, and select Allow (do not block) in the "Search" section, to make sure AI crawlers can find your site (you can also select this setting if you want to be found by agents and during AI training!).

### Write for the searches ChatGPT actually runs

Another way to give your page a better chance of being found, is by covering the various topics and angles ChatGPT explores when it searches.

As we already know, ChatGPT rarely searches for the exact question, and instead expands it during the process of query fan-out.

I ran a quick test on this process using Letaido, our AI marketing platform.

I analyzed 7.5K ChatGPT answers in Brand Radar in August 2026, and found that only 0.2% of searches copied the user’s question word for word during query expansion.

Instead, words were added for the type of evidence the question needed.

|

Question type

|

Words ChatGPT added most (% of answers)

|

The original query

|

The fan-out

|

Product or pricing

|

“price” (16%), “review” (7%), “reliability” (3%)

|

“How much does a Sling cost per month?”

|

“Sling TV monthly price 2026 plans”

|

A company’s own policies or services

|

“company” (11%), “ownership” (6%), “policy” (5%), “service” (5%)

|

“Does O’Reilly Auto Parts price match?”

|

“O’Reilly Auto Parts price match policy”

|

Comparisons and “best”

|

“comparison” (20%), “review” (9%), “reliability” (8%), “spec” (5%)

|

“Which is more expensive, LV or Coach?”

|

“Louis Vuitton handbags prices Coach handbags prices comparison”

|

Health

|

“evidence” (17%), “nutrition” (13%), “FDA” (5%), “guideline” (4%)

|

“Can kombucha lower cortisol?”

|

“kombucha cortisol randomized controlled trial”

|

Local and places

|

“location” (27%), “store” (10%), “near” (4%)

|

“Does the UK have Arby’s?”

|

“Arby’s UK locations”

|

People and news

|

“interview” (4%), “latest” (3%)

|

“Why did Greta Gerwig make Barbie?”

|

“Greta Gerwig Barbie interview”

|

Definitions

|

“meaning” (32%), “definition” (20%), “origin” (5%)

|

“What does its aura mean?”

|

“aura meaning”

For comparison questions, ChatGPT added “comparison” to 20% of searches and “reliability” or “specs” to many more.

For questions about a company, it searched for its “policy”, “ownership” or “customer service.”

For health questions, it looked for “evidence”, “nutrition” data and “FDA” guidance.

So work out which type of questions your page answers, then make sure the page contains the evidence ChatGPT searches for, like a stated policy, a side-by-side spec table or a cited study.

### Don't bother with llms.txt

Llms.txt is a markdown file that was proposed as a way to help AI models find the pages on your site that matter most.

But, according to our own data, almost nobody reads it.

In our llms.txt study of 137,210 sites, 97% of llms.txt files got zero requests in a month.

Your time will be much better spent on improving the pages themselves.

## Part 2: How to get cited by ChatGPT

Getting found only puts your page in the running, so now you need to make it the page ChatGPT chooses to cite.

### Avoid serving answers via JavaScript

Most AI crawlers don't render JavaScript, so make sure you serve your answers in plain HTML

If your content only loads with JavaScript, ChatGPT may find your page but cite another that it can actually read.

In fact, loading your content in JavaScript may stop you from getting found in the first instance.

That's because, if your content only appears after JavaScript runs, there may be little to no content stored in the index to actually match to a query.

Here's an example of that in action.

Suganthan Mohanadasan read through ChatGPT's reasoning across dozens of conversations, where the model talks itself through finding sources.

On one B2B SaaS query, it found Ahrefs' pricing straight away but couldn't find Profound's or Peec's, and blamed JavaScript for hiding them.

All this being said, some SEOs are seeing signs that ChatGPTs is getting better at handling JavaScript.

For example, Technical SEO Strategist, Amin Foroutan, tested a product page that loads its products with JavaScript.

While ChatGPT's live fetch only saw a search box, ChatGPT's cached copy of the same page showed the full product grid, filters and prices.

His logs also show OAI-SearchBot requesting more JavaScript, CSS and API files since late September.

That's encouraging, but it's only one test, and it doesn't measure citations.

What's more, OpenAI hasn't confirmed anything.

You can't control which version of your page ChatGPT reads (i.e. live or cached), so hedge your bets for now, and keep the answer you want cited in the HTML.

If you're not sure this affects you, check your page in Ahrefs' SEO Toolbar to see the raw HTML next to the rendered version.

This will show you what ChatGPT's bot sees.

For instance, below, the content of Moz's MozCast page is totally invisible to AI crawlers.

To check your whole site, you can run a crawl in Site Audit with JavaScript rendering switched on, then open the AI Discoverability report.

It flags every page that requires JavaScript to show its main content—i.e. the pages most AI bots will totally miss.

As it stands, we currently have 16 pages on our site that are JavaScript heavy and therefore likely hard for AI to discover.

Further reading

JavaScript SEO Issues & Best Practices

### Answer the question directly

It may sound painstakingly obvious, but if you want your page cited by ChatGPT, you need to make sure it clearly answers the question.

We found that cited pages were more than twice as likely to contain a clear answer, vs. non-cited pages.

We learned this by comparing the pages ChatGPT cited with the pages it found but skipped, across ~760 questions asked via GPT-6 Luna.

We had two AI models grade every page against the question.

A page counted as answering it if a reader could stop at one passage and have their answer.

For "Can you bring food back to your room on a cruise?", that would be a passage like "On most cruise lines you can bring food back to your room, though policies vary."

54% of cited pages had a passage like that, compared with 22% of skipped pages.

Pages didn't always need a direct answer to be cited, though.

45% of cited pages covered the topic without answering the exact question.

We also tested each page's "best" answer against the question.

When a page scored as the best answer in a list, ChatGPT had cited it 71% of the time, compared with 48% for the average page on the same list.

So work out the exact questions your page is meant to answer.

Methodology

How we did it. We took ~760 ChatGPT answers collected by Brand Radar between October and November 2026, covering ~3K pages. We scored every page with keyword match (BM25), meaning match (OpenAI embeddings) and an AI model rating each section against the question (standing in for a reranker), and had two AI models grade whether each page answered the question and where the answer sat.

Find the questions where ChatGPT skips your page

In Brand Radar's "Prompts" report, filter to ChatGPT, and to answers where your site was not mentioned, and found but not cited.

Then open a prompt to see which pages ChatGPT cited instead, and compare their answer with yours.

If theirs answers the exact question and yours only covers the topic, rewrite that passage first.

### Make your title relevant to the query

ChatGPT judges your page on the title before it reads anything else, so the closer your title matches the question, the better your chances of being cited.

When ChatGPT searches, each result comes back with just a title, a short snippet and the URL, according to research by Dan Petrovic.

ChatGPT uses those to decide which pages are worth opening.

In our earlier study of 1.4 million prompts, the pages ChatGPT cited had titles closer in meaning to the question than the pages it found but didn't cite.

The same was true for the fan-out queries ChatGPT wrote from that question.

So a vague title can mean ChatGPT never opens your page, however good the answer inside it is.

If your page answers "how long does a passport renewal take?", make that your title—e.g. "How Long Does Passport Renewal Take? (2026 Processing Times)".

### Write BLUF for readers, but treat citations as a bonus

BLUF ("bottom line up front") means putting your main answer in the first sentence or two, and it's often recommended as a way to get cited by AI.

But our data so far suggests it won't win you more ChatGPT citations.

In our BLUF study, pages that answered early weren't any more likely to be cited.

I followed that up using Brand Radar data and Letaido to compare the pages ChatGPT cited with the pages it found but skipped, and the two looked almost identical.

On both, just under half of the matching text came from the first 30% of the page.

Then I tested BLUF at section level. Cited and skipped pages started their sections with the answer equally often, in 75% of sections on both.

So ChatGPT leans on the top of pages and sections, but in our sample that didn't decide which pages it cited.

That was a surprise because Resoneo found that ChatGPT usually chose between pages to cite using only the title and first 200 characters of each one.

By that logic, a page that put its answer in those 200 characters should have had the edge, and in our data it didn't.

My working theory is timing. Resoneo's data was collected in July and August, and ours in October and November, after ChatGPT's free model (GPT-6 Luna) was updated.

If newer models read more of each page, an answer further down has a fair chance of being seen.

Nothing in our study confirms that, so someone with the right data is welcome to test it.

There is one clear limit to what we tested though: Every page was one ChatGPT had already found, so BLUF may still help a page get found in the first place.

Until we know more, I'd still advise keeping your answers near the top of each page and section.

BLUF is good for readers, whatever ChatGPT makes of it.

Sidenote

It's also worth removing any banners, breadcrumbs and long image alt text above your H1, in case ChatGPT does work from that short 200 character snippet.

### Keep the page current, and say so in the title

Update your page when the facts change, because cited pages are more likely to be recent.

That's based on a study I ran using Brand Radar data.

Among the pages in the study that showed a date, 64% of cited pages had been published or updated in the last 12 months, compared with 50% of skipped pages.

And when it came to pages with a year in the title, 86% of cited pages showed "2026", compared with 70% of skipped pages.

Sidenote

Fewer pages put a year in the title (about 1 in 6), so that gap rests on a slightly smaller sample.

One caveat before you go and refresh everything you've ever published.

Updating a page may earn it more citations, but it's just as possible that recent pages simply cover the topic better.

That said, the freshness pattern shows up in bigger datasets too.

In our study of ~17M citations, ChatGPT showed the strongest preference for new content of any AI platform we analyzed, citing URLs that were 458 days newer than Google.

ChatGPT may cite newer pages, but you should also know that a brand-new page can take months to earn its first citation.

Our Data Scientist, Xibeijia Guan, tracked ~220K English pages published in early 2026 for 220 days.

ChatGPT referenced just 0.87% of them, and the ones it did cite took a median of 76 days to get there.

By comparison, 6.26% reached Google's top 100, with a median of 28 days.

So don't expect a new page to be cited quickly, but keep your existing content updated; refresh your facts first, then update the date and the year in the title.

Find your stale pages in Site Audit

To find out which pages need refreshing, open the AI Discoverability report in Site Audit and look at the "Content freshness" chart.

It shows how much of your site is under 3 months old, 3–12 months, over 12 months, or has no date at all.

Then click into the "Outdated content" issue.

It lists every article that hasn't been updated in over 12 months, with its publish date, modified date and organic traffic.

Sort by traffic or citation, and you'll know which pages to refresh first.

It's also worth opening the issue: Date modified missing or not updated after content change

These are pages you've already edited where the date never caught up, so they're the easiest fixes on the list.

Further reading

Republishing Content for SEO & AI: How to Update Posts (Not Just Change Dates)

### Own the answer to questions about your brand

ChatGPT usually cites a brand's own website when someone asks about that brand, so make sure yours has the answers.

That means publishing your own pricing, features, and policies, and refreshing any information that becomes outdated.

In our 4,000-prompt study from October 2026, we found that 83% of ChatGPT's answers to brand questions cited the brand's own website, and 70% cited it as the first source.

So these are citations you're best placed to win, but only if your site actually answers the question.

If it doesn't, ChatGPT has to cite someone else, like a review site or a competitor's comparison page.

So make sure each thing people ask about you has a clear, readable page: pricing, plans, features, integrations, refunds.

### Use schema—but don't expect it to work overnight

Add schema as a long-term investment in entity optimization rather than a quick win for AI visibility, since we found no short-term citation lift from schema.

We tracked 1,885 pages that added schema, and found their ChatGPT citations rose just 2.2%, which wasn't statistically significant over the test window.

That doesn't mean schema is useless.

According to slides from Google's Search Central Live event in Zürich in December 2026, Google turns schema into entities in its index, like products, events and reviews, and AI Mode and AI Overviews base their answers on those entities.

Google Search Central live event slides. Photo courtesy of Aleyda Solis via X.

So schema shapes what's in Google's index before the AI writes anything.

That can reach ChatGPT too, because ChatGPT doesn't only search its own index.

For instance, former Google engineer Abhishek Iyer made a page that only Google could crawl, and ChatGPT still quoted it.

Around the same time, The Information reported that OpenAI used SerpApi, a service that scrapes Google results, to answer questions about news, sports and markets.

And we've seen ChatGPT calling on third-party SERP APIs in our own research.

More recent studies indicate that ChatGPT is increasingly citing pages from its own index, so Google may be a smaller route in than it once was.

Even so, schema might still help ChatGPT understand who you are and what you offer over time.

So add it to the pages where you can describe something concrete, like products, reviews and events, and make sure it matches what's visible on the page.

Then judge its impact over months, not weeks.

## Track your citations over time

Check your citations across many prompts, repeatedly, because ChatGPT's citations change from day to day.

In our citation stability study, 59% of ChatGPT citations were gone the next day.

About half of the lost citations came back within three days, and about three quarters within 20 days.

So one check on one day tells you very little.

There are two ways to track your citations over time.

OpenAI's Business Hub shows up to 28 days of what it calls "mentions"—but what it actually counts is the times ChatGPT referenced your website, so it's closer to what we've called a citation in this article.

So that's option one.

But what Business Hub doesn't do is show you your competitor's citations.

Option two is an AI monitoring tool like Brand Radar, and it's where you can track your own citations, but also competitor pages.

The pages ChatGPT cites instead of yours are the best brief you'll get.

Compare them with your own page on the things covered in this article, like how closely the title matches the question and how recently the page was updated, and you'll have a short list of what to change.

Then, you can add the pages you've worked on to the "Watch list" tab to follow their citations over time.

## Final thoughts

Getting cited by ChatGPT starts with making sure it can find and read your page.

After that, the pages it chose in our study were the ones that were accessible, fresh, and answered the question directly.

Citations come and go daily, so judge your progress over weeks, across many questions, rather than on a single answer.

Post byLouise Linehan
