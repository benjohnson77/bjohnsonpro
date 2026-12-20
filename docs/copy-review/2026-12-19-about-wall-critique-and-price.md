# About and $10M Wall critique, monthly price decision (Dec 19, 2026)

## Monthly price (grill-me with Ben)

1. Publish a "from $X a month" floor? **No.** The number is discussed on the call. (Pushback recorded: "a fraction of that" stays vague, and critics will keep flagging price.)
2. When does the client get the price? **In writing with the assessment report**, before committing to the engagement.
3. Is it locked? **Yes, for the first 90 days.**
4. After 90 days? **30 days' notice before any price change**, matching the client's 30 days' notice to leave.

Added to `facts.md` (Offer). Proposed home-page line for "How we'll work", replacing "You get senior ownership of the plan for a fraction of that" (not yet applied, needs Ben's go-ahead and `/critique`):

> You get the monthly price in writing with your assessment report, before you commit. It's locked for the first 90 days, and after that I give you 30 days' notice before any change.

Still open: what moves an assessment from $7,500 to $15,000.

## Critique: fresh critics, one per page and role

| Page | buyer-critic | copy-critic |
|---|---|---|
| About | 6/10, Maybe | Ben is the hero; grunt test fails |
| $10M Wall | 6/10, Maybe | Strong diagnosis; no plan, price or proof |

### Shared findings (both pages)

- **Fatal, rule breaks:** sale framing returns ("Build what someone else wants to own", "sellable", "valuation", "The diligence gap", "questions a buyer would ask", five Exit badges on About).
- **Fatal, claims not in facts.md:**
  - About: "launched all three in under a year" (OneTravel), "a decade in New York ad tech" (timeline shows about 7 years), Legalinc partners (Stripe Atlas, Yahoo Small Business, Amazon), "four years leading engineering" (LegalZoom), "98% accuracy", "100+ marine businesses in two years" (Dockworks), "70%" and "10x" (InvestingChannel), "$750K" and "60 countries" (Savoya), "2 hours to 15 minutes" (Experian), BookShout and IntelliCentrics, Colorado School of Mines, "Today it helps companies scale from $10M to $100M".
  - Wall: "I've spent 25 years building and scaling companies. Every one of them hit some version of this wall", "The ones that got through didn't spend more on technology", "Ship one working thing in 30 to 60 days".
- **Fatal, About:** placeholder headshot and family photo.
- **Fixable:** neither page shows the plan (assessment, workshop, engagement) or the first-step price; approved proof (Optic quote, $100K AI vendor spend) unused; Particle41 conflict raised on About and never answered; "25 years, from booking engines to AI" with no AI on the timeline; "Loving. Disciplined. Powerful." and "No victim stories"; Wall threshold "If it's two or more, the wall is already costing you"; header button says "Book a call", not "Book an intro call".
- **Ben's call, not a rule:** the children's names and ages on About.

### Ranked fixes

1. Add a "How we'll work" block to both pages (approved facts only, plus the new price line).
2. Remove the sale frame (Wall 4 becomes "The proof gap"; About belief rewritten; Exit badges reduced to one prose line).
3. Confirm or cut every claim listed above.
4. Rewrite the About hero around the buyer and the category (needs 9/10 from a fresh buyer-critic). Answer the Particle41 question with the second-quote promise once Ben confirms it.
5. Add Optic and the AI result as proof; change the header label to "Book an intro call".

## Facts Ben needs to supply

- Confirmation or source for each About timeline number above, and the Wall intro claims.
- OneTravel acquirer and year.
- Sign-off on the Particle41 second-quote promise.
- Real photos.
- What moves an assessment from $7,500 to $15,000.

## Pre-publish (Dec 19, 2026)

| Check | Result |
|---|---|
| Build | Pass on Hugo 0.172.4 (fails on 0.152). 9 pages. |
| Em dashes | Pass (source and built HTML). |
| Placeholders | **Fail**: headshot, family and speaking images on Home, About, Speaking. |
| Claims | **Fail**: unapproved claims on About and Wall (listed above). |
| Consistency | **Fail**: OneTravel Exit badge implies an unconfirmed acquisition. |
| Links | Pass: internal links resolve, Calendly set, no localhost. Production `baseURL` is still `http://`. |
| Critic | Done: About and Wall 6/10 (fresh buyer-critics). |
| Mobile (390px) | Home pass (headline and button above the fold, no overflow). About: button at 1009px, below the fold behind the photo. Wall: first "Book an intro call" at about 6150px. No horizontal overflow anywhere. |
| Log | This file. |

Verdict: not ready to merge.

## Fixes and re-score (Dec 19, 2026, same day)

Copy changed on About, the Wall, the shared "How we'll work" section (now `layouts/_partials/plan.html`, used on Home, About and Wall), `data/walls.yaml`, `data/timeline.yaml` and the header button. Not committed.

What changed:
- Plan, terms and price now on all three pages. "A fraction of that" replaced with: the monthly price is discussed on the intro call and comes in writing with the assessment report, locked 90 days, then 30 days' notice. Heading "A small first step" became "A fixed-price first step". "Including at companies I helped build that were later acquired" cut (not in facts.md).
- Wall: intro names the category and approved CTO roles (Legalinc, Dockworks); button near the top; "The diligence gap" became "The proof gap" (customers and lenders, no buyers or investors; concrete first move); Legalinc sale lesson cut; "30 to 60 days" and the "two or more" threshold cut; $100K AI proof under Wall 3; Optic quote before the plan; Wall 5 first move bridges to a fractional CTO; nav buttons became text links.
- About: new hero (below); unapproved numbers and partner names cut from story and timeline; "a decade" removed; sale belief and "valuation" removed; Exit badges replaced by the approved five-acquisitions line; plan moved up after the story; "Loving. Disciplined. Powerful." became "What working with me is like." with plain behaviors (Ben to approve); headshot below the text on mobile.
- Header button now reads "Book an intro call".

### Scores (fresh buyer-critic each round)

| Page | Before | After |
|---|---|---|
| $10M Wall | 6 | 7 |
| About | 6 | 7 |

About hero loop (fresh critic each round): round 1 best 8 ("Your technology plan needs an owner who answers to you", rewrite), round 2 best 7, round 3 best 7, round 4 best 8, round 5 best 7. Shipped draft (8/10, below the 9 gate):

> **You're the CTO by default. Hand it to someone who answers to you.**
> I'm a fractional CTO for founders of $10M to $100M companies. In 2 to 3 weeks you get a written 90-day plan your team can run, for a fixed price of $7,500 to $15,000 agreed up front. Then I own it with your developers, not around them: a weekly slot with your leadership team and same-business-day replies, month to month after the first 90 days, so I'm still here after the plan is written.

Every round named the same blocker: no proof of Ben as a client's CTO (only Particle41 delivery at Optic). The hero can't reach 9 on copy alone.

### What still blocks 9 and the merge (needs Ben)

1. A Ben-as-CTO story: Bizee client quote, or Ben's personal role at Optic.
2. Capacity: how many fractional clients at once, and who covers when Ben is out.
3. Whether the intro call ends with a monthly figure or range, and whether the first 90 days are a commitment (and what leaving early costs).
4. Timeline titles and dates from LinkedIn (Experian, OneTravel, Travel Ad Network scope, InvestingChannel, Savoya, LegalZoom title, Dockworks dates, BookShout, IntelliCentrics, Colorado School of Mines): confirm into facts.md or cut.
5. "30 minutes on Zoom. No pitch deck." and the workshop's "who does what, by when".
6. Family names, ages and the faith line: keep public?
7. Real photos; OneTravel acquirer and year; production `baseURL` to https.
