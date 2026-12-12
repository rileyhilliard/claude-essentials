# Reviewing Tests

For reviewing a diff that adds, changes, moves or deletes tests, and especially one a delegated agent wrote. A weak test reads exactly like a strong one, and an agent asked to make tests pass will find ways that hide the behavior instead of checking it. The review has to look for evidence, not for green.

## What to ask for in the brief

Put these in the task so the hand-off carries them:

- For every new or changed assertion, the product edit that broke it and the failure it produced, with the code then restored. The break must be in product code the test covers (remove the listener, delete the guard, change the timer). Changing the test's own input or expected value only proves the assertion compares something; agents report those as negative controls, and tests that can no longer fail pass that check.
- Each new or changed case run alone by name once.
- For every deleted or moved test, a list of what it asserted and the test and line that asserts each item now.
- No new skips, retries, longer timeouts or test-only branches in product code; a product bug found along the way is reported or fixed, never stepped around.

## What to check yourself

1. Re-run a sample of the claimed breaks. Pick the riskiest changes, apply the break, see the test fail, restore exactly. A claimed mutation that doesn't fail the test is the most common sign of a test that can't fail.
2. Read every absence check. It must look where the thing would appear, on a path where it does appear when the bug is present, and after the moment it would happen. A check scoped to a region the element never renders in, or for text no code produces any more, passes forever.
3. Read every expected value. A literal, or a value computed independently of the product, can fail; a value built by calling the product's own formatter or helper cannot.
4. Read every wait. It must wait for a condition the behavior produces, not a duration, not a network lull, and not a retry around the action. Under a held clock, steps go to exact points; arithmetic on wall time (`advance(3000 - (Date.now() - start))`) brings the host's speed back in.
5. Check each deletion's inventory against the keeper, and compare each moved assertion with the original, not only that it exists: a move that compares lengths where the old test compared bytes, or a count where it compared the list, has quietly weakened it. The keeper must also assert through the same interface the deleted test did: the response a caller sees, not the storage row behind it; the full list, not one record from it; the route's own work, not a collaborator that does the same job.
6. Look for workarounds dressed as fixes: a global faked because the product ignores the clock or client it was given, a setup step no user takes, a style override wider than the one animation it targets, a case skipped on a second platform without reading whether the behavior differs there (layout breakpoints, touch, no-script rendering).
7. Look for instrumentation of internals: spies on storage transactions, wrappers around the implementation's promise chain. They break on a harmless refactor and usually duplicate a result the test could assert directly.
8. Check that helpers and fixtures the deletions left without callers are removed, and that shared fixtures (a download shared per worker, a server shared per file) are captured after the app settles and never mutated by a consumer.

## Traps found in practice

| Trap | Why it passes when it shouldn't | Fix |
| --- | --- | --- |
| An end-to-end case deleted as a duplicate, its "keeper" asserting the database row | The route could return the wrong body or status and the row still matches | Drive the keeper through the route and assert the whole response before and after |
| A rule pinned only on a path whose collaborator also enforces it (a store that strips data the route should strip) | Remove the route's code and the store still does the work | Test each path with a collaborator that doesn't compensate, and see it fail with that path's code removed |
| Absence of lazy requests checked after a page settles, reading `response` events | A request that started but hasn't answered isn't in the log yet; one scheduled on idle comes later | Log `request` events for the whole test, wait one idle round, push a marker before the user action, and assert the whole ordered log |
| A unit test of storage-backed code in an environment with no storage global | The code catches the missing global and returns the fallback every row expects | Provide the global (a real `Storage` stub) and see a row fail with the code's parsing broken |
| Every animation in a file paused to make one transient state assertable | Entry animations freeze at their start, so later steps act on elements a user can't see | Pause only the animation under test, and end it through its real end event |
| A per-worker shared fixture captured right after an action | Fonts or a redraw that hasn't settled poison every consumer's reference | Wait for fonts and a stable drawing before capturing |
| A mid-test switch to real timers removed as a rule violation, when it was there to discard a held debounce | The held debounce now fires during the next wait and produces the result the test meant to get from another path (a pagehide save, a retry), so that path can be deleted and the test still passes | Before removing a clock switch, find what it discards; keep it with a comment saying so, and break the other path to confirm the test depends on it |
| A helper that blocked a resource reworked to block only writes | Tests about a blocked read now pass only because the test's next step usually lands first | Keep blocking what the tests rely on, say in the helper's doc which operations it holds, and break the product's cancel or abort check to see those tests fail |
| A deleted test's expiry or timing case rewritten with a frozen system clock | It hides that the product reads the real clock instead of the injected one | Pass the injected clock through in the product, then drive it |
| A no-output check after a refused action, waiting on a refusal message that was already showing before the action | The wait returns at once and the check runs in the same tick, before any wrongly started async work (a download, a log line) could land | Follow the refused action with a permitted one through the same queue or lock, wait for its output, then assert the refused one produced nothing |
| An absence check that waits for a sentinel event (another analytics event, a later request) | The sentinel travels a different path or batch, so it arrives while the ruled-out event is still unsent | Pick a sentinel queued behind the ruled-out event on the same path, drive past the flush that would send it, then assert |
