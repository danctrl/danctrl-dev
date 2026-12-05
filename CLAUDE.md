# CLAUDE.md – Website von Daniel Guntermann (danctrl.dev)

Gemeinsames Projekt von **Dan** (Code, Infrastruktur) und **Nastja** (Design, Figma). Dieses File lesen beide Claude-Instanzen. Bitte aktuell halten.

## Stack
- Astro 5 (statisch) + Tailwind CSS 4, TypeScript wo sinnvoll, kein React/Vue ohne Grund
- Hosting: Cloudflare Pages (Git-Integration, Branch `main` = Produktion)
- Kontaktformular: `functions/api/contact.ts` + Mailer-Worker `cloudflare-worker/` (Turnstile)
- Befehle: `npm install`, `npm run dev`, `npm run build`, `npx astro check`

## Neues Konzept (Redesign, Dez 2026)
Design-first, langfristiger Neuaufbau. Vollständiger Stand, Seitenstruktur, Phasen und offene Fragen: **`design/danctrl-handoff.md`** (zuerst lesen).
- **Schrift:** H1 und Datenzahlen Nippo Regular (Fontshare Free Font License, Web-Embedding-Lizenz prüfen); H2, H3, Fließtext, Captions Hanken Grotesk; Labels JetBrains Mono (sentence case, nie schwerer als Regular)
- **Skala:** H1 96, H2 52, H3 32, Body 28, Label 24, Daten 72; Tracking bei großen Größen enger; Betonung über Deckkraft (100 % Headlines, 82 % Text, 68 % Labels)
- **Farben:** Ice `#D5F6FE` (primär), Navy `#111328` / `#06070D` (sekundär), Deckkraftstufen 4-64 %; Referenz str8fire.io; Grain und Grid als Klassen
- **Stimmung:** dunkles Navy, eisblaue Typo, sichtbares Grid, dezenter Grain
- **Ziel:** Junior DevOps / Platform Engineering; Seite auf Englisch (EN + DE offen)
- Der ältere Stand (Emerald, Dark-first, JetBrains Mono) ist überholt; Details stehen in der Git-Historie.

## Single Source of Truth
- **Design:** Figma-Datei „Dan-Website“ (Nastja besitzt sie). Variablen und Komponenten dort sind maßgeblich.
- **Tokens:** Fließen nur in eine Richtung, Figma -> Code (`src/styles/global.css`). Tokens nie im Code erfinden oder zweimal pflegen; fehlt eins, in Figma ergänzen lassen.
- **Komponentennamen** in Figma und `src/components/` gleich halten (`Header`, `Hero`, ...).
- `design/` enthält Mockups und Notizen, `docs/` technische Doku (z. B. `docs/grid-system.md`).

## Arbeitsweise
- Teamregeln und 1x1 (Git, CLI, Begriffe): `docs/TEAM-GUIDE.md`
- Branches: `main` (Produktion, nur per Pull Request), `dan`, `nastja`. Details in `WORKFLOW.md`.
- Vor jeder Session `git pull`. Kleine, beschreibende Commits (`feat:`, `fix:`, `style:`, `docs:`).
- Vor dem Commit: `npx astro check` und `npm run build` müssen laufen.
- Nie committen: `.env`, Tokens, Zugangsdaten, `.claude/settings.local.json`.

## Qualitätsregeln
- Semantisches HTML, Tastatur-Navigation, Kontraste nach WCAG AA, Alt-Texte, `prefers-reduced-motion` respektieren
- Wenig JavaScript, Bilder optimiert (WebP/AVIF, lazy)
- Mobile-first
