***English** · [Deutsch](README.de.md)*

# i18n-overlay — runtime GUI translation for Paperclip

Translates the Paperclip interface at runtime via a swappable JSON language
file. The seed language is German (`de.json`); additional languages are
just more JSON files following the same schema.

## What it does

- The engine runs in the browser and replaces visible interface text with
  translations from the dictionary.
- It translates:
  - **Text nodes** by **exact match** (the trimmed node text must be a 1:1
    key in `text`), and
  - a **whitelist of attributes** — `placeholder`, `title`, `aria-label` —
    by exact match against `attr`.
- **Anything untranslated stays English** (fallback): if a key is missing or
  the translation is empty/identical, the original text is left unchanged.
- **User data is never touched.** Because only exact chrome strings (fixed
  interface text) are matched, dynamic content such as task titles, project
  names, or comments is left alone — they aren't dictionary keys.
- **Skip list:** content inside `script`, `style`, `code`, `pre`, `textarea`
  and `[contenteditable="true"]` is left out.

## Architecture in brief

The core is a **framework-free engine** (`src/engine.ts`):

- On start, a one-time pass over the DOM tree (`translateTree`).
- Then a **`MutationObserver`** that live-translates newly inserted nodes,
  `characterData` changes, and attribute changes (filtered to the whitelisted
  attributes). The engine's own writes are recognized via a `WeakMap` and
  ignored, so no infinite loop occurs.
- A **page-lifetime singleton** (`ensureStarted`) ensures the engine starts
  only once per page lifetime; mounting it multiple times is a harmless no-op.

The same engine is shared by **two delivery paths**.

## Two delivery paths

### A) Paperclip plugin (primary path)

A UI plugin that mounts an invisible sidebar slot component
(`I18nOverlayMount`), which starts the engine on first mount.

- **Build:**
  ```
  pnpm build
  ```
  This runs `tsc` followed by `scripts/build-ui.mjs`. esbuild bundles mount +
  engine + the **inlined dictionary** self-contained into `dist/ui/index.js`
  (react and the plugin SDK stay external bare specifiers that the host loader
  shims).
- **Install:** via Paperclip's plugin manager. Plugin ID:
  `paperclip.i18n-overlay`.
- **Update resilience:** runs through the plugin system and never touches
  the Paperclip core — survives Paperclip updates.

### B) Userscript (fallback)

A standalone userscript for Tampermonkey/Violentmonkey, in case the plugin
path isn't available.

- **Build:**
  ```
  pnpm build:userscript
  ```
  This runs `esbuild.userscript.mjs` and writes `dist/paperclip-de.user.js`
  (userscript header + bundled engine + inlined dictionary).
- **Install:** import the file into Tampermonkey/Violentmonkey.
- **Update resilience:** maximal — never touches Paperclip.
- **`@match` note:** the userscript matches only `http://localhost:*/*` and
  `http://127.0.0.1:*/*` by default (the default of
  `npx paperclipai onboard`). If Paperclip is bound to a LAN/Tailnet address
  or a hostname, add an extra `@match` line in `src/userscript/header.txt`
  and rebuild with `pnpm build:userscript`.

## Maintaining / growing the dictionary

`src/dictionary/de.json` is the **source of truth**. Structure:

```json
{
  "$meta": { "language": "de", "version": 1 },
  "text": { "Projects": "Projekte", "Run routine": "Routine ausführen" },
  "attr": {}
}
```

- `text` — map of original interface text to translation (exact match on
  text nodes).
- `attr` — same logic for the whitelisted attributes.

### Harvesting new strings

```
PAPERCLIP_UI_SRC=/path/to/paperclip/ui/src pnpm harvest
```

`tools/harvest.ts` runs Babel over the Paperclip UI sources
(`ui/src/**/*.tsx`), collects JSX text candidates and attribute strings
(`placeholder`, `title`, `aria-label`, `label`), and adds **new** keys with
an **empty value** to `de.json`. Existing translations are left untouched.
Test/story files (`.test.`, `.stories.`) are skipped; JSX text is
whitespace-normalized. At the end the tool reports how many keys are still
untranslated (empty).

