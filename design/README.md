# danctrl-dev / design

Design source for the danctrl.dev rebuild. Figma file: https://www.figma.com/design/NGscOJLPT0u3fvCZxNqV6p/Dan-Website

| Path | What it is |
|---|---|
| `slides/*.svg` | The four type and color system slides, 1920x1080. Drag into Figma: text stays editable text, swatches stay rectangles. |
| `tokens/tokens.json` | Color tokens, DTCG format. |
| `tokens/danctrl.tokens.json` | Colors, fonts and 7 text styles for the Tokens Studio plugin (import not yet tested). |
| `tokens/tokens.css` | Same tokens as CSS custom properties, plus grid and grain helpers. |
| `danctrl-handoff.md` | Project brief: goals, current-site capture, story, structure, build phases, accessibility rules. |

## Fonts (install before opening the SVGs in Figma)
- Nippo, headlines and data (Fontshare). Not committed here: check the license (FFL) before adding the font files to a repo.
- Hanken Grotesk, subheads and text (Google Fonts).
- JetBrains Mono, labels (Google Fonts).

## Notes
- A `.fig` file cannot be generated outside Figma. Figma is the source of truth; this folder holds the exportable parts.
- Text positions in the SVGs were measured with fallback fonts, so line breaks and widths can shift slightly once the real fonts are installed.
