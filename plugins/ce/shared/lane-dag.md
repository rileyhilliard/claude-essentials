# Lane DAG

How `deliver` turns a phased plan into merged code (`sprint` uses its own lighter workflow in `skills/sprint/` and reuses `scripts/plan_graph.py`). The skill that sent you here sets the effort profile: which reviews run, whether they block, and how the run ends. This file covers everything else, and the skill's steps use its terms.

## Contents

- The graph
- Planning the graph: contracts, sizing, model routing, briefs
- Existing codebases
- plan_graph.py
- Scaffold
- Running a phase
- Landing a lane and a phase
- Stopping for the user
- Reviews
- Manual QA
- Resuming

## The graph

```
plan ─> validate ─> scaffold ─> phase 1 ─┬─> phase 2 ─> phase 4 ─┐
                                         └─> phase 3 ────────────┴─> final review ─> finish

inside a phase:
  scaffold commit ─> lane a ─┐
                     lane b ─┼─> each lane landed as it reports ─> gate ─> phase review ─> tag <slug>-phase-N
                     lane c ─┘
```

A lane is one brief handed to one subagent, which works in its own worktree and branch on files no other running lane touches. Lanes are grouped into phases, and each phase adds one demoable capability. A phase's `Depends on` line names the phases it builds on: a phase depends on another if it imports, extends or demos on top of that phase's code, or if it needs one of that phase's files. It can start once every one of them is tagged and its own scaffold is committed. Phase 1 always runs alone. The landing branch is where phases merge, and the gate is the full test suite plus typecheck and build, if any. The last phase has no phase review of its own: the final review covers it along with everything else.

The plan file is the state store. Every lane's status and branch, every phase's scaffold SHA and tag, and every accepted choice and review decision live there, so a resumed run reads the plan instead of reconstructing state from git.

Small work skips the graph. When the whole change is one lane's worth of scope by the sizing table below, do it inline in one worktree (or none for a single-file change) with no plan file or phases. Record the base commit before starting. The final review then uses that commit as `<scaffold parent>` and the user's request (or the plan they gave you) as the spec, and rejected findings go in the final report instead of a plan Log.

## Planning the graph

Load `architecting-systems`, `writing-tests`, `handling-errors` and `writer`, and read code-shape.md. Module boundaries, contracts, error model and comment style are cheapest to decide here, before lanes depend on them.

Lanes pass their tests by the shortest route, usually one large file, and can only split work across files the plan gave them. So the contracts section lists every new module path with its single responsibility, and the spec states the error model (what fails, how it's reported, what a caller sees). A plan that names one implementation file for two responsibilities isn't ready.

Write the plan from plan-template.md, inside the run's checkout (the landing branch's worktree), and use that one absolute path for the plan from then on: in `plan_graph.py` calls, lane prompts and resume. Only phase 1 gets full lane briefs and a test-case list up front. Later phases get lane rows with owned files and a `Depends on` line, and their briefs are written while earlier phases run, so phases that will start together are all briefed before dispatch.

Phase 1 is the smallest end-to-end slice the user could watch work. Order phases by capability, not by layer, or there is nothing to show until the end.

### Sizing lanes

A phase takes as long as its slowest lane plus landing, and each lane has a fixed cost: agent startup and code reading, worktree setup, and about a minute of your time checking and merging. Keep lanes small, roughly equal and few. Size by scope, since time estimates are unreliable: agents estimate their own work like a human team would and say days for what lanes finish in minutes.

| Size | Scope | Where it goes |
| --- | --- | --- |
| Tiny | A few lines, one small function, a config change | Inline |
| S | 1 to 2 owned files, one function, endpoint or component, up to about 5 tests | Folded into a related lane, or grouped with other S units into one lane |
| M | One module or capability, with no contract seam inside it. Usually under about 8 files and 20 tests | A lane |
| L+ | More than one capability, or more code than you can check in one read (roughly 600+ lines outside tests) | Split by capability along a contract set in the scaffold, or across two phases |

Then check each phase:

