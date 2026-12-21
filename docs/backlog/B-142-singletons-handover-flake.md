---
id: B-142
title: "Two konekt tests flaked once each on CI: SingletonsTest's handover and ClientAgainstStandTest's plans screen"
status: open
priority: P3
size: XS
stage: stage-m4-proof
---

# B-142 — two konekt tests flaked once each on CI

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

## The second: ClientAgainstStandTest's plans screen

The next pull request, konekt#90, carried only this file. Its `e2e` job failed in the
`pull_request` run (run 50809204611), while the `push` run on the same commit passed. The two ran
on separate GitHub-hosted runners, so they did not share a stand.

The failing test was `ClientAgainstStandTest` > "pressing See plans reaches a plans screen the server
built". At `ClientAgainstStandTest.kt:223`, `onNodeWithText("20 GB · 300 min · 50 SMS")
.assertIsDisplayed()` found no node.

The test waits up to 15 s for a node with the text "Plans", then asserts the card's quota line at
once. Not verified: if "Plans" is on screen before the server's cards are composed (a title, a tab, the
button's own label), the assertion can run ahead of them.

- AC: the handover's elapsed time is printed by the test, so the next failure says how far over it
  was. Then either the window is widened with a reason, or a delay in the release path is found and
  fixed.
- AC: the plans test waits for the quota line itself, or a node only the plans screen has, rather
  than for "Plans". Or the run is shown to fail for another reason, and that reason is named here.
- Anchors: `server/src/test/kotlin/io/konekt/leader/SingletonsTest.kt`,
  `client/src/jvmTest/kotlin/io/konekt/client/stand/ClientAgainstStandTest.kt`.
