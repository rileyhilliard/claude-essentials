---
name: sprint
description: Builds something end to end against a tight clock, optimizing for a working MVP fast on a branch that stays demoable at every commit. Runs a fast grill and parallel repo recon, creates a plan folder with a README phase dictionary and explicit cut line, gets early approval on the MVP, dispatches parallel worktree lanes that prove their spec with quick tests, merges each green lane immediately for live demos, runs one background code review per phase and lands its fixes asynchronously, and iterates on later phase plans while earlier phases build. Use for "/ce:sprint <prompt>", 60-minute live coding interviews, timeboxed builds, prototypes and live demos. For production depth, use deliver.
argument-hint: "<what to build> [timebox, e.g. 45m]"
disable-model-invocation: true
---

# Sprint

If the repo has its own `.claude/rules/` or `CLAUDE.md` guidance on branching, testing or review, follow that where it conflicts with this file.

The goal is an **always-green landing branch** where the MVP ships fast and every later slice merges ready to demo, while parallel lanes build and a background review of each finished phase hardens what just landed. Your role in this session is **planner, orchestrator and validator**: run the fast grill, own the plan folder and cut line, get early MVP approval, delegate feature lanes and reviews to background subagents, verify and merge green work onto the landing branch, and keep this thread free to iterate on later phases or demo live with the user. Implement directly in this session only for thin green scaffolds, tiny inline fixes, or single-lane small work with no parallel phases.

## Bundled files (relative to this skill's directory)

Resolve every path below against this skill's directory, not the target repository. Load each file at the step that needs it instead of paraphrasing from memory; skipping them breaks `plan_graph.py` parsing, starts worktrees on the wrong branch, or leaves `builder` on its slower `deliver` defaults.

| File | Action | When and why |
| --- | --- | --- |
| [references/prompts.md](references/prompts.md) | Read before your first subagent dispatch (Step 1 or 3) | Exact dispatch prompts carrying worktree branch setup and `builder` speed overrides |
| [references/plan-folder.md](references/plan-folder.md) | Read at Step 2 (skip for 1-lane small work) | Exact `README.md` structure parsed by `plan_graph.py`, cut-line layout and 6-field brief template |
| [../../shared/grill.md](../../shared/grill.md) | Read at Step 1 only if grilling is needed | Native question-tool formatting for the fast grill |
| [../../shared/dispatch-prompts.md](../../shared/dispatch-prompts.md) | Read only for an opt-in lane review or a fix review | Its **Lane review (opt-in)** and **Fix review** prompts |
| `../../shared/scripts/plan_graph.py` | Run, do not read (Step 2 onward) | Resolve its absolute path once; validates plans, lists ready lanes, checks and lands lanes, and writes tags |

## 0. Intake

Note the build timebox `T`, if given, but **do not start the clock yet**. The timebox governs execution (Steps 3 through 6), not grilling, planning or MVP approval. Never skip Steps 1 or 2 or rush into coding because `T` looks short; building the wrong MVP costs far more time than a two-minute alignment.

Check `git status` and the current branch right away. Worktrees require at least one commit, so initialize git and make an initial commit if the directory has none. If uncommitted edits exist, ask in Step 1 whether to commit, stash or include them.

## 1. Fast grill and parallel repo recon

On an existing codebase, read [references/prompts.md](references/prompts.md) and dispatch its **Repo recon** prompt in the background right away so exploration runs while you talk to the user.

If the user's prompt leaves product scope, user-facing behavior or key architectural choices (data model, external contracts, storage or concurrency boundaries) open, read [../../shared/grill.md](../../shared/grill.md) and run a focused grill round (2 to 4 concrete questions). Wait for the user's answers before moving to Step 2. Aim to settle the MVP in one round, and run a short second follow-up round only if an answer opens a genuine ambiguity that would send the MVP down the wrong path rather than guessing through it. Skip grilling only when the prompt already settles all of those decisions. Never burn questions on plan mechanics, branch names (default to `sprint/<slug>` unless the user asked for the current branch), or facts repo recon can read.

If the repo has no `AGENTS.md` and recon finishes with useful commands and layout, you may drop a short `AGENTS.md` into the scaffold commit to speed up every later subagent.

## 2. Plan folder and early MVP approval

If the entire task is one small lane (one module or bug fix with no parallel work), skip the plan folder: state a 3-line MVP plan and live demo steps, wait for the user's quick approval, then start the build clock, build directly on the landing branch with quick spec tests, verify green, and run the final review and report.

Otherwise, read [references/plan-folder.md](references/plan-folder.md) first so the folder layout, cut line and lane tables match what `plan_graph.py` parses. Create the landing branch (`sprint/<slug>` unless the user chose the current branch), create `plans/sprint-<slug>/README.md` and `phase-1-mvp.md` (leave `phase-2.md` for Step 4 so nothing delays MVP approval), record the absolute paths to this `SKILL.md` and `plan_graph.py` in `README.md`, and run `python3 <abs plan_graph.py> validate <abs README.md>`. Fix any problem it prints.

