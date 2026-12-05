# Zusammenarbeit (Dan + Nastia)

## Branches
| Branch | Wofür | Deploy |
|---|---|---|
| `main` | Produktion (danctrl.dev) | automatisch via Cloudflare Pages |
| `dan` | Dans Arbeitsbranch | Preview-URL |
| `nastia` | Nastias Arbeitsbranch | Preview-URL |

Niemand pusht direkt nach `main`. Fertiges kommt per **Pull Request** `dan`/`nastia` -> `main`. Der jeweils andere schaut kurz drauf und mergt.

## Täglicher Ablauf
1. `git checkout nastia` (bzw. `dan`) und `git pull origin main`, damit dein Branch aktuell ist
2. Arbeiten (mit Claude Code oder Claude Desktop im Projektordner)
3. Commit und Push: `git push`
4. Auf GitHub Pull Request nach `main` öffnen, Preview-URL prüfen, mergen
5. Nach dem Merge: `git pull origin main` auf dem eigenen Branch

Mit der Claude Desktop App reicht „Commit, push und öffne einen Pull Request“.

## Figma -> Code
1. Nastia pflegt Variablen und Komponenten in Figma.
2. Claude (Figma-MCP) liest sie und aktualisiert die Tokens in `src/styles/global.css`.
3. Das kommt als eigener kleiner Commit (`design: update tokens`).

## Regeln gegen Konflikte
- Nastia: Figma, `design/`, Tokens. Dan: `src/`-Logik, Infrastruktur, `functions/`.
- Beide ändern dieselbe Datei nicht gleichzeitig; kurz absprechen.
- Immer erst `pull`, dann arbeiten.
