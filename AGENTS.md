# AGENTS.md — Project Knowledge & Instructions

## Project Overview

**Publish to Telegram** is an Obsidian community plugin (v6.2.2) that publishes notes to Telegram channels, groups, forum topics, and personal messages. It supports posting as a user account (mtcute / User API) or as a bot (Bot API), with both standard and rich-text Telegram formatting.

- **Plugin ID:** `publish-to-telegram`
- **Author:** pan4ratte (Mark Ingram / Ingrem)
- **License:** AGPL-3.0
- **Min Obsidian:** 1.13.0
- **Upstream repo:** `https://github.com/pan4ratte/obsidian-publish-to-telegram`
- **Fork repo:** `https://github.com/nodeus/obsidian-publish-to-telegram`

## Fork Additions

This fork adds one custom feature on top of upstream:

### Content Markers

Users can wrap a portion of a note with configurable markers (`:::post-start-here` / `:::post-end-here`) to publish only the text between them. Markers can be set globally or per-preset.

**Files containing content marker code:**
| File | What was added |
|------|---------------|
| `src/types.ts:41-42,126-127,147-148` | `postStartMarker`/`postEndMarker` fields on `TelegramChannel`, `TelegramSettings`, defaults |
| `src/telegram.ts:91-111,914-916` | `extractMarkerContent()` function + call in account publish path |
| `src/telegram-bot.ts:9,808-810` | Import + call in bot publish path |
| `main.ts:121,168-172,418-427,492-498,562-574,624-631` | Editor menu command, `insertContentMarkers()`, `writeSplitMarkerLinks()` |
| `src/gui.ts:2504-2510,2634-2651` | Global + per-preset marker settings UI |
| `lang/en.ts:40-45,196` | English strings |
| `lang/ru.ts:40-45,196` | Russian strings |

## Tech Stack

- TypeScript, esbuild bundler, Obsidian plugin API
- **mtcute** library (`@mtcute/web`, `@mtcute/html-parser`, `@mtcute/wasm`) for Telegram MTProto client
- ESLint with `eslint-plugin-obsidianmd`
- Node.js browser polyfills (`path-browserify`, `buffer`, `stream-browserify`, etc.)
- Tests: Node.js built-in test runner (`node --test`)

## Build & Test Commands

```bash
npm install          # Install dependencies
npm run dev          # Build in dev/watch mode (outputs to ./main.js)
npm run build        # Build production (outputs to ./main.js)
npm run release      # Build release bundle (outputs to ./fork-release/vX.Y.Z/)
npm test             # Run tests (builds test files + runs node --test)
npm run lint         # Run ESLint
```

## Build Outputs

| Command | Output | Purpose |
|---------|--------|---------|
| `npm run dev` | `./main.js` | Development (watch mode, unminified) |
| `npm run build` | `./main.js` | Production (minified, for Obsidian plugin store) |
| `npm run release` | `./fork-release/vX.Y.Z/` | Full release bundle (minified + docs) |

### Release bundle structure

`fork-release/vX.Y.Z/` contains everything needed for a manual install:
- `main.js` — bundled plugin
- `manifest.json` — Obsidian manifest
- `styles.css` — plugin CSS
- `CHANGELOG.md` / `CHANGELOG_RU.md` — changelogs
- `README.md` / `README_RU.md` — documentation
- `USER_GUIDE.md` / `USER_GUIDE_RU.md` — user guides

### How esbuild output path works

`esbuild.config.mjs` parses `--outdir` from CLI args:
- No `--outdir` → uses `outfile: "main.js"` (root)
- With `--outdir <dir>` → uses `outdir: <dir>`, esbuild outputs `main.js` inside it
- The `release` script passes `--outdir fork-release/vX.Y.Z` and copies docs via a Node.js one-liner

## Project Structure

```
├── main.ts                    # Plugin entry point (SendToTelegramPlugin class)
├── src/
│   ├── types.ts               # TypeScript interfaces & defaults
│   ├── telegram.ts            # MTProto client, message sending/editing
│   ├── telegram-bot.ts        # Bot API publishing method
│   ├── gui.ts                 # Settings tab, modals, UI components (~3400 lines)
│   ├── markdown.ts            # Markdown-to-Telegram conversion
│   ├── split.ts               # Note splitting logic (\split markers)
│   ├── util.ts                # Utility functions
│   ├── emoji*.ts              # Emoji picker, cache, data, search, inline
│   └── custom-emoji.ts        # Custom emoji thumbnail/preview
├── lang/
│   ├── en.ts                  # English strings
│   ├── ru.ts                  # Russian strings
│   └── helpers.ts             # i18n helper functions
├── tests/                     # Test suite
├── styles.css                 # Plugin CSS
├── manifest.json              # Obsidian plugin manifest
└── package.json               # NPM config
```

## Git Workflow (GitFlow)

- **Branches:** `main` (stable), `develop` (integration), `feature/*`, `release/*`, `hotfix/*`
- **Remotes:** `origin` (fork), `upstream` (original), `gitverse` (mirror)
- **Merge strategy:** Non-fast-forward (`--no-ff`) for feature/release/hotfix merges
- **Versioning:** Semantic (major.minor.patch) in `manifest.json`, `package.json`, `versions.json`

### Feature Branch Workflow

```bash
git checkout -b feature/my-feature main
# ... work ...
git add . && git commit -m "feat: description"
git checkout main
git merge --no-ff feature/my-feature
git branch -d feature/my-feature
```

### Upstream Sync Workflow

```bash
git fetch upstream
git checkout -b feature/merge-upstream-X.Y.Z main
git merge upstream/main
# Resolve conflicts
git add . && git commit -m "feat: merge upstream X.Y.Z"
git checkout main
git merge --no-ff feature/merge-upstream-X.Y.Z
```

## Key Conventions

- **Commit messages:** Conventional commits format (`feat:`, `fix:`, `docs:`, etc.)
- **Localization:** All user-facing strings go in `lang/en.ts` and `lang/ru.ts`
- **Settings:** New settings go in `TelegramSettings` interface in `src/types.ts` with defaults in `DEFAULT_SETTINGS`
- **UI:** Settings UI is in `src/gui.ts` — the `TelegramSettingsTab` class
- **Publishing paths:** Two parallel implementations — account API (`src/telegram.ts`) and bot API (`src/telegram-bot.ts`)

## Common Pitfalls

1. **When adding a new setting:** Add to `TelegramSettings` interface, `DEFAULT_SETTINGS`, `lang/en.ts`, `lang/ru.ts`, and the settings UI in `gui.ts`
2. **When modifying publish logic:** Both `telegram.ts` (account) and `telegram-bot.ts` (bot) need parallel changes
3. **Content markers are in BOTH paths:** Any change to marker logic must be applied to both `sendNoteViaTelegram` and `sendNoteViaBotApi`
4. **CSS changes:** The plugin's styles are in `styles.css` — avoid naming collisions with Obsidian's own classes
5. **Upstream sync:** When merging upstream, check that content marker code (7 files listed above) is preserved
