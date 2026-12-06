# Marker hunks — exact code and anchors

The fork's content-marker patch, as verified against upstream 7.1.1. Apply each hunk after the
stated anchor. These are the fork's originals: reproduce them character for character, and do
not "improve" them while merging.

## 1. `src/types.ts`

Three edits. `TelegramChannel` — append the two optional overrides as the last fields, right
after `topicId?: number;`:

```ts
    isDefault: boolean;
    topicId?: number;
    postStartMarker?: string;  // per-channel override for start marker
    postEndMarker?: string;    // per-channel override for end marker
}
```

`TelegramSettings` — append after `customEmojiFetchedAt?: number;` (the last field):

```ts
    postStartMarker: string;  // default start marker for post extraction
    postEndMarker: string;    // default end marker for post extraction
```

`DEFAULT_SETTINGS` — append after `recentEmoji: [],` (the last entry):

```ts
    postStartMarker: ":::post-start-here",
    postEndMarker: ":::post-end-here",
```

## 2. `src/telegram.ts`

**Hook A** — the exported helper, inserted directly between `extractFrontmatter` and the
`// ─── Attachment collection (shared) ───` banner:

```ts
// ─── Post marker extraction ──────────────────────────────────────────────────

export function extractMarkerContent(body: string, startMarker: string, endMarker: string): string {
    const hasStart = !!startMarker;
    const hasEnd = !!endMarker;

    if (!hasStart && !hasEnd) return body;

    const startIdx = hasStart ? body.indexOf(startMarker) : -1;
    const endIdx = hasEnd ? body.indexOf(endMarker, startIdx !== -1 ? startIdx + startMarker.length : 0) : -1;

    if (startIdx !== -1 && endIdx !== -1 && startIdx < endIdx) {
        return body.slice(startIdx + startMarker.length, endIdx);
    }
    if (startIdx !== -1 && endIdx === -1) {
        return body.slice(startIdx + startMarker.length);
    }
    if (startIdx === -1 && endIdx !== -1) {
        return body.slice(0, endIdx);
    }
    return body;
}
```

**Hook B** — in `sendNoteToTelegram`, near the top. The anchor is the line pair
`const content = await app.vault.read(file);` / `const { body } = extractFrontmatter(content);`
followed by the `// ── Update Existing Post ──` banner (there is a second
`app.vault.read(file)` further down in the comments path —
`editNoteCommentsViaBotApi`-style — which must **not** be touched):

```ts
    const channel = { ...tg_channel, chatId: resolveChatId(tg_channel.chatId) };
    const content = await app.vault.read(file);
    const { body: rawBody } = extractFrontmatter(content);

    // Apply post markers (start/end extraction)
    const startMarker = channel.postStartMarker || settings.postStartMarker;
    const endMarker = channel.postEndMarker || settings.postEndMarker;
    const body = extractMarkerContent(rawBody, startMarker, endMarker);

    // ── Update Existing Post ──────────────────────────────────────────────────
```

Note `settings` here (the parameter), not `_settings`.

## 3. `src/telegram-bot.ts`

**Hook A** — the import, after the proxy import:

```ts
import { activeBotProxy, proxiedHttpsRequest } from "./proxy";
import { extractMarkerContent } from "./telegram";
import { t } from "../lang/helpers";
```

**Hook B** — the file header's self-containment claim, which this import falsifies. Update it
rather than deleting the import:

```ts
// Telegram Bot API send path — used when a preset posts via a "bot" or "bot-rich" method.
// Self-contained: only imports from markdown.ts, split.ts, proxy.ts and Obsidian's API —
// plus, in the fork, extractMarkerContent from telegram.ts (see "Fork additions" in AGENTS.md).
```

**Hook C** — in `sendNoteViaBotApi`, after `if (targets.length === 0) throw new Error(t.ERR_NO_CHAT_TARGETS);`:

