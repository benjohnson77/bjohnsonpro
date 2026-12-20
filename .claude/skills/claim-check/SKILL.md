---
name: claim-check
description: Check every claim in site copy (numbers, clients, quotes, prices, exits, promises) against docs/copy-review/facts.md and flag anything unapproved or inflated. Use before committing copy, when adding proof, or when Ben asks "can we say this?".
---

# Claim check

Every claim on bjohnson.pro must be true, approved and checkable. A buyer who catches one inflated claim stops trusting the rest.

## Steps

1. Collect the copy in scope: the files Ben names, or `git diff origin/main` across `layouts/`, `content/` and `data/`.
2. List every claim: numbers, dates, prices, client names, quotes, results, exits and roles, and promises (terms, response times, guarantees).
3. For each claim, find the matching line in `docs/copy-review/facts.md` and classify it:
   - **Approved**: matches facts.md exactly.
   - **Stretched**: goes beyond what facts.md says (bigger number, broader scope, "all" where facts say "some", a role or result implied but not stated). Give the accurate version.
   - **Unapproved**: not in facts.md. Ask Ben for the source and approval; suggest removing it until then.
   - **Conflict**: contradicts another page (for example, the home page and the About timeline). Name both places.
4. Check client material against the confidentiality rule: only what the client said publicly or approved.
5. Check that promises are ones Ben has confirmed he will keep (for example, the Particle41 second-quote promise).

## Output

A table: claim (short quote), file, status, accurate wording or what is needed. Then the fixes in priority order. Don't edit files unless Ben asks. Never add a fact to facts.md without Ben's confirmation.