- Lanes own disjoint files. Two lanes that need the same file are one lane, or the shared part moves into the scaffold. `plan_graph.py validate` checks this across concurrent phases too.
- A lane never waits on another lane in its phase. A function, command signature or UI control that one lane calls and another lane writes is implemented (not stubbed) in the scaffold or an earlier phase. A lane whose tests need a sibling's work goes in a later phase.
- The scaffold owns registration files (the public index or barrel, routers, tests or docs that pin the public API) with every planned export stubbed, so no lane edits them.
- The longest lane is at most about twice the shortest.
- Two to four lanes. Each extra lane is another diff to check and merge.
- Each lane has a reads list: contracts, owned files, its tests, and at most two pattern files. Code reading is the largest per-lane overhead.
- A phase with only one unit of work, or only tiny ones, runs inline in your checkout.
- The scaffold is serial: every minute it takes is a minute no lane runs. Keep it to about one S lane of implementation outside stubs, types and tests. When the cross-lane code a phase needs is bigger than that (a UI skeleton the lanes render into, a shared command several lanes call), it is a lane of the previous phase, where it runs alongside that phase's other lanes, or the phase is cut wrong.

### Choosing a lane's model

Route by how much judgment a lane needs, not its size, since a wrong lane costs more to investigate. A lane goes to sonnet only when its contract and tests are settled in the scaffold, the spec answers every case it touches, it stays inside its owned files with no cross-module invariant, and a wrong implementation would fail its tests. Implementing against a contract, writing tests from a settled case list and mechanical edits usually qualify.

Everything else goes to opus: designing a contract others depend on, filling a spec gap, invariants around state, ordering, caching, concurrency, security or money, cross-module changes, and debugging a failed lane.

### Briefing lanes

Each lane's brief lets an engineer who never saw the conversation finish without asking anything; the template has the fields. Lanes come back green and still wrong in the same few ways: the change lands in one entry point but not its siblings (update, theme or option changes, deferred renders, other variants of the same component), state is dropped on re-render, an invalid value crashes, tests assert counts or identity and can't fail, or the brief itself named the wrong function, value or data source. The Entry points, Invalid inputs and Mutations fields target these, so fill them by searching the code for every function that touches the changed state, not from memory, and check every name and value the brief quotes against the code. Put every entry point the lane must change in its Owns files: ownership is enforced, so a sibling path left out of Owns stays unchanged. Paste it into the dispatch prompt in full, because every ambiguity left in becomes a choice the agent makes alone and you find in review. A brief you can't write without open questions means the lane isn't ready: settle the question, or route it to opus with the question named.

## Existing codebases

The scaffold mechanics assume new code. In an existing codebase:

- The scaffold holds only new contracts (new types, new module stubs, new exports added to shared registration files) and the phase's new failing tests. Existing modules aren't stubbed.
- When two lanes need the same shared file (a router, a types file, a barrel), declarations go in the scaffold and behavior goes to the one lane that owns the file. A phase where most lanes need the same file has too many lanes: run it as fewer, larger lanes or across two phases.
- A lane that needs a new dependency gets it from the scaffold: add it to the manifest and lockfile there, since `check-lane` rejects a lane that edits them. Read each lane's brief for new imports when planning the scaffold.
- When a lane adds files, register them in every config that lists files or directories (lint overrides, tsconfig includes, test setup, barrels) in the scaffold, or give that config to exactly one lane's Owns. Otherwise `check-lane` rejects the lane that has to touch it.
- A lane may edit existing tests it owns when the plan says the behavior changes. Its brief names which tests change and why.
- Give every lane a test file it can edit, so a review fix never lands without a failing case. Use the feature's own test file when the lane can own it. When that file is read-only to the lane, add a new one named for the behavior it covers, following the repo's test naming rules.
- When the scaffold changes an existing contract (adds a union member, renames an export, changes a signature), run the typecheck on the scaffold commit before dispatch. Fix each file it flags in the scaffold, or add it to exactly one lane's Owns, so no lane stops mid-run on a file it can't edit. When the change breaks many existing tests or callers that the scaffold's own code already satisfies (a test helper replaces a query used in nine files), moving them over is a mechanical migration lane on sonnet, dispatched with the phase's other lanes and owning those files, not scaffold work. The typecheck won't catch behavior that depends on the change, such as tests that walk a menu by position, so grep for those too.

