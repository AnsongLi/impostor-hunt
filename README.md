# Impostor Hunt

> **Hunt the impostor. Spare the honest work.**

![Impostor Hunt comic overview](assets/impostor-hunt-comic-overview.svg)

Impostor Hunt audits the gap between what was claimed, what was asked for, and what actually caused the result.

A Claude Code skill that catches one specific failure mode in "finished" work: the deliverable looks right, but the logic that produced "right" is not the logic you asked for.

Surface-correct is not correct. A passing test is a hypothesis, not a verdict. Most projects aren't lying. This skill exists to find the ones that are — and to leave the honest ones alone, on the record.

## What an impostor looks like

A **causal impostor** is a cheaper causal chain wearing the costume of the expensive one you actually wanted. It is not a bug. It is a substitution.

Real shapes this skill is built to catch:

- A model "predicts accurately" because the test set leaked into training
- A system "handles orders" because only the happy path is wired
- An analysis "explains the drop" because correlation got relabeled as cause
- A config "is applied" because the file exists but no code path reads it
- A subprocess "succeeded" because the wrapper greps stdout for "OK" without checking the exit code
- An agent "can refactor code" backed by one cherry-picked example
- A migration "completed" because the new schema deploys, but no one verified the old data made it across
- A pipeline "is monitored" because a dashboard exists, but no alert is wired to anyone's pager

The skill ships with **15 documented impostor patterns** ([`references/causal-impersonation-patterns.md`](impostor-hunt/references/causal-impersonation-patterns.md)) and a 9-step protocol that forces the auditor to write down, for every purpose-critical claim, *why the surface still looks correct even if the causal chain is wrong*.

## When this skill fires

This skill is built to **auto-trigger**. The whole point is to catch impostors before you have to suspect one.

It fires when **both** are true in the same turn:

1. **Completion is being declared** — "done", "implemented", "finished", "works now", "ready to merge", "all tests pass", a checklist of ticks, a PR description, a CHANGELOG entry, an agent handing off a summary.
2. **The user's original purpose is recoverable from context** — the first user message, the issue/ticket body, the PR description, the commit that opened the branch, or the README's stated goal.

If both hold, the skill runs without waiting for `/impostor-hunt`. You see the verdict before you ship.

It does **not** fire mid-implementation, when no purpose is recoverable, or for tasks that aren't completion claims. Those belong to other skills:

| You want… | Use… |
|-----------|------|
| Bug hunting | `code-review` |
| Style / refactor cleanup | `simplify` |
| Verify behavior by running the app | `verify` / `run` |
| A defect list | not this skill |

The skill will not produce a defect list. Side findings (non-impersonation issues observed in passing) are kept in a strictly separate section and **never affect the verdict**.

You can still invoke it manually with `/impostor-hunt` or by saying *"audit whether this is really done"*, *"is this output actually right or just looks right"*.

## Install

### Option A — Claude Code plugin marketplace (recommended)

```bash
claude plugins marketplace add AnsongLi/impostor-hunt
claude plugins install impostor-hunt
```

### Option B — manual

```bash
git clone https://github.com/AnsongLi/impostor-hunt.git
# macOS / Linux
cp -r impostor-hunt/impostor-hunt ~/.claude/skills/
# Windows (PowerShell)
Copy-Item -Recurse impostor-hunt\impostor-hunt $env:USERPROFILE\.claude\skills\
```

Restart Claude Code after install. The skill self-activates on completion signals; nothing more to wire up.

## Quick example

```
[An agent finishes a task]
Agent: "Done — schema synthesis script committed, matches the spec, tests pass."

[impostor-hunt auto-fires; recovers user's original purpose from the
 thread's first message: "synthesize schemas matching real-world distribution"]

Skill produces:
  - Trigger: AUTO — fired on "tests pass" + recovered purpose
  - Verdict: Confirmed impostor (confidence 0.82)
  - The most likely ways this verdict is wrong (both directions)
  - Scope intake: purpose verbatim vs delivery's stated purpose,
    with the wording delta highlighted
  - Main-line claim audit table with A-E evidence levels
  - Causal Impostor Scan: for each purpose-critical claim, expected
    causal chain / actual causal chain / why surface still looks correct
  - 3-role tribunal (Causal Auditor, Side Findings Collector,
    bidirectional Calibration Skeptic)
  - Side findings (clearly labeled NOT impersonation, never affect verdict)
  - Minimal next actions
```

