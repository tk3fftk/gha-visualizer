# Exec Plans

How we turn an idea into merged code without losing context.

## Lifecycle

1. **Draft.** Create `active/NNN-short-slug.md` (zero-padded sequence, kebab-case slug). Start with the template below. This is the file you will revise — not a one-shot artifact.
2. **Review.** A plan is reviewable before any code exists. Cheap to change here, expensive later.
3. **Execute.** Code the plan. If the plan changes in flight, update the file in the same PR — out-of-date plans are worse than missing plans.
4. **Close.** On merge, `git mv` the plan from `active/` to `completed/`. Do not delete; the history is useful.

## Plan template

```markdown
# NNN — <short title>

## Context
What problem or need triggered this? What constraints matter? Link to the issue / discussion.

## Target
What will exist after this PR? Be concrete: file paths, function signatures, UI states.

## Out of scope
What this plan deliberately does not address. Protects the reviewer from scope creep.

## Verification
How do we know it worked end-to-end? Commands to run, manual steps to take, tests that must pass.
```

## Conventions

- One plan = one PR, ideally. If the work is larger, split it into sequential plans and mark dependencies at the top (`Follows: 003-foo`).
- Reference the plan filename in the PR description so reviewers can find it.
- Tech debt discovered while executing a plan goes into [tech-debt-tracker.md](tech-debt-tracker.md), not into scope creep.
