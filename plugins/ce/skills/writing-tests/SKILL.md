---
name: writing-tests
description: Writes behavior-focused tests using the Testing Trophy model with real dependencies and minimal mocking, with references per stack (TypeScript and browser, Python, Go). Use when writing, changing or reviewing tests in any language, including a regression test for a bug fix even when the user doesn't say "test"; choosing between unit, integration and E2E; deciding what to mock; replacing sleeps with proper waits; fixing flaky tests that fail only alongside other tests; speeding up slow tests that time out under load or on CI; or trimming, merging or moving tests in a suite that repeats itself.
---

If the current repo has its own testing rules or skills (check .claude/rules/ and the repo CLAUDE.md), those take precedence. Apply this skill where they're silent.

# Writing Tests

Test what a user or caller can observe, using real dependencies, so tests survive refactoring and fail only when behavior breaks.

The approach, in short (detail in "Which kind of test" below):

- Behavior-driven: each test drives an interface a user or caller really uses and asserts what they can observe, named for the behavior, never for the function.
- Mostly integration (the Testing Trophy): the real database, real internal modules and real business logic, mocking only what you don't own.
- End-to-end for the few journeys and boundaries only the full stack shows: a real browser, a deployment, a second page load.
- Unit tests only where they fit: pure logic whose input combinations are too many to run through the interface, or an edge case no behavior test can reach.

The check for any test: a refactor that improves the code without changing what the app does must leave it passing, so the same test proves the behavior is unchanged before and after. A test that breaks on such a refactor hard-codes or stubs an assumption about the internals, which is the usual failure of unit tests.

## Read before you start

This file is the core and applies to every task. The references below are not optional extras: open each one the task calls for before you write or change a test, and name the ones you read when you hand the work off.

| Task | Also read |
| --- | --- |
| Writing or changing any test | The language reference for your stack (one of them; skip the others), and [flaky-tests.md](references/flaky-tests.md) "Patterns that flake later", so the test doesn't flake on a slower host |
| The test waits on anything asynchronous (a request, a timer, a render, a job) | The waiting reference for your language |
| Debugging a test that fails intermittently, or only alongside other tests | [flaky-tests.md](references/flaky-tests.md) in full, and the waiting reference for your language |
| Code that changes state other processes share, in several steps (lock files, queues, migrations, deploy scripts) | [interruption-tests.md](references/interruption-tests.md) |
| A test that is slow or times out under load or on CI | [slow-tests.md](references/slow-tests.md) |
| Deleting, merging or moving tests, or deciding how many a behavior needs | [test-value.md](references/test-value.md) |
| Reviewing a test diff, above all one a delegated agent wrote | [reviewing-tests.md](references/reviewing-tests.md), [flaky-tests.md](references/flaky-tests.md), and the diff's language reference |
| Delegating test work to another agent | [reviewing-tests.md](references/reviewing-tests.md) "What to ask for in the brief", and pass on this table so the agent reads the same references |

Language references, one per stack:

| Stack | Reference | Waiting |
| --- | --- | --- |
| TypeScript or JavaScript (Vitest, Jest, Testing Library, Playwright); browser-specific flaky, slow and review traps are in its last section | [typescript-react.md](references/typescript-react.md) | [waiting-typescript.md](references/waiting-typescript.md) |
| Python (pytest, fixtures, async) | [python.md](references/python.md) | [waiting-python.md](references/waiting-python.md) |
| Go | [go.md](references/go.md) | "Waiting" in [go.md](references/go.md) |

## Which kind of test

Most tests should be integration tests written as behavior tests (the Testing Trophy: integration is the widest layer, with fewer unit and E2E tests around it). Enter through an interface a user or caller really uses, such as an HTTP route, a CLI command, a rendered component or a service's public function. Run it against the real database and real internal modules, then assert on the observable result. Name each test for the behavior ("rejects a duplicate email"), not the function it calls.

Integration is the default because it covers the wiring between units, which is where most bugs live, and it survives refactoring because it knows nothing about internals. Isolated unit tests of code with dependencies mostly end up testing the mocks.

Reach for another type only when it fits:

