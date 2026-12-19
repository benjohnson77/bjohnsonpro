# Copy review: buyer-critic loop (Dec 19, 2026)

The site copy was reviewed with the adversarial (critic) pattern: separate AI critics that had not seen the copy being written read it cold and tried to break it. The result is the home page on branch `copy/buyer-critic-v2`.

## The critic

A non-technical CEO of a $25M, 120-person private company, not planning to sell, burned once by a consultant who left a slide deck. Question: "Would I book the call?" The persona now lives in `.claude/agents/buyer-critic.md`. A second critic, `copy-critic`, reviews with copy diagnosis (positioning, message order, wording) and StoryBrand SB7.

## Scores over time

| Version | Verdict |
|---|---|
| Original home page | Maybe, 35% |
| v2 (plan, terms, proof, Particle41 optional) | Maybe leaning yes, 65% |
| Hero round 1 (25 options) | Best 8/10 |
| Hero round 2 (8 refinements) | 9/10 from the same critic, but only 7 to 8 from a fresh critic (drift) |
| Hero rounds 3 and 4 (fresh critic each round) | 8/10 |
| Final hero (fresh critic) | 9/10: "Yes, it's a genuine 9. I would click the button." |
| Blind test vs 10 competitors | 1st place, 9/10 (next best: Leanware 8, Reyem Tech 7) |

Lesson: a critic that watches the drafts evolve drifts upward. Use a new subagent for every scoring round.

## What the critics found in the original site

Fatal:
1. No client proof. Every proof point was Ben's career, not a client result.
2. Particle41 read as a conflict of interest (the advisor also sells the engineers).
3. No shape to the engagement: no price, no time commitment, no way out. "For as much time as you need" was not believable.

Fixable:
- "2 exits" didn't hold up under scrutiny (Dockworks role, Legalinc then four years as an employee).
- Particle41's size and track record were never stated.
- "From booking engines to AI" with no AI result in the timeline.
- The home page told Ben's story, podcast and studio before any client result; five competing calls to action.
- Empty Insights page; "Powerful" read as ego.
- `content/_index.html` held an old résumé with typos (deleted on this branch).

StoryBrand audit: Ben was positioned as the hero, not the guide. Plan, success picture and identity transformation were missing; the internal problem and stakes lived only on the Wall page; no one-liner existed; the grunt test was a partial pass.

## Decisions Ben made

- Plan: assessment, then workshop, then engagement. Assessment $7,500 to $15,000, fixed and agreed up front, report kept, fee credited.
- Terms: weekly leadership slot, same-business-day replies, month to month after 90 days, 30 days' notice.
- Price framing: compared with a full-time hire.
- Particle41 is optional, and "advice plus A-players you can trust" is the selling point.
- Exits: five companies Ben was on the founding or early team of were acquired (OneTravel, Travel Ad Network, Arrivalist, Legalinc, Dockworks), plus the LegalZoom IPO. Worded as "founding or early team" because two deals closed after Ben left.
- Case study: Optic Systems (approved). AI proof: Particle41's own agents cut annual vendor spend by more than $100,000.
- Headline direction: rejected sale-focused lines ("Run your company like someone's about to buy it") and psychologically complex ones.

## Final hero

> **Your technology plan needs an owner. It shouldn't be you.**
>
> Your lead developer keeps the lights on. Your board wants an AI plan. You're deciding technology at 11pm. I'll own it with your team, not around them, and answer to you. In 2 to 3 weeks you get a written 90-day plan your team can run, and I stay to lead it. Fixed price, $7,500 to $15,000, agreed up front.

Why it works: it names the buyer's week (not Ben's résumé), answers the fear about the long-tenured developer, and gives a bounded, priced first step with something they keep. "And I stay to lead it" was borrowed from competitors after the blind test, to answer "does he leave after the plan?"

## Competitor heroes (blind test, Dec 2026)

Leanware (8): named person, published monthly price, meet before committing. Reyem Tech (7): names the owner's pain. Eric Brown (6), Kompella (5), Develomentor (5), fractionalcto.com.ar (4), metaCTO (3), Continuum (3), TechCXO (2), Thomas Prommer (1). Most competitors describe the category ("tech leadership"); the buyer skipped those.

## Changes on this branch

