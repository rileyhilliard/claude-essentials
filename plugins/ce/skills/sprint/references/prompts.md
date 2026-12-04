# Sprint Dispatch Prompts

Fill in the angle-bracketed fields and dispatch each prompt in the background. Every prompt bounds scope and output so agents stay fast under a tight timebox.

## Contents

- Repo recon
- Sprint plan critique
- Sprint lane
- Async lane review
- Quick review fix
- Final review

## Repo recon

Dispatch a fast background subagent (`model: sonnet`) during Step 1 on any existing codebase, in parallel with the grill.

```
Explore this repo quickly so we can plan a timeboxed build. Do not edit any files.

Find and report concisely:
1. Stack, language, package manager and top-level directory layout.
2. Key entry points (server/app bootstrap, routes/CLI, data/storage layer) relevant to: <short user goal>.
3. Exact commands for: full test suite, filtered single-file test run, typecheck/build, and starting the app for a live demo.
4. Worktree setup command that makes a fresh git worktree runnable without modifying lockfiles (for example symlinking node_modules or frozen install), plus any shared ports or DB files tests use.
5. Existing repo conventions (.claude/rules/, CLAUDE.md, AGENTS.md) and any hidden constraints (strict linter, generated types, schema migrations).

Keep the report under 25 lines with exact file paths and commands.
```

## Sprint plan critique

Dispatch `devils-advocate` (`model: sonnet`) in the background at the end of Step 2 as soon as `plan_graph.py validate` passes, in parallel with the user reviewing the MVP summary. Do not block showing the summary or starting Step 3 waiting on it.

```
Critique this sprint plan folder for execution-killing gaps: <absolute path to plans/sprint-<slug>/README.md> and <absolute path to phase-1-mvp.md>. Keep any code checks brief and targeted.

Look for, in this order:
1. Codebase reality: claims about existing files, schemas, types, routes or framework behavior that are wrong and will break implementation.
2. MVP minimalism: anything in Phase 1 that isn't required for the first end-to-end demo and should move to Phase 2 or below the cut line.
3. Integration traps: missing shared contracts, shared-file collisions between parallel lanes, or ordering/migration/transaction hazards that will fail at merge time.
4. High-impact gaps: an obvious failure mode or edge case that would break a live demo.

Return at most five findings, most important first, each in one or two sentences naming the plan section or file:line. Skip style, documentation and speculative future-scale concerns. If the plan is sound, say so in one line.
```

## Sprint lane

Dispatch `builder` with the model from the plan's lane table (`sonnet` by default; `opus` for complex invariants), in its own background worktree. Paste the lane brief from `phase-<N>.md` in full.

```
Implement lane <phase>/<lane> of the sprint plan at <absolute path to README.md>. Your brief below is the whole task.

Prompt overrides: you own both your implementation files and your listed new test files, so write focused, fast tests that prove the spec. Skip mutation testing, JSDoc docblock requirements and "Read" compliance essays so you finish quickly; focus on clean modular code, clear names, real error propagation (never swallow errors) and passing proof.

You start in your own worktree. Work only there with repo-relative paths and do not `cd` to another checkout.

Setup, first and one command at a time:
1. `git checkout -B <lane branch> <phase scaffold sha>`
2. `<worktree setup command>`

<lane brief pasted from phase-N.md>

Before coding, read the contract and pattern files named in your brief. Open other files only when blocked.

Ownership: edit only these files: <Owns files>. Do not edit pre-existing test files outside your owned list, dependency manifests or lockfiles. If you discover a required change outside your owned files, finish everything inside them first and report the outside change and why.

Verification before committing:
- Write quick, focused tests covering the brief's behaviors and realistic corner cases (real logic, no skipped tests or type suppressions): boundary and malformed inputs, failure and state-transition paths, and multi-entity isolation whenever state or rules are scoped per record, key or caller.
- Run `<filtered test command>` and `<typecheck command>` (plus any one-line manual proof command in the brief) and confirm they pass.
- Stage only your owned files by path and commit on your branch.
- Run `python3 <absolute plan_graph.py path> check-lane <absolute README.md path> <phase>/<lane> <phase scaffold sha>` and fix anything it reports. Do not merge, push or remove the worktree.

Report in at most six lines: what you built, test/typecheck/check-lane results, the demo or proof command, any assumption made where the brief was silent, and any outside change needed.
```

## Async lane review

Dispatch `code-reviewer` (`model: sonnet`) in the background *immediately after* a lane merges cleanly onto the landing branch. It never blocks the demo or the next phase.

```
Quick post-merge sprint review of lane <phase>/<lane>: `git diff <pre-merge-sha>..<merged-sha>` on branch <landing branch>.

Lane brief (this is the whole spec):
<lane brief pasted from phase-N.md>

Check only real defects that matter in a live demo or real use:
1. Correctness bugs or spec mismatches against the brief.
2. Unhandled edge cases, swallowed errors, or broken failure paths.
3. Contract/type mismatches or state, concurrency, security or money bugs.
4. Tests that don't actually exercise the new behavior (trivial mocks or assertions that cannot fail).

Skip formatting, JSDoc/comment style, function/file length nits, accessibility sweeps, README updates and anything out of scope. Do not run lint, typecheck or the full test suite.

Return at most four findings, most severe first, each as: `file:line` - concrete breaking input/state, why it fails, and the exact fix. Use this format instead of your default template. If no real defects exist, reply in one line: "Clean."
```

## Quick review fix

Dispatch `builder` (`model: sonnet`) in a background worktree when an async lane review returns confirmed defects that are larger than a quick inline edit, and when no currently running feature lane owns those files.

```
Fix confirmed post-merge review findings on branch <landing branch> (plan: <absolute README.md path>).

Prompt overrides: skip JSDoc requirements, mutation testing and "Read" essays. Keep the fix minimal and fast.

Setup, first and one command at a time:
1. `git checkout -B <fix branch> <current landing tip sha>`
2. `<worktree setup command>`

Findings to fix:
<numbered list of confirmed findings with file:line and exact fix>

Edit only these files: <files>. Add or tighten a focused test for each behavioral fix. Run `<filtered test command>` and `<typecheck command>`, confirm they pass, stage only your edited files by path, and commit on your branch. Do not merge, push or remove the worktree.

Report in at most four lines: each finding fixed, tests/typecheck result, and any finding that did not hold against the code.
```

## Final review

Dispatch `code-reviewer` (`model: opus`) once at Step 6 after all committed phases and lane-review fixes have landed.

```
Final sprint review of the full diff: `git diff <base-before-scaffold>..HEAD` on branch <landing branch>.

Read `<absolute README.md path>` for the agreed scope and cut line. Anything under Deferred or already rejected in `## Log` is out of scope unless the code changed since.

Check only real defects that matter in a live demo or real use:
1. Cross-lane integration bugs, contract mismatches and post-merge inline glue that per-lane reviews did not see.
2. Query scoping, state, concurrency, security, resource-leak or data-integrity bugs.
3. Unhandled malformed inputs, boundary conditions, swallowed errors or broken failure paths.
4. Missing corner-case tests where a real bug could hide behind a single-entity happy-path test.

Skip formatting, JSDoc/comment style, function/file length nits, documentation and anything below the cut line. Do not run lint, typecheck or the full test suite.

Return at most six findings, most severe first, each as: `file:line` - concrete breaking input/state, why it fails, and the exact fix. Use this format instead of your default template. If no real defects exist, reply in one line: "Clean."
```
