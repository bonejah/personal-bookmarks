# 📑 Personal Bookmark Manager

[![React](https://img.shields.io/badge/React-19-61DAFB?style=flat-square&logo=react)](https://react.dev/)
[![Vite](https://img.shields.io/badge/Vite-8-646CFF?style=flat-square&logo=vite)](https://vitejs.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-6-3178C6?style=flat-square&logo=typescript)](https://www.typescriptlang.org/)
[![TailwindCSS](https://img.shields.io/badge/TailwindCSS-v4-06B6D4?style=flat-square&logo=tailwindcss)](https://tailwindcss.com/)
[![Dexie.js](https://img.shields.io/badge/Database-IndexedDB%20(Dexie)-34D399?style=flat-square)](https://dexie.org/)
[![PWA](https://img.shields.io/badge/PWA-Installable-5A0FC8?style=flat-square)](https://vite-pwa-org.netlify.app/)
[![Vercel](https://img.shields.io/badge/Deploy-Vercel-000000?style=flat-square&logo=vercel)](https://vercel.com/)

A fast, offline-first personal bookmark manager built with **React 19, Vite, TypeScript, Tailwind CSS v4 and Dexie.js (IndexedDB)**.

Organize links into nested subjects (*Studies, News, AI, Weather, Dev, Work…*), with platform metadata detected automatically from the URL for YouTube, LinkedIn, GitHub, Twitter/X, weather services and news outlets.

**Live demo:** [personal-bookmarks-jade.vercel.app](https://personal-bookmarks-jade.vercel.app/)

---

## ✨ Features

### Organization

- **Nested subjects** — create folders inside folders; a parent lists the bookmarks of its whole subtree and its badge shows the rolled-up count. Folders expand and collapse in the sidebar.
- **Custom subjects** — create, edit (name, Lucide icon, accent color, parent folder) or delete a subject. Deleting a folder removes its descendants and their bookmarks, with undo.
- **Pinning** — pinned bookmarks always sort to the top.
- **Sorting and filtering** — sort by newest, oldest or alphabetical, and filter the grid by platform.

### Capture

- **Smart URL parser** — title, platform, badge detail and a suggested subject are derived from the URL alone, with no network request or page scraping:
  - **YouTube** — videos (with `img.youtube.com` thumbnail) and `@channel` handles
  - **LinkedIn** — `/in/` profiles and `/company/` pages
  - **GitHub** — `owner/repo` and user profiles
  - **Twitter / X** — `@username` handles
  - **Weather / News / AI** — classified from a known-host list, with a generic fallback for everything else
- **Duplicate detection** — URLs are normalized (protocol, `www.`, trailing slash, host case) before comparison, so the same link is not saved twice; path and query are preserved, since they are significant for things like YouTube video ids.

### Bulk editing

- **Selection mode** — select many bookmarks to pin, unpin, move or delete in one action.
- **Drag and drop** — drag a card (or a whole selection) onto a subject in the sidebar to move it.
- **Undo** — delete, bulk delete, move and folder deletion all show a toast with an Undo action.

### Data

- **100% local** — everything lives in your browser's IndexedDB. No backend, no account, no telemetry. The only outbound request is the favicon image fetched from Google's favicon service.
- **JSON backup** — export the whole library to a dated `.json` file and restore it later.
- **Browser bookmark import** — import a Netscape bookmark export (`.html`) from Chrome, Firefox, Edge or Safari; folder nesting becomes subjects and every link runs through the URL parser. Re-importing the same file skips duplicates instead of cloning them.
- **Replace or merge** — import merges by default, or clears the database first when "Replace All" is checked. A separate "Clear All Data" action wipes everything.

### Interface

- **Command palette** — `⌘K` / `Ctrl+K` to add a bookmark, create a subject, jump to any subject, toggle the theme or open the backup tools.
- **Keyboard shortcuts** — `n` adds a bookmark, `/` focuses the search field (both ignored while typing in a field).
- **Live search** — instant filtering by title, URL, domain, tag or platform detail.
- **Light and dark themes** — persisted in `localStorage`, with transitions suppressed during the switch so the UI repaints in a single flicker-free pass.
- **Accessible modals** — Escape to close, focus moved into the dialog and restored on close, Tab trapped inside, body scroll locked.
- **Installable PWA** — the app is precached by a service worker and updates itself automatically.

---

## 🛠️ Tech Stack

| Layer | Technology |
| :--- | :--- |
| **Framework** | [React 19](https://react.dev/) + [Vite 8](https://vitejs.dev/) |
| **Language** | [TypeScript 6](https://www.typescriptlang.org/) |
| **Styling** | [Tailwind CSS v4](https://tailwindcss.com/) (via `@tailwindcss/vite`) + glassmorphism UI |
| **Animation** | [Framer Motion](https://www.framer.com/motion/) |
| **Icons** | [Lucide React](https://lucide.dev/) |
| **Local database** | [Dexie.js](https://dexie.org/) (IndexedDB) + `dexie-react-hooks` |
| **PWA** | [vite-plugin-pwa](https://vite-pwa-org.netlify.app/) (Workbox) |
| **Linting** | [oxlint](https://oxc.rs/docs/guide/usage/linter.html) |
| **Testing** | [Vitest](https://vitest.dev/) + jsdom |
| **Hosting** | Static deploy on Vercel with SPA rewrites ([`vercel.json`](./vercel.json)) |

---

## 🚀 Getting Started

Requires **Node.js 18+** and npm.

```bash
git clone https://github.com/bonejah/personal-bookmarks.git
cd personal-bookmarks
npm install
npm run dev
```

Then open `http://localhost:5173`.

### Scripts

| Command | Description |
| :--- | :--- |
| `npm run dev` | Start the Vite dev server |
| `npm run build` | Type-check (`tsc -b`) and build to `dist/` |
| `npm run preview` | Serve the production build locally |
| `npm run lint` | Run oxlint |
| `npm test` | Run the test suite once |
| `npm run test:watch` | Run tests in watch mode |

Run a single test file or case:

```bash
npx vitest run src/utils/dedup.test.ts
npx vitest run -t 'always provides a favicon url'
```

---

## 🧪 Tests

Vitest covers the pure utilities — URL parsing, duplicate normalization, the category tree, the command-palette filter and the HTML bookmark parser. Test files live next to the code they cover as `src/**/*.test.ts`.

---

## 🌐 Deploy

The database runs entirely in the browser, so the app deploys as static files anywhere.

**Vercel CLI:**

```bash
npx vercel          # preview
npx vercel --prod   # production
```

**GitHub:** import the repository in the [Vercel Dashboard](https://vercel.com/dashboard). Vite is auto-detected (`Build: npm run build`, `Output: dist`), and [`vercel.json`](./vercel.json) rewrites every path to `index.html` so deep links work.

---

## 📂 Project Structure

```text
personal-bookmark/
├── public/                 # favicon.svg, icons.svg
├── src/
│   ├── components/         # Navbar, Sidebar, BookmarkGrid/Card, modals,
│   │                       # CommandPalette, Toast provider, icon helpers
│   ├── db/
│   │   └── database.ts     # Dexie schema (v2: nested folders) + seed data
│   ├── hooks/
│   │   └── useModalA11y.ts # Escape, focus trap/restore, scroll lock
│   ├── types/
│   │   └── bookmark.ts     # Category, Bookmark, PlatformType, ParsedUrlMetadata
│   ├── utils/
│   │   ├── categoryTree.ts       # subtree slugs & rolled-up counts
│   │   ├── commandFilter.ts      # command palette ranking
│   │   ├── dedup.ts              # URL normalization & duplicate check
│   │   ├── dnd.ts                # drag-and-drop dataTransfer type
│   │   ├── exportImport.ts       # JSON backup, restore, clear
│   │   ├── htmlBookmarkParser.ts # Netscape bookmark HTML import
│   │   └── urlParser.ts          # platform & metadata detection
│   ├── App.tsx             # layout, state ownership, all database writes
│   ├── index.css           # Tailwind v4 + light/dark theme variables
│   └── main.tsx            # entry point, service worker registration
├── vercel.json             # SPA rewrites
├── vite.config.ts          # React, Tailwind, PWA plugins
└── vitest.config.ts        # jsdom test environment
```

---

## 🔒 Privacy

Bookmarks never leave your device: there is no server, no sync and no analytics. Two things are worth knowing:

- Favicons are loaded from `https://www.google.com/s2/favicons?domain=…`, so Google sees the **domains** you save (not URLs, titles, tags or notes).
- Because data lives in IndexedDB, clearing site data, using a private window or switching browsers loses it. Use the JSON export for backups.

---

## 📄 License

Released under the [MIT License](LICENSE).
