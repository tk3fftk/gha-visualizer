# Reliability

Rules for keeping the extension well-behaved inside VS Code.

## Disposables

Every `Disposable` returned by a `vscode.*` registration **must** be pushed to `context.subscriptions` in `activate()`. VS Code calls `dispose()` on each entry when the extension deactivates (window close, extension disable, reload). Forgetting this leaks handlers across dev-host reloads and produces duplicated event firings that are painful to debug.

Current `src/extension.ts` already does this for `gha-visualizer.helloWorld`. Preserve the pattern.

## Error surfacing

- **User-visible failures:** `vscode.window.showErrorMessage(...)`. Keep the message short, actionable, and free of stack traces.
- **Diagnostics (developer-facing):** `console.error` / `console.warn`. These appear in the Extension Development Host's Debug Console.
- **Never `throw` out of a command handler without a user-facing message.** VS Code swallows the throw and shows a generic "command failed" toast, which tells the user nothing.

When we add persistent logs, route them through a single `vscode.OutputChannel` (named `GHA Visualizer`) so users can copy output into bug reports.

## Activation

- Prefer command-triggered activation (empty `activationEvents` + commands in `contributes.commands`) over `onStartupFinished`. Cold-start cost is charged to every user whether they use the extension or not.
- If we later need workspace-aware activation, use the most specific event available (e.g. `workspaceContains:.github/workflows/**/*.yml`) rather than broad ones.
- Keep `activate()` synchronous and fast. Defer I/O to the first command invocation.

## Deactivation

`deactivate()` is best-effort. VS Code may terminate the host process without calling it (crash, force quit). **Do not rely on it for critical cleanup** — use `context.subscriptions` for anything that must run, or persist state as soon as it changes via `context.workspaceState.update(...)`.

## Failure modes to watch for

- **Unhandled promise rejections inside command handlers** → surface with `showErrorMessage`, log the error object to `console.error`.
- **Blocking the extension host with sync I/O** → always use async APIs.
- **Leaking webview panels** → track them in a `Set` and dispose on deactivate.