| Type | Use it for | Don't use it for |
| --- | --- | --- |
| Unit | Edge cases a behavior test can't reach, and pure logic (parsers, calculations, validators, state machines) whose input combinations are too many to run through the interface | Cases a behavior test already covers, and anything that needs a mock of your own module to run. Write an integration test instead |
| E2E / acceptance | A handful of critical journeys (sign-up, checkout, login) through the deployed stack in a real browser, and behavior only the full stack shows: browser quirks, deployment wiring, third-party redirects | Edge cases and error branches. Cover those at the integration level, where tests are faster and less flaky |

When unsure, write the integration test.

## Mocking

Mock only what you don't own or can't control: external HTTP APIs, third-party services (payments, email), time and randomness. Use the real database, real internal modules and real business logic. When a mock is needed, make it match the real API's shape, including error responses.

## Assertions

| Context | Assert on | Not on |
| --- | --- | --- |
| UI | Visible text, roles, labels | CSS classes, component state |
| API | Status and response body | Rows in the database behind it |
| Library | Return values and raised errors | Private methods |

## Anti-patterns

| Pattern | Instead |
| --- | --- |
| Asserting a mock was called | Assert the outcome the call produced |
| Test-only methods in production code | Put helpers in test utilities |
| A fixed sleep before an assertion | Wait for the condition the behavior produces, with your language's waiting helpers |
| Asserting internal state | Assert observable output |
| A retry loop around an action (act, check, and repeat until it passes) or a shorter timeout | Find the race and remove it; a retry hides it until a slower host |
| Asserting a moment inside a delay or animation | Assert before and after a delay that is a contract; cut assertions on choreography |
| Building the expected value with the code under test (`expect(label).toBe(formatDate(d))`) | Write the expected value as a literal, or compute it independently of the product; a test that asks the code what it should return can't fail |
| An absence check where the thing could never appear: the wrong scope, text no code produces any more, a request log read before the request could start | Show it present first, scope the check to where it would appear, and keep watching past the moment it would happen |
| Faking a global (system time, `fetch`, a module) because the code ignores the clock or client it was given | Fix the injection in the product, then drive the injected one |
| One test walking through several independent behaviors, slow and near its timeout | Split it into one case per behavior, each with its own setup and whole-result assertions; keep steps together only when a later one depends on state an earlier one left |
| A test that rebuilds the markup, config or table the product renders (its own copy of a page's static images, its own route list) | Render or import the product's own builder in the test, so reverting the product fails it |
| Instrumenting internals to know when to assert (wrapping the implementation's promises, counting its storage transactions) | Observe at a public interface, or assert a result that already implies it (a revision number, an ordered request log) |

## Cover behavior realistically

A behavior test is not only the happy path. Drive the real entry point through the combinations and edge cases real use produces: inputs in the order and shapes callers send them, chained and mixed operations, state left over from an earlier step, failures of the things it depends on, and the near misses it must not get wrong. One realistic flow often exercises what several contrived single-function tests would, and it keeps doing so through a refactor. Give each realistic case its own row so a failure names it. A realistic flow is one behavior whose later steps depend on what the earlier ones left. A test that runs several independent behaviors back to back (edit five fields, then undo each) is several tests in one: split it so each case sets up what it needs, asserts its whole result and names its behavior. The long version hides which behavior broke, reruns the whole chain to debug one step, and is the first to time out on a loaded CI runner.

Find the cases by asking what real users, machines and data will throw at the code, not only the cases you had in mind while writing it. Bugs cluster in a few places:

- Boundaries: empty, one, many, the limit and one past it, very large input.
- State already there: existing records, a duplicate, a half-finished earlier run, data from an older version.
- Dependencies failing: errors, timeouts, retries, a slow or partial response.
- Order and timing: concurrent requests, repeated or out-of-order actions, an interruption partway through a write.
- Text and environment: unicode, quotes and newlines in input, paths with spaces or symlinks, time zones and locales, missing permissions or tools.

There are two ways to get a test to the state an edge case starts from:

1. Reproduce the steps a user takes to get there: click the button, fill the form, submit, have the API fail, then check what the UI shows.
2. Set the state up directly: give the component or function the realistic data those steps would have produced (rows in the real database, files on disk, the props a parent would pass), have the API fail, then check what the UI shows.

Prefer the first. It survives a refactor of anything between the entry point and the state, because it knows only what the user does. Use the second when the steps are impractical to replay (they take days of simulated time, or need a system you can't drive), and keep the data as realistic as what the steps would produce.

Reach for a unit-style test only when a behavior test can't reach the edge case either way, or when the combinations of a pure function are too many to run through the interface. Don't add one to repeat what a flow already covers.

Size the suite to the behaviors, not the inputs: one case per rule, branch or contract, plus one near miss per kind of false positive. Rows that run another spelling of the same input down the same path, or repeat every case across an independent dimension, add cost and make the behavior expensive to change. Before trimming a suite, prove each deleted test is redundant by breaking the code and its config one rule at a time and checking something still fails; [references/test-value.md](references/test-value.md) has the method.

## Make each test able to fail

A test that passes whether or not the behavior works protects nothing, and it reads exactly like one that does.

- Watch every new test fail once. Break the behavior it covers (revert the fix, delete the rule, invert the condition), run the test, confirm it fails with the message you expect, then restore the code. A test that stays green isn't testing the change. Restore the break exactly and check that the diff shows no product change before you commit: a break committed alongside its test ships the bug. Break where the result can differ: a break that can't change the outcome on this host (two values that happen to be equal on this OS or filesystem) proves nothing until it runs where they differ.
- Run every new test alone once, by name. A test that passes only after the tests before it depends on what they left behind (loaded modules, fonts, a warmed cache, stored rows), and it fails whenever a shard or a filter separates them.
- When a test fails, or the state it needs is refused or can't be reached through real steps, find out whether the product is wrong before touching the test. Fix the product when it is. Never change a fixture, add a setup step a user wouldn't take, or pick different input so the test steps around the behavior; that turns a bug into a passing test. Change the test only when the behavior it asserts is no longer the intended one, and say so.
- When a realistic break leaves the test green, look for a second guard in the product doing the same job before you call the test weak. Break both to see the test fail, then report the duplicate guard: one rule should have one owner.
- Test a layer with collaborators that don't do its job for it. If the store already strips a field, a test that the route strips it must run against a store that doesn't, or it passes with the route's code removed. When the same rule is enforced on several paths, each path needs a test that fails when that path alone forgets it.
- Assert the whole observable result, not just the part you expected: the full response or decoded output, the exact set of findings or errors, both output streams and the exit status. Check that nothing extra happened too: no unexpected output, writes or calls to the outside. A substring or a single field passes when the rest is wrong.

## Where a test goes

A suite stays navigable when a feature's coverage is in one obvious place, and stays small when nobody adds a test that already exists.

- Before adding a test, search the test trees for the behavior's visible text, error message and operation name. If it is already asserted, extend that test rather than writing a second one.
- Put a regression case in the feature's own test file, under a `describe` for the behavior if that helps, not in a separate regressions file. Sidecar files scatter one feature's coverage across names nobody searches for.
- Give each test file a name unique in the repo and specific to the feature, so a search for the feature lands on it.
- When UI or an endpoint calls a pure helper (ranking, formatting, parsing, mapping a status to a sentence), test the helper beside it at the unit layer and keep one row per path in the behavior test. Rows that differ only in the helper's input belong in the helper's test.
- When you move a check to a cheaper layer, make sure it can still fail there: a unit environment may lack a global or service the code catches errors from, so every row passes vacuously unless the test provides it.

## Keep tests fast

A slow test is a flaky test waiting for a busy machine: the suite runs in parallel on small CI runners, and a test that takes seconds alone times out there. Write each test so its cost is what it asserts and nothing more:

- Set up only what the test reads. Share read-only fixtures across tests; copy a fixture only when the test mutates it.
- Make fakes return valid responses unless the test is about the failure, so the code's retry and backoff never run by accident.
- Call code in-process; spawn a process only when the process boundary is the behavior under test.
- Test a shared artifact (a template, a wrapper, a config shape) once, not once per consumer of it.
- Give each slow case its own row, and size any explicit timeout from the work it covers.
- Wait for every child process and server a test starts before its cleanup runs.
- Do expensive harness work once per thing it checks, not once per row: a shared helper that repeats a step for every row of a table, or replays a growing prefix for every case, multiplies its cost by the table's size.
- Profile a slow suite before optimizing it. The cost is often not in the setup everyone suspects.

Check the cost when you add tests: run the file with per-test durations shown and look at the slowest. [references/slow-tests.md](references/slow-tests.md) has the patterns in detail and how to catch them in the suite.
