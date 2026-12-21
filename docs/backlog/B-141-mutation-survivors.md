---
id: B-141
title: "Run kaputt over the usage position fix with Postgres and the broker, and pin what survives"
status: open
priority: P3
size: S
stage: stage-m4-proof
---

# B-141 — kaputt over the usage position fix needs Postgres and the broker

Every JVM module now applies sborka's mutation convention, through `konekt.jvm` in `build-logic`:
kaputt, with its version pinned by sborka (youndie/kaputt#5). Nothing is instrumented until
`mutationTest` is named.

The first run replayed the server's half of #66 (`32b5ba7`) and #74 (`32571ff`) on the JVM target.
With no Docker on the machine, the tests were narrowed to the server test classes that use neither
`PostgresHarness`, a container nor `BrokerHarness`.

```bash
./gradlew --no-configuration-cache :server:mutationTest -Pmutation.since=32b5ba7~1 -Pmutation.tests=<those classes>
```

Result: 141 mutants, 4 killed, 137 survived, 135 never executed, 123 s.

**This is not a verdict on the suite.** All 69 mutants on #74's lines in `UsageChain.kt` and
`UsageConsumer.kt` survived without running. They cover:
- the stored position;
- the refusal when it is past the end of the log;
- the gap that retention deleted;
- the already-applied skip;
- the per-record filters.

`UsagePositionTest` and `TrafficChainTest` exercise them on Postgres and the broker.

#62, #64 and #66's purchase half live in `feature/purchase-server-data`, and every test there that
reaches them is on Postgres. They were not run at all.

Two survivors did run, outside the fixes: `realtimeUrl = ... .takeIf { it.isNotBlank() }` in
`KonektConfig.kt` (#76) can return `true` or `false` for every value. No test sets `REALTIME_URL`
blank, or sets it at all.

- AC: the same command without `-Pmutation.tests`, with the compose stack up (CI, or the box), and
  the same over `:feature:purchase-server-data` since `8e84dbb~1`. The usage-position, hold, provision
  and stranded-pass mutants are killed, or named here.
- Anchors: `server/src/main/kotlin/io/konekt/mocks/traffic/UsageChain.kt`,
  `server/src/main/kotlin/io/konekt/mocks/traffic/UsageConsumer.kt`,
  `feature/purchase-server-data/src/main/kotlin/io/konekt/feature/purchase/server/data/ExposedPurchaseRepositories.kt`.
