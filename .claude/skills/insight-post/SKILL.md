---
name: insight-post
description: Plan and draft an Insights article for bjohnson.pro, organized around the $10M Wall, in Ben's voice. Use when Ben wants to write an article, turn a podcast episode or talk into a post, or fill the Insights section.
---

# Insights article

Insights articles are for the same buyer: a non-technical CEO of a $10M to $100M company. Each one should help them spot one problem and take the first move, and give them a reason to book a call.

## Steps

1. Pick the wall it belongs to (`data/walls.yaml`): duct-tape systems, the hero problem, AI without a plan, the diligence gap, or the empty chair. One article, one problem.
2. Run `grill-me` with Ben until you have: the one question the article answers, a real story or example (from Ben or an approved public source), the first move, and what Ben would say on a call about it.
3. Outline: the answer in the first paragraph (so a busy CEO and an AI assistant both get it), the signs, why it breaks past $10M, the first move, and a closing line pointing to the intro call.
4. Draft in Ben's voice: plain words, short sentences, the reader as subject, business terms (margin, speed, risk, valuation) over technical ones. No em dashes. No invented statistics, clients or quotes.
5. Save as `content/insights/<slug>.md` with `title`, `description` (under 155 characters) and `draft: true` until Ben approves.
6. Run `claim-check` and `/critique` before Ben publishes. If the post is Ben's first, also remove Insights' "first articles are on their way" message.
