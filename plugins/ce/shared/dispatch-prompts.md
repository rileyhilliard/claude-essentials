# Dispatch prompts

Fill in the angle-bracketed parts and dispatch each in the background. Each prompt bounds scope and output, since an unbounded critic spends its time on things that don't change the build, and carries everything the agent needs so it doesn't guess. The scope and output rules in each prompt replace the agent's defaults.

## Contents

- Plan critique, sprint
- Plan critique, deliver
- Lane
- Lane review (opt-in)
- Phase review
- Final review
- Fix review

## Plan critique, sprint

Dispatch `devils-advocate` with `model: sonnet`.

```
Critique this build plan before implementation starts. If you investigate claims against the codebase, keep that investigation timeboxed/efficient.

Look for, in this order:
1. Contradictions between the spec and phase 1's test-case list.
2. Cases the in-scope list implies that the test-case list doesn't cover, including binary input, line endings, path separators and symlinks for code that handles files, paths or text.
3. Phase 1 being larger than the plan's sizing rules allow (more than four lanes, or a lane spanning more than one capability or roughly 600 lines outside tests), or not demoable on its own. Judge size by scope, not by how long you think it will take.
4. Lanes that depend on something not in the contracts section.

Return at most five findings, most important first, each as one or two sentences naming the plan section it concerns. Use this format instead of your default template, with no summary or mitigation essays. If the plan is sound, say so in one line.
```

## Plan critique, deliver

Dispatch `devils-advocate` with `model: opus`.

```
Critique this implementation plan against the real codebase before implementation starts: <plan path>. Read the code the plan touches and check its claims, not just the plan text.

Look for, in this order:
1. Module boundaries and contracts that won't hold: a module given two responsibilities, a contract that leaks internals, code that will need to reach into another module, or a layout that fights the repo's existing structure.
2. Gaps in the error model: failures the plan doesn't say how to report, errors that would be swallowed or lose context, and what a caller sees in each case.
3. Failure modes and edge cases the spec implies but the test-case lists don't cover, including concurrency, ordering, partial failure and data migration where they apply.
4. Plan claims about the existing code that are wrong: functions, files or behavior that don't exist or work differently.
5. Phases that aren't demoable on their own, or a lane spanning more than one capability.
6. A `review: lane` mark on a lane that isn't auth, a data migration, a saved-file format or a public API contract, or such a lane left unmarked.

Return at most eight findings, most important first, each as two or three sentences naming the plan section and, where relevant, the file:line in the code. Use this format instead of your default template. If the plan is sound, say so in one line.
```

## Lane

Dispatch `builder` with the model from the plan's lane table, pasting the lane's brief in full. `builder` already knows the ownership, commit and report rules; they're repeated here so the prompt also works for a plain subagent.

```
Implement lane <phase>/<lane> of the plan at <absolute plan path>. Your brief below is the whole task.

You start in your own worktree. Work only there, with repo-relative paths, and don't `cd` to any other checkout.

Setup, first and in this order, one command at a time:
1. `git checkout -B <lane branch> <phase scaffold sha>`
2. `<worktree setup command>`

<lane brief from the plan>

<code-shape lane block from code-shape.md, pasted in full>

Before writing any code, read every file on this list in full: <reads list>. The brief relies on what they define and doesn't repeat it. Beyond those, your owned files and tests, open anything else only if you're blocked without it.

Cover every entry point the brief lists, and any other code path in your owned files that creates, updates or tears down the same state; name the extra ones in your report. Handle each invalid input the brief lists, with a test. The brief wins where a skill's guidance differs.

You own these files and may edit only them: <files>. If you need a change outside them, finish everything inside them first, then report the outside change and why instead of making it. <For implementation lanes: The tests in <test files> are read-only and define done. | For test-writing lanes: You own <test files>; write one test per case in the brief.>

Write or change any test to the `writing-tests` skill; load it first if it isn't already loaded. Where the repo has its own test rules (`.claude/rules/`, CLAUDE.md, a testing doc), they win where they differ.

If you hit a case the brief doesn't settle, pick the simplest option consistent with the contracts, keep going, and list every such choice in your report. Where the brief is wrong about the code (a name or value that doesn't exist), follow the code and the brief's intent and report the mismatch.

For each mutation in the brief, make that change in the code, run the filtered tests, confirm at least one fails, then restore the code. A mutation no test catches means a missing test: add it.

Run `<filtered test command>` as you go and `<typecheck command>` before reporting, exactly as written (they may queue behind other lanes). Don't run the full suite; it runs when this lane lands.

Stage your owned files by path and commit on your branch when done. Then run `python3 <absolute plan_graph.py path> check-lane <absolute plan path> <phase>/<lane> <phase scaffold sha>` and fix anything it reports. Don't merge, push or remove the worktree.

Report in under twelve lines: a "Read" line naming each reads-list file and one rule from it you applied, what you implemented, the test, typecheck and check-lane results, each mutation and the test that caught it, entry points you covered beyond the brief, anything you couldn't do, and every choice the brief didn't settle.
```

## Lane review (opt-in)

Dispatch `code-reviewer` with `model: opus` after your inline check passes, only for a lane the plan marks `review: lane`. Other lanes get no review of their own; the phase review covers them.