- `layouts/home.html`: new hero; one primary CTA; Wall intro rewritten with the internal problem and stakes; "How we'll work" (3 steps, terms, full-time comparison, Particle41 optional); Proof (Optic, own AI); "What we work toward"; About rewritten with the five acquisitions; podcast and Venture Studio removed from the home page (still in the menu).
- `data/stats.yaml`: proof strip now 100+ products, 25+ years, 2 to 3 weeks to a plan, $10M to $100M. Acquisitions moved out of the strip (fresh critics read them as aimed at sellers).
- `data/timeline.yaml`, `layouts/about.html`: exit badges for OneTravel and Travel Ad Network; Arrivalist as founding team (acquired by AirDNA, 2023).
- `layouts/_partials/cta.html`: dropped "You'll leave knowing your first move" (read as a smooth-talker line).
- Deleted `content/_index.html` (old résumé).
- Added `CLAUDE.md`, `.claude/agents/buyer-critic.md`, `.claude/agents/copy-critic.md`, `.claude/commands/critique.md`, `docs/copy-review/facts.md`.

## Open items (in priority order)

1. Monthly engagement price ("from $X a month"). The buyer's biggest remaining question, and Leanware publishes theirs.
2. One story where Ben was the fractional CTO, not the team building. Bizee is the best candidate: needs a client quote and ideally a CEO reference.
3. OneTravel acquirer and year (the About timeline marks it as an exit).
4. What moves an assessment from $7,500 to $15,000 (the buyer will ask on the call).
5. "Meet before you commit" line, borrowed from Leanware.
6. Turn the five Wall sign lists into a self-scoring Wall check (transitional call to action for buyers not ready to book).
7. Healthcare AI case (Agilitas): needs approval and a result.
8. Hide Insights from the menu until it has articles. Reconsider "Loving. Disciplined. Powerful." on About.
9. Confirm the Particle41 second-quote promise before it ships.
10. Run `/critique` on the About and Wall pages (not yet re-reviewed).

## Project skills added (Dec 19, 2026)

Added to `.claude/skills/` so Claude Code works the same way on this repo:

- `grill-me`: one-question-at-a-time interview before any new copy (adapted from Matt Pocock's MIT skill).
- `claim-check`: every claim against `facts.md`; flags stretched, unapproved or conflicting claims.
- `page-cro`: conversion review focused on booked intro calls.
- `seo-audit`: technical, on-page and AI-search audit of the built Hugo site.
- `case-study`: turns approved client material into proof, following the confidentiality rule.
- `insight-post`: plans and drafts Insights articles around the $10M Wall.
- `pre-publish`: build, copy rules, claims, placeholders, links, mobile and critic score before shipping.

These are written for this site rather than copied from public collections. If Ben wants the general-purpose originals too, he can install them himself in Claude Code (for example, `claude plugin install mattpocock-skills@claude-plugins-official`, or Corey Haines' marketingskills collection for copywriting, CRO and SEO).

Known issues for `seo-audit` to pick up: `config/production/config.yaml` uses `http://` rather than `https://` for `baseURL`, and the headshot and family photo are still placeholders.

## Third-party skills added (Dec 19, 2026)

Searched GitHub for skills covering Hugo, marketing pages, design, the critic pattern and StoryBrand. Added after reading them (copied unchanged, licenses kept, `evals/` removed):

- From coreyhaines31/marketingskills (MIT, the most-installed marketing skill collection): `product-marketing`, `copywriting`, `copy-editing`, `cro`, `seo-audit`, `schema`, `marketing-council` (a simulated board of marketers with a required dissenter, which fits the critic pattern).
- From vjanma/storybrand (Apache-2.0): `storybrand` (SB7 with the StoryBrand 2.0 updates, BrandScript, one-liner, audit mode).
- From anthropics/skills (Apache-2.0): `frontend-design`.

Written for this project: `hugo-site` (where copy lives, build gotchas) and `hugo-seo` (was `seo-audit`, renamed to avoid clashing with the general skill). Also drafted `.agents/product-marketing.md`, the context file the general skills read; Ben should review it with the `product-marketing` skill.

Looked at and skipped: gauntlet-loop (a game-building critic loop), no-slop-ui, ship-site and hugo-landing-skill (they include scripts or scaffold new sites, and the project skills already cover them), and a second StoryBrand skill (vjanma's is more complete). Matt Pocock's grill-me delegates to his `grilling` skill; this project keeps its own adapted `grill-me`.