## plan_graph.py

`scripts/plan_graph.py` (in the shared directory) checks the plan and a lane's diff. Run it; don't read it. `-h` describes the plan format it parses. Resolve its absolute path once and write it into the plan header, and give that path to every lane, since lanes run in other worktrees.

| Command | When |
| --- | --- |
| `validate <plan>` | After writing or changing the plan, and before every dispatch |
| `ready <plan>` | Whenever a lane finishes or a phase tags, to see what to dispatch next |
| `check-lane <plan> <phase>/<lane> <base>` | By the lane itself before it reports, and by you before reading its diff |
| `land <plan> <phase>/<lane> --check '<command>'...` | Once you accept a lane: checks it again, merges it, runs the checks, marks it `merged` and commits |
| `mark <plan> <phase>/<lane> <status> [--branch <name>]` | When you dispatch (`running`, with its branch) or cut (`cut`) a lane, or merged one by hand (`merged`) |
| `tag <plan> <phase> <tag>` | After you create the git tag for a phase |

Exit 1 means it found problems, listed one per line; fix the plan or send the lane back. Exit 2 means a usage or git error.

`check-lane` covers ownership (every changed path is under the lane's `Owns files`, so a lane's read-only `Tests` are protected too), manifest and lockfile changes, and added skip, focus or suppression markers. A plan can extend the manifest and suppression lists in its header.

## Scaffold

Create the landing branch and commit the scaffold for phase 1:

- The plan file.
- Shared types and interfaces.
- The folder layout from the contracts section, with the entry point limited to wiring.
- A stub at every new module path that exports its signatures and throws "not implemented", so typecheck passes and only tests fail.
- Phase 1's tests, written from the test-case list with a test for every edge case the spec names, and read by you before committing. Load `writing-tests` before writing them and follow it; the repo's own test rules win where they differ. A lane implements what its tests check and skips the rest.
- Anything the gate needs.

When a phase's test-case list is long enough that writing it would hold the scaffold well past the time of one lane (as a rough guide, more than about 30 cases), commit the contracts and stubs first and dispatch test-writing lanes in parallel, one per implementation lane's test files: `builder` on sonnet with the "Lane" prompt and the case list pasted in. Land them, read them against the case list, and record the SHA after them as the phase's scaffold. Don't split a short list: each extra round of agents rereads the same contracts.

Record the SHA on the phase's `Scaffold:` line; lanes start from it. Tests are read-only to implementation lanes, and you fix a missing case in the scaffold.

Later phases get their own scaffold commit of stubs and tests when they start. Never merge a later phase's tests early, or the gate fails on tests nobody is meant to pass yet.

Before phase 1, find: the test runner and its filter syntax, the typecheck command, and how long the full gate takes (run it once); one setup command that makes a fresh worktree runnable without touching the lockfile (symlink the dependency directory from the main checkout, or a frozen-lockfile install); ports, databases or other services the tests share, which the setup command gives each worktree its own copy of; any wrapper that queues or offloads test runs; and whether lanes can run tests, typecheck and `git add`/`git commit` without permission prompts, since background lanes can't answer one.

## Running a phase

Run `plan_graph.py ready` and dispatch what it prints. It holds lanes until their phase's dependencies are tagged and its scaffold is recorded, and caps lanes in flight at four across all phases, since each is a diff you check by hand.

A phase that runs alongside another scaffolds on its own phase branch, `<landing branch>-p<N>`, cut from the landing tip, so its tests stay off the landing branch until it's green. Its lanes branch from that scaffold. A phase's base branch is that phase branch when it has one, and the landing branch otherwise; its lanes merge into it. When both phases add exports to a registration file, commit both phases' stubs to the landing branch before either starts; stubs don't fail the gate, only tests do.

