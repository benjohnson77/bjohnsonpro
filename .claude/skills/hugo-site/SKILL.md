---
name: hugo-site
description: How the bjohnson.pro Hugo site is built and where each piece of copy lives (layouts, data files, content, config). Use before editing any page, adding a page or section, changing navigation, or when a Hugo build fails.
---

# Working in the bjohnson.pro Hugo site

## Where copy lives

Most visible copy is hard-coded in templates, not in Markdown. Change it where it lives:

| What | File |
|---|---|
| Home page sections and hero | `layouts/home.html` |
| Proof strip under the hero | `data/stats.yaml` |
| The five $10M Wall problems (home summary and the full Wall page) | `data/walls.yaml` |
| Career timeline and exit badges (About) | `data/timeline.yaml` |
| Family names and ages (About) | `data/family.yaml` |
| About, Wall, Venture Studio, Speaking, Podcast pages | `layouts/about.html`, `wall.html`, `venture.html`, `speaking.html`, `podcast.html` |
| Page titles and meta descriptions | front matter in `content/*.md` |
| Closing call to action | `layouts/_partials/cta.html` (heading and body passed in per page) |
| Header, footer, menu | `layouts/_partials/header.html`, `footer.html`, menu in `config/_default/config.yaml` |
| Site-wide settings (Calendly link, CTA label, call length, podcast feed, default description) | `params` in `config/_default/config.yaml` |
| Production URL | `config/production/config.yaml` |
| Design tokens and components | `static/css/site.css`, documented in `DESIGN.md` |

Insights articles go in `content/insights/<slug>.md` (see the `insight-post` skill).

## Rules

- Follow `DESIGN.md`: use the CSS variables and existing classes (`section`, `section--surface`, `container`, `cards`, `card`, `prose`, `split`, `eyebrow`, `lead`, `measure`, `stats`). Don't add raw colors, new fonts or a second accent.
- Keep one primary button per section, using `site.Params.ctaLabel` and `site.Params.calendly`.
- Never hard-code a fact in two places when a data file exists for it. Facts must be in `docs/copy-review/facts.md`.
- `content/_index.md` is the home page's content file; don't add a second `_index` file for the same page.

## Build and preview

- Use a recent Hugo (extended). The templates use `site.Language.Locale`, which Hugo 0.152 doesn't support; 0.160 builds cleanly.
- Preview: `hugo server`. Production build: `hugo --destination public` (what `.github/workflows/build-and-push.yml` runs before building the nginx Docker image).
- The podcast episode list loads from the Buzzsprout feed at build time; if the network blocks it, the page shows a fallback message instead of failing.
- After any layout change, check the home page at desktop width and at 390px wide.

## Before shipping

Run the `pre-publish` skill.
