---
name: hugo-seo
description: Site-specific SEO and AI-search checks for the bjohnson.pro Hugo build (baseURL, sitemap, meta, schema, placeholders). Run with the general seo-audit and schema skills. Use when Ben asks about SEO, search visibility, being cited by AI assistants, meta tags, schema, or before launching a new page.
---

# SEO and AI-search audit

Audit the built site, not only the templates. Build first with `hugo --destination public` (needs a recent Hugo; 0.152 fails on `site.Language.Locale`) and inspect the HTML in `public/`.

## Technical

- `config/production/config.yaml` `baseURL`: must be `https://` and match the live domain. Canonical and Open Graph URLs come from it.
- `robots.txt` (enableRobotsTXT) and `sitemap.xml` exist and list every public page. Drafts and `docs/` are not published.
- Every page returns a unique `<title>` and meta description (`description` in front matter, falling back to `site.Params.description`). Flag duplicates and descriptions over about 155 characters.
- Open Graph and Twitter tags on every page, including an `og:image` (the site has placeholder images today: flag them).
- Structured data in `layouts/baseof.html`: a `Person` for Ben and a `ProfessionalService` (fractional CTO) with areaServed, and `FAQPage` only where a real FAQ exists. Validate the JSON.
- Images have `alt`, width and height; no broken internal links.

## On-page

- One `h1` per page, and headings that describe the content (the skim test).
- The terms a buyer would search are present in plain words: "fractional CTO", "Frisco" / "Dallas", "CTO for $10M company", "technology assessment", "AI plan". Never stuff keywords; the copy rules in `CLAUDE.md` win.
- Internal links: the home page, the $10M Wall page and Insights articles link to each other.

## AI search (GEO/AEO)

- Each page answers one question clearly in its first paragraph, so an AI assistant can quote it.
- Facts are stated consistently across pages (name, location, offer, price range), matching `docs/copy-review/facts.md`.
- The $10M Wall works as a citable framework: give each wall a clear definition sentence.

## Output

Findings ranked by impact, each with the file to change and the fix. Don't change copy meaning while fixing SEO; if a fix changes visible copy, run `/critique` on it.
