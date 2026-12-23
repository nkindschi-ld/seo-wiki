---
type: source
tags: [aeo]
date_published: 2026-12-17
date_ingested: 2026-12-22
origin: raw/studies/tryprofound-answer-engines-follow-up-questions-2026.md
---

# Answer Engines Ask Questions While They Recommend (Profound)

**Citation:** Huang, Allison. "Answer Engines ask questions while they
recommend." Profound Blog, 2026-12-17.
https://www.tryprofound.com/blog/answer-engines-ask-questions-while-they-recommend

## Data / method

- The first five responses of English, commercial-intent conversations:
  24,987 ChatGPT responses (8,836 conversations) and 24,994 Gemini
  responses (11,653), 2026-10-01 to 10-27. Source of the conversation logs
  and how they were selected aren't described.
- gpt-6-luna flagged follow-up questions (with up to two prior exchanges
  as context); gpt-6.1-terra classified their topics. Offers to do more
  work, rhetorical questions and "anything else?" weren't counted.

## Rigor

**3/5.** Large and specific, but the conversation source and selection
aren't stated, classification is by LLM with no reported validation, and
Profound sells conversation-level tracking, which the findings support.

## Key takeaways

- **ChatGPT asks a personal follow-up in 19% of commercial responses,
  Gemini in 7%.** Both usually answer first (often naming brands) and ask
  at the end. ChatGPT asks at a steady rate across the funnel; Gemini asks
  most in early research.
- **Nearly half the questions ask what the user already owns or uses,
  what they're working on, or which features they want.** ChatGPT asks
  about budget almost as often as about features.
- **The shortlist moves turn by turn.** When consecutive responses both
  name brands, ~4 in 5 later responses add at least one new brand; about
  half mix old and new, ~30% switch to an entirely new set, ~1 in 5 stick
  to names already given.
- Recommendations: state what a product works with or replaces, what
  it's for and which features it has; add tracked prompts that include
  the user's answers (what they own, their project, their must-have
  features).

## Conflicts and agreement

- Extends [[ai-shortlist-effect]]: the shortlist is a conversation, not
  one answer, so single-prompt tracking sees only part of it.
- Extends [[personal-context-signals-in-ai-search]]: assistants collect
  personal context in the conversation itself, not only from connected
  accounts.

## Pages updated

- [[ai-shortlist-effect]]
- [[personal-context-signals-in-ai-search]]
- [[ai-visibility-measurement-methodology]]
