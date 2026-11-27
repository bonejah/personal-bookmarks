# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

```bash
npm run dev          # Vite dev server on http://localhost:5173
npm run build        # tsc -b (type-check) then vite build -> dist/
npm run preview      # serve the production build locally
npm run lint         # oxlint (not ESLint)
npm test             # vitest run (single pass)
npm run test:watch   # vitest in watch mode
```

Run a single test file or test case:

```bash
npx vitest run src/utils/dedup.test.ts
npx vitest run -t 'treats www and trailing slash as the same url'
```

`npm run build` runs `tsc -b` first, so a type error fails the build even when Vite alone would succeed. Only `src/**/*.test.ts` files are picked up by Vitest (`vitest.config.ts`) — a test in a `.tsx` file will silently never run.

`vitest.config.ts` is deliberately separate from `vite.config.ts`: Vitest bundles its own Vite types, which conflict with this project's Vite 8 plugin types during `tsc -b`. Keep them separate.

## Architecture

A fully client-side React 19 + TypeScript SPA. There is no backend, no API and no server state: everything lives in the browser's IndexedDB. Deployed as static files on Vercel, where `vercel.json` rewrites all paths to `/index.html`.

### Data layer (`src/db/database.ts`)

Dexie (IndexedDB) is the single source of truth. `PersonalBookmarkDB` holds two tables, `categories` and `bookmarks`, currently at schema version 2 (v2 added `parentSlug` to `categories` for nested folders). Any new indexed field needs a new `this.version(n).stores({...})` block — never edit an existing version's schema, or existing users' databases fail to upgrade.

`seedDatabaseIfEmpty()` inserts `DEFAULT_CATEGORIES` and `DEFAULT_BOOKMARKS` only when the respective table is empty; `App` calls it once on mount.

Components never hold bookmark or category state. `App` reads both tables through `useLiveQuery` from `dexie-react-hooks`, so any write anywhere in the app (including inside the import modal) re-renders the UI automatically — no manual refetch or callback is needed after a mutation.

### State ownership (`src/App.tsx`)

`App` is the only stateful container: it owns the active category, the search query, every modal's open flag, the theme, and *all* database write handlers (`handleSaveBookmark`, `handleMoveBookmarks`, `handleDeleteCategory`, bulk handlers, …). Child components are presentational and receive callbacks. Put new persistence logic in `App` and pass it down rather than writing to `db` from a leaf component.

Destructive handlers follow a consistent **snapshot-then-undo** pattern: read the affected rows first, perform the write, then show a toast whose `action` re-inserts the snapshot. `handleDeleteCategory` does this for a whole subtree inside a single `db.transaction('rw', ...)`. Keep this pattern for any new destructive action.

### Category tree (`src/utils/categoryTree.ts`)

Categories are a tree linked by `slug` / `parentSlug` (slugs, not ids, are the relational key — `slug` is a unique index). Two helpers encode the tree semantics used everywhere:

- `collectSubtreeSlugs` — a folder's slug plus all descendants. Used by `BookmarkGrid` so a parent folder lists its descendants' bookmarks, and by delete so a folder removes its whole subtree.
- `buildRecursiveCounts` — per-slug counts rolled up to parents, for the sidebar badges.

The reserved slug `'all'` means "no category filter"; it is not a row in the database.

### URL metadata (`src/utils/urlParser.ts`)

`parseUrlMetadata` is pure, synchronous and offline: it derives title, platform, `platformDetail`, thumbnail and a suggested category **from the URL string alone** — it never fetches the page. Platform detection is an ordered `if/else` chain (YouTube → LinkedIn → GitHub → Twitter/X → weather hosts → news hosts → AI hosts → generic fallback), so a new platform must be inserted before any broader rule that would match it first (e.g. the news branch matches any hostname containing `news`). Every new branch sets `platform`, `suggestedCategorySlug`, `title` and `platformDetail` consistently, and adding a `PlatformType` means updating `src/types/bookmark.ts`, the brand icons in `PlatformIcons.tsx` and the grid's platform filter.

