---
id: B-142
title: "SingletonsTest's clean handover missed its 3 s window once on CI"
status: open
priority: P3
size: XS
stage: stage-m4-proof
---

# B-142 — SingletonsTest's clean handover missed its 3 s window once on CI

`SingletonsTest` > "of two replicas exactly one runs the singletons, and a clean stop hands them over
within a poll" failed once on CI. The failure was `AssertionFailedError: the other replica did not take
over`: the `awaitLeader(listOf(other), 3.seconds)` that follows `leader.close()` returned null.

It happened on konekt#89, in the `build` job of the `pull_request` run (run 50805159505), on head
`868c3fe`. The `push` run on the same commit passed, and so did a rerun of the failed job. The 40
`check` runs on main before it were green. That PR changed no code under test, only the build:
`sborka.mutation` applied, and sborka 0.5.0.142 → 0.5.0.155.

So this is timing, not a regression. Which side is slow is not known: the release that marks the
lease, vojak's notification, or the other replica's `pollEvery = 200.milliseconds` loop under a
loaded runner. The test asserts two numbers:
- `awaitLeader(..., 3.seconds)`;
- `closed.elapsedNow() < timing.localLease` (2 s).

One failure says the 3 s window was missed once. It does not say by how much.

- AC: the handover's elapsed time is printed by the test, so the next failure says how far over it
  was. Then either the window is widened with a reason, or a delay in the release path is found and
  fixed.
- Anchors: `server/src/test/kotlin/io/konekt/leader/SingletonsTest.kt`.
