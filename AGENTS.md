# Dialogue Tree

A browser-only Next.js editor for branching dialogue. There is no server and no account; the project
is saved in the browser's localStorage. The [README](README.md) lists the commands and explains how to
use the app, and `docs/README.md` routes to everything else.

This repo follows the project documentation standard, canonical in the `project-docs-standard` skill.

- This repository is public, docs included. Write nothing here about private projects or data.
- Pushing `master` publishes nothing. Pushing it to the `deploy` branch rebuilds the public demo at
  <https://henrybzhang.github.io/dialogue-tree/>.
- Open the dev server through `localhost` or HTTPS. Over plain HTTP on a network address the page
  crashes on load, because `src/stores/useProjectStore.ts:newId` uses `crypto.randomUUID`, which
  browsers offer only in secure contexts.

## Verification

| Change | Checks |
|---|---|
| `src/` or config | `pnpm test` (formatting, lint, types; there are no behavior tests), then use the changed view in a browser |
| Build, base path, or anything about to be deployed | `pnpm build` |
| `docs/` | `docs-lint` |
