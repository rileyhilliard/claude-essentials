# Flaky Tests

For tests that pass alone and fail when run with the rest of the suite, or fail intermittently.

## Diagnose before fixing

Run the failing test about ten times alone, then about ten times with the suite, and compare.

| Symptom | Likely cause | Fix direction |
| --- | --- | --- |
| Same error every time with the suite, never alone | Shared state leaking between tests | Isolate state per test |
| Different or random failures | Race: the test doesn't wait for async work | Wait for the condition, not a duration |
| Port, file lock, or connection errors | Two tests or workers competing for one resource | Give each test or worker its own resource |
| Timeouts only with the suite or on a small CI runner | The test does more work than it needs and loses the race for CPU | Remove the work; see [slow-tests.md](slow-tests.md) |

Find the polluting test by bisecting the suite order (`pytest -p randomly` with a fixed seed, `jest --runInBand` with a subset) rather than guessing.

## Shared state

| State | Isolation |
| --- | --- |
| Database | Transaction or savepoint rollback per test; a database per worker under parallel runs |
| Globals, singletons, module caches | Reset in setup/teardown, or build a fresh instance per test (`jest.resetModules()`) |
| Mocks and spies | `clearAllMocks` before each test, `restoreAllMocks` after |
| Files | Temp directories per test (`tmp_path`, `tempfile.TemporaryDirectory`) |
| Environment variables | Save and restore around the test (`monkeypatch.setenv`) |

Savepoint rollback with SQLAlchemy async:

```python
@pytest.fixture
async def db_session(db_engine):
    async with db_engine.connect() as conn:
        await conn.begin()
        await conn.begin_nested()
        # yield a session bound to conn
        await conn.rollback()
```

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
| Polling for a short CSS animation or transition state | The state ends before the poll sees it | Pause only that animation, and end it with its real end event |
| A network lull (`networkidle`) as proof that nothing loaded | A request starts after the lull | Log requests for the whole test and assert the ordered log around a marker |
| Watching for "nothing changed" (a mutation observer, a request log) from the moment one part settled, while others still mount, load fonts or animate | The rest finishes during the watch on a slow host | Start watching once every part has settled: all drawn, fonts loaded, no running animations; see the watch fail under a break that does change something |
| A fixed id, token or name in a test harness that keys a map shared across workers or files | Two tests pick the same constant and one acts on the other's resource | Generate it per test, and read the current value wherever it is used later |
| Host differences: scrollbars, fonts, device scale, locale | The test moves to a runner on another platform | Pin the difference once for the whole project in its setup file, not in one test |

## Races

Replace sleeps with waits on the observable condition. See [waiting-typescript.md](waiting-typescript.md) and [waiting-python.md](waiting-python.md).

## Resource conflicts

```python
# pytest-xdist: one database per worker
@pytest.fixture(scope="session")
def database_url(worker_id):
    return "postgresql://localhost/test" if worker_id == "master" else f"postgresql://localhost/test_{worker_id}"
```

```typescript
// Let the OS pick a free port
const server = app.listen(0);
const { port } = server.address();
```

## Confirming the fix

Repeat the test many times in the configuration that failed (`pytest --count=20 -n auto`, or `jest` in parallel after `jest --runInBand` passes). A single green run proves little for an intermittent failure.
