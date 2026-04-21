# Agent Instructions — gha-visualizer

VS Code extension that visualizes GitHub Actions workflows.

**Status:** Scaffold stage. Only the `helloWorld` command is wired up; real workflow parsing and visualization are not yet implemented.

This file is the **table of contents** for agents working in this repo. Deeper guidance lives in `docs/`. Read the doc matching your task before editing code — do not try to reconstruct conventions from source alone.

## Agent quickstart

1. Before editing `src/`, skim [docs/DESIGN.md](docs/DESIGN.md) for the layered architecture and import rules.
2. Before starting new work, check [docs/exec-plans/active/](docs/exec-plans/active/) for an existing plan; if none, write one (see [docs/exec-plans/README.md](docs/exec-plans/README.md)).
3. After every code change, run `pnpm run check-types && pnpm run lint`. Before opening a PR, run `pnpm run compile`.
4. When adding tests, follow [docs/TESTING.md](docs/TESTING.md) — tests run inside a real Extension Host; do not mock the `vscode` module.
5. If a convention feels wrong, fix the doc in the same PR. Stale docs are worse than missing docs.

## Commands

| Task | Command |
|---|---|
| Install deps | `pnpm install` |
| Type-check | `pnpm run check-types` |
| Lint | `pnpm run lint` |
| Compile (type-check + lint + bundle) | `pnpm run compile` |
| Production bundle | `pnpm run package` |
| Run tests | `pnpm run test` |
| Watch (esbuild + tsc) | `pnpm run watch` |

## Docs index

- [docs/DESIGN.md](docs/DESIGN.md) — Layered architecture, project structure, bundle contract, activation policy.
- [docs/TESTING.md](docs/TESTING.md) — Mocha + `@vscode/test-electron` conventions and the pre-test hook chain.
- [docs/RELIABILITY.md](docs/RELIABILITY.md) — Disposables, error surfacing, deactivation semantics.
- [docs/QUALITY_SCORE.md](docs/QUALITY_SCORE.md) — Per-domain quality grades and current gaps.
- [docs/design-docs/index.md](docs/design-docs/index.md) — ADRs and design notes (the "why" behind the code).
- [docs/design-docs/core-beliefs.md](docs/design-docs/core-beliefs.md) — Project principles that trump local taste.
- [docs/exec-plans/README.md](docs/exec-plans/README.md) — How to write and lifecycle a plan.
- [docs/exec-plans/tech-debt-tracker.md](docs/exec-plans/tech-debt-tracker.md) — Known debt, continuously paid down.
- [docs/references/vscode-extension-api.md](docs/references/vscode-extension-api.md) — VS Code API pointers and repo-local naming conventions.
- [docs/references/esbuild-bundling.md](docs/references/esbuild-bundling.md) — Bundling rules and when to edit `esbuild.js`.
- [docs/references/github-actions-graph-rendering.md](docs/references/github-actions-graph-rendering.md) — How github.com itself renders the workflow DAG (observed 2026-04-21).

## Invariants (hard rules)

- **Strict TypeScript.** `tsconfig.json` has `strict: true`. Do not add `any` or `@ts-ignore` to silence errors — fix the type.
- **`vscode` is always external.** Never import `vscode` in files that run outside the Extension Host (future pure-logic modules must stay `vscode`-free so they are testable in isolation).
- **Commands are declared, then registered.** Every `contributes.commands[*].command` in `package.json` must be registered via `vscode.commands.registerCommand` in `activate()`, and every disposable pushed to `context.subscriptions`.
- **Test files match `**/*.test.ts` under `src/test/`.** The test runner relies on this pattern.
- **Bundle, don't ship sources.** The published artifact is `dist/extension.js` (CommonJS, Node platform, `vscode` external). See [docs/references/esbuild-bundling.md](docs/references/esbuild-bundling.md).

## Where to ask for clarification

- The **"why"** behind a convention → [docs/design-docs/](docs/design-docs/).
- User-facing copy (marketplace description, features) → [README.md](README.md).
- Build / bundler questions → [docs/references/esbuild-bundling.md](docs/references/esbuild-bundling.md).
- VS Code API questions → [docs/references/vscode-extension-api.md](docs/references/vscode-extension-api.md), then upstream https://code.visualstudio.com/api.
