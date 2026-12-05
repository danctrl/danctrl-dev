# Team Guide: danctrl-dev

How Dan and Nastja work together on this site. Keep it short, keep it true. If reality changes, change this file in the same pull request.

## 1. The setup in one picture

```
Figma (design, Nastja)  --tokens-->  Repo on GitHub  --auto-->  Cloudflare Pages
                                      main / dan / nastja         main = danctrl.dev
                                                                  other branches = preview URLs
```

- **Figma** is the source of truth for design (colors, type, spacing, components).
- **GitHub** is the source of truth for code and docs.
- **Cloudflare Pages** builds and deploys by itself from GitHub. GitHub Actions only checks that the build works. Nobody deploys by hand.
- **Claude** (Claude Code or Claude Desktop) is a tool for both of us. It reads `CLAUDE.md` and this guide, so keep both up to date.

## 2. Branches

| Branch | Purpose | Who | Goes live? |
|---|---|---|---|
| `main` | Production, always working | merge via PR only | yes (danctrl.dev) |
| `dan` | Dan's working branch | Dan | preview URL |
| `nastja` | Nastja's working branch | Nastja | preview URL |

Short-lived extra branches are fine for bigger things (`feat/hero`, `fix/mobile-nav`). Delete them after merging.

## 3. Daily routine

1. **Sync:** `git checkout <your-branch>` then `git pull origin main`.
2. **Work** in small steps. Run `npm run dev` and look at the result.
3. **Check:** `npx astro check` and `npm run build` must pass.
4. **Commit and push:** small commits, clear messages. `git push`.
5. **Pull request** from your branch to `main`. Open the preview URL, click through desktop and mobile.
6. **Merge** after a quick look (see review rules). Then sync again (step 1).

Rule of thumb: pull before you start, push before you stop. Do not leave work only on your laptop overnight.

## 4. Work ethics

- **Main is always shippable.** If it would embarrass us live, it does not go to `main`.
- **Small and often.** Many small pull requests beat one huge one. Aim for changes someone can review in 10 minutes.
- **Say what you touch.** Drop a line in the chat before editing a shared file (global styles, layout, tokens). Two people in one file is how conflicts happen.
- **Ownership, not gatekeeping.** Nastja leads design (Figma, tokens, `design/`), Dan leads code and infrastructure (`src/` logic, `functions/`, CI). Either can change the other's area, but talk first and review afterwards.
- **Review kindly and specifically.** Say what is good, say what to change and why. Questions beat orders. "Looks fine" is not a review: open the preview.
- **Be honest about status.** "Stuck", "unsure" and "I broke something" are normal sentences. Fixing fast beats hiding.
- **Credit and consent.** Fonts, images and code from others only with a valid license. Note the source and license in the PR (see section 8).
- **Accessibility is not optional.** Contrast (WCAG 2.2 AA), keyboard use, visible focus, alt text, reduced motion. See `design/danctrl-handoff.md`.
- **No secrets in the repo.** Never commit `.env`, API keys, tokens or private data. If it happens anyway: tell the other person at once, rotate the key, then clean up. Deleting the file in a later commit is not enough.
- **Private data stays private.** Public CV details (phone, address) are decided by Dan, not by default.
- **Claude is a helper, not an author without a reader.** Read what Claude changed before you commit. You are responsible for every line you push.

## 5. Working with Claude

- Start sessions in the repo folder so Claude loads `CLAUDE.md`.
- Give Claude the goal, not just the task: "Build the hero from the Figma frame `Hero/Desktop`, tokens only, no hard-coded colors."
- Ask for a plan on bigger work, then approve it.
- Tokens flow one way: **Figma -> code** (`src/styles/global.css`). Claude must not invent new tokens in code; missing ones get added in Figma first.
- Let Claude run `npx astro check` and `npm run build` before you commit.
- Commit messages from Claude are fine if they follow section 6. Check them anyway.
- If Claude is wrong about the project, fix `CLAUDE.md`, so the next session is right.

## 6. Commits and pull requests

Commit message format: `type: short summary in present tense`

