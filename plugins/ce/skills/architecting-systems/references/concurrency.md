# Concurrency

Concurrency bugs are some of the hardest to reproduce and fix. The structural decisions you make early determine whether concurrency is manageable or a constant source of subtle failures.

## Default to Message Passing Over Shared State

Shared mutable state + multiple writers = race conditions. This is true regardless of language. Prefer architectures where components communicate through messages, channels, or queues rather than reading/writing the same data.

| Approach | Mechanism | Best for |
|----------|-----------|----------|
| Message passing / channels | CSP (Go channels), actor model | Cross-component coordination |
| Immutable data | Functional transforms, copy-on-write | Data processing pipelines |
| Single-owner state | One writer, many readers | State that changes infrequently |
| Locks / mutexes | Explicit synchronization | Last resort for shared mutable state |

## Async/Await Pitfalls

- **Don't mix sync and async.** Blocking inside async code causes deadlocks. If you need sync code in an async context, isolate it in a worker thread.
- **Limit concurrency explicitly.** Unbounded `Promise.all()` on 10,000 items will overwhelm downstream services. Use semaphores or concurrency-limited utilities.
- **Always propagate cancellation.** Pass abort signals / cancellation tokens through the entire call chain. Orphaned async tasks leak memory and connections.
- **Count a polling interval from the answer, not from the question.** When a loop also has other work, a slow answer makes the next question due at once. The loop then does nothing but ask, and it looks like a hang.
- **Handle partial failures.** When running concurrent operations, some will succeed and some will fail. Design for this from the start (use `Promise.allSettled()` over `Promise.all()` when partial success is acceptable).

## In-Process Async vs Queue-Based Processing

| Use in-process async when | Use a queue when |
|--------------------------|------------------|
| Task completes in milliseconds | Task takes seconds or longer |
| Failure is immediately visible | Work needs to survive process restarts |
| Scale within a single process | Producers and consumers scale independently |
| Low operational overhead matters | Fault tolerance and retry logic matter |

Start with in-process async. Move to queues when you need durability, independent scaling, or cross-service decoupling.

## State That Other Processes Share

Files, lock directories, rows used as a queue: no single process owns this state. A process can die between any two steps, a command can arrive long after its sender gave up, and an older version of the program can be using the same state. First ask whether a database transaction or an existing lock service can own it. If not, write these down before the code, and keep them next to it:

- **The layout**: every file or key, who creates it and who removes it.
- **What always has to hold**, in a form a test can check ("no slot has two runs", "a directory isn't deleted while a run is in it").
- **What a crash leaves behind** after each step, and who cleans that up. If the answer is "nobody", the step needs another design.
- **What older versions do** when they meet the new state.

Patterns that keep these short:

- Build the new state elsewhere and move it into place in one atomic step (a rename, a transaction). Then it's complete or absent.
- After getting the lock, check again that the thing you decided about is still the same. What you read before is old.
- A command that failed without a clear answer may have worked. Find out or clean up before going on.
- What can't be determined counts as taken.

Hand-picked race tests miss cases here, because you only test the ones you thought of. Interrupt the operation after every step instead. The `writing-tests` skill's `references/interruption-tests.md` has the method.
