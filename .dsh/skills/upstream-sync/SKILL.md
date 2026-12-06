---
name: upstream-sync
description: Use when updating this obsidian-publish-to-telegram fork to a newer upstream (pan4ratte) release, or when verifying that the fork's content-marker ("метки постинга") patches survived an upstream merge. Covers preflight, adopting the upstream tree, re-applying the marker hooks, version/docs/changelog bump, verification gates, and the merge/tag flow.
---

# Sync this fork with upstream

This fork (`origin` = nodeus, `gitverse` = mirror) adds **content markers** — publishing only
the text between configurable start/end markers — on top of `pan4ratte/obsidian-publish-to-telegram`.
Upstream never has these hunks, so every sync re-applies them by hand.

Read `AGENTS.md` (upstream's own guidance) and `AGENTS.local.md` (the fork's overlay, section
**Fork additions (nodeus)**) first; the latter is the maintained source of truth for the hook
table. This skill is the executable procedure; if the two disagree, trust `AGENTS.local.md` and
fix this file.

**Where the fork's instructions live.** The fork keeps everything upstream-owned untouched:
`AGENTS.md` is byte-identical to `upstream/main` and must stay that way — never add fork content
to it, because upstream rewrites it on every release. Fork guidance goes in `AGENTS.local.md`,
which DSH auto-loads after `AGENTS.md` (it is a default `localInstructionFileCandidates` entry)
and which survives the upstream adoption below. When you learn something new about a sync, write
it into `AGENTS.local.md`, not `AGENTS.md`.

## Ground rules

- **Never run `git add -A` / `git commit -a`.** `.opencode/` (retired), `.mimocode/`, `docs/`
  and `session-ses_*.md` are untracked by design and must not be committed; they are listed in
  `.git/info/exclude` (not `.gitignore`, which upstream owns and the sync reverts). `fork-release/`
  **is** tracked — stage it by name when you rebuild a bundle.
- **Never push.** Build the merge, tag it, and stop. The maintainer pushes to `origin` and
  `gitverse`.
- Fork tags are **lightweight** and have **no `v` prefix** (`git tag 7.1.2`, not `-a`).
- The maintainer confirms in Obsidian before a feature commit; a pure upstream sync does not
  need that, but the version bump does change what ships — report clearly what you did.

## 0. If the first command fails with a permission error

A command failing with `Win32 5` / `grantWrite(...)` before producing any output is the DSH
Windows sandbox being unable to provision the workspace, not a git problem. This repo sits
inside a vault's `.obsidian/plugins/`, whose rights are inherited from the drive root. Load the
`diagnose-windows-sandbox-acl` skill and run its one repair command; then repeat the original
command. Do not start diagnosing git.

## 1. Preflight

```powershell
git status                            # must be clean of tracked changes
git fetch upstream --tags
git log --oneline -5 upstream/main    # what's new
git diff --stat HEAD upstream/main    # size of the delta
```

Then read upstream's changelog **twice over**:

```powershell
git show upstream/main:CHANGELOG_RU.md | Select-Object -First 40
```

- Upstream keeps **unreleased `## x.y.z` sections at the top** ahead of the actual release.
  Check whether the top heading is already released before choosing the fork bump number, or
  the fork version collides with upstream's next release.
- The fork bump is normally **upstream's latest release + 1 patch** (e.g. upstream 7.1.1 →
  fork 7.1.2). The top unreleased section, if any, means bump above *that* instead.

Record the upstream release you are adopting; it goes in the commit subject.

## 2. Adopt the upstream tree

Upstream history diverges from the fork at `9a1f4e7`, so upstream commits are **not** ancestors
of `main` and a plain `git merge upstream/main` is conflict-heavy. The working approach:

```powershell
git checkout -b feature/merge-upstream-<version>
git checkout upstream/main -- .
```

**`AGENTS.md` reverts to upstream's copy here — that is correct and requires nothing.** The
checkout writes every path in the upstream tree, so `AGENTS.md` becomes byte-identical to
upstream, and the fork's guidance stays intact in `AGENTS.local.md`, which upstream does not
have and this command therefore never touches. Do **not** re-add fork content to `AGENTS.md`.

`versions.json` is different: upstream does not know the fork's own releases, so the fork's
previous entry is dropped by the checkout and must be restored in step 4.

`git checkout upstream/main -- .` does **not** delete files upstream lacks, so untracked local
dirs survive on their own. New upstream source files (e.g. `src/insert-modal.ts`) land on disk
untracked and must be staged explicitly in step 6.

## 3. Re-apply the marker hooks

Apply every hook in `references/marker-hunks.md`. That file holds the exact code and the anchor
to insert it after, for: `src/types.ts`, `src/telegram.ts`, `src/telegram-bot.ts`, `main.ts`,
`src/gui.ts`, `lang/en.ts`, `lang/ru.ts`, `esbuild.config.mjs`.

Two hooks are easy to get wrong when upstream reshuffles the file:

- **`src/gui.ts`** — the global settings belong **inside `generalCard`**, not `containerEl`
  (upstream groups general options into one card); the per-preset pair belongs inside the
  preset card, right after the default-preset toggle's `.settingEl.addClass("telegram-preset-default")`.
- **`src/telegram-bot.ts`** — keep the `extractMarkerContent` import from `./telegram` even
  though the file's own header calls itself self-contained. There is no cycle
  (`telegram.ts` never imports `telegram-bot.ts`). Update the header comment to name the
  exception rather than "fixing" the import out.

Marker logic must stay **parallel in both** send paths: `sendNoteToTelegram` (account) and
`sendNoteViaBotApi` (bot). The scheme is frontmatter → `rawBody` → markers → `body`.

