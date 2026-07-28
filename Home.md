# VGuide Research Wiki

This Wiki is the active research narrative for the clean, upstream-based VGuide implementation. The code branch starts directly from CPAchecker `1848f9eb597ca99a170fd98af8aad716743a2bfe`; it does not merge the legacy fork.

## Current foundation

- **Baseline:** frozen SV-COMP 2027 snapshot baseline v1, C ReachSafety Loops, 764 tasks, resolved on 2026-07-22.
- **Trust boundary:** models and agents propose candidates; CPAchecker and JavaSMT remain the only verification gate.
- **Implementation:** one post-native-refinement decorator, versioned context, strict response schema, loop-head validation, replacement of prior-round model predicates, fixed role portfolio, provider-neutral interface.
- **Status:** hard-case dataset v1 is frozen and published. The paper view contains 341 family-split hard tasks from SV-Benchmarks, ESBMC and SeaHorn: 293 CEGAR eligible, 39 no-event within the frozen probe, seven hook/no-loop and two explicit infrastructure failures. The original 764-task measurement remains fail-closed evidence rather than an accepted competition baseline. Dataset v1 is a hardware/configuration-conditional research corpus, not an official SV-COMP result.
- **Dataset v2 discovery:** Issue #16 preregisters a strict 320-task, SV-only cap-8 expansion. All three Valkyrie Phase-A packages are accepted: 106 → 91, 54 → 45 and 160 → 134 survivors, for 270 survivors total. Two reboot-interrupted Athena attempts remain excluded. Thermal-throttle and swap-I/O deltas remain provenance warnings. See [Results](Results#hard-case-dataset-v2-phase-a-discovery-complete).
- **Dataset v2 formal freeze:** r6 freezes the authenticated 270-task Phase-B manifest and a Valkyrie-only runner for two sequential 900/910/920-second stock repetitions. The r6 release is published and remotely verified, but its first launch was rejected before output initialization by a Bash positional-argument bug; zero formal tasks ran. r7 fixes arguments 10–15. Its first corrected attempt was stopped after unrelated P-core load appeared; neither started task completed. Code `558e54c5da5982db46ffb8fbca4704f4b6e03f21` implements r8 recovery and the fixed contention rule: a foreign process must use at least 50% of one CPU equivalent on P-core logical CPUs continuously for 10 seconds. Only overlapping active cases are tainted; complete untainted rows survive and replacements run until clean. The r8 preregistration release is published and remotely verified. Formal attempt 2 passed closure, build, machine and ten-sample load preflight and began repetition 1 on 2026-07-28 at 10:27:23 Asia/Taipei.
- **Dataset v2 cap-16 expansion:** Before any cap-16 measurement, the license-clean cap-16-minus-cap-8 cohort is frozen at 254 new SV-Benchmarks tasks. A pre-measurement readiness snapshot found zero safe P-core capacity on Cthulhu, so the outcome-independent assignment places all 254 on Athena. Phase A uses stock CPAchecker, 120/130/140-second limits, two four-core slots on physical P-cores, and per-case recovery that preserves complete untainted rows. r1 was rejected before launch for a missing sourced helper and wrong-host Python pins; zero tasks ran. Corrected code `ca1528b591ee2c30cb84bb4ed098ddf172834759` passed the Athena zero-task runtime closure and two reproducible builds. r2 release `hard-case-dataset-v2-cap16-prereg-r2-20260728` is published and remotely verified. Its first invocation was rejected during manifest validation before output initialization because the shared Athena SV-Benchmarks sparse checkout had not materialized a candidate file; zero tasks ran. A new isolated checkout materialized and validated all 532 required Git paths. Invocation 2 then rejected a launcher-only wrong JDK path before output initialization; the pinned JDK itself was unchanged and valid, no output directory was created, and zero tasks ran. The corrected absolute JDK path passed an exact pre-output manifest/runtime/cgroup check through the cooperative P-core lock. Invocation 3 completed all 254 primary rows, but r2 then exited before taint/plan/summary because a local declaration reset Bash `PIPESTATUS`; the raw XML is preserved and no survivor selection was accepted. Code `10571980b30d442648d35a217f209e1fd46727de` captures the pipeline statuses immediately and permits only the exact archived r2 runner hash for evidence-preserving resume. Safe replay proves 254 complete rows, zero taints and therefore zero benchmark reruns. Recovery release `hard-case-dataset-v2-cap16-prereg-r3-20260728` was published and remotely verified, but its postprocessing run was rejected during summary validation because the shared exact-path allowlist omitted the BenchExec working-directory-relative representation when a benchmark definition was supplied. It created no second attempt and ran no benchmark case. Frozen code `1ea5cc122273a9233862840d358c885f6a222b6a` restores that one exact representation without changing the protocol; a post-commit read-only preflight produced 224 analysis survivors, 19 correct-fast and 11 verifier-failure rows. r4 recovery is published and remotely verified; retry has not started and no Phase-A selection is accepted.

## Pages

- [Architecture](Architecture)
- [Soundness and Trust Boundary](Soundness-and-Trust-Boundary)
- [Baseline Protocol](Baseline-Protocol)
- [Hard-Case Dataset](Hard-Case-Dataset)
- [Context Schemas](Context-Schemas)
- [Predicate Lifecycle](Predicate-Lifecycle)
- [Multi-Agent Design](Multi-Agent-Design)
- [Model Comparison](Model-Comparison)
- [Experiment Registry](Experiment-Registry)
- [Results](Results)
- [Decision Records](Decision-Records)
- [Reproduction](Reproduction)
- [Historical and Stopped Directions](Historical-and-Stopped-Directions)
