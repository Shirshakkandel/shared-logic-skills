# shared-logic-skills

Agent skills for sharing one TypeScript/React package between two apps in the
same repo — e.g. a browser extension and its web app.

## Skills

### `shared-logic-across-surfaces`

Share logic between a browser extension and a web app via one workspace
package (`packages/shared`, `@scope/shared`) instead of copy-pasting code
into both apps.

Covers:

- What goes in the shared package vs. per-app adapters (placement test)
- Subpath exports (`./engine`, `./ui/<feature>`, …) and host-framework peers
- Wiring both consumers: workspaces, `tsconfig` paths, re-export shims
- Host injection for shared UI (store/callbacks via context — no storage,
  fetch, or router inside shared components)
- Top-down migration procedure and verification in both apps

Use it when you say: "share logic", "make it shared", "both extension and web
app need this", or "deduplicate this between extension and website".

Do **not** use it for a single-app project or for publishing an npm package.

## Install

```bash
npx skills add Shirshakkandel/shared-logic-skills
```

Pick the `shared-logic-across-surfaces` skill and your agent (OpenCode, Claude
Code, Cursor, Codex, …) when prompted. Works with any agent that supports the
open `SKILL.md` format.

## Update

```bash
npx skills update
```

## Origin

This is the pattern used by ShareTracker
(`@share-tracker/shared`): a WXT extension and a Next.js web app sharing pure
domain logic and host-free UI, with all `chrome.*` / DOM / storage code kept
in per-app adapters. The skill generalizes that setup to any
extension + web app (or app + app) pair.
