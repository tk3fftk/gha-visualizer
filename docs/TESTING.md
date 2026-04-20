# Testing

## Runner

Tests run under `@vscode/test-cli` + `@vscode/test-electron`. This spins up a real VS Code Extension Host, loads the extension, and executes Mocha suites inside it. Configuration lives in [`.vscode-test.mjs`](../.vscode-test.mjs).

## File layout

- Test sources: `src/test/**/*.test.ts`.
- Compiled output: `out/` (via `pnpm run compile-tests`, which runs `tsc -p . --outDir out`).
- The runner discovers tests by the `**/*.test.ts` pattern — keep the suffix.

## Pre-test hook chain

`pnpm run test` depends on `pretest`, which runs **three** steps in order:

```
pnpm run compile-tests   # tsc → out/
pnpm run compile         # check-types + lint + esbuild bundle → dist/
pnpm run lint            # eslint src (again; keeps CI honest)
```

If any step fails, tests do not run. When a test seems to hang at startup, suspect `compile-tests` or `compile` — re-run them directly to see the error.

## Adding a test

```ts
// src/test/my-feature.test.ts
import * as assert from 'assert';
import * as vscode from 'vscode';

suite('my-feature', () => {
  test('registers the command', async () => {
    const commands = await vscode.commands.getCommands(true);
    assert.ok(commands.includes('gha-visualizer.helloWorld'));
  });
});
```

## What NOT to do

- **Do not mock the `vscode` module.** Tests run inside a real Extension Host — use the actual API. Mocks here lie about behavior VS Code actually has.
- **Do not rely on global state between tests.** Mocha runs each `test` in order within a `suite`, but do not depend on cross-suite ordering.
- **Do not call `activate()` manually.** The Extension Host activates the extension for you based on `activationEvents`.

## Coverage

No coverage tooling yet. When we add it, it must run as part of `pnpm run test` (not a separate command) so CI measures the same runs developers see locally.