Name each lane's branch before dispatch, `<landing branch>-<phase><lane>` (for example `sprint/orders-2a`), and `mark` it `running --branch <name>`. Then dispatch all ready lanes in one message as background `builder` agents, each in its own worktree, with the lane prompt from dispatch-prompts.md and the code-shape lane block. The agent's own isolation creates that worktree, so don't create sibling worktrees for lanes or put another checkout path in the prompt: a lane that works outside the directory it started in gets its commands refused, and a background lane can't ask. The agent's worktree is cut from whatever branch the harness picks, often main rather than the landing branch, so the prompt's first setup step (`git checkout -B <lane branch> <phase scaffold sha>`) puts it on the scaffold commit under the lane's name. Worktrees share one object store, so the sha is always there, and the plan, the lane's own `check-lane` and a resume all know the branch. Use the phase's recorded `Scaffold:` sha in every lane prompt, `check-lane` call and lane review, so all of them diff from the same commit. Plan edits after it stay off the lane branches, and lanes read the plan at its absolute path, so they see those edits anyway. `builder` defaults to sonnet; pass `model: opus` per the routing above.

While lanes run, do the phase's inline work, then write briefs and test-case lists for every phase that can start once this one lands. Commit inline work whenever it compiles, since lane merges land in the same checkout.

| Who | When | Runs |
| --- | --- | --- |
| Lane | While working | Tests for its own files, filtered |
| Lane | Before reporting | Filtered tests, typecheck, `check-lane` |
| Fixer (review findings) | Before reporting | Tests for the files it touched, filtered, plus any guard tests the plan names, typecheck |
| You | Each phase landing | Full gate |
| You | End of run | Full gate plus the demo |

Every agent that writes or changes tests (you in the scaffold, test-writing lanes, implementation lanes adding cases to their own test files, fixers) writes them to the `writing-tests` skill: behavior through the real dependencies, whole-result assertions, condition waits instead of sleeps, and each new test seen failing for the right reason. `builder` and `code-reviewer` preload it; any other dispatch, such as a plain subagent or a Codex delegate, says in its prompt to load it first. A lane delegated to another coding agent through a CLI (Codex, for example) gets the same brief in that tool's task format: the Entry points, Invalid inputs and Mutations fields, Owns files as its editable scope, and the filtered commands. It lands the same way as any lane, with the "Lane review" prompt only if the plan marks it `review: lane`. A repo's own test rules win where they differ.

Lanes and fixers skip the full suite because the landing gate repeats it. Write the filtered commands into every dispatch, fix dispatches included: a prompt that only says "run the tests" gets the full suite, and several agents running it at once on one machine slow each other until tests time out. If the full gate takes under about 10 seconds, lanes can run it too. When the repo has a wrapper that queues or offloads test runs, put every test and typecheck command through it, yours and the lanes', and write the wrapped commands into each brief. Before starting a run, stop any earlier run of yours that is still going. A queued run spends its time limit waiting, so when you run one in the background, set the limit to the wrapper's longest lock wait plus the run itself; a shorter default kills it while it is still in the queue.

## Landing a lane and a phase

Check each lane as soon as it reports. The usual lane failures (an edit outside its files, a weakened test, an unrequested feature, a silent assumption) pass the gate, and the next phase builds on whatever merges.

1. `plan_graph.py check-lane`. Any violation sends the lane back.
2. A short read of the diff against the brief: no scope drift or anything extra added, no broken contract, no new export that exists only for tests, no test that cannot fail, and you accept each choice the lane reported. Log accepted choices in the plan.
3. For shape, using "Checking a lane diff" in code-shape.md. Tests don't catch these, and they compound across phases.
4. A lane review, only when the plan marks the lane `review: lane`: dispatch `code-reviewer` in the background with the "Lane review" prompt and keep landing other lanes while it runs. This lane waits for it: triage its findings per "Reviews", and have the fixes made on the lane branch before it merges, so a merged lane never has an open review. The mark is for work where a mistake found at the phase end is expensive: auth, a data migration, a saved-file format, a public API contract. Every other lane merges on these checks plus the related tests below, and the phase review covers it.

