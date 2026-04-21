# 001 — Workflow graph MVP (static rendering)

## Context

Per [ADR-001](../../design-docs/001-graph-rendering-strategy.md), we render workflow DAGs in a Webview using React Flow. This plan delivers the **static** MVP: user opens a `.github/workflows/*.yml`, runs a command, and sees the DAG. No live status, no matrix expansion yet.

The plan establishes the full layering (parser → graph model → webview) so future features have a skeleton to extend. It also lands the Webview esbuild entry referenced by [DESIGN.md §Bundle contract](../../DESIGN.md) as a future need.

## Target

### New files

- `src/services/workflow-parser.ts`
  - `parseWorkflow(yaml: string): Workflow` — YAML → domain model (`js-yaml`).
  - Domain types in `src/services/types.ts`: `Workflow`, `Job`, `JobId`, with `needs` normalized to `JobId[]`.
  - **No `vscode` import.** Unit-testable.

- `src/services/graph-model.ts`
  - `toGraph(workflow: Workflow): Graph` — returns `{ nodes: GraphNode[]; edges: GraphEdge[] }`.
  - `GraphNode = { id: JobId; label: string }`. `GraphEdge = { id: string; source: JobId; target: JobId }`.
  - **No `vscode`, no React.**

- `src/ui/graph-webview.ts`
  - `openWorkflowGraph(context: ExtensionContext, uri: Uri): Promise<void>` — creates a `WebviewPanel`, loads `dist/webview.js` + `dist/webview.css`, posts an `initGraph` message with the `Graph` payload.
  - Uses `webview.asWebviewUri` + a strict CSP.

- `webview/index.tsx`
  - React entry. On message `initGraph`, mount `<WorkflowGraph graph={...}/>`.

- `webview/WorkflowGraph.tsx`
  - Computes layered layout with `dagre` (direction `LR`, sensible `ranksep`/`nodesep`).
  - Renders `<ReactFlow>` with `nodes`, `edges`, `edgeTypes={{}}` default, `defaultEdgeOptions={{ type: 'smoothstep', pathOptions: { borderRadius: 16 } }}`.
  - Includes `<Background/>`, `<Controls/>`, `<MiniMap/>`.

- `webview/tsconfig.json`
  - `jsx: react-jsx`, `lib: ["DOM", "ES2022"]`, `module: ESNext`. Separate from the extension `tsconfig.json`.

- `src/test/services/workflow-parser.test.ts`, `src/test/services/graph-model.test.ts`
  - Pure-logic tests (still run inside Extension Host per TESTING.md; they just don't use `vscode`).

### Modified files

- `package.json`
  - `contributes.commands`: add `gha-visualizer.openWorkflowGraph` — title "GHA Visualizer: Open Workflow Graph".
  - `activationEvents`: leave empty; activation via the new command.
  - `dependencies`: `js-yaml`, `react`, `react-dom`, `@xyflow/react`, `dagre`.
  - `devDependencies`: `@types/js-yaml`, `@types/react`, `@types/react-dom`, `@types/dagre`.
- `src/extension.ts`
  - Register `gha-visualizer.openWorkflowGraph`; the handler resolves the active editor's `Uri` (or prompts) and calls `openWorkflowGraph`.
- `esbuild.js`
  - Add a second build config: entry `webview/index.tsx`, outfile `dist/webview.js`, `platform: "browser"`, `format: "iife"`, `bundle: true`, `loader: { ".css": "css" }`, external: none (React + React Flow get bundled).
  - Extension entry (`src/extension.ts`) stays `platform: "node"`, `format: "cjs"`, `external: ["vscode"]`.
- `.vscodeignore`
  - Ensure `webview/` source is excluded from the VSIX; only `dist/` ships.

## Out of scope

- Live job status / streaming updates (no equivalent of GitHub's `<streaming-graph-job>`).
- Matrix job expansion / collapsible groups.
- Multi-workflow navigation, workflow run history, log viewers.
- Authentication / GitHub API calls (see [DESIGN.md §What's deliberately missing](../../DESIGN.md)).
- Theming beyond respecting VS Code's `vscode-*` CSS variables for background/foreground.
- Pixel-perfect match to GitHub's rendering — `smoothstep` edges + rounded-card nodes is enough.

## Verification

**Build & lint**
- `pnpm run compile` succeeds (type-check + lint + bundle for both entries).
- `dist/extension.js` and `dist/webview.js` both produced; neither bundles `vscode`.
- `pnpm run package` produces a VSIX whose contents (`unzip -l`) show `dist/` only, no `webview/` or `node_modules/`.

**Unit tests**
- `pnpm run test` — new suites for `workflow-parser` (parses jobs, normalizes `needs: string | string[]`, handles empty) and `graph-model` (node/edge counts, edge ids, missing `needs` target handled).

**End-to-end manual**
1. Open a repo containing `.github/workflows/ci.yml` in the Extension Development Host (F5).
2. With the YAML file active, run **Command Palette → GHA Visualizer: Open Workflow Graph**.
3. A Webview panel opens beside the editor, rendering the DAG with left-to-right layout.
4. Verify: zoom in/out, pan, fit-to-view, minimap all work. Edges are orthogonal with rounded corners.
5. Try a workflow with fan-out/fan-in (multiple `needs:`). Edges route cleanly, no overlap on simple cases.
6. Try a malformed YAML — command surfaces an error via `window.showErrorMessage`, does not crash.

## Follow-ups (not this PR)

- ADR-002 on real-time job status strategy (polling vs. GitHub webhooks vs. no-op).
- Matrix expansion — likely uses React Flow sub-flows or a custom node type.
