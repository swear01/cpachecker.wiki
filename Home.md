# VGuide Research Wiki

This Wiki is the active research narrative for the clean, upstream-based VGuide implementation. The code branch starts directly from CPAchecker `1848f9eb597ca99a170fd98af8aad716743a2bfe`; it does not merge the legacy fork.

## Current foundation

- **Baseline:** frozen SV-COMP 2027 snapshot baseline v1, C ReachSafety Loops, 764 tasks, resolved on 2026-07-22.
- **Trust boundary:** models and agents propose candidates; CPAchecker and JavaSMT remain the only verification gate.
- **Implementation:** one post-native-refinement decorator, versioned context, strict response schema, loop-head validation, replacement of prior-round model predicates, fixed role portfolio, provider-neutral interface.
- **Status:** hard-case dataset v1 is frozen and published. The paper view contains 341 family-split hard tasks from SV-Benchmarks, ESBMC and SeaHorn: 293 CEGAR eligible, 39 no-event within the frozen probe, seven hook/no-loop and two explicit infrastructure failures. The original 764-task measurement remains fail-closed evidence rather than an accepted competition baseline. Dataset v1 is a hardware/configuration-conditional research corpus, not an official SV-COMP result.
- **Dataset v2 discovery:** Issue #16 preregisters a strict 320-task, SV-only cap-8 expansion. All three Valkyrie Phase-A packages are accepted: 106 → 91, 54 → 45 and 160 → 134 survivors, for 270 survivors total. Two reboot-interrupted Athena attempts remain excluded. Thermal-throttle and swap-I/O deltas remain provenance warnings. See [Results](Results#hard-case-dataset-v2-phase-a-discovery-complete).
- **Dataset v2 formal freeze:** r6 freezes the authenticated 270-task Phase-B manifest and a Valkyrie-only runner for two sequential 900/910/920-second stock repetitions. After pre-task r6/r7 failures, reviewed r8 code `558e54c5da5982db46ffb8fbca4704f4b6e03f21` introduced per-case contention recovery and was published and remotely verified. Attempt 2 completed repetition 1, including its exact clean 18-case replacement. During repetition 2, the E-core monitor exited when a disappearing `/proc` entry raised an uncaught `ProcessLookupError`; BenchExec continued until the fail-closed stop. Reviewed r9 code `4cbe547881` authenticates the exact 146-file r8 tree, preserves repetition 1, accepts only 13 fully monitored repetition-2 rows and reruns 257. Monitor death now terminates the exact named BenchExec cgroup, including `setsid()` descendants, while unrelated processes survive; full directory topology and the authentic result path are pinned. Immutable preregistration and fresh verification remain required before launch.
- **Dataset v2 cap-16:** The frozen 254-task Athena screen is accepted from its single original benchmark attempt: 224 analysis survivors, 19 correct-fast and 11 verifier-failure rows, with zero wrong, infrastructure, tainted or replacement cases. The preserved raw XML remains `555eabee...caf6`; the authenticated portable Phase-A package has 87 files and aggregate `b0ce4f33...5dee`. Athena rebooted during formal repetition 1 after 50 completed rows, then again during r6's exact 174-case replacement after three authenticated XML rows. Reviewed r7 and r8 successively hardened that recovery. Immutable r8 release `361451951` passed publication verification; its first stage lacked saved Git history, while the rebuilt stage recovered the marker and then exposed a 174-versus-224 subset-render bug before attempt 2 or any benchmark task. Independent audit preserves 395 entries / `0248a6f0...5cb2`, three reusable rows and exact 171 pending (`ed8394bc...dbca`). Reviewed r9 code `e7ec28f8e7` authenticates every canonical cap-16 prior replacement—including a complete 224-task contended one—before parsing only its exact definition subset; original full primaries and cap-8 remain strict. Immutable r9 release `361478587`, mandatory fresh postpublication audit and the final immediate Athena gate passed. The exact 171-task attempt-2 recovery started at 2026-07-29 11:16:51 +08 under InvocationID `5d05a085...3f32`. Independently accepted code `c55326eb20` integrates hardened Phase C onto cap-16 r9 and pins the cap-8 r9 recovery identity; both Phase-B aggregate placeholders still keep Phase C disabled. Phase-D preparation `e2a91cbf62` remains disabled by its Phase-C aggregate placeholders.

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
