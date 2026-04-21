# Design Docs Index

This directory holds the **"why"** behind the code — decisions that are not obvious from reading the source. Rules, invariants, and tactical conventions live in the top-level `docs/*.md`; this folder is for reasoning that outlives any single file.

## Standing documents

- [core-beliefs.md](core-beliefs.md) — Project principles that trump local taste.

## ADRs

Architecture Decision Records use the filename pattern `NNN-kebab-title.md`, where `NNN` is a zero-padded sequence number.

- [001-graph-rendering-strategy.md](001-graph-rendering-strategy.md) — Render the workflow DAG in a Webview using React Flow + dagre. *(Accepted)*

### ADR template

```markdown
# NNN — <short title>

**Status:** Proposed | Accepted | Superseded by ADR-XXX
**Date:** YYYY-MM-DD

## Context
What forced this decision? What constraints are in play?

## Decision
What did we choose? State it as a rule, not a description.

## Consequences
What becomes easier? What becomes harder? What do we have to maintain as a result?
```

Keep ADRs short. If an ADR wants to be more than a page, it is probably two ADRs.
