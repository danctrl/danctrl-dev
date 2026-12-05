# Grid system

Structure comes from **columns and 1px rules**. No cards, pills, shadows,
radii or glow. Implementation: the `GRID SYSTEM` block in
`src/styles/global.css`.

## Layout

| Part | Class | Rule |
|---|---|---|
| Section | `.g` | 12 columns, 1.5rem gutter, max 64rem, 1.5rem side padding |
| Rail | `.g-rail` | cols 1–3 on `md+`, sticky, holds the section label (and at most one control). Stacks above main below `md` |
| Main | `.g-main` | cols 4–12 on `md+`, full width below |
| Row | `.g-row` | 9-column sub-grid inside main, 1px rule on top, last row also gets a bottom rule |
| Cells | `.g-c3` `.g-c6` `.g-c9` | spans of the 9-col row. Always sum to 9 on one line (3+6 or 9). Full width below `md` |

Spacing is on an 8px grid: row padding 24px, gutter 24px, section gap
`pt-20` / `pb-48` (unchanged), sub-section gap `pt-40`.

## Type (one style per role, no variants)

| Role | Class | Use |
|---|---|---|
| Section label | `.g-label` | Mono, 12px, uppercase, accent. One per section, in the rail |
| Row title | `.g-title` | Mono, 16px, semibold |
| Body | `.g-text` | 15px, muted |
| Meta | `.g-meta` | Mono, 13px, muted: dates, institution, status, stack |

## Content rules

1. **One heading per section**, the rail label. No second heading level above rows.
2. **Row title ≤ 3 words.** Company, institution or status goes in meta, not the title.
3. **Description ≤ 2 sentences (≈ 160 characters).** No marketing adjectives; say what it does or what the result was.
4. **Bullets ≤ 3 per row**, each one line of text. Prefer a number over an adjective.
5. **Lists are text, not pills.** Skills, stack and interests use `.g-list` (inline, separated by `·`). ≤ 8 items per list, most relevant first.
6. **One status marker per row** (`.g-marker` + a word: Live, GitHub). No icons next to it.
7. **Dates are meta**, mono, in the left cell (`.g-c3`), format `Mon YYYY – Mon YYYY` or `Mon YYYY – Present`.
8. **One accent use per row**: the title on hover or the marker. Accent is never used for body text.
9. **Images are optional**, 2:1, in `.g-c3`, never decorative. No image without an alt text that says what it shows.
10. **Links are underlined text** (`.g-link`) or a whole linked row (`.g-row--link`). Buttons are reserved for actions (download, submit, toggle).

## Hooks you must not break

- `.timeline-entry` and `.timeline-dot` are read by `Astronaut.astro` (the
  dot is now a `.g-marker`).
- `.project-card`, `.archive-card`, `data-status` are read by the archive
  toggle in `Projects.astro`.
- `#experience`, `#education`, `.snap-block`, `.fade-in` drive the nav and
  scroll behaviour.

## Not yet on the grid

Hero and Contact keep their own layout (headline, form). The contact card
still uses `.section-card`.