## 4. Docs, version, changelog

- **`AGENTS.local.md`** — the fork's own file: record anything new you learned about a sync
  here. `AGENTS.md` itself needs no edit (step 2); if it ever differs from `upstream/main`,
  reset it with `git checkout upstream/main -- AGENTS.md`.
- **Version bump** in `manifest.json`, `package.json`, `versions.json` (add the entry; keep the
  fork's previous one) and the **`release` script in `package.json`**, which hardcodes
  `fork-release/vX.Y.Z` **twice**. Then regenerate the lock:
  ```powershell
  npm install --no-audit --no-fund
  ```
  It may warn `esbuild@… (postinstall) blocked because … allowScripts` — harmless; the build
  works. `package-lock.json` diverges hugely from upstream's on every bump; that is expected.
- **`package.json` also carries the fork's lint flags** — `lint:ts`, `lint:css` and `lint:fix`
  pass `--ignore-pattern` for `fork-release/`, `.opencode/`, `.mimocode/` and `docs/`. Upstream
  owns this file, so the sync reverts them; re-apply or `npm run lint` scans the minified
  bundles and reports tens of thousands of problems. Afterwards confirm `npm run lint` exits 0.
- **Guides** — mirror the marker section in all four docs: a top-level **Features** entry
  (`### 7.` in both `README`s) and **`### 3.2`** in both `USER_GUIDE`s, renumbering the sections
  below (`Attachments` → `3.4`, `Buttons` → `3.5`). Russian is the source; keep EN/RU identical
  in section count and order.
- **Changelog** — *move* (don't duplicate) the `Content markers feature (fork)` /
  `Функция маркеров контента (форк)` block to the newest `## x.y.z` heading; those become the
  release notes. Two blank lines before each `##`.
- **Consider a test note.** `test-notes/` has no note for content markers. Per `CONTRIBUTING.md`
  a feature isn't finished without one; offer to add it, but only the maintainer can confirm it.

## 5. Verification gates — all must pass before committing

```powershell
npx tsc --noEmit
npm test
npx eslint main.ts src/ lang/
npx stylelint "styles.css"
npm run build
```

- `npx tsc --noEmit` reports **3 pre-existing errors**, all in `main.ts`: `settings` (TS2564,
  TS2612) and the `file-menu` handler (TS2769). They exist in `upstream/main` too. Any *fourth*
  error is yours. Confirm with `git diff upstream/main -- main.ts` before chasing anything.
- Use the targeted eslint/stylelint above, not `npm run lint`: the full run also lints the
  fork's untracked dirs and is noisy by design.
- `npm test` runs `tests/*.test.ts`; upstream adds test files, which are picked up by the glob
  but must be present in the `node --test` file list in `package.json` to actually run.

Confirm the marker feature really shipped in the bundle, and that the build patch works:

```powershell
(Select-String -Path main.js -Pattern "post-start-here" -AllMatches).Matches.Count   # > 0
npm run release                                                                      # writes fork-release/vX.Y.Z/
Get-ChildItem fork-release/vX.Y.Z
```

`npm run release` must write into `fork-release/vX.Y.Z/` and leave the live root `main.js`
alone — that is what the fork's `--outdir` patch to `esbuild.config.mjs` is for. If `main.js`
in the repo root is what changed, the patch is missing and must be re-applied.

**Scope check — the single most valuable gate.** After staging, the only differences from
upstream must be the known fork surface:

```powershell
git diff --cached --stat upstream/main -- src/ lang/ main.ts esbuild.config.mjs manifest.json package.json versions.json
```

Expect exactly: `src/types.ts`, `src/telegram.ts`, `src/telegram-bot.ts`, `src/gui.ts`,
`lang/en.ts`, `lang/ru.ts`, `main.ts`, `esbuild.config.mjs`, `manifest.json`, `package.json`,
`versions.json` (+ the fork docs/`AGENTS.local.md` when you touched them). **`AGENTS.md` must
not appear** — if it does, fork content leaked back into the upstream-owned file. Anything else
means a stray edit. Also read the code diff once
(`git diff --cached upstream/main -- src/ lang/ main.ts`) and check the re-applied hunks match
the originals character for character.

## 6. Commit and merge

Stage explicitly — never `git add -A` (see Ground rules). Include upstream's new source files
and test notes by name; leave the untracked local dirs alone:

```powershell
git add -u
git add src/insert-modal.ts src/insert-syntax.ts src/map-link.ts src/segmented-bar.ts tests/insert.test.ts
git add "test-notes/…"                # new upstream notes, quoted — paths contain spaces
git add fork-release                  # only when this sync rebuilt a bundle
git status --short                    # only intended paths staged; ?? dirs unstaged
```

PowerShell has **no heredoc** (`<<'MSG'` fails). Write the message to a file and use `-F`:

```powershell
git commit -F '..\_fork-merge-<version>\commit-msg.txt'
git checkout main
git merge --no-ff feature/merge-upstream-<version> -m "Merge feature/merge-upstream-<version>: upstream <upstream> with content markers (<fork>)" -m "…"
git tag <fork>                        # lightweight, no leading v
git diff --stat main feature/merge-upstream-<version>   # must be empty
```

Commit style: one short English subject, no `Co-Authored-By` or AI attribution trailers.

If `AGENTS.local.md` itself changed during the sync, commit it too — it is a tracked fork file
and the one place fork guidance belongs.

## Reporting to the maintainer

State: the upstream version adopted, what's new for users (from upstream's own changelog
sections, grouped by release), which marker hooks were re-applied, the version bump, each
verification gate's result, and that nothing was pushed. Flag honestly anything unverified —
especially that no marker test note exists, so the feature has never been confirmed in Obsidian.
