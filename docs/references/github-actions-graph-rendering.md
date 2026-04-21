# GitHub Actions Workflow Graph — How It's Rendered

Primary-source reference for how the **official GitHub Actions workflow run page** renders its job DAG. Gathered by direct DOM / network inspection on a live run; no SDK or docs exist for this (the UI is closed source).

**Date of investigation:** 2026-04-21
**Target:** <https://github.com/apache/airflow/actions/runs/24674622880>

This doc records observed behavior so we can design `gha-visualizer` with or against this baseline without re-investigating. If the upstream UI is rewritten, retest and update — GitHub does not version-pin this view.

## Bottom line

GitHub uses **no external graph library**. The layout is plain CSS Flexbox; the edges are hand-generated SVG paths. The whole thing is one Catalyst controller (`action-graph`) on top of server-rendered HTML, with a `<streaming-graph-job>` Web Component for live status updates.

Zero hits for `dagre`, `elkjs`, `reactflow` / `xyflow`, `cytoscape`, `d3-dag`, `ranksep`, `nodesep` in the `workflow-run-*.js` chunk.

## Architecture

### Frameworks in play

| Layer | Tech | Evidence |
|---|---|---|
| Server render | Rails / ViewComponent | `data-view-component`, HTML fully populated on first byte |
| Client glue | [Catalyst](https://github.com/github/catalyst) + Turbo | `data-controller="action-graph"`, `data-action="…:action-graph#method"`, `data-targets`, `data-catalyst`, `data-turbo` |
| Job node | Web Component (`HTMLElement` subclass) | `<streaming-graph-job>` custom element; `connectedCallback` wires a WebSocket for status streaming |
| React | **Not used for the graph.** | React chunks load for other page regions (annotations, global UI) but not for `.WorkflowGraph` |

### Key JS chunk

`workflow-run-<hash>.js` — ~11 KB brotli / ~35 KB decompressed. Contains one Catalyst class registered as `action-graph` with these members:

- **Targets (single):** `canvas`, `visualGraph`, `zoomFit`, `zoomIn`, `zoomOut`, `stages`, `connectorLineHighlights`
- **Targets (multi):** `connectorLines`, `paths`, `pathHighlights`, `jobs`, `matrices`
- **Methods:** `fit`, `in`, `out`, `expandMatrix`, `mouseEnter`, `mouseLeave`, `updateJob`, `cancelEvent`

A source map (`workflow-run-*.map`) is referenced at the end of the chunk; in principle, original symbol names could be recovered.

## DOM structure

```
<div class="WorkflowGraph" …>
  <div>…header: "ci-amd-arm.yml", toolbar (fit / zoom-out / zoom-in)…</div>
  <div class="visual-graph" data-x="0" data-y="0">        ← pan origin (x,y in data attrs)
    <svg class="WorkflowConnectors" width="3352" height="4075">   ← one SVG for ALL edges
      <path class="WorkflowConnector" data-from="…" data-to="…" d="M 260 63 H 1012"/>
      <path class="WorkflowConnector" d="M 260 63 H 619 C 627.5 63 636 71.5 636 80 V 1474 C 636 1482.5 644.5 1491 653 1491 H 664"/>
      …(296 paths on the Airflow run)…
    </svg>
    <div class="WorkflowStage d-inline-flex flex-column">    ← "rank" column (10 on this run)
      <div class="WorkflowCard">
        <streaming-graph-job class="WorkflowJob"
                             data-job-id="…" data-group-id="…"
                             data-should-stream="airflow"
                             data-url="/apache/airflow/actions/runs/…/graph/job/build-info"
                             data-channel="…">
          …status icon, job title, duration…
        </streaming-graph-job>
      </div>
      …
    </div>
    …(more stages)…
  </div>
</div>
```

Observed counts on the Airflow run: **10 stages, 41 jobs, 53 cards, 296 connector paths, 0 canvases, 1 master SVG overlay for edges.**

## Layout algorithm

**There isn't one in the client.** Positioning is delegated entirely to CSS Flexbox:

1. Each `.WorkflowStage` is `d-inline-flex flex-column` → stages sit side-by-side (a horizontal row of columns); cards within stack vertically.
2. Stages are emitted by the server in topological order; i.e., the **rank assignment (Sugiyama step 1) happens server-side** from the workflow's `needs:` graph.
3. Vertex ordering within a stage (Sugiyama step 2) is also server-decided — HTML order = visual order.
4. Coordinate assignment (Sugiyama step 3) reduces to "ask the browser": flex does it.
5. Only **edge routing** runs client-side.

Direction: **left → right**, always. No `LR` / `TB` toggle.

## Edge routing

Client-side, after the DOM is laid out, the controller iterates `connectorLines` targets and sets each `path.d` by reading the source/target node `getBoundingClientRect()`.

Path style: **orthogonal (Manhattan) with rounded-cubic corners**. From the bundle (approx.):

```js
// "down" case: target is below+right of source
`M ${r.x+r.w} ${r.y}
 H ${e}
 C ${e+t/2} ${i} ${e+t} ${i+t/2} ${e+t} ${i+t}
 V ${a}
 C ${n} ${a+t/2} ${n+t/2} ${a+t} ${n+t} ${a+t}
 H ${s.x}`
```

Two variants are generated (`up` / `down`) depending on whether the destination is above or below the source's row. `t` is a corner radius constant.

All paths go into the single `<svg class="WorkflowConnectors">` overlay positioned absolutely over `.visual-graph`.

## Pan / zoom

- `data-x`, `data-y` on `.visual-graph` hold the pan offset.
- `fit` / `in` / `out` methods on the controller drive the toolbar buttons in the bottom-right.
- At rest (unzoomed, unpanned) `transform` is identity; scale / translate are applied by those methods. The container is natively scrollable (`scrollWidth=3360 > clientWidth=814` on the test page), so even without using the zoom buttons the user can pan by scrolling.

## Real-time updates

`<streaming-graph-job>` subscribes to a socket channel (`data-channel`, `data-streaming-url`) and listens for `socket:message`. `action-graph#updateJob` is wired as the action, so a pushed status change reruns edge routing as needed. For a **live** run, expect nodes to flip state without full page reload.

## What this means for `gha-visualizer`

This file is descriptive, not prescriptive — decisions live in an ADR — but the shape of the options this opens up:

- **Mirror GitHub's approach**: topological rank → HTML flex columns → SVG overlay for edges. Near-zero dependencies, maps cleanly to a VS Code webview, and the Domain Services layer stays pure TS (rank assignment is just a toposort).
- **Use a layout library** (dagre / ELK / xyflow): overkill for the canonical "jobs-with-needs" shape GitHub shows, but buys flexibility for UIs that want free placement, richer routing, or non-left-to-right orientations.

If you want to match GitHub's visual language, note: orthogonal edges with rounded corners, single SVG overlay, flex-driven node placement, no transform scaling at rest. Copying this is cheaper than wiring up dagre.

## Notes for a future re-check

- Same selectors (`.WorkflowGraph`, `.WorkflowStage`, `.WorkflowJob`, `.WorkflowConnector`, `streaming-graph-job`) should appear on any public workflow run page.
- `workflow-run-*.js` is the chunk to grep; its hash changes but the filename prefix is stable.
- If you see `react-flow__*` / `dagre`-prefixed classes next time, this doc is obsolete — GitHub will have switched libraries.
