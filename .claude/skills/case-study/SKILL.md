---
name: case-study
description: Turn approved client material into a short case study for bjohnson.pro (card on the home page or a full page). Use when Ben has a client story, quote or result to add as proof.
---

# Case study

Proof is what the buyer-critic asks for most: one company like theirs, what was broken, what Ben did, and one number that changed, ideally where Ben was the fractional CTO (not only his team building).

## Rules

- Ben's confidentiality rule: use only what the client said publicly (for example, on the Particle Accelerator podcast) or has approved in writing. No internal emails, meeting notes, numbers, stack, customers or integrations unless public.
- Never invent or round up a result. Use the client's own words for the result where possible.
- Name the client only with approval. Otherwise use industry and size ("a $40M logistics company").
- Drafts of fuller case studies live in Ben's `CMO/Case Studies/` folder. Ask Ben before using one; check its status line for approval.

## Steps

1. Run `grill-me` with Ben if any of these are missing: client and approval, size and industry, what was broken, Ben's role (CTO or team), what changed, the number, a quote, a CEO who will take a reference call.
2. Write the card: a headline that states the result; two or three sentences (situation, what Ben did, the result); one short quote with name and title.
3. Add each new fact to `docs/copy-review/facts.md` with its source, after Ben confirms.
4. Run `claim-check`, then `/critique` on the section.
