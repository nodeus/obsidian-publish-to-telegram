# AGENTS.md

Guidance for AI coding agents working in this repository. Read `CONTRIBUTING.md` as well —
especially **Deferred ideas**, which lists features that were investigated and rejected, and
why.

## Project

**Publish to Telegram** is an Obsidian plugin (`manifest.json` id `publish-to-telegram`,
min app 1.13.0, desktop and mobile) that posts notes to Telegram chats, groups, forum topics
and channels. It has four publishing methods (`PostMethod` in `src/types.ts`):

| Method         | Path                  | Engine                          |
| -------------- | --------------------- | ------------------------------- |
| `account`      | `src/telegram.ts`     | User API via mtcute             |
| `account-rich` | `src/telegram.ts`     | mtcute, Rich Messages (Premium) |
| `bot`          | `src/telegram-bot.ts` | Bot API over HTTPS              |
| `bot-rich`     | `src/telegram-bot.ts` | Bot API, Rich Messages          |

## Commands

```
npm run dev       # watch build → main.js
npm run build     # production build
npm run lint      # eslint (TypeScript) + stylelint (styles.css)
npm run lint:fix  # autofix both
npm test          # esbuild-bundles tests/*.test.ts, runs them with node --test
npx tsc --noEmit  # type-check — esbuild does not
npm run test-notes -- push|pull  # sync the manual test notes with the dev vault
```

Run `npm run lint` and `npm test` after changes, and `npx tsc --noEmit` to make sure you
haven't added type errors. The repository is checked out inside a development vault's
`.obsidian/plugins/` folder, so `main.js` is the live plugin — there is no separate deploy step.

## Layout

- `main.ts` — plugin class: commands, editor/file menus, settings load/save and migrations,
  scheduled-link resolution. Entry point for esbuild.
- `src/gui.ts` — all UI: settings tab (declarative `getSettingDefinitions()` API), the
  advanced publishing modal (`MultiPresetModal`), auth panels, chat picker, changelog and
  formatting-help modals. The largest file by far.
- `src/telegram.ts` — account send/edit paths, mtcute client creation, dialogs, scheduled posts.
- `src/telegram-bot.ts` — bot send/edit paths. Imports only `markdown.ts`, `split.ts`,
  `proxy.ts`, Obsidian — plus, in the fork, `extractMarkerContent` from `telegram.ts` (see
  "Fork additions").
- `src/proxy.ts` — proxy routing (desktop only): mtcute transports over Node sockets
  (SOCKS5, HTTP(S) CONNECT, MTProxy) for accounts, and tunnelled HTTPS for the Bot API.
  `setProxies()` is called by the plugin on load and on every settings save.
- `src/proxy-link.ts` — parsing pasted proxy links and validating MTProxy secrets. No
  Obsidian/Node imports.
- `src/markdown.ts` — Obsidian markdown → Telegram HTML (classic) and → Rich Markdown (rich).
- `src/split.ts` — `%% \split %%` markers: splitting a note into posts and writing published
  links back into the markers. No Obsidian/Telegram imports.
