# Changelog

All notable changes to this skill will be documented in this file.

The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.2.0] — 2026-06-01

### Changed
- **Renamed skill from `completion-truth-audit` to `impostor-hunt`.** New tagline: *Hunt the impostor. Spare the honest work.* The phenomenon the skill catches is unchanged; the name now matches the job.
- Verdict tier labels: `Confirmed impersonation` → `Confirmed impostor`, `Suspected impersonation` → `Suspected impostor`. `Causally aligned` and `Undecidable` unchanged.
- Slash command: `/completion-truth-audit` → `/impostor-hunt`.
- Directory layout: top-level `completion-truth-audit/` skill folder → `impostor-hunt/`. Marketplace `source` updated.

### Added
- **Auto-trigger.** The skill now self-activates when a turn declares completion (done / implemented / finished / works now / ready to merge / tests pass / PR description / CHANGELOG entry / agent handoff summary) AND the user's original purpose is recoverable from context. No need to wait for `/impostor-hunt`.
- **Purpose-recovery channels.** Documented priority order for finding the user's original purpose from context: first user message → issue/ticket body → PR description → opening commit message → README goal statement. Inferred clauses still require explicit `[inferred]` marking.
- **Trigger-line in report.** When auto-invoked, the first line of the report quotes the completion signal that fired the skill, so the user always sees why it decided to audit.
- Sharper docs tone. The skill's restraint is now stated as load-bearing: a clean audit is a successful audit.

### Migration
- Manual installs: remove `~/.claude/skills/completion-truth-audit/`, copy `impostor-hunt/` in its place. Marketplace installs handle this automatically on `claude plugins update`.

## [0.1.0] — 2026-06-01

### Added
- Initial release.
- 9-step audit protocol (`SKILL.md`).
- 15 documented causal impersonation patterns (`references/causal-impersonation-patterns.md`).
- 10 audit lenses split into main-line (verdict-eligible) and side-line (`references/audit-lenses.md`).
- 3-role tribunal protocol (`references/tribunal.md`).
- A–E evidence model with D-level treated as a tracked lead, not a dead end (`references/evidence-model.md`).
- Verdict rubric with `Causally aligned` as a first-class verdict (`references/verdict-rubric.md`).
- Fixed report template with verdict + symmetric pre-mortem in the first 30 lines (`references/report-template.md`).
- Side-findings cap: `count(side) ≤ 2 × count(main-line positions checked)`.
- Default no-execution policy to avoid manufacturing new surface-correct outputs that mask original impersonation.
