---
name: pre-publish
description: Final checklist before bjohnson.pro changes are merged or deployed: Hugo build, copy rules, claims, placeholders, links, mobile and critic score. Use before merging a copy branch, deploying, or when Ben asks "is this ready to ship?".
---

# Pre-publish check

Run every step and report pass or fail for each. Don't merge, push or deploy; tell Ben what's ready and let him ship.

1. **Build.** `hugo --destination public` completes with no errors (a recent Hugo; 0.152 fails on `site.Language.Locale`).
2. **Em dashes.** None in visible copy: `grep -rn "—" layouts content data` (and in `public/` after the build).
3. **Placeholders.** No "Placeholder", "TODO", "$X", "lorem" or placeholder images left on pages that ship. List any that remain (the headshot and family photo are placeholders today).
4. **Claims.** Run `claim-check` on everything changed since `origin/main`. No unapproved claims ship.
5. **Consistency.** The home page, About timeline and footer agree on Ben's exits, roles and the offer.
6. **Links.** Internal links resolve; the Calendly link and `site.Params` links are set; no links point to localhost.
7. **Critic.** If visible copy changed, `/critique` has run and the latest score is recorded in `docs/copy-review/`. Hero changes need 9/10 or better from a fresh `buyer-critic`.
8. **Mobile.** At 390px wide, the hero headline and the "Book an intro call" button are visible without scrolling, and nothing overflows.
9. **Log.** The review doc in `docs/copy-review/` lists what changed and what is still open.