```ts
    const content = await app.vault.read(file);
    const { body: rawBody } = extractFrontmatter(content);

    // Apply post markers (start/end extraction)
    const startMarker = channel.postStartMarker || _settings.postStartMarker;
    const endMarker = channel.postEndMarker || _settings.postEndMarker;
    const body = extractMarkerContent(rawBody, startMarker, endMarker);

    // ── Edit existing message ─────────────────────────────────────────────────
```

Note `_settings` here (the parameter is underscore-prefixed and otherwise unused), and
`channel` rather than `tg_channel`. The other two `extractFrontmatter` call sites in this file
are the comments path and must stay untouched.

## 4. `main.ts`

**Hook A** — the context-menu item, inserted between the split-marker item and the buttons item
(upstream rewrote the buttons item to `openInsert({ kind: "button" })` — insert around it, do
not revert it):

```ts
                menu.addItem((item) => {
                    item.setTitle(t.MENU_INSERT_SPLIT).setIcon("scissors").setSection(MENU_SECTION);
                    item.onClick(() => this.insertSplitMarker(editor));
                });

                menu.addItem((item) => {
                    item.setTitle(t.MENU_INSERT_CONTENT_MARKERS).setIcon("brackets").setSection(MENU_SECTION);
                    item.onClick(() => this.insertContentMarkers(editor));
                });
```

**Hook B** — the method, right after `insertSplitMarker`:

```ts
    // Inserts a pair of content markers (start + end) at the cursor, placing the cursor
    // between them so the user can immediately type the post content.
    private insertContentMarkers(editor: Editor): void {
        const startMarker = this.settings.postStartMarker || ":::post-start-here";
        const endMarker = this.settings.postEndMarker || ":::post-end-here";
        const cursor = editor.getCursor();
        const line = editor.getLine(cursor.line);
        const needsNewlineBefore = line.trim().length > 0;
        editor.replaceSelection(
            `${needsNewlineBefore ? "\n" : ""}${startMarker}\n\nContent goes here\n\n${endMarker}\n`
        );
        // Place cursor on the "Content goes here" line
        const newPos = editor.getCursor();
        editor.setCursor({ line: newPos.line - 2, ch: 0 });
        editor.focus();
    }
```

`brackets` is a valid Lucide icon name; an unknown name renders an empty button.

## 5. `src/gui.ts`

**Hook A — global settings, inside `generalCard`.** Anchor: the `alwaysSilent` toggle, before
the `// How accounts and bots reach Telegram` comment. The card variable is `generalCard`
(upstream groups general options into one card — do **not** put these in `containerEl`):

```ts
        new Setting(generalCard).setName(t.SETTING_POST_START_MARKER_NAME).setDesc(t.SETTING_POST_START_MARKER_DESC)
            .addText(text => text.setPlaceholder(t.SETTING_POST_START_MARKER_PLACEHOLDER).setValue(this.plugin.settings.postStartMarker)
                .onChange(async (v) => { this.plugin.settings.postStartMarker = v; await this.plugin.saveSettings(); }));

        new Setting(generalCard).setName(t.SETTING_POST_END_MARKER_NAME).setDesc(t.SETTING_POST_END_MARKER_DESC)
            .addText(text => text.setPlaceholder(t.SETTING_POST_END_MARKER_PLACEHOLDER).setValue(this.plugin.settings.postEndMarker)
                .onChange(async (v) => { this.plugin.settings.postEndMarker = v; await this.plugin.saveSettings(); }));
```

**Hook B — per-preset settings, inside the preset card.** Anchor: the default-preset toggle's
closing `.settingEl.addClass("telegram-preset-default");`, still inside the
`this.plugin.settings.channels.forEach((channel, index) => { … })` body. The empty-string case
must delete the override (that is the documented "clear it" gesture):

