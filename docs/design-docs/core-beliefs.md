# Core Beliefs

Principles that override local taste. When a PR conflicts with one of these, the PR loses — or the belief gets explicitly amended in the same PR.

## 1. Strict TypeScript, no escape hatches

`tsconfig.json` has `strict: true`. We do not use `any`, `@ts-ignore`, or `@ts-expect-error` to paper over real type errors. If the type system is wrong, fix the type; if the code is wrong, fix the code.

## 2. Small public surface

Every `contributes.*` entry in `package.json` (command, view, setting, menu) is a forever-commitment — removing one is a breaking change for users and workspace configs. Don't add one speculatively. Each entry needs a reason that would read well in release notes.

## 3. Bundle, don't ship `node_modules`

The published VSIX ships `dist/extension.js` only. Dependencies are bundled or externalized; `node_modules/` never ships. This keeps install time fast and makes the extension's real footprint visible.

## 4. Tests run in a real Extension Host

We never mock the `vscode` module. Tests exercise the actual API via `@vscode/test-electron`. Mocked tests lie about behavior VS Code actually has, and that gap is where reliability bugs hide.

## 5. Agents are first-class contributors

The repository is laid out so a coding agent can find what it needs in one hop from `AGENTS.md`. We prefer **mechanical enforcement** (types, lints, structural tests, bundler config) over prose rules, because prose rots and mechanics do not. When mechanics are not yet in place, we write the rule down and score it honestly in [QUALITY_SCORE.md](../QUALITY_SCORE.md).