Send a lane back with the violations or findings, and let it fix its own failure first, since it has the context. If it fails again, or it's a sonnet lane that reported failing tests, made a choice you reject, or touched a contract or another lane's files, redispatch it on opus with the brief, the diff and what went wrong, since it needed judgment the routing missed. Send a lane back only while its agent is still live, or resume it with a message only if its worktree still exists (`git worktree list`). The harness removes a finished agent's worktree when it has no changes, and a resumed agent without one runs in your checkout, where its `checkout -B` moves the landing branch out from under you. Otherwise redispatch it fresh with the full prompt. Before any redispatch, remove the earlier attempt's worktree (`git worktree remove --force <path>`): a branch can be checked out in only one worktree, so setup would fail on the lane branch. Setup's `checkout -B` resets the lane branch to the sha in the prompt, so pass the scaffold sha to start over, or the lane branch's tip to keep the earlier commits.

Land each lane with one command, run in the checkout of its phase's base branch:

```bash
python3 <plan_graph.py> land <plan> <phase>/<lane> --check '<related tests>' --check '<lint and typecheck>'
```

The related tests are those for the files the merge changed (`vitest related --run <files>`, `jest --findRelatedTests <files>`, or the test suites of the packages it touched). A lane's filtered run covers only its own tests, so it misses a contract it tightened breaking another lane's code, or a lint-time boundary rule. This catches both in seconds, before a full gate costs minutes. `land` prints one line when it works and the end of the output when a check fails, so don't run the merge, the tests and `mark` as separate steps: each one is another turn that rereads your whole context. It commits your uncommitted plan edits (Log lines, `mark` changes) with the merge, and refuses to start when anything else is uncommitted. Outside a landing, plan edits ride along with the next commit you make, never a commit of their own.

The checks run from the repository root, on the merged tree, and must only report: a check that rewrites files stops the landing, since what it passed isn't what would be committed. When a check fails or `land` is interrupted, it undoes the merge and leaves the plan as it was. Send the lane back with the output, or merge by hand if the fix is a few lines.

Merge by hand for that, for a conflict, and for branches `land` doesn't take: a test-writing lane that lands before its phase's scaffold is recorded, and a fix lane, which has no row in the plan. Run `git merge --no-ff --no-commit <branch>`, fix or resolve, run the same checks, `mark` the lane if it has a row, `git add <plan>`, and commit. To back out, copy the plan aside, run `git merge --abort` (or `git reset --hard <pre-merge sha>` once the merge is committed), and copy the plan back: both commands drop its uncommitted edits.

Run the full gate after the phase's last merge.

Fix a gate failure yourself only when it is a few lines in one or two files and you can already see the cause. Give anything bigger to a `builder` as a fix lane, with the failing output in its brief: every file you read and edit stays in your context for the rest of the run, and a fresh agent's doesn't.

A merge conflict means two lanes shared a file, which `validate` should have caught, or you changed a lane's file on the landing branch. Merge by hand, resolve it and fix the plan.

