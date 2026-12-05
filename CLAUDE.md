# CLAUDE.md – Website von Daniel Guntermann (danctrl.dev)

Gemeinsames Projekt von **Dan** (Code, Infrastruktur) und **Nastja** (Design, Figma). Dieses File lesen beide Claude-Instanzen. Bitte aktuell halten.

## Stack
- Astro 5 (statisch) + Tailwind CSS 4, TypeScript wo sinnvoll, kein React/Vue ohne Grund
- Hosting: Cloudflare Pages (Git-Integration, Branch `main` = Produktion)
- Kontaktformular: `functions/api/contact.ts` + Mailer-Worker `cloudflare-worker/` (Turnstile)
- Befehle: `npm install`, `npm run dev`, `npm run build`, `npx astro check`

## Neues Konzept (Redesign, Dez 2026)
Design-first, langfristiger Neuaufbau. Ziele: Barrierefreiheit, UX/Storytelling, Design Tokens, wiederverwendbare Komponenten.
- Typografie: Nippo (Fontshare)
- Farbwelt: Navy / Eisblau, Grain und Grid (Referenz: str8fire.io)
- Zielgruppe: Recruiter und Engineering-Teams (Junior DevOps / Platform Engineering)
- Sprache der Seite: Englisch. Doku in diesem Repo: Deutsch oder Englisch.
- Der ältere Stand (Emerald, Dark-first, JetBrains Mono) ist überholt; Details stehen in der Git-Historie.

## Single Source of Truth
- **Design:** Figma-Datei „Dan-Website“ (Nastja besitzt sie). Variablen und Komponenten dort sind maßgeblich.
- **Tokens:** Fließen nur in eine Richtung, Figma -> Code (`src/styles/global.css`). Tokens nie im Code erfinden oder zweimal pflegen; fehlt eins, in Figma ergänzen lassen.
- **Komponentennamen** in Figma und `src/components/` gleich halten (`Header`, `Hero`, ...).
- `design/` enthält Mockups und Notizen, `docs/` technische Doku (z. B. `docs/grid-system.md`).

## Arbeitsweise
- Branches: `main` (Produktion, nur per Pull Request), `dan`, `nastja`. Details in `WORKFLOW.md`.
- Vor jeder Session `git pull`. Kleine, beschreibende Commits (`feat:`, `fix:`, `style:`, `docs:`).
- Vor dem Commit: `npx astro check` und `npm run build` müssen laufen.
- Nie committen: `.env`, Tokens, Zugangsdaten, `.claude/settings.local.json`.

## Qualitätsregeln
- Semantisches HTML, Tastatur-Navigation, Kontraste nach WCAG AA, Alt-Texte, `prefers-reduced-motion` respektieren
- Wenig JavaScript, Bilder optimiert (WebP/AVIF, lazy)
- Mobile-first
