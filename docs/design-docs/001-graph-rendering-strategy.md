# 001 — Graph rendering strategy: React Flow in a Webview

**Status:** Accepted
**Date:** 2026-04-21

## Context

The extension's core value is visualizing a GitHub Actions workflow as a DAG (jobs connected by `needs:`). Before writing code, we had to decide how to render it.

We investigated the native GitHub Actions workflow graph (via Chrome DevTools against a real Apache Airflow run) and confirmed it is a **bespoke implementation**: server-rendered HTML with CSS Flexbox for node layout, a single overlay `<svg>` containing hand-drawn orthogonal connector paths, a Catalyst controller (`action-graph`) for zoom/pan, and `<streaming-graph-job>` Web Components for live status. No third-party graph library (dagre, ELK, React Flow, Cytoscape, d3-dag) is used.

Three strategies were weighed for `gha-visualizer`:

- **A. GitHub-style custom** — Flexbox ranks + one SVG overlay for edges, computed by us.
- **B. dagre + custom SVG** — external layout engine, self-rendered nodes/edges.
- **C. External graph library** — delegate layout, rendering, and interaction (zoom/pan/hover) to a library.

A/B require us to own zoom, pan, fit-to-window, hover highlighting, edge path math, and many edge cases before we have an MVP. The crossing-minimization step in A alone is non-trivial.

Of the external libraries, **React Flow (xyflow)** fits best: its `smoothstep` edge type is visually indistinguishable from GitHub's orthogonal-with-rounded-corners connector style, zoom/pan/minimap/selection come out of the box, and `dagre` plugs in for layered layout in ~30 lines. Bundle impact (~200 KB gzipped for React + React Flow + dagre) is acceptable for a VS Code Webview.

## Decision

Render the workflow graph in a **VS Code Webview using React + React Flow**, with **dagre** computing layered (left-to-right) layout.

- Domain Services (`src/services/`) produce a **plain graph model** (`{ nodes: Node[], edges: Edge[] }`) from the parsed workflow. They remain free of `vscode` and React — unit-testable in isolation.
- The Webview layer (`webview/`) consumes that model and is the **only place** React, React Flow, and dagre are imported.
- Edges use React Flow's `smoothstep` type to match GitHub's visual language without hand-rolled SVG.
- The Webview is bundled as a separate esbuild entry (`webview/index.tsx` → `dist/webview.js`), per [DESIGN.md §Bundle contract](../DESIGN.md) and [references/esbuild-bundling.md](../references/esbuild-bundling.md).

## Consequences

**Becomes easier**

- MVP (read YAML → render DAG) is reachable in days, not weeks. Zoom/pan/fit/minimap are free.
- Visual parity with GitHub is cheap: `type: "smoothstep"` + Primer-like CSS tokens.
- Domain Services stay pure — `Workflow → Graph` is a testable pipeline, independent of rendering.

**Becomes harder / maintenance cost**

- A second esbuild entry (webview) must be maintained. Its target is `browser`/`iife`, not Node.
- Runtime dependencies grow: `react`, `react-dom`, `@xyflow/react`, `dagre`. All are bundled into `dist/webview.js` (no `node_modules/` ships, per [core-beliefs §3](core-beliefs.md)).
- We inherit React Flow's upgrade cadence. Pin a minor version and upgrade deliberately.
- If matrix/sub-workflow expansion grows complex, we may need React Flow sub-flows or custom node types — still cheaper than rebuilding zoom/pan ourselves.

**Non-goals of this decision**

- Real-time job status streaming (comparable to GitHub's `streaming-graph-job`) — revisit in a later ADR once the static graph lands.
- Matching GitHub's exact CSS pixel-for-pixel — we aim for *feel*, not a clone.