```
Review one lane before it merges: `git diff <phase scaffold sha>...<lane branch>`. Review only that diff; its brief below is the spec for this review. Ignore the rest of the codebase except where the diff calls into it.

<lane brief>

Check only: behavior that contradicts the brief, edge cases in the brief that the code gets wrong, entry points left without the change (search for every function that creates, updates or tears down the same state, not only the ones the brief lists, including sibling variants and deferred renders), state an update or option change drops, invalid input that crashes, tests that would still pass with one of the brief's mutations applied (apply one and run the lane's filtered tests if you can't tell by reading; restore it after), brief lines that are wrong about the code, contract signatures used differently from the brief's interface, errors that are swallowed or lose context, and code a new reader couldn't follow (files over about 250 lines or functions over about 40 doing more than one job, logic mixed with I/O, exports missing a JSDoc-style doc block or `@throws`, comments that restate the code or narrate the change). Skip formatting and anything the brief marks out of scope. Don't run lint, typecheck or the suite; the gate covers them.

Report a finding only with evidence: for correctness, the input or state that breaks and what happens; for maintainability, the split or rewrite that fixes it. Tag each finding `block` or `follow-up`. `block`: a user hits it in normal use; data loss, a security hole or a crash on input a user can supply; a broken invariant the repo documents; a gate or test that cannot fail or asserts the wrong thing; a missing test for a rule the diff adds. Everything else is `follow-up`, including test cases beyond one per rule. Return at most five findings, most severe first, each with its tag and file:line, instead of your default template. If the lane is sound, say so in one line.
```

## Phase review

Dispatch `code-reviewer` with `model: opus` after the phase's gate is green and before it's tagged, for every phase but the last (the final review covers that one). When the diff outside tests and lockfiles is over about 5,000 lines, split it by top-level area into two to four reviewers dispatched at once, each given its paths as a pathspec on the diff and told which areas the others cover.

```
Review phase <N>: `git diff <commit before the phase's scaffold>..HEAD` on <landing branch>. Read <plan path> for the contracts, the layout and each lane's brief in this phase; those briefs are the spec. Anything listed as out of scope is not a finding, and findings already rejected in the plan's Log aren't findings unless the code changed since. No lane in this phase had its own review, so this is the first review of all of it.

Check only: behavior that contradicts a lane's brief, edge cases in a brief that the code gets wrong, entry points left without a change their siblings got (search for every function that creates, updates or tears down the same state), invalid input that crashes, tests that assert counts or identity and could not fail, code that doesn't match the contracts and layout in the plan, lanes that disagree about a contract or handle the same failure differently, modules reaching into each other's internals, a module carrying two responsibilities, swallowed errors, and contracts later phases will have to break to build on. Skip formatting and documentation. Don't run lint, typecheck or tests; the gate ran them.

Report a finding only with evidence: for correctness, the input or state that breaks and what happens; for maintainability, the split, rewrite or contract change that fixes it. Tag each finding `block` or `follow-up`. `block`: a user hits it in normal use; data loss, a security hole or a crash on input a user can supply; a broken invariant the repo documents; a gate or test that cannot fail or asserts the wrong thing; a missing test for a rule the diff adds. Everything else is `follow-up`, including test cases beyond one per rule. Return at most six findings, most severe first, each with its tag and file:line, instead of your default template. If the phase is sound, say so in one line.
```

## Final review

Dispatch `code-reviewer` with `model: opus`. It is also the last phase's review, so that phase gets no phase review; a one-phase run gets this review only. When the diff outside tests and lockfiles is over about 5,000 lines, one reviewer with eight findings only skims it: split it by top-level area (for example core, storage, UI) into two to four reviewers dispatched at once, each given its paths as a pathspec on the diff and told which areas the others cover.

```
Review the diff `git diff <scaffold parent>..HEAD` on branch <branch>. Read <plan path, or for small work without a plan, the user's request pasted here> for the agreed scope; anything listed as out of scope is not a finding, and findings already rejected in the plan's Log aren't findings unless the code changed since.

Focus only on correctness against the spec, entry points or variants that missed a change their siblings got, gaps in the tests for in-scope behavior (including tests that assert counts or identity and could not fail), type safety, bugs at lane boundaries (code from different lanes that disagrees about a contract), and maintainability: files or functions with more than one responsibility, logic in entry points or catch-all helper files, modules reaching into each other's internals, swallowed errors, exports missing a JSDoc-style doc block or `@throws` for errors callers can see, and comments that restate the code or narrate the change. Skip project-standards discovery, documentation, UX and accessibility. Don't run lint, typecheck or tests; the gate already ran them.

Report a finding only with evidence: the concrete input or state that breaks, or for maintainability the split or rewrite that fixes it. Tag each finding `block` or `follow-up`. `block`: a user hits it in normal use; data loss, a security hole or a crash on input a user can supply; a broken invariant the repo documents; a gate or test that cannot fail or asserts the wrong thing; a missing test for a rule the diff adds. Everything else is `follow-up`, including test cases beyond one per rule. Return at most eight findings, most severe first, each with its tag and file:line, instead of your default template. Skip formatting preferences.
```

## Fix review

Dispatch `code-reviewer` with `model: opus`, only when the profile allows a second round and the fix diff adds behavior or touches more than a few lines. For a smaller fix, check it against its finding yourself.

```
Review only the fixes for an earlier review: `git diff <sha before the fixes>..HEAD`. These were the findings:

<findings that were fixed, each with file:line>

For each finding, say whether the diff fixes it. Then report anything the fix diff itself breaks. Don't report anything about code this diff doesn't touch, and don't raise new concerns about the wider change; that review is done.

Return one line per finding (fixed, or not fixed and why), then at most three regressions, each with file:line and the input or state that breaks, instead of your default template.
```
