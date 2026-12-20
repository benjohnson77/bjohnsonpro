# DESIGN.md: bjohnson.pro

Personal site of Ben Johnson, fractional CTO and advisor to CEOs of $10M to $100M companies.
**Direction:** dark technical, restrained. The vocabulary of a well-built engineering product (a framed layout, hairline structure, panels, a mono face for data), used with the calm of a senior operator. It must not read as a startup launch page: no glows, no gradient text, no animated backgrounds, one accent.
The site is dark only (there is no light mode). All values live as CSS variables in `static/css/site.css`; pages use the variable names, never raw values.

`site.css` is ordered in layers: 1 tokens, 2 base, 3 layout, 4 components, 5 page-specific, 6 utilities, 7 responsive. Add new rules to the right layer, not to the end of the file.

## Color

| Token | Value | Role |
|---|---|---|
| `--bg` | `#0A0B0D` | Page background |
| `--surface` | `#111317` | Alternate sections, panels on `--bg` |
| `--surface-2` | `#171A1F` | Hover states, nav pills, secondary buttons |
| `--border` | `#23272E` | Hairlines, panel borders, section dividers, the frame rails |
| `--border-strong` | `#343A44` | Button outlines, timeline rule, check boxes |
| `--grid` | `rgba(255,255,255,.06)` | Hero dot grid only |
| `--text` | `#EDEEF0` | Headings and body text |
| `--text-muted` | `#A3A9B3` | Subheads, secondary copy |
| `--text-subtle` | `#7A818C` | Metadata, labels, footer |
| `--primary` | `#F2B544` | The only accent: buttons, links, numerals, markers, focus rings |
| `--primary-hover` | `#F7C76A` | Hover state for primary |
| `--primary-soft` | `rgba(242,181,68,.12)` | Tag backgrounds |
| `--on-primary` | `#14110A` | Text on primary buttons |

Why amber: it's warm (family, people-first), reads clearly on near-black, and keeps Ben's personal brand separate from Particle41's cyan. There's no second accent and no gradients.

## Typography

- **Sans (headings and body):** Geist, 400 / 500 / 600. Headings 600 with tight tracking (display -0.045em, h1 -0.035em, h2 -0.03em).
- **Mono:** Geist Mono, 400 / 500. Only for data and structure: numerals, eyebrows and labels, years, dates, panel headers, the footer line. Never for running text or headlines.
- Loaded from Google Fonts with `display=swap`; fallbacks `Inter, system-ui` and `ui-monospace`.
- Eyebrows and labels are sentence case, not all caps. Eyebrows carry an 8px amber square marker.

| Token | Size | Line height | Use |
|---|---|---|---|
| `--fs-display` | clamp(2.5rem, 4.6vw + 1rem, 4.5rem) | 1.02 | Home hero headline |
| `--fs-h1` | clamp(2.25rem, 3vw + 1rem, 3.375rem) | 1.08 | Page titles |
| `--fs-h2` | clamp(1.75rem, 1.8vw + 1rem, 2.375rem) | 1.15 | Section headings |
| `--fs-h3` | 1.3125rem | 1.3 | Panel and row titles |
| `--fs-lead` | 1.1875rem | 1.6 | Subheads and intros |
| `--fs-body` | 1.0625rem (17px) | 1.65 | Body text |
| `--fs-small` | 0.9375rem | 1.5 | Captions and metadata |
| `--fs-mono` | 0.8125rem | 1.4 | Mono labels, dates, years |

Running text is capped at `--measure: 66ch`.

## Layout and spacing

8-based scale: `--s-1` 4px, `--s-2` 8px, `--s-3` 12px, `--s-4` 16px, `--s-5` 24px, `--s-6` 32px, `--s-7` 48px, `--s-8` 64px, `--s-9` 96px, `--s-10` 128px.
- Content width: `--container: 1160px`, with `--gutter` 24px (16px below 480px). Content is left aligned.
- Section spacing: `--section` is `--s-9` on desktop, `--s-8` below 960px.
- **The frame (the one bold element):** from 1240px up, two fixed 1px `--border` rails mark the container edges for the whole page, and every top-level section is separated by a full-width hairline. The hero and page heroes add a 24px dot grid in `--grid` that fades out from the top left. Nothing else is decorative.

## Shape and depth

- Radius: `--r-sm` 8px (buttons, inputs), `--r-md` 12px (panels, lists, stat strip), `--r-lg` 16px (photo frames).
- Depth comes from `--bg` / `--surface` steps and 1px borders. No drop shadows, no glassmorphism except the header's blur. The primary button has a 1px inset top highlight.

## Components

- **Primary button:** `--primary` background, `--on-primary` text, 600 weight, 13px/20px padding, `--r-sm`. One primary button per screen.
- **Secondary button:** `--surface-2` background, 1px `--border-strong`; on hover the border turns `--text-subtle`.
- **Quiet link:** `--primary` text, no underline; underlines on hover.
- **Inline links:** `--text`, with a 1px `--primary` underline offset 3px.
- **Navigation:** sticky, 64px, `--bg` at 82% with blur and a bottom hairline. Amber square + name on the left; links as small pills (current page gets `--surface-2`); "Book an intro call" as the primary button. Below 960px it collapses into a disclosure menu.
- **Eyebrow:** mono, sentence case, `--text-muted`, amber square marker.
- **Panel** (class `.card`): 1px border, `--r-md`, background one step off the section's. The first `.numeral` becomes a mono header strip with a hairline under it. Further paragraphs are split by a dashed hairline.
- **Stat strip:** a single bordered panel split into cells by hairlines. Large sans values, small subtle labels. Only real, sourced numbers.
- **Wall list:** a bordered table of rows, mono amber numerals, the whole row is the link target and highlights on hover. Numerals are fine here because the walls are referred to as "five".
- **First move:** a small panel with an amber mono header strip.
- **Checks:** square boxes in `--surface-2` with an amber tick.
- **Quote:** a `--surface` panel with a 2px amber left edge; the quote in `--text` at 19px, attribution small and muted.
- **Timeline:** `--border-strong` vertical rule, square nodes (amber for exits), mono years, dashed hairlines between entries.
- **Photo frame:** the photo sits inside a `--surface` frame with 8px padding and `--r-lg`.
- **Footer:** `--bg`, amber square + name, nav, links, and a mono © line.
- **Skip link:** first focusable element; visible on focus.

## Motion

Only in answer to the reader: color and border transitions of 150ms on hover. No entrance animations. `prefers-reduced-motion` turns transitions off.

## Imagery and icons

- Real photos of Ben only. Photos get `filter: saturate(0.9)` and the photo frame.
- Until real photos arrive, `static/img/placeholder-*.svg` files stand in. They're labeled so nobody mistakes them for final art.
- Icons: none by default. Squares, numerals and type carry the hierarchy. If one is needed, use an inline 1.5px-stroke SVG.
- No stock photos, no emoji, no illustrations, no gradient text.

## History

- Dec 2026: moved from "dark modern" (Inter / Inter Tight, borders-only cards) to "dark technical" at Ben's choice. Kept the near-black base, amber and the no-gradient rule; added Geist / Geist Mono, the frame, panels and the hero dot grid. Copy did not change.
