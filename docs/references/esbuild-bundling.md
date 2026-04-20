# esbuild — Bundling Rules

What [`esbuild.js`](../../esbuild.js) does and when to edit it.

## Contract

| Field | Value | Why |
|---|---|---|
| `entryPoints` | `src/extension.ts` | Single entry today; webview bundles will be added as additional entry points. |
| `bundle` | `true` | VS Code loads one file. |
| `format` | `cjs` | VS Code's extension host requires CommonJS. |
| `platform` | `node` | Extension runs in Node, not the browser. |
| `outfile` | `dist/extension.js` | Must match `main` in `package.json`. |
| `external` | `['vscode']` | The host supplies this; bundling it breaks at runtime. |
| `minify` | `true` in production, `false` in dev | Readable stack traces during development. |
| `sourcemap` | `false` in production, `true` in dev | We do not ship sourcemaps. |
| `sourcesContent` | `false` | Even dev sourcemaps do not inline source — keeps `dist/` small. |

## Modes

- `node esbuild.js` — one-shot dev build.
- `node esbuild.js --watch` — rebuild on change (used by `pnpm run watch:esbuild`).
- `node esbuild.js --production` — minified, no sourcemaps (used by `pnpm run package`).

## Problem matcher

`esbuild.js` registers an `esbuild-problem-matcher` plugin that prints `[watch] build started` / `build finished` markers. The VS Code tasks config (`.vscode/tasks.json`) pairs this with a problem matcher so errors surface in the Problems panel during the watch task.

Do not remove this plugin — F5 Extension Development Host relies on it to know when the build is done before launching.

## When to edit `esbuild.js`

- **Adding a webview bundle** → add a second `entryPoints` entry (e.g. `src/webview/index.ts`) with `platform: 'browser'` and `format: 'iife'`. Do NOT try to cram it into the same build: the extension host and webview have different targets.
- **Adding a native dep that cannot be bundled** → add it to `external` and ensure it is listed under `dependencies` (not `devDependencies`) so it ships in the VSIX.
- **Changing the output path** → update `main` in `package.json` and `.vscodeignore` in the same PR.

## What NOT to do

- Do not switch to webpack or another bundler without an ADR in [docs/design-docs/](../design-docs/). esbuild is fast, simple, and sufficient.
- Do not add `vscode` to `dependencies`. It is host-provided.
- Do not bundle test code into `dist/`. Tests compile via `tsc -p . --outDir out` — separate pipeline.