The only outbound network request the app makes is the favicon image, `https://www.google.com/s2/favicons?domain=<host>&sz=128`, loaded directly by the browser. It is the single thing that leaks a saved domain off-device; keep that in mind before adding other remote lookups.

### Import / export (`src/utils/exportImport.ts`, `src/utils/htmlBookmarkParser.ts`)

`importUserData` accepts both this app's JSON backup (`BackupData`, `version: 1`) and browser-exported Netscape bookmark HTML, sniffing the format by filename and content and falling back from a failed `JSON.parse` to the HTML parser. The HTML parser walks `DT`/`H3`/`DL` nesting with `DOMParser`, turning folders into categories with `parentSlug` links and running each link through `parseUrlMetadata`.

Deduplication goes through `normalizeUrl` in `src/utils/dedup.ts` (adds a protocol, lowercases the host, strips `www.` and a trailing slash, keeps path case and query because they can be significant, e.g. YouTube video ids). Both single-add and import use it, so re-importing a file skips rather than duplicates. Any new write path that accepts a URL should reuse `isDuplicateUrl` / `normalizeUrl` instead of comparing raw strings.

### Theming (`src/index.css`, `src/App.tsx`)

Tailwind CSS v4 via `@tailwindcss/vite` (no `tailwind.config.js`; `@import "tailwindcss"` in `index.css`). Colors come from CSS custom properties on `:root` (dark) overridden under `.light`, and `App` toggles the `light`/`dark` class on `documentElement` while persisting the choice in `localStorage` (the only `localStorage` use in the app).

Theme switching adds a `theme-no-transition` class for one frame (two nested `requestAnimationFrame` calls) so every panel repaints in a single pass; without it the many blurred `transition-*` surfaces animate independently and read as a flicker. Don't remove that class or the double rAF when touching theme code.

### Cross-cutting UI conventions

- **Toasts** — `ToastProvider` wraps `App` in `main.tsx`; use the `useToast()` hook's `showToast({ type, message, action })` for user feedback, including undo actions.
- **Modals** — every modal calls `useModalA11y(isOpen, onClose)` (`src/hooks/useModalA11y.ts`), which handles Escape, body-scroll lock, focus-in / focus-restore and Tab trapping, and returns the ref for the dialog container. New modals should use it rather than re-implementing that behavior.
- **Drag and drop** — bookmark cards are `draggable` and write a comma-separated id list to the `dataTransfer` type exported as `BOOKMARK_DND_TYPE` (`src/utils/dnd.ts`); sidebar categories are the drop targets and call `onMoveBookmarks`. The same handler serves bulk move from the grid's selection mode.
- **Icons** — `CategoryIcon` resolves a Lucide icon by *name string* at runtime, falling back to `Folder`. Icon and color choices offered in the UI come from `AVAILABLE_CATEGORY_ICONS` / `AVAILABLE_CATEGORY_COLORS` in `CategoryIcon.tsx`.
- **PWA** — `vite-plugin-pwa` with `registerType: 'autoUpdate'` and `registerSW({ immediate: true })` in `main.tsx`. The service worker precaches the build, so a stale cached shell is a plausible cause when a change doesn't appear in `npm run preview` or in production.

### Tests

Vitest with the `jsdom` environment and globals enabled. Covered today are the pure utilities only (`urlParser`, `dedup`, `categoryTree`, `commandFilter`, `htmlBookmarkParser`); there are no component or Dexie tests. The practical consequence: new logic is much easier to test if it lives in a pure function under `src/utils/` rather than inside a component.

## Notes

`README.md` is out of date — it claims React 18 / Vite 6 (actually React 19 / Vite 8 / TypeScript 6) and documents neither the nested folders, command palette (`Cmd/Ctrl+K`), keyboard shortcuts (`n`, `/`), bulk selection, drag-and-drop, HTML bookmark import, toasts/undo, nor the PWA. Treat the source as authoritative.
