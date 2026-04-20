# Quality Score

A living per-domain rubric. Agents update this file when they notice a gap or close one. The grade reflects **current reality**, not aspiration.

## Rubric

- **A** — Meets the invariant described in the linked doc, has mechanical enforcement (lint rule, type, or test), and has meaningful test coverage.
- **B** — Meets the invariant, but enforcement is by convention only (documented, not mechanical).
- **C** — Partially meets the invariant, or enforcement is ad-hoc. Known gaps listed.
- **D** — Invariant is documented but not followed, or documentation itself is missing / stale.
- **F** — Broken or actively misleading. Fix before shipping new work in this area.

## Current grades

| Domain | Grade | Gaps | Owner |
|---|---|---|---|
| Activation / Commands | B | Only `helloWorld` registered. No error paths tested. No lint rule that `contributes.commands` ↔ `registerCommand` stay in sync. | — |
| Testing | C | Scaffolding only; zero meaningful assertions about extension behavior. | — |
| Bundling | A | esbuild config is minimal and correct; `vscode` properly externalized. | — |
| Docs (agent-facing) | B | This PR lifted the grade from D. Next step: a lint or CI check that every link in `AGENTS.md` resolves. | — |
| Reliability | C | Patterns documented in [RELIABILITY.md](RELIABILITY.md) but not enforced. No `OutputChannel` wired up yet. | — |
| Security | n/a | No network, no secrets, no persistence. Add this row when that changes. | — |
| Linting | B | ESLint covers the basics (`curly`, `eqeqeq`, `semi`, `no-throw-literal`, naming). No custom rules yet to enforce layered-architecture imports. | — |

## When to update this file

- After closing a gap listed above (raise the grade, trim the row).
- After noticing a new gap (lower the grade or add a row, with a one-line reason).
- When adding a new domain (e.g. "Webviews" once we have one).

Do **not** update this file just to mark progress on a feature — the grade is about the harness, not the roadmap. Feature progress belongs in [exec-plans/](exec-plans/).