```ts
                .settingEl.addClass("telegram-preset-default");

            // Post markers settings
            new Setting(channelDiv).setName(t.SETTING_POST_START_MARKER_NAME).setDesc(t.SETTING_POST_START_MARKER_DESC)
                .addText(text => text.setPlaceholder(t.SETTING_POST_START_MARKER_PLACEHOLDER).setValue(channel.postStartMarker ?? this.plugin.settings.postStartMarker)
                    .onChange(async (v) => {
                        if (v === '') {
                            delete channel.postStartMarker;
                        } else {
                            channel.postStartMarker = v;
                        }
                        await this.plugin.saveSettings();
                    }));

            new Setting(channelDiv).setName(t.SETTING_POST_END_MARKER_NAME).setDesc(t.SETTING_POST_END_MARKER_DESC)
                .addText(text => text.setPlaceholder(t.SETTING_POST_END_MARKER_PLACEHOLDER).setValue(channel.postEndMarker ?? this.plugin.settings.postEndMarker)
                    .onChange(async (v) => {
                        if (v === '') {
                            delete channel.postEndMarker;
                        } else {
                            channel.postEndMarker = v;
                        }
                        await this.plugin.saveSettings();
                    }));
        });
    }
```

## 6. `lang/en.ts` and `lang/ru.ts`

Same two insertions in both files, at the same positions, under the **same keys**.

Six setting strings — after `SETTING_ALWAYS_SILENT_DESC`, before `SECTION_PRESETS`:

```ts
    SETTING_POST_START_MARKER_NAME: "Start marker",
    SETTING_POST_START_MARKER_DESC: "Text between this marker and the end marker will be published",
    SETTING_POST_START_MARKER_PLACEHOLDER: "Enter start marker (e.g. :::post-start-here)",
    SETTING_POST_END_MARKER_NAME: "End marker",
    SETTING_POST_END_MARKER_DESC: "Text between the start marker and this marker will be published",
    SETTING_POST_END_MARKER_PLACEHOLDER: "Enter end marker (e.g. :::post-end-here)",
```

```ts
    SETTING_POST_START_MARKER_NAME: "Маркер начала",
    SETTING_POST_START_MARKER_DESC: "Будет опубликован текст между этим маркером и маркером конца",
    SETTING_POST_START_MARKER_PLACEHOLDER: "Введите маркер начала (например, :::post-start-here)",
    SETTING_POST_END_MARKER_NAME: "Маркер конца",
    SETTING_POST_END_MARKER_DESC: "Будет опубликован текст между маркером начала и этим маркером",
    SETTING_POST_END_MARKER_PLACEHOLDER: "Введите маркер конца (например, :::post-end-here)",
```

One menu string — after `MENU_INSERT_SPLIT`. In `lang/en.ts`:

```ts
    MENU_INSERT_CONTENT_MARKERS: "Insert content markers",
```

In `lang/ru.ts`:

```ts
    MENU_INSERT_CONTENT_MARKERS: "Вставить маркеры контента",
```

## 7. `esbuild.config.mjs`

Upstream does not ship this; without it `npm run release` overwrites the live root `main.js`.

Top of file:

```js
import esbuild from "esbuild";
import { existsSync, mkdirSync } from "fs";

const prod = process.argv[2] === "production";

// Parse --outdir from args (e.g. --outdir fork-release/v6.2.2)
const outdirIdx = process.argv.indexOf("--outdir");
const outdir = outdirIdx !== -1 ? process.argv[outdirIdx + 1] : null;

// Ensure outdir exists if specified
if (outdir && !existsSync(outdir)) {
    mkdirSync(outdir, { recursive: true });
}
```

In the `esbuild.context({ … })` options, replacing `outfile: "main.js",`:

```js
    outfile: outdir ? undefined : "main.js",
    outdir: outdir || undefined,
```

## 8. Version and release script

`manifest.json` + `package.json` version → the new fork version; add it to `versions.json`
(keeping the fork's previous entry, which upstream drops). Add to `package.json` scripts:

```json
    "release": "node esbuild.config.mjs production --outdir fork-release/vX.Y.Z && node -e \"const fs=require('fs'),p=require('path');const d='fork-release/vX.Y.Z';['manifest.json','styles.css','CHANGELOG.md','CHANGELOG_RU.md','README.md','README_RU.md','USER_GUIDE.md','USER_GUIDE_RU.md'].forEach(f=>{if(fs.existsSync(f))fs.copyFileSync(f,p.join(d,f))})\"",
```

Replace `vX.Y.Z` in **both** places.
