# Sprint Plan Folder

How `sprint` structures its plan directory so the MVP gets approved early, later phases can be iterated while MVP builders run, deferred phases never burn time unless promoted, and `plan_graph.py` drives execution without ceremony.

## Contents

- Directory layout
- `README.md` template (phase dictionary, cut line and lane tables)
- Phase brief file (`phase-1-mvp.md`, `phase-2.md`)
- Sizing lanes and routing models
- Existing codebases
- Promoting a deferred phase

## Directory layout

Create one folder per run inside the landing branch checkout:

```
plans/sprint-<slug>/
  README.md          # Spec, contracts, phase dictionary, cut line, lane tables, log and follow-ups
  phase-1-mvp.md     # Detailed lane briefs for Phase 1 (written and approved first)
  phase-2.md         # Detailed lane briefs for Phase 2 (drafted while Phase 1 runs)
```

Keep deferred phases (Phase 3 and beyond) out of their own files until promoted. Writing briefs for work beyond the cut line wastes minutes that belong to the MVP.

Pass the absolute path to `plans/sprint-<slug>/README.md` to every `plan_graph.py` call and lane prompt so worktrees and resumed sessions read the same source of truth.

## `README.md` template

`plan_graph.py` parses header directives (`Suppressions:`, `Manifests:`), `### Phase <N>:` headings, `Depends on:` / `Scaffold:` / `Tag:` lines, and lane tables (`Lane`, `Owns files`, `Status`, `Branch`, plus optional columns). Only committed phases use `### Phase <N>:` headings; deferred phases sit under `## Deferred` as a plain table so `plan_graph.py validate` and `ready` never schedule them until promoted.

```markdown
# Sprint: <name>

Skill: sprint. On resume, re-read `<absolute path to sprint SKILL.md>` and this file first.
plan_graph: <absolute path to plan_graph.py>
Started: <epoch seconds, set when Step 3 begins after MVP approval>. Timebox: <build T or none>. Landing branch: <branch>.
Gate: `<full test + typecheck/build command>` (<seconds>s).
Filtered tests: `<command with file/name filter>`. Typecheck: `<command>`.
Worktree setup: `<command that makes a fresh worktree runnable without touching lockfiles>`.
Demo: `<concrete live steps against the running app, API, CLI or UI (start command plus copy-pasteable actions)>`.

## Spec

What this builds and what a live demo proves, in two or three sentences.

- In scope (MVP): the core end-to-end slice that must work first.
- Error model: what fails, how callers or users see it.
- Assumptions: defaults chosen without grilling, which the user can override.

## Contracts and layout

Shared types, interfaces, endpoints or schemas that multiple lanes depend on, plus the files being added or modified (one line per module and its job). Anything two lanes need lives here and lands in the green scaffold.

## Phase dictionary and cut line

Committed phases are sized for the timebox. Deferred phases stay out of scope unless committed phases finish early and the user asks to promote them.

| Phase | Band | Focus | Brief file |
| --- | --- | --- | --- |
| Phase 1 (MVP) | Committed (100% focus first) | Smallest end-to-end demoable slice | [phase-1-mvp.md](phase-1-mvp.md) |
| Phase 2 | Committed (plan while Phase 1 runs) | Next high-impact capability | [phase-2.md](phase-2.md) |

### Cut line: Deferred (ask before starting)

- **Phase 3: <capability>** - Deferred because <reason>; promote only if Phase 2 lands with time left.
- **Phase 4: <capability>** - Deferred because <reason>.

## Phases

### Phase 1: <capability> (MVP)

Demo: `<exact command, request or UI flow that proves MVP>`
Checkpoint: <clock time or elapsed % target>

| Lane | Size | Owns files | Model | Status | Branch | Done when |
| --- | --- | --- | --- | --- | --- | --- |
| a | M | src/core.ts, src/core.test.ts | opus | pending | | core state and edge-case tests pass |
| b | M | src/api.ts, src/api.test.ts | sonnet | pending | | route tests + live check pass |

### Phase 2: <capability>

Demo: `<exact command or flow>`
Depends on: phase 1
Checkpoint: <clock time or elapsed % target>

| Lane | Size | Owns files | Model | Status | Branch | Done when |
| --- | --- | --- | --- | --- | --- | --- |
| a | M | | sonnet | pending | | |

(Fill Phase 2 Owns files and write phase-2.md while Phase 1 runs.)

## Log

Phase merges, tags, cut lanes, accepted assumptions, and review findings (fixed, rejected or downgraded, with a reason). Log lines are committed with the next landing commit, not on their own.

## Follow-ups

Review findings tagged `follow-up`, one line each with file:line. They lead the next phase's brief and go in the walkthrough report.
```

