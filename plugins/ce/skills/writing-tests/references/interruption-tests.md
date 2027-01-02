# Interrupt every step

For code that changes state other processes share (lock files, a job queue, a multi-step migration, a deploy script), the bugs are in the gaps: the process dies between two steps, or someone else acts there. You can't list those gaps by thinking. Generate them.

## The test

1. List the operations (take, give back, take over, clean up) and the scenes they start from.
2. Run each operation once and record the points where it changes something.
3. For each point, start from a fresh scene and stop the operation right after that change. Then try what can happen next: a retry, the normal cleanup, another actor doing each of its operations, a host that refuses further writes.
4. After every combination check the same few rules. They're about the state, not about this case: no resource has two owners, nobody believes they own what they don't, nothing is deleted under its user, and everything is free again once all actors are done.

Stopping after a change needs a hook at that level: a debug trap that counts commands in a shell script, a wrapper around the store that throws after the nth write, a transaction that's cut off. Kill the process for real where that's cheap, because a thrown error still runs the cleanup that a kill skips.

## Keep it honest and fast

- Put a known bug back and see the test fail. Do it once per rule. A version of this test that checks too little passes on everything.
- Check that the other actor really acted inside the gap, and that it had something to take. Otherwise the combination tests nothing.
- Skip combinations that leave the same state as one already tested: hash the state after the interruption.
- Run the scenes in parallel and leave them out of the quick suite, not out of CI.

A new operation belongs in the list, and then needs no crash tests of its own. Keep a named regression test for each bug that got out, because it says what went wrong.
