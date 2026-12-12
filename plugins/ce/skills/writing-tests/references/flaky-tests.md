# Flaky Tests

For tests that pass alone and fail when run with the rest of the suite, or fail intermittently, and for writing new tests that won't. Language-neutral: browser-specific patterns are in [typescript-react.md](typescript-react.md#browser-tests-flaky-slow-and-review-traps).

## Diagnose before fixing

Run the failing test about ten times alone, then about ten times with the suite, and compare.

| Symptom | Likely cause | Fix direction |
| --- | --- | --- |
| Same error every time with the suite, never alone | Shared state leaking between tests | Isolate state per test |
| Different or random failures | Race: the test doesn't wait for async work | Wait for the condition, not a duration |
| Port, file lock, or connection errors | Two tests or workers competing for one resource | Give each test or worker its own resource |
| Timeouts only with the suite or on a small CI runner | The test does more work than it needs and loses the race for CPU | Remove the work; see [slow-tests.md](slow-tests.md) |

Find the polluting test by bisecting the suite order with a fixed seed or a subset run in one worker, rather than guessing. Your language reference names the runner's flags.

## Shared state

| State | Isolation |
| --- | --- |
| Database | Transaction or savepoint rollback per test; a database per worker under parallel runs |
| Globals, singletons, module caches | Reset in setup/teardown, or build a fresh instance per test |
| Mocks and spies | Clear before each test and restore after |
| Files | A temp directory per test |
| Environment variables | Save and restore around the test |

Your language reference shows the database rollback fixture for its stack.

## Patterns that flake later

Each of these passes on the machine and day it was written:

| Pattern | Fails when | Instead |
| --- | --- | --- |
| A real-time window in the test (a session that expires one second from now, then an assertion that it is still open) | Setup on a slow runner takes longer than the window | Inject the clock and step it to just before and just after the boundary |
| Arithmetic on wall time under a held clock (`advance(3000 - (Date.now() - start))`) | The host's speed decides how much held time already passed | Step the held clock to exact points and act with commands that don't advance it |
| Dates built from "now" and compared as text | The run crosses midnight, or the host is in another time zone | Use a fixed timestamp, and format the expected text independently of the product |
| A failed dynamic import or load cached for the module's lifetime, so its tests must "run last" | A shard, a filter or a new test changes the order | Put each module state in its own file, where the runner gives it a fresh module graph |
| A fake upstream on a real local port (`localhost:11434`, `localhost:5432`) | A developer runs that service, and a missed stub reaches it | Use a reserved name that can't resolve (`assistant.test`, `.invalid`) |
| A wall-clock threshold (median under 200 ms, frames per second) | The runner is slower or busier than the author's machine | Assert the functional result; report timings from a script that doesn't gate |
| Watching for "nothing changed" (a mutation observer, a request log) from the moment one part settled, while others still mount, load fonts or animate | The rest finishes during the watch on a slow host | Start watching once every part has settled: all drawn, fonts loaded, no running animations; see the watch fail under a break that does change something |
| A fixed id, token or name in a test harness that keys a map shared across workers or files | Two tests pick the same constant and one acts on the other's resource | Generate it per test, and read the current value wherever it is used later |

## Races

Replace sleeps with waits on the observable condition. Your language's waiting reference has the helpers: [waiting-typescript.md](waiting-typescript.md) or [waiting-python.md](waiting-python.md).

## Resource conflicts

Give each worker its own database and each server a port the OS picks (listen on port 0 and read the port back). Your language reference shows how for its stack.

## Confirming the fix

Repeat the test many times in the configuration that failed, in parallel as the suite runs it, after it passes in one worker. A single green run proves little for an intermittent failure.
