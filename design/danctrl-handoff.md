# danctrl.dev rebuild: project handoff

> **History.** This is the first brief, from early December 2026. The direction has changed since: see `README.md` and `concept.md` in this folder. The Figma sections named in the handover note at the end now sit on the Archive page.

Quelle: Chat „Ausgefallene kostenlose Schriften“ (5. Dez 2026). Stand der Entscheidungen zum Redesign.

## Goal
Rebuild danctrl.dev as a design-first, accessible portfolio that tells Dan's career story and targets junior / entry-level DevOps and Platform Engineering roles. Design in Figma first, then build in Astro. Work together long term, with attention to detail.

- Figma file: https://www.figma.com/design/NGscOJLPT0u3fvCZxNqV6p/Dan-Website?node-id=0-1 (fileKey `NGscOJLPT0u3fvCZxNqV6p`)
- Domain: `danctrl.dev` (portfolio), `danctrl.net` (infra/backend).

## Current site (text capture of the old danctrl.dev)
- Stack: Astro, Tailwind CSS, Cloudflare Pages. Theme color `#0a0a0a`. Single page with anchor sections. Floating astronaut SVG mascot in the hero.
- Nav: About, Projects, Skills, Contact, "Download CV".
- Hero: "Open for opportunities." / "Documenting the journey of building infrastructure." DevOps enthusiast in Berlin bridging technical systems and business. Buttons: About me, Browse Projects.
- About: product-minded technologist (infrastructure automation, containerization, cybersecurity), self-hosted Podman homelab on Red Hat Linux, studying Business Administration at HWR Berlin. Interests: AI and automation, cybersecurity, self-hosting, open source, smart home, privacy-first systems. Links: GitHub, LinkedIn, Telegram.
- Experience: Freelance Technologist (Mar 2023 to now: Podman homelab on RHEL, Traefik, Home Assistant in a KVM VM, Hugo portfolio with CI/CD); Technical Specialist, Apple (Oct 2021 to Jan 2023, Genius Bar); Public Support Specialist, Foundever (Jan to Sep 2021, NRW COVID-19 vaccination hotline); Social Media Manager, nussknagger GmbH (Nov 2020 to Jan 2021); Project Manager, JobTender24 GmbH (Jul 2018 to Oct 2019).
- Education: B.A. Business Administration, HWR Berlin (Apr 2024 to now, part-time); Full-Stack Web Developer, Le Wagon (Nov 2023); English business certificate, IHK zu Lippe Detmold (Mar 2016).
- Projects: danctrl.dev (Astro, Tailwind, Cloudflare Pages); Podman homelab stack (Podman, systemd, Traefik, Authentik); Home Assistant "Stadium" (KVM, Zigbee/Matter, 409 entities); my kita (Rails, PostgreSQL, built at Le Wagon); legacy Hugo portfolio.
- Skills: grouped (DevOps and Infrastructure, Development, Security and Networking, Business and Tools). Contact: form with Cloudflare Turnstile.
- Planned earlier by Dan: context-sensitive floating header, orbit-line background animation, refined type and shape system.

## Decisions so far
Type system:
- H1 and data numbers: Nippo Regular (variable file, Fontshare Free Font License, check web-embedding terms).
- H2, H3, body, captions: Hanken Grotesk. Labels: JetBrains Mono, sentence case, no all-caps hairlines. Labels and data never heavier than Regular.
- Scale: H1 96, H2 52, H3 32, body 28, label 24, data 72. Tracking tighter at display sizes (H1 and data -5 %, H2 -3 %, H3 -2 %, body -0.5 %). Emphasis through opacity: 100 % headlines and data, 82 % text, 68 % labels.

Color (reference: str8fire.io):
- Primary Ice (`#D5F6FE` at 100), secondary Navy (`#111328` at 900, `#06070D` at 950), opacity steps 4 to 64 %, button states (primary, secondary, ghost), grain and grid classes.
- Contrast on Navy 900: Ice 100 16.1, Ice 300 9.9, Ice 400 7.2.