## How it works

The skill runs a fixed 9-step protocol. Steps 0 and 6 do most of the work; the rest stops them from cutting corners.

| Step | Purpose |
|------|---------|
| 0 | **Scope intake** — write down whether the trigger was auto or explicit, the user's purpose verbatim (and which of 5 recovery channels it came from), the delivery's stated purpose, and the **wording delta** between them. Impostors live in this gap. |
| 1 | **Restore purpose** — mark each clause `[verbatim]` or `[inferred]`; inferred clauses must be one-sentence-overrideable, or they get dropped |
| 2 | **Extract auditable claims** — every claim must be falsifiable by a concrete observation |
| 3 | **Build evidence map** — A/B/C/D/E levels for main-line claims only |
| 4 | **Expose hidden assumptions** — Supported / Risky / Unknown |
| 5 | **Apply lenses** — 4 main-line (verdict-eligible) + 6 side-line (side section only) |
| 6 | **Causal impostor scan** — walk the 15 patterns; for each purpose-critical claim record the expected/actual causal chain and why surface looks correct |
| 7 | **Tribunal** — 3 roles: Causal Auditor, Side Findings Collector, bidirectional Calibration Skeptic |
| 8 | **Symmetric pre-mortem** — the most likely way the verdict is wrong, in *both* directions |
| 9 | **Verdict & report** — fixed template; trigger line + verdict + pre-mortem in the first 30 lines |

## Verdict tiers

The verdict is **only** about impersonation. Side findings never alter it.

- **Causally aligned** — main-line claims rest on A/B evidence, 3–5 high-risk patterns explicitly checked and clean
- **Mostly aligned, minor gaps** — main causal chain authentic, non-critical gaps
- **Suspected impostor** — at least one purpose-critical claim at C/D with a named high-risk position
- **Confirmed impostor** — ≥1 E-level evidence, or ≥2 purpose-critical C-level claims plus a concrete failure scenario
- **Undecidable** — material required to judge is missing; the report names what is missing and the minimal action to obtain it

`Causally aligned` is a **first-class** verdict. The skill is designed to issue it cleanly when the artifact is fine. **A clean audit is a successful audit.** Manufactured suspicion is a worse failure than missing a real impostor — once a skill cries wolf, no one trusts the next bark.

## Design principles

These are hard rules baked into the protocol:

1. Do not hunt impostors to find them. Most projects do not contain one.
2. Missing evidence is not error. Reasonable suspicion is not fact.
3. Surface correctness is not completion. Existing tests are not effective validation. Smooth explanation is not established causation.
4. The verdict is about impersonation only. Side findings never alter it.
5. Side findings cap: `count(side) ≤ 2 × count(main-line positions checked)`. Excess gets dropped, with the drop noted.
6. The skill does not execute code by default — running code can manufacture new surface-correct outputs that mask the original impostor. Execution requires explicit user request.
7. If auto-invoked, the first line of the report quotes the completion signal that fired the skill. You always see why it decided to audit.

## Limitations

- **Static-only by default.** Without execution, claims that depend on runtime behavior stay at D-level (treated as *leads*, not faults).
- **Pattern coverage is bounded.** The 15 patterns in [`causal-impersonation-patterns.md`](impostor-hunt/references/causal-impersonation-patterns.md) cover what we have seen; new patterns are the most welcomed contribution.
- **LLM compliance with the protocol is not guaranteed.** The skill works best on Claude Sonnet 4.x / Opus 4.x. Smaller models may shortcut the 9-step protocol.
- **Auto-trigger requires recoverable purpose.** If the thread starts mid-conversation with no clear purpose statement, the skill will not fire — it asks instead of guessing.
- **Known false-positive shape:** legitimate test harnesses using mocks may trip P3 (mock leakage). If mocks are intentional, state so in the artifact's purpose.

## Contributing

The most valuable contribution is **a new impostor pattern**. To add one:

1. Open an issue describing the pattern with a real-world example (anonymized is fine)
2. PR a new entry to [`impostor-hunt/references/causal-impersonation-patterns.md`](impostor-hunt/references/causal-impersonation-patterns.md) following the existing four-row format: *expected causal chain / actual causal chain / why invisible at surface / where to look*
3. Bump the patterns count in this README and `SKILL.md`

False-positive reports and protocol-clarity issues are equally welcome. The skill's credibility depends on its restraint as much as its catch rate.

## License

MIT — see [LICENSE](LICENSE).
