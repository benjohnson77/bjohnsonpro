# DESIGN.md: bjohnson.pro

Personal site of Ben Johnson, fractional CTO and advisor to CEOs of $10M to $100M companies.
**Direction:** dark modern, calm and senior. It should feel like a trusted operator, not a startup launch page.
The site is dark only (there is no light mode). All values live as CSS variables in `static/css/site.css`; pages use the variable names, never raw values.

## Color

| Token | Value | Role |
|---|---|---|
| `--bg` | `#0B0D10` | Page background |
| `--surface` | `#12151A` | Raised sections, cards, the timeline |
| `--surface-2` | `#1A1E25` | Hover states, inputs, inset panels |
| `--border` | `#262B33` | Dividers and card borders (we use borders, not shadows) |
| `--text` | `#ECEEF1` | Headings and body text (17:1 on `--bg`) |
| `--text-muted` | `#A3A9B3` | Subheads, captions, secondary copy (8.4:1) |
| `--text-subtle` | `#7A818C` | Metadata, labels, footer (4.9:1) |
| `--primary` | `#F2B544` | The only brand color: buttons, links, numerals, focus rings (10.9:1) |
| `--primary-hover` | `#F7C76A` | Hover state for primary |
| `--on-primary` | `#14110A` | Text on primary buttons |
| `--success` / `--warning` / `--error` | `#4ADE80` / `#FBBF24` / `#F87171` | Status only (forms, notices) |

Why amber: it's warm (family, people-first), reads clearly on near-black, and keeps Ben's personal brand separate from Particle41's cyan. There's no second accent and no gradients.

## Typography

- **Headings:** Inter Tight, weight 600, tracking -0.02em.
- **Body:** Inter, weight 400 / 500 / 600.
- Loaded from Google Fonts with `display=swap`; fallback `system-ui, sans-serif`.

| Token | Size | Line height | Use |
|---|---|---|---|
| `--fs-display` | clamp(2.5rem, 5vw + 1rem, 4.25rem) | 1.05 | Home hero headline |
| `--fs-h1` | clamp(2.25rem, 3vw + 1rem, 3.25rem) | 1.1 | Page titles |
| `--fs-h2` | clamp(1.75rem, 2vw + 1rem, 2.25rem) | 1.15 | Section headings |
| `--fs-h3` | 1.375rem | 1.3 | Wall titles, card titles |
| `--fs-lead` | 1.25rem | 1.55 | Subheads and intros |
| `--fs-body` | 1.0625rem (17px) | 1.65 | Body text |
| `--fs-small` | 0.9375rem | 1.5 | Captions and metadata |
| `--fs-eyebrow` | 0.8125rem, uppercase, tracking 0.12em | 1.4 | Section eyebrows |

Running text is capped at `--measure: 68ch`.

## Spacing

8-based scale: `--s-1` 4px, `--s-2` 8px, `--s-3` 12px, `--s-4` 16px, `--s-5` 24px, `--s-6` 32px, `--s-7` 48px, `--s-8` 64px, `--s-9` 96px, `--s-10` 128px.
- Content width: `--container: 1120px`, with 24px side padding (16px below 480px).
- Section spacing: `--s-9` on desktop, `--s-8` on mobile.

## Shape and depth

- Radius: `--r-sm` 6px (buttons, inputs, tags) and `--r-md` 12px (cards, photos, panels).
- Depth comes from `--surface` steps and 1px `--border` lines. There are no drop shadows and no glassmorphism.

## Components

- **Primary button:** `--primary` background, `--on-primary` text, 600 weight, 14px/22px padding, `--r-sm`. On hover it uses `--primary-hover`. On focus it gets a 2px `--primary` outline, offset 3px. One primary button per screen.
- **Secondary button:** transparent background, 1px `--border`, `--text` label; on hover the border turns `--text-muted`.
- **Quiet link:** `--primary` text with an arrow (→) and no underline; it underlines on hover and focus.
- **Inline links:** `--text`, with a 1px `--primary` underline offset 3px.
- **Navigation:** sticky, `--bg` at 92% opacity with a bottom border. Name on the left, links on the right, and "Book a call" as the primary button. Below 960px it collapses into a disclosure menu.
- **Wall list:** a numbered list in large `--primary` numerals, not identical cards. Each row has a title, a one-liner and "You'll recognize it if" checks.
- **Timeline:** a vertical rule on `--surface`, with the year in `--text-subtle` and the company in `--text`.
- **Stat strip:** three or four facts in a row, with large numbers in `--text` and labels in `--text-subtle`. Only real, sourced numbers.
- **Footer:** `--surface`, with the name, a short line, nav, LinkedIn, and © year.
- **Skip link:** first focusable element; visible on focus.

## Imagery and icons

- Real photos of Ben only: a headshot in the hero, candids on About and Speaking. Corners use `--r-md`, and photos get a subtle desaturation (`filter: saturate(0.9)`).
- Until real photos arrive, `static/img/placeholder-*.svg` files stand in. They're labeled so nobody mistakes them for final art.
- Icons: none by default. Numerals and typography carry the hierarchy. If one is needed, use an inline 1.5px-stroke SVG.
- No stock photos, no emoji, no illustrations, no gradient text.

## Not based on real examples

UXKIN wasn't connected, so this direction comes from the competitor research in this project (Amazing CTO, Vincent Schmalbach, April Dunford, Scaling Up, Dan Martell, lethain.com), Ben's choice of "dark modern", and the rules above. None of it comes from a design library.