Mood: dark navy, ice-blue type, visible grid, subtle grain.

## Proposed story and structure (to validate)
Narrative spine: "I fix real systems for real people, and I'm now doing it at the platform layer." Support work (Apple, hotline) taught diagnosis under pressure and communication; project management and the business degree gave context; Le Wagon gave building skills; the homelab is the proof of operating infrastructure.

Single-page flow, recruiter-first (30-second scan, then depth):
1. Hero: role target, one-line positioning, two proof points, CV and contact.
2. Story: timeline "How I got here", each step with what it taught.
3. Selected work: 3 to 4 case studies (problem, approach, stack, result), each on its own page `/work/<slug>`.
4. Skills as evidence: every skill links to the project that shows it, no tag cloud.
5. Now and next: current study, what he is building, availability.
6. Contact: short form plus direct links.
Extra pages: `/cv`, `/privacy`, 404. Open question: language (EN only or EN + DE).

## Build phases
1. Audit and screenshots of the live site, content inventory.
2. Story and information architecture, low-fi wireframes (desktop, tablet, mobile).
3. Design tokens as Figma variables (color, type, spacing, radius, opacity), then components (nav, hero, timeline item, project card, skill row, button, form field, footer) with states.
4. High-fi pages in Figma, accessibility annotations.
5. Agent-ready files: `AGENTS.md`, `llms.txt`, `tokens.json`, JSON-LD Person schema, sitemap, `robots.txt` policy for AI crawlers (Dan decides).
6. Astro build from the Figma file, component by component, with accessibility checks in CI.

## Accessibility and UX rules
WCAG 2.2 AA minimum: text contrast 4.5:1 (3:1 for large text), visible focus on every control, 24 px minimum target size, skip link, landmarks and one H1 per page, logical heading order, alt text, form labels and error messages, keyboard-only navigation, `prefers-reduced-motion` turns off grain, orbit and scroll animations, no information in color alone, text resizes to 200 %. Story rules: lead with the outcome, one idea per section, proof before claims, clear next action on every screen.

## Skills and tools
- Figma MCP skills: `figma-use` (required before `use_figma`), `figma-generate-library`, `figma-generate-design`, `figma-design-to-code`, `figma-code-connect`. Confirm the bridge works before relying on it.
- Worth creating as custom skills: `danctrl-design-system`, `a11y-review`, `portfolio-copy`.

## Open questions
Languages, photo or mascot (keep the astronaut?), what goes in the public CV (phone, address), which employers or projects can be named, whether AI crawlers should be allowed.

## Handover · 7 Dec 2026, evening (open feedback from Nastia)
Figma file: https://www.figma.com/design/vdNVFzqe4ibgsFdTpEsEUB/Dan-Website (page Screens). Chosen direction: section "v7 · Section designs", frame "Home · Hero B · headline, full-bleed band with stats" (node 33:2978, Hanken Grotesk column) and the Home sections stacked under it. Wireframes with the UX + copy pass: section "v6 · UX + brand pass" (notes board "v6 · UX + brand notes"). v5 and v7 stay as they are; work on copies.

Type system: headlines Hanken Grotesk Medium, body Hanken Grotesk Regular, tags/labels Geist Mono, logo and callouts over halftone photos Disassembler Grid. Format 1452 was rejected for tags (too quirky).

Feedback to resolve next:
1. CTAs are not punchy. "Book a free stack check" is too long: 3 words, never 5. (The v6 notes also question "stack check" as jargon for non-tech buyers.)
2. Drop the secondary CTA "See what you'd save": it prompts nothing. If a second button isn't needed, don't have one.
3. Too many buttons in one spot: the header button plus two hero buttons make three CTAs in the first screen. Reduce.
4. Rethink the upper part of the hero: the grouping of eyebrow, headline, lead and buttons doesn't work yet. Nastia will do this with another agent in Dan's project.
