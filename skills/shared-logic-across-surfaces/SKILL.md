---
name: shared-logic-across-surfaces
description: Share one TypeScript/React package between two apps in the same repo (browser extension + web app). Use when the user says "use the shared logic skill", "share logic", "make it shared", "both extension and web app need this", "deduplicate this between extension and website", or asks for a monorepo `packages/shared` / `@scope/shared` package. Covers what goes in shared vs per-app adapters, subpath exports, host injection for shared UI, and wiring both consumers. Do NOT use for a single-app project, for copy-pasting code into two sibling folders, or for publishing an npm package.
---

# Shared Logic Across Surfaces

One workspace package, consumed by two (or more) apps in the **same repo**.
Reference implementation: `@share-tracker/shared` in ShareTracker
(WXT extension at repo root + Next.js app in `nepse-web/`).

## What "our way" means — read this first

When the user invokes this skill, they mean exactly this shape:

```
repo/
  package.json                 <- workspaces: ["packages/*", ...apps]
  packages/shared/             <- @scope/shared, the ONLY shared package
    package.json               <- subpath "exports", peerDeps for host frameworks
    src/
      types.ts  format.ts  cn.ts
      engine/                  <- pure domain logic (no I/O, no DOM, no storage)
      <domain>/                <- pure domain logic + types, grouped by feature
      ui/<feature>/            <- React components, host-free (see Host injection)
  app-a/                       <- e.g. WXT extension (keeps its existing folder/name)
  app-b/                       <- e.g. Next.js web app (keeps its existing folder/name)
```

Not these — do not substitute them:

- A `src/shared-logic/` folder inside one app. Dead end: the other app cannot import it cleanly.
- Copy-pasting the same file into both apps, however obvious the duplication.
- A sibling folder outside the repo with relative `../shared` imports.
- Publishing to npm. The package is `private: true`, version `0.0.0`, `workspace:*` only.
- A new internal `utils/` folder in a single-app project. That is normal refactoring, not this skill.

If the two apps are in **separate folders/repos with different package managers**
(e.g. web app on bun, extension on pnpm), say so and propose moving them under one
repo root with one workspace + one package manager **before** creating the package.
Do not create a shared folder floating between two repos.

## The placement test

For every file/function/component, answer in order:

1. **Will ≥2 apps need it, identically?** No → private to that app. Stop.
2. **Is it free of host I/O?** (no storage, fetch, DB, DOM scrape, framework server APIs)
   Yes → shared. No → it is an *adapter*: keep it in the app, and put only its
   pure core / types / interface in shared.
3. **Does it render UI?** Shared UI must receive host capabilities via props/context
   (Host injection below). If it cannot be made host-free, keep it private until it can.

| Shared (`packages/shared/src`) | Adapter (stays in each app) |
|---|---|
| Domain types, enums, constants | `chrome.*` / WXT `#imports`, content-script DOM scraping |
| Pure math/transforms: totals, merges, scoring, parsing strings → typed rows | Storage: `chrome.storage`, IndexedDB/Dexie schemas, localStorage keys |
| Formatters (money, %, dates), `cn()` | Fetching: API URLs, auth-token handling, background-worker messaging |
| Layout/state codecs, presets, filter logic | Next.js server code, DB/ORM queries, auth session |
| React UI given a host store/callbacks via context | Implementing that host store (Dexie-backed, chrome-backed, API-backed) |
| Test fixtures / demo data (pure) | Router wiring, page entrypoints, manifest/config |

Hard rule: grep must stay clean — shared code imports **none** of:
`chrome.`, `browser.`, `#imports`, `wxt`, `next/server`, `dexie`,
host-page selectors, or any app's internal `@/...` alias.

## Package skeleton

`packages/shared/package.json` — subpath exports per feature, never one god-barrel
(each app bundles only what it imports, and a broken feature import fails loudly):

```json
{
  "name": "@scope/shared",
  "version": "0.0.0",
  "private": true,
  "type": "module",
  "exports": {
    "./types": "./src/types.ts",
    "./format": "./src/format.ts",
    "./cn": "./src/cn.ts",
    "./engine": "./src/engine/index.ts",
    "./<domain>": "./src/<domain>/index.ts",
    "./ui/primitives": "./src/ui/primitives/index.ts",
    "./ui/<feature>": "./src/ui/<feature>/index.ts"
  },
  "dependencies": { "clsx": "...", "tailwind-merge": "..." },
  "peerDependencies": {
    "react": "^19", "react-dom": "^19", "lucide-react": "...", "radix-ui": "..."
  }
}
```

