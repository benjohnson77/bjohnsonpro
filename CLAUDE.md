# bjohnson.pro

Ben Johnson's personal site: fractional CTO for founders of $10M to $100M companies. Hugo site (layouts in `layouts/`, copy in `layouts/*.html`, `content/` and `data/*.yaml`). Design rules live in `DESIGN.md`.

## Who the site is for

A non-technical CEO of a $10M to $100M private company who is not necessarily selling, has been burned by a consultant before, and is deciding whether to trust Ben with scaling the company. Every line of copy is judged by whether it earns that person's trust and the booked call.

## Copy rules

- Never use em dashes. Use commas, colons, periods or parentheses.
- Never invent clients, quotes, numbers, prices, results or deadlines. Every claim must be in `docs/copy-review/facts.md`. If a claim is not there, ask Ben before using it.
- Client case studies follow Ben's confidentiality rule: only what the client has said publicly or approved.
- The founder is the hero and Ben is the guide. Lead with the buyer's situation, not Ben's résumé.
- Don't frame the offer around selling the company. Acquisitions are proof of experience, not the pitch.
- One primary call to action per section: "Book an intro call."

## Push back like the critic

Before making a copy change Ben asks for, check it against the critics' findings in `docs/copy-review/`. If the change would bring back something the buyer-critic flagged (vague promises, consultant-speak, unproven claims, a sale-focused frame, competing calls to action), say so plainly and suggest a stronger option. Ben wants the pushback, not agreement.

## Review workflow

- After any change to visible copy, run `/critique` (it uses the `buyer-critic` and `copy-critic` agents in `.claude/agents/`) and report the score and ranked fixes before committing.
- Hero and headline changes must reach 9/10 or better from a fresh `buyer-critic` (a new subagent that has not seen earlier rounds). A critic that has watched the drafts evolve tends to drift upward; don't count its score.
- Log meaningful reviews and decisions in `docs/copy-review/` (one dated file per review).

## Skills and agents in this project

| Use it when | Tool |
|---|---|
| Before writing anything new: agree the plan first | `grill-me` skill ("grill me") |
| Any visible copy change | `/critique` (runs `buyer-critic` and `copy-critic`) |
| Adding proof or asking "can we say this?" | `claim-check` skill |
| Turning a client story into proof | `case-study` skill |
| Not enough booked calls, or launching a page | `page-cro` skill |
| Search and AI-assistant visibility | `seo-audit` skill |
| Writing for Insights | `insight-post` skill |
| Before merging or deploying | `pre-publish` skill |

Default order for new work: `grill-me`, then draft, then `claim-check`, then `/critique`, then `pre-publish`.

## Open items

See the "Open items" section of the latest review in `docs/copy-review/`.
