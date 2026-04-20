# VS Code Extension API — Reference

Pointers to the parts of the VS Code API this extension uses or is likely to use, plus repo-local naming conventions.

## Upstream (primary source)

- API root: https://code.visualstudio.com/api
- Namespace reference: https://code.visualstudio.com/api/references/vscode-api
- Contribution points (`package.json` `contributes.*`): https://code.visualstudio.com/api/references/contribution-points
- Activation events: https://code.visualstudio.com/api/references/activation-events
- Extension manifest: https://code.visualstudio.com/api/references/extension-manifest

Always read the upstream docs for the truth. This file links to the bits we touch most.

## Namespaces we use (or will)

| Namespace | Used for | Notes |
|---|---|---|
| `vscode.commands` | Registering command handlers | Every entry in `contributes.commands` must have a matching `registerCommand`. |
| `vscode.window` | Messages, status bar, output channels, webviews | Prefer `showErrorMessage` for user-visible failures. |
| `vscode.workspace` | Workspace files, configuration, file system events | Watch `.github/workflows/**/*.yml` when we implement detection. |
| `vscode.Uri` / `vscode.workspace.fs` | Path + I/O | Never use `node:fs` directly — it breaks on remote / virtual workspaces. |
| `vscode.WebviewPanel` | Future: rendering the workflow graph | Webview bundle lives in its own esbuild entry point when added. |

## Repo-local naming conventions

- **Command IDs:** `gha-visualizer.<verb-noun>` (kebab-case). Examples: `gha-visualizer.helloWorld` (placeholder), future `gha-visualizer.showGraph`.
- **View IDs / setting prefixes:** `ghaVisualizer.<…>` (camelCase). VS Code accepts either, but views and settings use camelCase by convention in the ecosystem.
- **Output channel name:** `GHA Visualizer` (title case, space-separated). One channel for the whole extension.

## Gotchas worth remembering

- The `vscode` module is supplied by the host; never install it as a dependency. It is an `external` in `esbuild.js` and a `devDependency` only for types.
- `workspaceContains:` activation events support globs and are cheaper than `onStartupFinished`. Use them when activation depends on files.
- `Thenable<T>` is VS Code's alias for `PromiseLike<T>`. Return `Promise<T>` from our own code; accept `Thenable<T>` from API callers.
