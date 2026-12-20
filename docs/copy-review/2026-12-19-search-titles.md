# Search-result titles (Dec 19, 2026)

Page titles show as the blue link in Google, so they were treated as headlines: options scored by a fresh `buyer-critic` each round (searcher persona: a $25M CEO who typed "fractional CTO"). Titles are set with `seoTitle` in front matter (`layouts/baseof.html`). The pages' visible headings are unchanged.

## Inner pages (applied in the working tree, not committed)

| Page | Was | Now | Critic |
|---|---|---|---|
| About | About \| Ben Johnson (3) | Ben Johnson: Fractional CTO, Building Software Since 1998 | 8 |
| $10M Wall | The $10M Wall \| Ben Johnson (4) | Why Companies Stall Past $10M: 5 Things That Break | 8+ (critic's own refinement of an 8) |
| Insights | Insights \| Ben Johnson (2) | Technology, Teams and AI for $10M to $100M Founders | 7 |
| Podcast | Podcast \| Ben Johnson (2) | Particle Accelerator: Founder Conversations with Ben Johnson | 7 |
| Speaking | Speaking \| Ben Johnson (2) | Ben Johnson, Speaker on Scaling Technology Past $10M | 7 |
| Venture Studio | Venture Studio Light \| Ben Johnson (3) | Venture Studio Light: For Founders Building from Zero | 7 |

Also shortened the Speaking meta description from 162 to 145 characters (same meaning).

## Home page: not changed, did not reach 9

| Round (fresh critic) | Best | Score |
|---|---|---|
| 1 | Fractional CTO for $10M to $100M Companies \| Ben Johnson | 8 |
| 2 | Fractional CTO for $10M to $100M Private Companies | 7 (same round-1 winner scored 6) |
| 3 | Fractional CTO for Private Companies Past $10M \| 25+ Years | 7 |
| 4 | Stop Being the CTO by Default \| Fractional CTO, Ben Johnson | 8 |

What the critics agreed on:
- Category titles ("Fractional CTO for $10M to $100M") blend in with ten firms saying the same thing. A named person plus the buyer's situation stands out.
- "Private" helps: it signals this isn't about selling. "25+ Years" is résumé, every competitor can say it.
- Ad-style and slogan titles ("Hire a Fractional One", "Own the plan", "Free Assessment") cost trust.
- The blocker for a 9 is the home meta description (`site.Params.description`): "ready for the next stage" read as consultant-speak, and "AI plans" as a buzzword. It also repeats the size band, so titles that use it waste space.

Next step (needs Ben): rewrite the home meta description in the buyer's words, then rescore the round-4 shape (situation, "Fractional CTO", Ben's name, under about 55 characters) together with it.

## Home page: applied (round 5, Ben accepted 8/10)

Ben accepted 8/10 for the home title on Dec 19, 2026, in place of the usual 9 for headlines. Round 5 scored titles and descriptions as a pair with a fresh critic, after giving the home page its own description in `content/_index.md` (the site-wide `site.Params.description` is unchanged and still used by schema and llms.txt).

- Title: "Stop Being the CTO by Default | Fractional CTO"
- Description: "One person holds the keys, and your board wants an AI plan. I'll own the plan with your team and report to you every week. Free 3-week assessment."
- Pair score: 8. Description alone: 8 ("the only line on that results page that describes my actual situation").

Every phrase comes from approved copy: the Empty Chair wall ("CTO by default"), the Hero Problem wall ("One person holds the keys"), the hero (board's AI plan, own the plan with your team, report every week, free 3-week assessment).

What would reach 9, per the critic: say what the buyer has after the three weeks, beyond "a report". `facts.md` only approves "a written report" for the assessment, so naming more needs Ben. "Free" with nothing attached reads as "what's the catch".

## Home description, round 6 (after Ben confirmed what the assessment report contains)

Ben confirmed (Dec 19, 2026) that the assessment report ranks the client's top technology risks and comes with the monthly price in writing. A fresh critic scored four descriptions with the title "Stop Being the CTO by Default | Fractional CTO". The winner was the one with "your top risks, ranked, and a price" (8): "the only option where I know what I walk away with." Its weakness: "a price" for what? Applied that one, with "a monthly price" so it reads as the ongoing work, not a project quote (156 characters):

"One person holds the keys, and your board wants an AI plan. I'll own the plan with your team. Free 3-week assessment: top risks ranked, and a monthly price."

Still 8 (accepted by Ben). What still stops a 9: the description doesn't say "so you stop being the CTO" outright, and "own the plan" could say more about what happens week to week.
