# First Insights articles, share card, Dallas (Dec 19, 2026)

## Decisions from the grill-me interview

- "Do I need a fractional CTO?": the answer comes first; it says who doesn't need one; it explains why a senior developer isn't the right owner (small decisions build the wall); it uses the cloud-account pattern (labeled as a pattern, not a client); Optic as proof, using only the approved role wording.
- "Fractional vs full-time CTO": hire full-time when technology is the product and you need a leader in the building every day. Ben helps clients hire one when it's the right call. Either side can change involvement, and the price changes to match.
- "Have you hit the $10M Wall?": a self-check with a threshold.
- New facts confirmed by Ben: Dallas area, clients anywhere in the US, the assessment report ranks top risks and comes with the monthly price, help hiring a full-time CTO, changing involvement.
- Still assumptions (marked in facts.md): the threshold "two or more signs in one wall"; the unit of involvement (the articles now say "involvement", not "time").

## Reviews

| Article | Buyer-critic round 1 | After fixes (fresh critic) |
|---|---|---|
| Do I need a fractional CTO? | 7 | 7 |
| Fractional vs full-time CTO | 5 | 6 |
| Have you hit the $10M Wall? | 7 | 7 |

Claim-check found two fatal problems, both fixed: the Optic paragraph implied Ben was Optic's CTO, and Forte read as if it had bought this offer. Forte was removed from the fractional vs full-time article; the buyer also read it as a pitch for a dev shop, and as a contradiction (a company whose product is technology). The copy-critic's fixes were applied: the self-check now answers its title in the first paragraph, every article ends by pointing to the one intro call, stock phrases were cut, and claims not in facts.md were removed ("50 hours", "longer than they think").

What would raise the scores (needs Ben):
1. One result at Optic that can be tied to Ben's role (facts.md says not to tie the year and a half to it).
2. A published price range or starting point (Ben chose not to publish one).
3. How much of the client's team's time the assessment takes (not published; discussed on the call).
4. The closing paragraph is the same in all three articles; the critic read it as templated.

All three are `draft: true` and don't appear in the production build.

## Also in this change

- Share card `static/img/og-card.jpg` (1200x630, approved hero), source in `docs/og-card/`. `og:image` and `twitter:card summary_large_image` now use it.
- Footer, llms.txt and schema: "Frisco, Texas, in the Dallas area", and clients across the US.
- Home meta description now names what the assessment gives: "top risks ranked, and a monthly price" (8/10, see 2026-12-19-search-titles.md).
- BlogPosting schema and Home > Insights > article breadcrumbs for Insights articles; og:type article.