| type | use for |
|---|---|
| `feat` | new feature or section |
| `fix` | bug fix |
| `style` | visual or CSS change, no logic |
| `design` | token or Figma sync |
| `docs` | documentation only |
| `refactor` | code change without behavior change |
| `chore` | tooling, dependencies, CI |

Pull request checklist:
- [ ] Builds locally (`npm run build`)
- [ ] Looked at the preview on desktop and mobile
- [ ] Keyboard and focus still work
- [ ] No secrets, no unlicensed assets
- [ ] Docs (`CLAUDE.md`, this guide) updated if the rules changed

Review rule: for normal changes, one quick look by the other person or a self-review of the preview is enough. For `functions/`, CI, tokens or anything touching the contact form, the other person looks first.

## 7. Git 1x1

| Task | Command |
|---|---|
| Get the repo | `git clone git@github.com:danctrl/danctrl-dev.git` |
| What changed? | `git status` and `git diff` |
| Switch branch | `git checkout nastja` |
| Update from main | `git pull origin main` |
| Stage and commit | `git add -A` then `git commit -m "style: tighten hero spacing"` |
| Push | `git push` |
| Last commits | `git log --oneline -10` |
| Undo local edits to one file | `git checkout -- path/to/file` (cannot be undone) |
| Undo the last commit, keep changes | `git reset --soft HEAD~1` |
| Park work temporarily | `git stash` then `git stash pop` |

Merge conflict: Git marks the file with `<<<<<<<`, `=======`, `>>>>>>>`. Keep the right lines, delete the markers, `git add` the file, `git commit`. If it looks scary, stop and ask. Do not force through.

Never run `git push --force` on `main`. On your own branch it is allowed, but tell the other person.

## 8. Command line 1x1

| Task | Command |
|---|---|
| Where am I? | `pwd` |
| List files | `ls -la` |
| Change folder | `cd ~/Developer/danctrl-dev` |
| One level up | `cd ..` |
| Show a file | `cat README.md` |
| Search text in the repo | `grep -rn "Hero" src/` |
| Install dependencies | `npm install` |
| Start dev server | `npm run dev` (open the shown localhost URL, stop with Ctrl+C) |
| Type check | `npx astro check` |
| Production build | `npm run build` |
| Preview the build | `npm run preview` |

If something odd happens after pulling, run `npm install` again.

## 9. Fonts, images and licenses

- Nippo (Fontshare Free Font License): **check web-embedding terms before it goes live.** Store the font files in the repo only once that is confirmed, and add the license text next to them.
- Hanken Grotesk and JetBrains Mono are open fonts (SIL OFL). Self-host them, no third-party font CDN.
- Images: own work or licensed. Note source and license in the PR. Optimize before committing (WebP or AVIF, sensible size).
- Never reference str8fire.io or other inspirations by copying their assets or code. Inspiration yes, copying no.

## 10. When something breaks

1. **Preview or production looks wrong:** check the Cloudflare Pages deployment log (Dashboard -> Workers & Pages -> danctrl-dev). Build errors show there.
2. **CI fails on GitHub:** open the failed run, read the first red line, reproduce locally with `npm run build`.
3. **Production is broken:** revert fast, investigate later. On GitHub: open the merged pull request -> **Revert**. Merge the revert PR.
4. **Not sure:** write in the chat before you push.

## 11. Glossary

| Term | Meaning |
|---|---|
| Repo | The project folder with its whole history |
| Branch | A parallel line of work |
| Commit | A saved snapshot with a message |
| Push / Pull | Send your commits to GitHub / get others' commits |
| Pull request (PR) | Proposal to merge one branch into another, with review |
| Merge | Combine two branches |
| Preview URL | Temporary website for one branch, created by Cloudflare Pages |
| Production | The live site at danctrl.dev |
| Design tokens | Named design values (colors, sizes, fonts) shared by Figma and code |
| Component | Reusable building block (Header, Hero, Card) |
| CI | Automatic checks on GitHub after a push |
| MCP | Connector that lets Claude use tools such as Figma |
| WCAG | Web accessibility standard; target level AA |