> Because this plugin lives **standalone, outside** the Paperclip monorepo,
> the path to the UI sources must be pointed at the `ui/src` directory of a
> Paperclip checkout via the `PAPERCLIP_UI_SRC` environment variable. If the
> directory is missing, the tool aborts with a message.

### Workflow

1. `pnpm harvest` — collect new keys with empty values.
2. Translate the empty values in `de.json`.
3. Rebuild: `pnpm build` and/or `pnpm build:userscript`.

> **Important:** the dictionary is embedded into both bundles at **build
> time**. A changed `de.json` only takes effect **after a rebuild**. The
> reason is a plugin-UI loader limitation: the host loads the plugin UI as a
> blob; relative imports and raw JSON imports aren't loadable on that path —
> so the dictionary is inlined. "Swappable language file" therefore applies
> at the dev/build level, not at runtime.

## Known limits / risks

- **String matching against the finished GUI is fragile.** If a new Paperclip
  version changes an interface text, the dictionary entry no longer matches —
  then the string simply stays English. This **degrades safely** (never
  wrong, only untranslated). After Paperclip updates, run `pnpm harvest`
  again to see new/changed strings.
- **No interpolation/plurals in v1.** Composite strings like "3 of 5" are not
  an exact match and stay English.
- **The plugin path (A) depends on the shared host DOM.** Slot UIs share the
  host DOM today, which is why the engine can see the whole interface. If a
  future Paperclip were to isolate slot UIs in iframes, path A would break —
  then the userscript fallback (path B) takes over.
- **Reversible.** Disable the plugin or turn off the userscript → the
  interface is English again. No data is modified.

## Development / tests

```
pnpm test        # Vitest + jsdom: engine + harvest (15 tests)
pnpm typecheck   # tsc --noEmit
pnpm build       # plugin bundle to dist/ui/index.js
pnpm build:userscript   # dist/paperclip-de.user.js
pnpm harvest     # collect new strings from ui/src/**/*.tsx
pnpm clean       # delete dist/
```

### File structure

```
src/
  engine.ts             framework-free translation engine + singleton
  dictionary/de.json    dictionary (source of truth)
  manifest.ts           plugin manifest (ID paperclip.i18n-overlay, sidebar slot)
  worker.ts             plugin worker entrypoint
  index.ts              plugin entrypoint
  ui/
    Mount.tsx           invisible sidebar mount, starts the engine
    index.ts            UI entry (bundled by build-ui.mjs)
  userscript/
    entry.ts            userscript entry (starts the engine)
    header.txt          userscript header (@match etc.)
scripts/build-ui.mjs    bundles the plugin UI to dist/ui/index.js
esbuild.userscript.mjs  builds dist/paperclip-de.user.js
tools/harvest.ts        Babel harvest of UI strings
test/                   Vitest suites (engine + harvest)
```

## Manual smoke test (to be run by the user)

These steps are to be performed **in-app against a running Paperclip** and
are not part of the automated tests.

### Plugin mode

1. Start Paperclip in dev — `pnpm dev` at the repo root.
2. In the plugin manager, enable the `paperclip.i18n-overlay` plugin for a
   company.
3. Reload the GUI.
4. Check:
   - Seed strings appear in German — e.g. in the sidebar
     "Projects" → "Projekte", "Run routine" → "Routine ausführen".
   - Untranslated strings stay English.
   - User content (e.g. task titles) is untouched.

### Userscript mode

1. Install `dist/paperclip-de.user.js` in Tampermonkey/Violentmonkey.
2. Reload Paperclip.
3. Check the same seed strings as above (German present, the rest English,
   user content untouched).

## Adding a new language

The seed dictionary is German, but nothing is German-specific. To add a
language, copy `src/dictionary/de.json` to e.g. `xx.json`, set
`$meta.language`, translate the values, point the build at it, and rebuild.
The harvest/translate/rebuild workflow above is language-agnostic.

## License

Apache-2.0. See [LICENSE](LICENSE).

Built against Paperclip's official, MIT-licensed
[`@paperclipai/plugin-sdk`](https://github.com/paperclipai/paperclip). This
is an independent, third-party plugin and is not affiliated with or endorsed
by Paperclip AI.
