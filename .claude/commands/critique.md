---
description: Run the buyer-critic loop on changed site copy and report what to fix
argument-hint: "[optional: file, section, or 'hero']"
---

Run the copy review loop for bjohnson.pro. Scope: $ARGUMENTS (if empty, review every visible copy change on this branch compared with `origin/main`).

1. Collect the copy. Use `git diff origin/main --stat` and read the changed files under `layouts/`, `content/` and `data/`. Turn templates into the text a visitor would read (strip HTML and Hugo template code, fill data files into the sections that render them).
2. Check every claim against `docs/copy-review/facts.md`. Flag any claim that is not there; do not send unverified claims to the critics as fact.
3. Send the copy to the `buyer-critic` agent. For a page or section rewrite, also send it to the `copy-critic` agent. Use a new subagent each time so neither critic sees earlier rounds.
4. For bigger positioning or offer questions, optionally convene `marketing-council` (3 to 5 seats, at least one dissenter) and run a `storybrand` audit (Mode C). Treat both as more critics, not as approval.
5. Triage the findings into fatal (fix before shipping), fixable, and noise (say why).
6. For hero or headline changes, loop: write 10 to 25 options, score them with a fresh `buyer-critic`, refine the top 3, and repeat with a new `buyer-critic` each round until one scores 9 or more. Report each round's top score.
7. Report back with: the critic's verdict and score, the ranked fixes, any facts Ben needs to supply, and the proposed copy. Do not commit copy changes until Ben approves them.
