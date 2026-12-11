# Slow Tests

For tests that are slow, or that pass alone and time out when the suite runs on a busy machine or a 2-core CI runner. A timeout under load is usually a test doing more work than it needs, so the fix is to remove the work, not to raise the timeout.

## Measure under load first

A test that takes 2 seconds alone can take 15 inside a parallel suite on a small runner. Time the test alone, then again with the CPU busy (its file together with a heavy file, more workers than cores, or a few busy-loop processes), and find where the seconds go: process startup, fixture setup, network fakes, or the code under test.

## Patterns that make tests slow

| Pattern | What it costs | Instead |
| --- | --- | --- |
| Copying a whole fixture tree (a data directory, a registry, a repo) for a test that reads one entry | I/O that grows with the fixture, per test | Build or copy only what the test touches. Share a read-only fixture across tests in `beforeAll`; give a test its own copy only when it mutates it |
| A fake that returns invalid data, so the code under test retries with real backoff | Seconds of sleeping per test, invisible in the assertions | Make the fake return a valid response unless the test is about the failure. When it is, inject the clock or set the retry delay to zero |
| Spawning a process to call code the test could call in-process | Interpreter or binary startup, every call | Call the entry point in-process. Spawn only when the process boundary is what's under test (signals, exit codes, a fresh process's state), and once per test, not once per assertion |
| A matrix that tests the same artifact once per consumer (every service that uses a shared wrapper, every stack that ships the same hook) | Rows that grow with the number of consumers while testing nothing new | Deduplicate by the artifact: one row per distinct template, script or config shape, plus the cases where a consumer differs |
| Many slow operations in a loop inside one test | One timeout shared by all of them; the failure doesn't say which case broke | One row per case (`test.each`, `pytest.mark.parametrize`), so each has its own timeout and a failure names its case |
| A fixed timeout unrelated to the work, on a test whose cost grows with its data | It passes until the data grows past it, then fails as a "flake" | Derive the timeout from the work: if the test allows a budget per run and runs it three times, its timeout is three budgets plus slack |
| A deadline on each call inside a test (an abort signal or subprocess timeout) set from an idle local run | It kills a healthy call once concurrent tests share a loaded runner, and the failure reads like a hang | Let the test's timeout bound the call, or size the deadline from a loaded measurement and keep the test timeout above it |
| Expensive context rebuilt for every case (loading the app, a registry or a schema, starting a server) | That load's cost times the number of cases, each inside its own timeout | Build it once per file (in `beforeAll`, or at collection when the cases are generated from it) and give each case only what it reads |
| A shared harness step that every row of a table repeats (a second pass over each case, reopening the same screen), or a case that replays every earlier step before its own | Rows times the step; per-case prefix replays grow with the square of the case count | Run the step once per distinct path it checks (per component that consumes it, not per row), and list in a comment what each kept row covers. Cache replayed prefixes per file in a lazily filled map that any case can rebuild alone, so cases stay independent |
| A server or process started per test when most tests only read from it | Startup times the number of tests | Share one per file for the tests that leave it unchanged. Register its teardown and a baseline check so they run after the app's own cleanup (Vitest runs `afterEach` before `onTestFinished`), make the baseline cover everything the harness writes, and keep tests that end sessions or change shared state on their own server |
| Browser tests on the framework's development build | Development-only checks and warnings can take a quarter to a third of CPU | Run most of the suite on the production build and one shard on development to keep the warnings. Without React's `act()`, render returns before the app mounts, so wait for a mounted landmark before checking that a loading state is gone |
| Pointer clicks for setup steps that aren't about the pointer | Each click waits on actionability checks (tens of milliseconds) plus the app's work, and clicks dominate browser-test time | Use keyboard input for setup in shared helpers (close a dialog with Escape), and keep clicks where the click is the behavior |
| Captures nobody asserts (screenshots for a human to compare) in the default run | A page load and a render per capture | Put them behind an opt-in variable |
| Cleanup that deletes a temp directory while a child process is still writing | Intermittent `ENOTEMPTY` or missing-file errors in teardown | Track every child the test starts and wait for it to exit before cleanup |
| A fixture tool that leaves background work running (a `git commit` that starts detached auto-maintenance, a package manager's post-install task, a daemon a CLI spawns) | A snapshot or cleanup that sees a lock file appear or vanish, only on a slow machine | Turn the background work off in fixtures (`git -c maintenance.auto=false -c gc.auto=0`, offline or no-daemon flags), or wait for it to finish before taking the snapshot |
| A process under test that exits before reading its stdin while the test writes to it | Intermittent `EPIPE` in the test's write, worse with large payloads | Have the program drain stdin on every exit path; test it with an input larger than a pipe buffer (256 KiB) |

## Catching them before they flake

Slow tests rarely fail on the day they're written; they fail weeks later on a loaded runner. Make cost visible so it's caught when the test lands:

- Profile a slow browser suite before changing it: time setup, waits and actions per test, and take a CPU profile of one file. The cost is often not where it is assumed.
- Show per-test durations in the normal run and read the slowest few after adding tests: Vitest flags tests over `slowTestThreshold` (set it, e.g. 300 ms, in the config), Jest has `--verbose` and `slowTestThreshold`, pytest has `--durations=10`, Go has `go test -v` timings.
- Keep the default per-test timeout short (5 s or less) so an expensive test has to declare its timeout and its reason, rather than hiding inside a generous global default.
- When adding a test file, compare the suite's wall time before and after. A file that adds more than a few seconds needs the patterns above checked.
- In review, treat a raised timeout, a `beforeAll` that copies a large tree, a fake with retries enabled, or a test that spawns a process per case as a finding to justify, the same as a skipped assertion.
- For the inherently slow tests, assert a budget only where the cost is the point (a CPU or wall-time budget derived from the input size), so growth fails a named test instead of turning into timeouts elsewhere. Calibrate it on the machine that enforces it: a budget measured on a fast host sits at its limit on a CI runner.
- When the suite is slow because it has many valuable tests, shard it across CI jobs rather than cutting tests or raising timeouts ([test-value.md](test-value.md)).

## When a long timeout is right

Some tests are slow by nature: a full build, a real database migration, an end-to-end run. Keep them, give each an explicit timeout sized from a measurement under load (about three times the loaded duration), and say in a one-line comment what it runs and why it takes that long. A bare raised timeout with no measurement hides the next regression.

## Confirming the fix

Report the test's duration before and after, alone and under load, and run it several times in the configuration that failed. A test that went from 3 seconds to 0.4 no longer depends on the machine being idle.