- `src/emoji*.ts`, `src/custom-emoji.ts` — emoji bar, bundled emoji data (generated —
  don't hand-edit `emoji-data.ts`), custom (Premium) emoji and their preview cache.
- `src/types.ts` — settings and data model, `DEFAULT_SETTINGS`.
- `lang/en.ts`, `lang/ru.ts`, `lang/helpers.ts` — UI strings (`t.KEY`); the helpers also import
  the user guide and changelog `.md` files, which are bundled as text and shown in-app.
- `shims/` — browser shims for Node built-ins mtcute expects (see `esbuild.config.mjs`).
- `tests/` — Node tests for the Obsidian-free modules only.
- `test-notes/` — manual test notes for Obsidian, one per feature (Russian); synced with the dev
  vault by `scripts/test-notes.mjs`. See "Manual test notes" in `CONTRIBUTING.md`.

## Constraints and gotchas

- **Bundling.** `obsidian`, `electron`, `@codemirror/*` and `@lezer/*` must stay external —
  a second CodeMirror copy breaks the editor extension. Keep `target: chrome110`; it stops
  esbuild emitting `Uint8Array.fromBase64` for the inlined mtcute wasm. Don't add a `crypto`
  shim (see the comment in `esbuild.config.mjs`).
- **Node built-ins.** `net`, `tls` and `http` are external and loaded only by a
  `Platform.isDesktop`-guarded `import()` in `src/proxy.ts`; `supported: { "dynamic-import":
  false }` lowers it to a `require` the renderer can resolve. Never import them statically —
  the bundle has to load on mobile, where they don't exist.
- **Rich Messages are sent as server-parsed markdown** (`type: "markdown"`). Don't switch to the
  `blocks` form: the server parser does headings, tables, collages and the rest, and also turns
  `<tg-button-row>` tags into buttons, which is how `account-rich` posts carry them
  (`buttonsToRichMarkdown` in `src/markdown.ts`).
- **Classic posts must be one message.** If a classic (non-rich) post's attachments would
  produce more than one message, it is refused up front (`MIXED_MEDIA_CLASSIC`) rather than
  sent in pieces. The account path also refuses photo+video albums. This is deliberate — don't
  add a per-item fallback.
- **Secrets never go in `data.json`.** Account sessions, API credentials and bot tokens live in
  `app.secretStorage`; settings only hold ids that reference them. `data.json` is gitignored
  and contains real settings — never commit it.
- **Lint rules are the ones Obsidian's community plugin review runs.** ESLint uses
  `eslint-plugin-obsidianmd` (use `window.setTimeout` and friends, `void` or handle promises,
  no inline styles, etc.); stylelint uses `stylelint-config-obsidianmd`, checking browser
  support against Electron 39 (see `stylelint.config.mjs`). Fix the code rather than
  disabling a rule.
- **Settings tab:** custom DOM in a declarative-settings `render` callback must go inside
  `setting.settingEl`. Anything appended to `group.listEl` is removed by Obsidian after render.
- **`AbstractInputSuggest`:** return a `Promise` from `getSuggestions` instead of calling
  `open()` after async work — `open()` is a no-op once the suggest has opened empty.
- **Icons:** `setIcon` takes Lucide icon names only; an unknown name renders an empty button.
- **CSS:** all classes are prefixed `telegram-` and live in `styles.css`. Rules that end in the
  same element (`svg`, `img`, `p`, `ol`, `.setting-item-control`…) must run from least to most
  specific across the whole file, so the least specific ones sit in the "Least-specific rules"
  block at the top. Keep the `-webkit-` prefixes on `user-select` and `box-decoration-break`, and
  `max-width` media queries rather than range syntax: iOS Safari needs both.

## Localisation and documentation

- Every UI string goes into both `lang/en.ts` and `lang/ru.ts` under the same key.
- **Russian is the source.** The maintainer writes `CHANGELOG_RU.md`, `README_RU.md` and
  `USER_GUIDE_RU.md` first; the English files are translations and must mirror them exactly —
  same sections, same bullet count and order, including removals.
- The user guide body (sections 1–9) appears in all four of `README.md`, `README_RU.md`,
  `USER_GUIDE.md` and `USER_GUIDE_RU.md`. The Features section is only in the two READMEs.
  When syncing, change only the section that was edited; don't write new prose unless asked.
- **Changelog:** newest version first, bare `## x.y.z` headings, one short bullet per
  user-visible change — no notes, causes or caveats. Section headings:
  - `### Improvements and bug fixes` / `### Улучшения и исправления багов`
  - `### New features` / `### Новые функции`
  - `### Major update: …` / `### Крупное обновление: …` (x.0.0 only)
  - hotfix releases have no subheading, just one bullet: `* **Hotfix.** …` / `* **Хотфикс.** …`

  Leave two blank lines before each `##`.
- When you investigate a feature and decide not to build it, add an entry under
  **Deferred ideas** in `CONTRIBUTING.md`: the versions it was checked against, the blocker,
  and when to revisit. Leave a pointer comment in the code where someone would reach for it.
- **Every new feature gets its own new test note** in `test-notes/`, in the folder for its
  section of the user guide, describing the steps and the expected result. That note must pass:
  the feature isn't finished, and isn't committed, until the maintainer has published the note
  in Obsidian and confirmed the result matches what it expects. Push it to the vault
  (`npm run test-notes -- push`) for testing and commit it with the feature. Error cases go in
  a separate note in `13 Ошибки`. Changes to an existing feature update its existing note.

## Releases and git

- Pushing a `manifest.json` version bump to `main` triggers `.github/workflows/main.yml`,
  which builds, attests and publishes a GitHub release. Its notes are the `## x.y.z` section of
  `CHANGELOG.md`. `manifest.json` and `package.json` versions must match or the workflow fails;
  also update `package-lock.json` and add the version to `versions.json`.
- Commit each finished piece of work without being asked (after the maintainer confirms it works,
  if it needs testing in Obsidian), under the configured git identity, with one short English
  subject line in the existing style ("New feature: Full proxy support", "mtcute upgraded",
  "Docs"). Don't push or release unless the maintainer asks.
- Don't add `Co-Authored-By` or other AI attribution trailers to commits.

## Fork additions (nodeus)

Upstream repo: `https://github.com/pan4ratte/obsidian-publish-to-telegram`.
Fork remotes: `origin` (fork), `gitverse` (mirror). Extra command: `npm run release`
builds a manual-install bundle into `fork-release/vX.Y.Z/` (minified `main.js` + docs).

**For an upstream sync, load the `upstream-sync` skill** (`.dsh/skills/upstream-sync/`): it is the
step-by-step procedure, with the ready-to-paste marker hunks and their anchors in
`references/marker-hunks.md`. This section stays the source of truth for the hook table; if the
two disagree, fix the skill.

**Content markers** — publish only the text between configurable start/end markers
(defaults `:::post-start-here` / `:::post-end-here`), set globally or per preset:

| File | What was added |
| ---- | -------------- |
| `src/types.ts` | `postStartMarker`/`postEndMarker` on `TelegramChannel` (optional overrides), `TelegramSettings` + `DEFAULT_SETTINGS` |
| `src/telegram.ts` | `extractMarkerContent()` + call in account publish path (frontmatter → `rawBody` → markers → `body`) |
| `src/telegram-bot.ts` | Import + call in bot publish path (same scheme) |
| `main.ts` | Editor menu `MENU_INSERT_CONTENT_MARKERS` + `insertContentMarkers()` |
| `src/gui.ts` | Two global settings in `generalCard` + two per-preset settings in `channelDiv` (empty string deletes the override) |
| `lang/en.ts`, `lang/ru.ts` | `SETTING_POST_START/END_MARKER_*` + `MENU_INSERT_CONTENT_MARKERS` |
| `esbuild.config.mjs` | `--outdir` support the `release` script relies on |
| `README*.md`, `USER_GUIDE*.md` | Marker section + section renumbering |
| `CHANGELOG*.md` | `Content markers feature (fork)` block, moved to the newest `##` heading |
| `package.json`, `manifest.json`, `versions.json` | Version bump + `release` script |

When merging upstream, check that these marker hunks survive; marker logic must stay
parallel in both `sendNoteToTelegram` and `sendNoteViaBotApi`. The fork makes
`src/telegram-bot.ts` import `extractMarkerContent` from `src/telegram.ts`, so that file is no
longer strictly "self-contained" — don't "fix" the import back out.

**Build and dependencies (fork notes):**

- `package-lock.json` is regenerated by the local npm and diverges massively from upstream's
  (tens of thousands of lines) on every bump; that is expected, just run `npm install` after
  editing `package.json` and commit the result — don't try to reconcile it with upstream's.
- `npm install` may report `esbuild@… (postinstall) blocked because … allowScripts` on this
  machine. The build still works; only if esbuild's binary is actually missing, run
  `npm install-scripts approve esbuild` (or `npm install-scripts ls` to review).
- `npx tsc --noEmit` reports three *pre-existing* errors in `main.ts` — `settings` (TS2564,
  TS2612) and the `file-menu` handler (TS2769) — the same errors are in `upstream/main`.
  Confirm with `git diff upstream/main -- main.ts` before chasing anything.
- `npm run release` writes the minified bundle to `fork-release/vX.Y.Z/main.js` (via the fork's
  `--outdir` patch) and copies the docs next to it; the live `main.js` at the repo root is not
  touched. The fork's release tags are lightweight and named without a `v` prefix (`7.1.2`).
- Release flow: build the feature branch, `git merge --no-ff` into `main`, tag, then push the
  branch and the tag to both `origin` and `gitverse`.

**Upstream merge checklist:**

- Upstream history diverges from the fork at `9a1f4e7`, so upstream commits are *not*
  ancestors of `main` and a plain `git merge upstream/main` is conflict-heavy. The working
  approach (used for 6.3.0, 7.0.0 and 7.1.1) is: branch, `git checkout upstream/main -- .` to
  adopt the upstream tree, then re-apply the fork hunks above by hand. `AGENTS.md` itself is
  upstream's file too, so that checkout reverts it — restore this section with it.
- Upstream keeps *unreleased* `## x.y.z` sections at the top of `CHANGELOG.md`/`CHANGELOG_RU.md`
  ahead of the actual release. Check them before picking the fork bump number, or the fork
  version will collide with upstream's next release.
- Fork changelog convention: on bump, *move* the `Content markers feature (fork)` block to the
  newest `##` heading (don't duplicate it) — the release notes are taken from that section.
- `src/gui.ts` global marker settings must end up inside `generalCard` (upstream groups general
  options into one card), not directly in `containerEl`; the per-preset ones go inside the
  preset card after the default-preset toggle.
- `esbuild.config.mjs`: upstream doesn't ship the `--outdir` patch, so it must be re-applied —
  otherwise `npm run release` would overwrite the live `main.js` instead of writing to
  `fork-release/vX.Y.Z/`.
- Docs mirroring: the fork adds the marker section as a top-level `### 7.` in both `README`s
  (as a Features entry only) and as `### 3.2` in both `USER_GUIDE`s; upstream sections below
  shift by one (e.g. Buttons becomes `3.5` in the guide).
- `npm run lint` also lints the fork's untracked dirs (`.opencode/`, `fork-release/`, `docs/`),
  so it is noisy by design. For a clean signal lint tracked sources directly:
  `npx eslint main.ts src/ lang/` and `npx stylelint "styles.css"`.
- The `release` script hardcodes the version (`fork-release/vX.Y.Z` twice in `package.json`) —
  update it on every bump, then run `npm run release`.