As soon as `validate` passes, read [references/prompts.md](references/prompts.md) if not already loaded and dispatch `devils-advocate` (`model: sonnet`) **in the background** using its **Sprint plan critique** template so it critiques the plan while the user reviews. Do not wait for it before presenting the summary.

Show the user a short approval summary (5 to 10 lines) and **wait for their go-ahead before Step 3** (do not commit the scaffold or dispatch builders before they approve; if DA returns while they are reviewing, share any valid execution-killing findings concisely without starting Step 3):
- **Phase 1 (MVP):** what it ships, its lanes and the exact demo command
- **Phase 2 (next):** 1-line headline (briefs to be written while MVP runs)
- **Cut line (deferred unless prompted):** Phase 3+ bullet list
- Note that DA is running in the background, and ask for a quick go or tweak on the MVP.

## 3. Build clock, green scaffold and MVP dispatch

Once the user approves the MVP, **start the build clock** (`date +%s`) and record it on `Started:` in `README.md`. Measure all checkpoints below from this moment (skip checkpoint cuts if no timebox was given):

| By | Target |
| --- | --- |
| 10% of T | Green contract scaffold committed, Phase 1 (MVP) lanes dispatched |
| 40% of T | Phase 1 (MVP) merged, green, tagged and demoable on the landing branch |
| 75% of T | Committed follow-up phases landed; stop starting new features |
| 90% of T | Final Opus review and fixes merged, full gate green |
| 100% of T | Walkthrough report given |

When a checkpoint slips, cut scope from later phases rather than skipping quick spec tests or breaking the landing branch. Measure elapsed time (`date +%s` minus start) against these checkpoints instead of guessing how long work will take; agents systematically overestimate duration in human-days and cut scope that fits the clock. Phase 1's actual elapsed time is the best calibration for Phase 2.

Read [references/prompts.md](references/prompts.md) if you have not already loaded it (its templates carry the required worktree checkout step and `builder` speed overrides):

1. **Green scaffold:** Fold in any valid execution-killing findings if DA already returned; if DA is still running, do not wait for it (fold valid findings into running lanes, a quick follow-up fix, or Phase 2 when it returns). Commit only compiling, gate-passing shared foundations to the landing branch: the `plans/sprint-<slug>/` folder, shared types/interfaces, any new dependency install, and config wiring that keeps existing tests green. Never commit throwing stubs or failing tests to the landing branch, so the checkout stays runnable from commit one. Record this commit SHA on Phase 1's `Scaffold:` line in `README.md`, and append `.claude/worktrees/` to `.git/info/exclude` (if not already ignored) so worktrees do not pollute `git status` or the repo's `.gitignore`.
2. **Dispatch Phase 1:** Run `plan_graph.py ready <abs README.md>`, name each lane's branch (`<landing branch>-<phase><lane>`, for example `sprint/tally-1a`), `mark` each `running --branch <name>`, and dispatch all ready lanes in one message as background `builder` worktrees using the **Sprint lane** template from [references/prompts.md](references/prompts.md).

## 4. Iterate on Phase 2 while MVP runs

While Phase 1 builders run in parallel, draft `plans/sprint-<slug>/phase-2.md` and fill in Phase 2's `Owns files` and lane rows in `README.md`, then run `plan_graph.py validate`.

Because `phase-2.md` lives in its own file, you and the user can review and refine Phase 2 (or re-scope based on live interview questions) in real time without slowing down MVP execution.

## 5. Merge fast, demo immediately and review at phase ends

Check every lane as soon as it reports. Do not wait for a whole phase to finish before landing a green slice, because early merges make progress visible right away.

### Landing a lane

1. Run `python3 <plan_graph.py> check-lane <abs README.md> <phase>/<lane> <phase scaffold sha>`. Send the lane back only on real ownership, manifest or suppression violations.
2. Read the diff against the brief in under a minute for scope drift, broken contracts, obvious bugs and tests that cannot fail. Skip style, JSDoc and function-length nits so velocity stays high. This check is the lane's review: no reviewer agent runs per lane unless the plan marks the lane `review: lane` (auth, a data migration, a saved-file format, a public API contract), in which case dispatch the **Lane review (opt-in)** prompt from [../../shared/dispatch-prompts.md](../../shared/dispatch-prompts.md) and merge after its fixes.
3. Record `<pre-merge-sha>` (`git rev-parse HEAD`), then land it from the landing branch's checkout: `python3 <plan_graph.py> land <abs README.md> <phase>/<lane> --check '<related tests>' --check '<typecheck or build>'`. It merges, runs the checks, marks the lane `merged` and commits, with your uncommitted `README.md` edits in the same commit. When a check fails it undoes the merge and prints the failure, so the landing branch never goes red: fix a tiny integration issue by merging by hand (`git merge --no-ff --no-commit <lane branch>`, fix, rerun the checks, `mark`, `git add README.md`, commit), or send the lane back with the output. The checks must only report, not autofix.
4. Record `<merged-sha>` from its output. Outside a landing, Log lines are committed with the next fix or tag commit, never as a plan-only commit of their own.
5. Post a short update in chat so the user knows what just landed and how to preview or inspect the diff right away:

```markdown
**Landed <phase>/<lane> on `<landing branch>` (green)**
- Demo now: `<concrete live command, curl/CLI call or UI URL against the real app>`
- Changed: `<files>` - <1-line core decision> (`git diff <pre-merge-sha>..<merged-sha>`)
- Verified: `<filtered tests + typecheck result>`
- In flight: <running lanes and reviews>
```

### Handling phase and final review findings

Use the review templates in [references/prompts.md](references/prompts.md) as written, including their finding caps and output format; override only the model. A hand-written review prompt drops the cap, and each extra finding becomes a bigger fix lane.

When a review returns, triage every finding against the code and drop anything without concrete breaking evidence. Each finding comes tagged `block` or `follow-up` (the templates define them). You may upgrade a tag freely; downgrading `block` to `follow-up` needs a one-line reason in `## Log`. Fix every `block` that holds:

- If a confirmed fix is tiny (a few lines) and no running lane owns the file, apply it inline on the landing branch, run related tests + typecheck, and commit (`fix: <what>`).
- Otherwise, if no running lane owns the files, dispatch the **Quick review fix** prompt (`builder`, `model: sonnet`) from the current landing tip, then verify green and merge onto the landing branch.
- If a currently running feature lane owns one of those files, log the finding in `README.md` and apply it right after that lane merges so parallel worktrees do not collide.
- Log every fixed or rejected finding in one line under `## Log` in `README.md`.

Put each `follow-up` in `## Follow-ups` in `README.md`; they lead the next phase's brief and go in the walkthrough report.

A fix lane's brief contains only its findings. When a fix seems to need a new mechanism the finding didn't ask for, make it its own lane or a follow-up. Fixes get one round: check each fix against its finding yourself, and when a fix diff adds behavior or touches more than a few lines, dispatch the **Fix review** prompt from [../../shared/dispatch-prompts.md](../../shared/dispatch-prompts.md) on it. There is no third round. A behavior change the user asks for after the final review gets one scoped review of its own diff with the **Final review** template and the same cap; it doesn't restart the cycle.

### Closing a phase and respecting the cut line

- If one straggler lane misses its checkpoint while the rest of the phase is demoable, land the phase without it and either merge it into the next phase or mark it `cut`.
- When all kept lanes in a phase are merged and the full gate passes, and more committed phases remain, dispatch `code-reviewer` (`model: opus`) in the background with the **Phase review** prompt on the phase's full diff (`<phase base sha>..HEAD`, where the base is the landing tip before the phase's scaffold commit). Don't wait for it. The last committed phase gets no phase review; Step 6's final review covers it.
- Then tag `<slug>-phase-N`, run `plan_graph.py tag <abs README.md> <N> <slug>-phase-N`, and remove finished lane worktrees (`git worktree remove --force <path>`) and leftover `worktree-agent-*` branches. The next phase starts while the phase review runs, and its findings go to whichever lane owns the file.
- To start the next committed phase (Phase 2), commit any thin green contract changes if needed, record the green landing tip SHA as `Scaffold: <sha>` in `README.md`, run `plan_graph.py validate` and `ready`, and dispatch its lanes.
- **Cut line rule:** When all committed phases are tagged, stop and check the clock. Never start deferred phases (Phase 3+) automatically. If comfortable time remains before the 75% checkpoint, ask the user whether to promote the next deferred item per [references/plan-folder.md](references/plan-folder.md) or move straight to hardening and walkthrough.

## 6. Freeze, finish reviews and report

At the 75% checkpoint (or when committed phases finish and no deferred work is promoted), stop starting new feature lanes. Wait for any in-flight phase reviews to finish and land their `block` fixes. Then dispatch one fresh-context `code-reviewer` (`model: opus`) using the **Final review** template from [references/prompts.md](references/prompts.md) on the full diff (`<base-before-scaffold>..HEAD`). It is the last phase's review as well as the pass over cross-lane seams and post-merge glue, so a one-phase sprint gets exactly this one review. Land its `block` fixes per "Handling phase and final review findings". As soon as the last fix merges, start the full gate (and any CI-equivalent runs the repo names, such as sharded or other-platform runs) in the background and write the report below while it runs. When it's green, run the live demo and tag `<slug>-final`. Merge to main or push only when the user asks.

Give a walkthrough-ready report drawn from `git log` and `README.md`:
1. **Delivered:** each landed phase, its tag, and copy-pasteable live demo steps against the running app, API, CLI or UI (not only an in-memory script).
2. **Design and delegation:** key architectural choices, what was delegated vs kept inline, and any plan adjustments from DA or live iteration.
3. **Validation:** tests added, plus specific bugs or edge cases caught by reviews and fixed.
4. **Deferred / next steps:** what stayed below the cut line, the `## Follow-ups` list, known risks, and what you would ship next for production.

## 7. Resuming

After compaction or a restart, re-read this file and `plans/sprint-<slug>/README.md`. For any lane marked `running` whose agent is no longer live: if its branch has commits past its phase's `Scaffold:` SHA, land it through step 5; otherwise remove its worktree if present, `mark` it `pending`, and let `ready` dispatch it again. If all lanes in a phase are `merged` with no `Tag:` line, run the full gate, tag it, and continue.