- Real `dependencies`: only framework-free libs the shared code uses.
- `peerDependencies`: anything the host app must supply/provide its own single copy of
  (react, react-dom, radix, icon sets, editor libs like Lexical). Never duplicate React.
- Each feature folder has an `index.ts` barrel; consumers import from the subpath, not deep files.

Source layout mirrors features the apps share, e.g.:

```
src/engine/            pure computation, grouped/split per file (<500 lines)
src/<domain>/          types + pure helpers for one domain noun
src/ui/<feature>/      components + hooks, host-injected
src/ui/primitives/     wrappers around radix etc. (shared so both apps style identically)
```

## Wire each consumer (do all of these, every time)

1. Root `package.json`: `"workspaces": ["packages/*"]` (+ app folders if the repo
   convention uses them), and the app depends on `"@scope/shared": "workspace:*"`.
2. Each app's `tsconfig.json` `paths` — note the relative prefix differs per app depth:

```json
"@scope/shared/engine": ["<relative>/packages/shared/src/engine/index.ts"],
"@scope/shared/types":  ["<relative>/packages/shared/src/types.ts"],
"@scope/shared/ui/<feature>": ["<relative>/packages/shared/src/ui/<feature>/index.ts"]
```

3. Re-export shims where an app already has import paths: keep the old path working,
   e.g. `<app>/src/lib/engine/index.ts` → `export * from '@scope/shared/engine'`.
   Migrate call sites to the `@scope/shared/*` import over time; shims are the bridge, not the goal.
4. Reinstall at the root (`bun install` or the repo's manager) so workspace links resolve.
   Do not hand-edit `node_modules`.

## Host injection for shared UI

Shared components never read storage, fetch, or touch the host page. The consumer
supplies a store object; shared code defines only the interface + context:

```tsx
// packages/shared/src/ui/journal/JournalHost.tsx
export interface JournalStore {
  loadEntries(): Promise<JournalEntry[]>;
  saveEntry(e: JournalEntry): Promise<void>;
}
const JournalHostContext = createContext<JournalStore | null>(null);
export function JournalHostProvider({ store, children }: { store: JournalStore; children: ReactNode }) {
  return <JournalHostContext.Provider value={store}>{children}</JournalHostContext.Provider>;
}
export function useJournalStore(): JournalStore {
  const s = useContext(JournalHostContext);
  if (!s) throw new Error('JournalHostProvider missing');
  return s;
}
```

Each app implements `JournalStore` its own way (Dexie in the extension, API sync in
the web app) and renders `<JournalHostProvider store={...}><JournalScreen /></JournalHostProvider>`.
Same pattern for callbacks: pass `onOpenScrip?: (symbol: string) => void` as a prop
instead of reaching for a router/`window.open`/extension API inside shared code.

## Procedure (top-down, verify after each step)

1. **Confirm the shape**: ≥2 apps, same repo (or agreed move to one root), one package
   manager for the workspace. If version skew blocks sharing (e.g. editor lib `0.39`
   in the extension vs `0.50` in the web app), align versions first or keep that
   component private — never paper over skew with two copies in shared.
2. **Skeleton first**: create `packages/shared` with `types.format/cn` moved verbatim,
   wire ONE consumer, get its typecheck green. Only then wire the second.
3. **Move pure logic next**: types → formatters → engine/domain. One feature at a time;
   after each move, delete the app-local copy and re-typecheck both apps.
4. **Move UI last**, converting direct storage/fetch/router access to host props/context
   as you go. Keep old import paths alive with shims during the move.
5. **Finish**: no duplicate implementation remains in any app; shims are either removed
   (call sites migrated) or documented as intentional.

Verify (adapt commands to the repo, but always check **both** apps):

- Root install succeeds; each app's typecheck passes (`tsc --noEmit` / `bun run compile`).
- `grep -RnE "chrome\.|browser\.|#imports|from 'wxt'|next/server|dexie" packages/shared/src` → no hits.
- Build both apps if the repo has a build; confirm shared code appears from the package, not a copy.

## Ambiguity rules

- "Share this" + only one app exists → do not create the package; build it as a normal
  internal module and note it can be promoted later.
- "Share this" but the logic needs host I/O → share the pure core + types, keep one
  adapter per app. Show the split to the user before writing it.
- Unsure whether a file belongs in shared → apply the placement test out loud in one
  line per file; if still unclear, ask. Never guess by moving code.
- The user names a feature from a reference project (e.g. "like ShareTracker's journal"):
  copy the *structure* (package layout, host pattern), never the other project's
  domain code, names, or data.