Add `Scaffold: <sha>` under a phase heading only when its green base commit is ready for lanes to branch from, and let `plan_graph.py tag` write `Tag: <tag>`. Leaving `Owns files` blank on Phase 2 until `phase-2.md` is written passes `plan_graph.py validate` as long as Phase 2 has no `Scaffold:` line yet.

## Phase brief file (`phase-1-mvp.md`, `phase-2.md`)

Keep each brief short enough to write in under two minutes and clear enough that a builder finishes without asking questions. Six fields per lane, plus an optional Review line:

```markdown
# Phase 1 (MVP) Briefs

## Lane 1/a: <short title>

- **Goal:** What this lane ships, in one or two sentences.
- **Contract:** Exact signatures, types, routes or schemas it implements or calls, and the files it reads first (contracts plus at most two existing pattern files).
- **Key behaviors and edge cases:** Concrete inputs, outputs and failure cases this lane must handle.
- **Quick proof:** The focused tests to write in the lane's owned test files (plus any one-line manual command like a curl or CLI run) that prove the spec works.
- **Out of scope:** What this lane should leave alone, including polish or later-phase work.
- **Done when:** Filtered test command and typecheck pass, and `plan_graph.py check-lane` is clean.
- **Review:** `lane`, with a one-line reason, only for auth, a data migration, a saved-file format or a public API contract, where a mistake found at the phase end is expensive. Leave it out otherwise; the phase review covers the lane.
```

## Sizing lanes and routing models

Keep Phase 1 as small as possible while remaining genuinely demoable end to end. Order phases by user-visible capability, not technical layer, so you can show real progress early.

- **Tiny / single-file work:** Do it inline on the landing branch instead of paying worktree overhead.
- **One lane (M):** One cohesive capability (roughly 1 to 6 files including its spec tests) with no contract seam inside it. Aim for 1 to 3 lanes in Phase 1 and at most 4 lanes in flight across all phases.
- **Disjoint files:** Two lanes that edit the same file either combine into one lane or move the shared declaration into the green scaffold. `plan_graph.py validate` checks overlaps across concurrent phases too.
- **Model routing:** Pick per lane by invariant risk, not habit. Use `sonnet` for CRUD, routes, UI wiring and settled mechanical slices. Use `opus` when a lane touches transactions, concurrency/workers, auth/crypto/security, complex queries, money or tricky existing code; debugging a wrong lane costs more time than `opus` adds.

## Existing codebases

- **Keep the landing branch green:** Commit only compiling, test-passing shared changes in the scaffold (types, interfaces, new dependencies, config entries). Do not commit throwing stubs or failing tests to the landing branch, because the demo checkout stays runnable at every commit.
- **Shared registration files:** When two lanes both need a router, barrel or config file, either register their entry points in the green scaffold (if they compile without the lane) or assign that file to one lane and put the dependent wiring in the next phase.
- **Protect existing tests:** Put a lane's *new* test files in its `Owns files` so builders write quick spec tests in parallel. Leave pre-existing test files out of `Owns files` unless the plan intentionally changes existing behavior, so `check-lane` blocks accidental edits to existing tests.

## Promoting a deferred phase

When all committed phases are tagged and meaningful time remains before the 75% feature-freeze checkpoint, ask the user whether to promote the next deferred item or stop and harden. If they say yes:

1. Move that item from `## Deferred` into `## Phases` as `### Phase <N>: <capability>` with `Depends on:` and its lane table, and update the phase dictionary table.
2. Write `phase-<N>.md`, run `plan_graph.py validate`, record the current green landing tip (or thin contract commit) as `Scaffold: <sha>`, and dispatch its lanes.
