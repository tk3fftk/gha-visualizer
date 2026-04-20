# Design

How the extension is organized, why, and what rules keep it that way.

## Layered architecture

VS Code extensions naturally form layers. We make them explicit so agents (and humans) can reason about dependency direction without reading every file:

```
Manifest         (package.json → contributes.*, activationEvents)
   ↓
Activation       (src/extension.ts → activate / deactivate)
   ↓
Command Handlers (thin — validate input, dispatch into services)
   ↓
Domain Services  (future: workflow parser, graph model, layout)
   ↓
VS Code UI       (future: webview, tree view, status bar)
```

**Import rule:** layers only depend downward. A Domain Service must not `import 'vscode'` or call a Command Handler. This is currently informal — there is only one file — but **every new module must respect it** so that Domain Services remain unit-testable outside an Extension Host.

**Cross-cutting concerns** (logging, telemetry, settings) enter through a single explicit module when we add them. Do not sprinkle `vscode.workspace.getConfiguration(...)` calls across services; wrap them.

## Project structure

```
src/
  extension.ts          # Entry: activate() / deactivate()
  test/
    extension.test.ts   # Mocha suites (see docs/TESTING.md)
dist/                   # esbuild output (gitignored)
out/                    # tsc output for tests (gitignored)
esbuild.js              # Build configuration (see docs/references/esbuild-bundling.md)
eslint.config.mjs       # Flat ESLint config
tsconfig.json           # Strict TS, targets ES2022 / Node16 modules
```

As the codebase grows, new modules land under `src/<layer>/` — e.g. `src/services/workflow-parser.ts`, `src/ui/graph-view.ts`. Resist flat dumps into `src/`.

## Extension manifest

- **`main`** points to `dist/extension.js` (the bundled output, not `src/extension.ts`).
- **`contributes.commands`** is the source of truth for command IDs. Every entry here must have a matching `vscode.commands.registerCommand` call in `activate()`. The linter does not currently check this — future mechanical enforcement candidate.
- **`activationEvents`** is currently empty, which means the extension activates only via its contributed commands (VS Code 1.74+ behavior). When we add views or language features, list their activation events explicitly and prefer the most specific event available (`onView:...`, `onLanguage:yaml`) over `onStartupFinished`.

## Bundle contract

- Entry: `src/extension.ts` → Output: `dist/extension.js`.
- Format: `cjs`. Platform: `node`. Externals: `vscode`.
- Production: minified, no sourcemaps. Dev: unminified with sourcemaps.
- The published VSIX ships `dist/` only — `src/`, `out/`, `node_modules/` are excluded via `.vscodeignore`.

Details and change guidance: [references/esbuild-bundling.md](references/esbuild-bundling.md).

## Development workflow

1. `pnpm install` once after clone.
2. Press **F5** in VS Code to launch an Extension Development Host with the extension loaded. The default build task (`watch`) runs esbuild and `tsc --noEmit` in parallel.
3. Edit code. esbuild rebuilds `dist/extension.js` on save; `tsc --noEmit` reports type errors in the Problems panel.
4. Run tests via the Testing view or `pnpm run test`.
5. Before committing: `pnpm run compile` (type-check + lint + bundle).

## What's deliberately missing

- No HTTP client, no external API calls. If/when the extension fetches workflow metadata from GitHub, a `docs/SECURITY.md` and a dedicated `src/clients/` layer must land in the same PR.
- No state persistence beyond `context.workspaceState` / `globalState`. Document any new persistence surface in an ADR under `docs/design-docs/`.
- No webview. When we add one, its bundle gets a separate esbuild entry point (see [references/esbuild-bundling.md](references/esbuild-bundling.md)).
