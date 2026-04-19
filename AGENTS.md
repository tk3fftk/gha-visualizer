# Agent Instructions — gha-visualizer

VS Code extension that visualizes GitHub Actions workflows. Currently at early scaffold stage.

## Tech Stack

- **Language**: TypeScript (strict mode)
- **Runtime**: VS Code Extension Host (Node.js)
- **Bundler**: esbuild (see [esbuild.js](esbuild.js))
- **Package manager**: pnpm
- **Test framework**: Mocha via `@vscode/test-cli` / `@vscode/test-electron`
- **Linter**: ESLint with `typescript-eslint`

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

## Project Structure

```
src/
  extension.ts          # Entry point: activate() / deactivate()
  test/
    extension.test.ts   # Mocha test suites
dist/                   # esbuild output (gitignored)
out/                    # tsc output for tests (gitignored)
esbuild.js             # Build configuration
```

## Key Conventions

- Entry point is `src/extension.ts` — exports `activate()` and `deactivate()`
- Commands are declared in `package.json` under `contributes.commands` and registered via `vscode.commands.registerCommand()` in `activate()`
- Bundle target: `dist/extension.js` (CommonJS, Node platform, `vscode` is external)
- Test files must match `**/*.test.ts` pattern inside `src/test/`
- ESLint rules: enforce `curly`, `eqeqeq`, `semi`, `no-throw-literal`, and camelCase/PascalCase imports

## Development Workflow

1. Press **F5** to launch Extension Development Host with the extension loaded
2. The `watch` task (esbuild + tsc) runs automatically as the default build task
3. Tests run via the VS Code Testing view or `pnpm run test`

## Extension Manifest

The extension activates on its contributed commands (see `activationEvents` in [package.json](package.json)). The `main` field points to `dist/extension.js`.
