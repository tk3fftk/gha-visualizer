# Tech Debt Tracker

Running log of known gaps, smells, and stale pieces. Paid down continuously in small PRs rather than in painful end-of-quarter bursts.

Format: `- [ ] <item> — <one-line rationale>`. Strike (`[x]`) or delete when resolved.

## Active

- [ ] `README.md` is still the Yeoman / VS Code generator template. Rewrite before the first marketplace publish so users see real feature copy, not placeholder text.
- [ ] `CHANGELOG.md` is effectively empty. Add an `Unreleased` section and start capturing user-visible changes per PR.
- [ ] `vsc-extension-quickstart.md` is generator boilerplate. Either adopt and maintain it or delete it — do not leave it to rot.
- [ ] Only `gha-visualizer.helloWorld` exists. It is a placeholder and should be replaced (not supplemented) by the first real command.
- [ ] `activationEvents: []` is correct for today, but revisit when we add views / language features — list events explicitly rather than falling back to `onStartupFinished`.
- [ ] No CI configured. Add a workflow that runs `pnpm run compile` + `pnpm run test` on PRs before merging anything risky.
- [ ] No custom ESLint rule enforcing that `contributes.commands` ↔ `activate()` `registerCommand` calls stay in sync. Candidate for mechanical enforcement once the command list grows past two.

## Resolved

_(none yet)_
