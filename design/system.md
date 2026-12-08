# Design system v9, in text

A reading aid for the Figma page "Design system · v9". Figma is the source of truth: if this file and Figma disagree, Figma wins. Values were read from the file on 8 December 2026.

The tokens here are **not in the code yet**. `tokens/` and `src/styles/global.css` still hold the earlier system.

## Colour

Two layers. Primitives are raw colours. Theme tokens say what a colour is for, and are the only ones used in designs.

### Primitives in use

| Name | Value |
|---|---|
| `navy/900` | `#111328` |
| `navy/800` | `#1B1E33` |
| `navy/950` | `#06070D` |
| `paper/100` | `#F7F7F4` |
| `paper/0` | `#FFFFFF` |
| `sky/100` | `#D6E6F5` |
| `lime/400` | `#D8F26A` |

Tones of text are navy or paper at a fixed opacity (`navy-alpha/64`, `paper-alpha/72` and so on), not separate greys.

### Theme tokens (collection "Theme · v9")

Names follow `role/name` and `component/variant/state`. Each variable in Figma has a description with its use and contrast ratio.

| Token | Points to | Use |
|---|---|---|
| `surface/default` | `paper/100` | Page background |
| `surface/raised` | `paper/0` | Offer bands, cards |
| `surface/info` | `sky/100` | Calm colour fields, form fields |
| `surface/action` | `lime/400` | Closing call-to-action fields only |
| `surface/inverse` | `navy/900` | Dark sections, footer |
| `text/primary` | `navy/900` | Headlines, body, links. 17.0:1 on the page background |
| `text/secondary` | navy at 64 % | Leads, captions. 5.4:1 |
| `text/muted` | navy at 64 % | Mono labels and meta. Same step as secondary so 13 px labels pass AA; the mono face sets them apart |
| `text/on-inverse` | `paper/100` | Text on navy. 17.0:1 |
| `text/on-inverse-secondary` | paper at 72 % | 9.2:1 on navy |
| `text/on-inverse-muted` | paper at 48 % | 4.7:1 on navy |
| `button/primary/bg`, `bg-hover`, `bg-pressed`, `text` | `navy/900`, `navy/800`, `navy/950`, `paper/100` | The one button |
| `button/inverse/bg`, `bg-hover`, `bg-pressed`, `text` | `paper/100`, `paper/0`, `sky/100`, `navy/900` | The same button on navy |
| `focus/ring`, `focus/ring-inverse` | `navy/900`, `paper/100` | 2 px ring with a 2 px gap |
| `fill/subtle`, `fill/hover` | navy at 8 %, 16 % | Quiet fills and hover |
| `fill/on-inverse-subtle`, `fill/on-inverse-hover` | paper at 8 %, 16 % | The same on navy |
| `status/live` | `lime/400` | Status dot |

## Type

Three families. Text styles are named `v9/...` in Figma.

| Style | Font | Size / line | Tracking |
|---|---|---|---|
| `display` | Hanken Grotesk Medium | 104 / 112 | −4.5 % |
| `heading/lg` | Hanken Grotesk Medium | 56 / 64 | −3 % |
| `heading/md` | Hanken Grotesk Medium | 32 / 40 | −1 % |
| `quote` | Hanken Grotesk Regular | 32 / 40 | −1.5 % |
| `title` | Hanken Grotesk Medium | 24 / 32 | −1 % |
| `lead` | Hanken Grotesk Regular | 20 / 32 | 0 |
| `body` | Hanken Grotesk Regular | 16 / 24 | 0 |
| `body-strong` | Hanken Grotesk Medium | 16 / 24 | 0 |
| `label`, `label-row` | Geist Mono Regular | 13 / 20, 13 / 24 | 0 |
| `data/lg`, `data/md`, `data/sm` | Disassembler Grid | 112, 56, 32 | −3 %, 0, 0 |

Disassembler Grid is the dot-matrix font. It is used for the logo, for one number per section, and for words set on top of images. See the licence note in `README.md`.

## Grid

Desktop frame 1440 wide, 120 margin left and right, 12 columns of 78 with 24 gutters. The left edge of column k is `120 + (k − 1) × 102`. A span of k columns is `78k + 24(k − 1)` wide.

Mobile is not designed yet.

## Components

| Component | Variants | Use |
|---|---|---|
| Button | Tone (Ink, On navy) × State (Default, Hover, Focus, Pressed) | A round pill, 44 high, label "Book a call". At most one per section; the header carries it on every page |
| Link | Tone × State (Default, Hover, Focus) | Text plus an arrow. Every other action |
| Header | A "Current · page" switch per nav item | The same on every page |
| Stat pair | Size (L 112, M 56, S 32) × Tone | A dot number with a normal-text label |
| Label chip | none | Status only, never clickable, so never round |
| Offer band | Tone (Light, Navy) × Layout (Wide, Narrow) | One thing Dan sells: name and who it is for, three facts, a case-study link, a price |
| Callout · action | Layout (Wide, Narrow) | The lime field that closes a section with the button |
| Field | Size (Line, Area) × State (Default, Focus, Error) | Form fields. Label above, always visible |
| Cookie notice | none | A navy bar across the bottom |

Blocks are whole Home sections saved as components: Hero, Is this you, Benefits, Steps, Callout quote, Packages, Stop renting, Proof, Contact, Footer. Their masters are the Home page itself (Figma, Designs page, section "01 · Home"). Inner pages reuse Header, Contact and Footer.

## Rules

- Round means you can press it. Everything else is square.
- One button per section at most. A second action is a text link with an arrow, placed where the copy ends.
- Closing calls to action are colour fields on the grid, never a loose centred row.
- One kind of dot number per section: a single stat, or one row of numbers you compare. Never the same figure twice on a page, and no words in the number font.
- No hairlines and nothing that is only decoration. Space and colour fields do the grouping.
- Intros sit under or over their headline, never beside it.
- A case-study link appears only when that case exists on Work, and is named like its card.
- Emphasis comes from the opacity steps, not from more greys.

## Images

All images are one photo of a white wall, and Dan's portrait, turned into a dense navy halftone. The files used in the designs are in `images/`. Icons are emoji shapes drawn on the same dot grid.

## Accessibility notes

- Text contrast is WCAG AA or better for every token pair listed above.
- Focus is always visible: a 2 px ring with a 2 px gap, on buttons, links and fields.
- Form errors are a line of text under the field, never colour alone.
- Motion ideas exist only as a study. With "reduce motion" set, the final frame shows at once.

## Link previews

The image a chat or social app shows when someone shares a link. One per page, 1200 × 630, in Figma on the Designs page, section "03 · Link previews". Frames are named `og · home`, `og · care` and so on, and are set up to export as PNG at 1x.

Each one is the page's headline on the left, the logo above it, the address below, and that page's image on the right. For the tags: `og:title` is the page headline, `og:description` is the lead under it.
