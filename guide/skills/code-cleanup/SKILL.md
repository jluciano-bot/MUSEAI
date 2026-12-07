---
name: code-cleanup
description: "Periodic code cleanup sweep for a project repo: baseline the gates first, then format/lint autofix, dead-code and unused-dependency detection (Knip), file-placement audit against the project's structure rules, TODO/FIXME sweep, and read-only dependency triage that never breaks matched version sets (e.g. an Expo SDK). Reports everything before touching code, fixes only with approval in small category PRs, and ends only when the project's gates are green. Use when the user asks to tidy, clean up, or run a 'faxina' on a codebase, or as a recurring cadence."
---

# Code Cleanup — the sweep

Mess accumulates quietly: dead exports, files in the wrong layer,
dependencies nobody imports, TODOs from three months ago. This
skill is the periodic sweep that keeps a repo from rotting. It
complements the Guide's structuring rules (which prevent mess) and
the project's quality gates (which catch breakage) — the sweep is
what removes the mess that still got in.

## Principles

- **Report before touching.** The sweep always produces the full
  findings list first. Nothing is deleted or moved on suspicion.
- **Behavior-preserving only.** Cleanup never changes what the
  code does. A change that alters behavior is a feature or a
  refactor with its own issue — not cleanup.
- **One category per PR.** Format, dead code, file moves, and
  dependency changes land in separate small PRs, each reviewable
  in minutes. Never mix cleanup with feature work.
- **The project's rules win.** The project's `AGENTS.md`, the
  Guide's structuring guide, and the project's gates define what
  "clean" and "done" mean here. This skill defers to all three,
  including human review before merge.
- **A red gate stops the batch.** If a fix breaks a gate, revert
  that batch and report it. Never patch around a failure to make
  the sweep look finished.

## Step 0 — Baseline

Before any finding, run the project's gates exactly as CI runs
them (same commands, full file set) and record the result. A repo
that starts red is reported as starting red — the sweep does not
take the blame, and does not hide pre-existing failures under
cleanup commits.

## The sweep

### 1. Format and lint (mechanical)

Run the project's formatter/linter with autofix (e.g. Biome
`check --write`). Purely mechanical changes only. Review the diff:
an autofix that renames or restructures logic is not mechanical —
split it out.

### 2. Dead code and unused dependencies (Knip)

Run Knip and report, with evidence, every:

- unused file,
- unused export,
- unused dependency or devDependency.

Beware false positives: framework entry points, dynamically
imported modules, and files referenced by config or native code
can look dead to a static tool. Configure Knip's entry/project
patterns for the stack instead of deleting blindly. Removals are
approved first, land as one PR, and the gates re-run immediately
after.

### 3. Structure audit

Compare the tree against the project's structure rules:

- files living in the wrong bounded context or layer,
- logic in files that should be thin (routes, adapters),
- pure/domain modules importing framework code,
- names drifting from the project's ubiquitous language,
- new architectural decisions with no ADR.

Report each with the proposed move. Moves land as their own PR —
a move plus an edit in the same commit is forbidden (history
becomes unreadable).

### 4. TODO / FIXME / HACK sweep

List every marker with its age (git blame). Each one leaves the
sweep in exactly one of three states: turned into an issue,
deleted because it is done or obsolete (with approval), or kept
with a stated reason. No silent edits to other people's TODOs.

### 5. Duplication spot-check

Flag repeated blocks (roughly 10+ lines) across contexts. Report
candidates for extraction — extraction itself is a separate
refactor, never part of this sweep's fixes.

### 6. Dependency health (read-only triage)

List outdated dependencies and classify them:

- **Patch/minor, standalone** — safe candidates; normal PR flow.
- **Matched sets** — packages that only move together (an Expo
  SDK set: `expo`, `react`, `react-native`, and SDK-matched
  libraries such as `react-native-svg`, `react-native-screens`).
  A piecemeal bump of one member breaks the set even when semver
  calls it "minor" — and in 0.x packages, a "minor" bump breaks
  like a major. Matched sets are upgraded only as a deliberate
  SDK migration, never by the sweep and never by a bot.
- Enforcement lives in the project's Dependabot config (ignore
  majors; hold minors of matched-set members). The sweep may
  *propose* config changes; it never edits them silently.

### 7. Branch and PR hygiene (report only)

Merged-but-not-deleted branches, stale bot PRs awaiting a
decision, PRs failing for known-benign reasons (e.g. a scanner
that cannot run under a bot's read-only token). Report; the
human decides.

## The report

End every sweep with:

1. Baseline vs final gate status.
2. Findings by category, with counts.
3. What was fixed, with PR links.
4. What awaits approval, and what each item needs.
5. What was deliberately left alone, and why.

## Cadence

Monthly, or right after a large feature lands. A sweep is cheap
when it is frequent and painful when it is rare — that is the
point of making it a routine instead of an event.

## What this skill does NOT do

- No behavior changes, no features, no "while I'm here" fixes.
- No dependency upgrades beyond listing and classifying them.
- No deleting code without evidence plus approval.
- No overriding the project's `AGENTS.md` or review flow.
