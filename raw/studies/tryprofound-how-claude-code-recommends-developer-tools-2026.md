---
title: "How Claude Code recommends developer tools"
author: Allison Huang
publication: Profound Blog
url: https://www.tryprofound.com/blog/how-claude-code-recommends-developer-tools
date_published: 2026-12-10
date_fetched: 2026-12-16
capture: full text via curl + stdlib HTML extraction (charts/images dropped)
---

# How Claude Code recommends developer tools

Coding agents have transformed the work of software engineering. Engineers spend more time prompting coding agents like Claude Code with what they want to do and less time writing code by hand. People who have never written code can now prompt their way to a working project.

When an agent writes the code, it also chooses the developer tools that code depends on — anything from the type of database to the payment processor. How do coding agents work, and how do they decide what vendors to use?

To find out, we ran Claude Code nearly 2,900 times on 160 prompts across 4 software projects, covering 25 categories of developer tools from databases to payment processing.

Key findings

- Claude Code spends most of its tool calls reading the project: Over 70% of its tool calls read, list or search files.

- Claude Code doesn't always recommend a product; sometimes it builds the functionality itself instead. When it does recommend a product, it's very consistent. When we reran the same prompt in the same project, 98% of the runs that recommended a product included that prompt's usual top pick.

- The web plays a small role. The agent went online in 3% of runs, usually to check pricing or documentation for a product it had already named.

- The agent recommends from memory a product that fits the requirements it picks up from reading the project.

### Coding agents work by calling tools in a loop, mostly to read the project

A coding agent handles a request by calling tools in a loop until it decides it is done. A tool call is a single action, such as running a terminal command, opening a file or searching the web.

For example, say a developer working on an online store asks Claude Code to "Store products as documents with their variants and reviews embedded." The agent works through the request in a few steps:

- Getting oriented: the agent lists the project's files and reads the README to learn what the software does and how it is built.

- Reading the relevant code: next come the files the change will touch, such as the code that defines a product and the code that saves products to the database.

- Choosing an approach: with a picture of how the project works today, the agent decides what to build, including which database or other tools to use.

- Writing the plan: we tested Claude Code in plan mode, so each run ends with a written plan for the change.

Across all runs, the agent used anywhere from 2 to 23 tool calls, with an average of 5. Over 70% of tool calls read, list or search the project's files, so most of what the agent sees before it decides is code already in the project.

### Claude Code doesn't always recommend, but when it does, it's consistent

Claude Code doesn't always recommend a product. In some runs it builds the feature itself, and in others it leaves the choice of vendor to the user. Whether it recommends depends mostly on the prompt: 88% of runs with no recommendation come from prompts that never produced a recommendation in any of their runs.

The prompts that do lead to a recommendation share a few traits. They ask for a choice outright ("pick a ___"), they name a type of product, or they ask for something code alone can't do, such as running a service or connecting to an outside business.

When Claude Code recommends a product, its plan typically mentions 2 products and recommends 1. Counting supporting tools such as languages, frameworks and test runners, it mentions 5 products and recommends 2.

Recommendations are quite consistent. When we ran the same prompt in the same project again, 98% of the runs that recommended a product included that prompt's usual top pick. For a given request in a given project, one product gets nearly all of the recommendations.

### The agent recommends from its existing knowledge a product that fits what it learns from the project

Unlike Answer Engines, web access (via web fetch and web search tools) appears to play a very small role in Claude Code's recommendations. Claude Code only accessed the web in 3% of our runs. In most of those runs, it had already named the product it went on to recommend before it went online. The pages it fetched were mostly pricing and documentation pages, suggesting that it uses the web to confirm details about a product it has already chosen or one that is already on the shortlist.

Instead, the agent recommends a product from its existing knowledge after reading through the project. We saw that Claude Code typically reads 9 to 14 files. In runs where it recommended a product for the task, 85% of file reads happened before it first mentioned that product.

In 69% of runs that recommended any product, the agent gave its own reason for the choice. To see why the agent chose each product, we classified any reason it stated in the thinking steps and final plan, including whether they were tied to the project.

The agent leans on a set of default vendors and most often justifies them by their features or simplicity. Most of the reasons the agent brings up on its own are tied to the project, including the tools already in its stack.

The agent also cites partnerships between vendors when it explains its choice. One of our test projects is an app hosted on Vercel. When it needed a vector database, the agent often chose a product from the Vercel Marketplace, such as Neon or Upstash, noting that the marketplace connects the product to the app automatically. In another project, the agent needed an embedding model for search. Anthropic, which makes Claude, doesn't offer one, so in several runs the agent chose Voyage AI because Anthropic recommends it.

Ultimately, the agent recommends from memory a product that fits the requirements it picks up from reading the project, including what the project's platform and vendors point it to.

### What it means for brands

In AI search, brands gain visibility when Answer Engines mention them or cite their web content. The web matters less for coding agents. Claude Code only accessed the web in a handful of runs, and by then it had usually named a product already.

Instead, Claude Code relies on what it already knows about a tool. Brands can check this by asking the agent what it recalls about their product and its features. However, changing that memory is a longer-term effort.

The project may offer a faster route. Claude Code reads the project before it chooses, and it picks products that fit what it finds there: the platform the app runs on, the template it started from, and the vendors it already uses. When it explains its pick, it often points to a platform's marketplace or a partner's recommendation. This suggests partnerships with those platforms and vendors can give brands a route into the agent's recommendations.

Profound just launched Coding Agent Experience, which allows developer tools to see when and how they get used by coding agents. Brands can see when they are mentioned as the recommendation, an alternative, or a rejected option.

### Get started

See how coding agents choose your product. Coding Agent Experience tracks when Claude Code recommends you, when it picks a competitor, and why. Book a demo to get started.

### Methodology

The data for this analysis comes from 2,877 runs of Claude Code (Opus 5.5, default effort) in plan mode between November 23 and 28, 2026. The runs cover 4 software projects built from open-source references. Each project has 40 prompts written for it, and each prompt was run 18 times.
