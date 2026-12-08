# design/

Everything about the design of danctrl.dev that is not code. Start here.

**Status, 8 December 2026:** this is a proposal by Nastia. Dan has not reviewed it yet, so nothing here is decided. Nothing is built; the live site is still the old one.

## Read in this order

1. [`concept.md`](concept.md): the idea on one page. Five minutes.
2. [`questions-for-dan.md`](questions-for-dan.md): 27 questions only Dan can answer. About 30 minutes.
3. The Figma file (below): the designs themselves.
4. [`system.md`](system.md): colours, type, grid and components, for building it.

## Figma

File: https://www.figma.com/design/vdNVFzqe4ibgsFdTpEsEUB/Dan-Website

The file has three pages (the free plan allows no more).

| Page | What is on it |
|---|---|
| **Designs · v9 (current)** | `00 · For Dan`: the concept and the questions as two boards. `01 · Home`: approved by Nastia. `02 · Inner pages`: Care, Setups, Work, Shop, About, Contact, Privacy, 404 and the cookie notice, first pass. `03 · Link previews`: the share image for each page. `Assets`: source images and the logo. |
| **Design system · v9** | Read me, colour, opacity ramp, type, spacing and grid, components with their states, blocks. Component masters sit on the board "03b · Component masters". |
| **Archive · input → wireframes** | How we got here, in rows A to E: input, references, look-and-feel explorations, wireframes v1 to v5, earlier visual designs. Nothing on this page is current. |

Figma is the source of truth. This folder holds what can live in text or as files.

## This folder

| Path | What it is | Current? |
|---|---|---|
| `README.md` | This file. | yes |
| `concept.md` | The proposal: who the site is for, what it sells, the pages. | yes |
| `questions-for-dan.md` | Open questions, each with today's guess. | yes |
| `system.md` | The v9 design system in text: tokens, type, grid, components, rules. | yes |
| `images/` | The halftone images used in the v9 designs. | yes |
| `tools/halftone-wall.html` | The tool that turns a photo into dots. Open it in a browser. How to use it: `system.md`, "Images". | yes |
| `motion/` | Three short clips of how images move, the stills, and `motion-study.html` to try it yourself. | study, not approved |
| `danctrl-handoff.md` | The first brief from early December, plus a handover note from 7 December. | history |
| `slides/` | Four SVG slides of the first type and colour system (Nippo, Ice, Navy). | history |
| `tokens/` | Token export from that first system. | history, see below |

Kept on Nastia's computer and not in Git (see `.gitignore`):

- `fonts-to-install/`: font files. Licences don't allow putting them in a public repo.
- `archive/`: reference screenshots from other people's work, and renders of the directions we did not choose. The same material is on the Archive page in Figma.

## What is out of date

The direction changed between 6 and 8 December. These still describe the earlier one (dark navy, Nippo headlines, a portfolio aimed at Junior DevOps roles) and were left alone on purpose until Dan has agreed to the new concept:

- `CLAUDE.md` in the repo root, section "Neues Konzept".
- `danctrl-handoff.md`, everything above the handover note.
- `tokens/` and `src/styles/global.css`. The v9 tokens exist only in Figma so far. They get exported in one go, as a `design: update tokens` commit, once the concept is agreed.

## Fonts

| Font | Used for | Licence |
|---|---|---|
| Hanken Grotesk | Headlines, text | Open Font License (Google Fonts) |
| Geist Mono | Small labels | Open Font License |
| Disassembler Grid (Typodermic) | Logo, big numbers, words on images | Desktop licence is free for static output such as images. A web licence is **not checked yet**. Until then, numbers in this font would have to ship as images or SVG outlines. |

## How changes get here

As in `WORKFLOW.md`: Nastia works on the branch `nastia` and opens a pull request to `main`. Design tokens only ever flow from Figma to code, never the other way.