When the gate is green, commit any fixes as `phase N: fixes`, dispatch the phase review the profile calls for (and, when the profile says it blocks, wait for it and land its fixes), run the demo, create the git tag `<slug>-phase-N` (the plan file's slug, so a second plan in the same repo doesn't collide with the first one's `phase-1`), run `plan_graph.py tag`, and remove the phase's lane worktrees and the `worktree-agent-*` branches their isolation created, which setup's `checkout -B` leaves behind. Then tell the user in one line what the phase adds and how to try it (see "Manual QA"). Tags are the demo points; commits between them may be red.

A phase on its own branch lands the same way, with its lanes merged into the phase branch. Once its gate is green there, merge the phase branch into the landing branch, run the full gate again, and tag on the landing branch.

A lane far behind the others doesn't hold the phase when the profile has a timebox. Land without it, then merge it at the start of the next phase, or cut it. A phase that needs its code waits until it merges.

## Stopping for the user

Stop and ask when the same error comes back after a lane's second attempt, or when the plan leaves open a decision the user would want to make (a tradeoff, not a fact you can look up). Otherwise keep going; the user sees progress through phase tags.

## Reviews

The profile sets which reviews run. These rules apply to all of them.

Each review has one scope:

| Review | Diff | Checks |
| --- | --- | --- |
| Lane (opt-in) | Phase scaffold to the lane branch | The lane against its brief |
| Phase | Before the phase's scaffold to the phase's gate-green HEAD | Every lane in the phase against its brief and the contracts, and the boundaries between them |
| Final | Scaffold parent to HEAD | The whole change against the plan; it doubles as the last phase's review |
| Fix | Pre-fix SHA to HEAD | Whether each earlier finding was fixed, and whether the fix broke anything |

Use the matching prompt from dispatch-prompts.md as written, changing only the model if you must. Each prompt sets the diff, the scope, the finding cap and the output format, which override `code-reviewer`'s defaults; a hand-written prompt drops the cap, and an uncapped review produces a fix lane too big to check.

When a phase or final diff is over about 5,000 changed lines outside tests and lockfiles, split it by top-level area (for example core, storage, UI) into two to four reviewers dispatched at once, each given its paths as a pathspec and told which areas the others cover. That is still one round.

A finding needs evidence. A correctness finding names the input or state that breaks and what happens; a maintainability finding names the split or rewrite that fixes it. Drop a finding without that.

Each finding carries a tag. `block` means a user hits it in normal use; data loss, a security hole or a crash on input a user can supply; a broken invariant the repo documents; a gate or test that cannot fail or asserts the wrong thing; or a missing test for a rule the diff adds. Everything else is `follow-up`, including test cases beyond one per rule.

You triage. Check each finding against the code, then fix it or reject it with a one-line reason in the plan's Log. You have the spec, and the reviewer doesn't. You may upgrade a tag freely; downgrading `block` to `follow-up` needs a one-line reason in the Log. Fix every `block` that holds. Put `follow-up` items in the plan's `## Follow-ups` list: they lead the next phase's brief and appear in the final report.

A fix lane's brief contains only its findings. When a fix seems to need a new mechanism (a new module, option or state the finding didn't ask for), that mechanism becomes its own lane or a follow-up, not part of the fix. When you send fixes to background `builder` agents (split by area so their files don't overlap), give each prompt the same first step as a lane, `git checkout -B <fix branch> <landing tip sha>`, since their worktrees start wherever the harness picks, which can be the remote's default branch from before the run.

Fixes get one round. When a fix diff adds behavior or touches more than a few lines, dispatch the "Fix review" prompt on it; otherwise check each fix against its finding yourself. A fix review is the only second round. It reviews the fix diff, not the whole change, and can't raise findings on code the fix didn't touch. There is no third round. Anything still open goes in the final report.

A behavior change requested after the final review gets one scoped review of its own diff, with the "Final review" prompt pointed at that diff and the same cap. It doesn't restart the cycle.

Leave structural cleanup to a running review instead of refactoring under it, since the refactor makes its findings stale and goes unreviewed.

## Manual QA

Every phase tag is a point the user can check by hand while later phases keep running. QA is optional: never wait for a sign-off, and a run where the user checks nothing proceeds the same way.

When a phase tags, create a separate checkout for it (`git worktree add <dir> <slug>-phase-N`), since lane merges keep changing files in the landing checkout and would shift under a running dev server. Tell the user the directory and the demo command. Remove these checkouts when the run finishes.

Treat issues the user reports like review findings. One in files no running lane owns becomes a fix lane in the next phase to start, or a fix commit before the final review if no phases are left. One in files a running lane owns waits until that lane merges. Pause dependent phases only when the user asks to hold after a phase.

## Resuming

After a compaction or restart, re-read this file, the skill and the plan. The plan header names the skill and profile. For each lane marked `running` whose agent is no longer live: if its branch has commits past the phase's scaffold, land it as if it just reported, including its lane review if the plan marks one; otherwise remove its worktree if it still exists, `mark` it `pending` and let `ready` dispatch it again. A phase whose lanes are all `merged` but which has no `Tag:` line resumes at the gate: run it, then any review the profile puts before the tag, then tag.

## Commits

Commit messages say what changed and why, not which step of this process produced them: `phase 2: fixes` names the phase, and its body says what was fixed.
