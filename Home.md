# VGuide Research Wiki

This Wiki is the active research narrative for the clean, upstream-based VGuide implementation. The code branch starts directly from CPAchecker `1848f9eb597ca99a170fd98af8aad716743a2bfe`; it does not merge the legacy fork.

## Current foundation

- **Baseline:** frozen SV-COMP 2027 snapshot baseline v1, C ReachSafety Loops, 764 tasks, resolved on 2026-07-22.
- **Trust boundary:** models and agents propose candidates; CPAchecker and JavaSMT remain the only verification gate.
- **Implementation:** one post-native-refinement decorator, versioned context, strict response schema, loop-head validation, replacement of prior-round model predicates, fixed role portfolio, provider-neutral interface.
- **Status:** hard-case dataset v1 is frozen and published. The paper view contains 341 family-split hard tasks from SV-Benchmarks, ESBMC and SeaHorn: 293 CEGAR eligible, 39 no-event within the frozen probe, seven hook/no-loop and two explicit infrastructure failures. The original 764-task measurement remains fail-closed evidence rather than an accepted competition baseline. Dataset v1 is a hardware/configuration-conditional research corpus, not an official SV-COMP result.
- **Dataset v2 discovery:** Issue #16 preregisters a strict 320-task, SV-only cap-8 expansion. All three Valkyrie Phase-A packages are accepted: 106 → 91, 54 → 45 and 160 → 134 survivors, for 270 survivors total. Two reboot-interrupted Athena attempts remain excluded. Thermal-throttle and swap-I/O deltas remain provenance warnings. See [Results](Results#hard-case-dataset-v2-phase-a-discovery-complete).
- **Dataset v2 formal freeze:** r6 freezes the authenticated 270-task Phase-B manifest and a Valkyrie-only runner for two sequential 900/910/920-second stock repetitions. After pre-task r6/r7 failures, reviewed r8 code `558e54c5da5982db46ffb8fbca4704f4b6e03f21` introduced per-case contention recovery and was published and remotely verified. Attempt 2 completed repetition 1, including its exact clean 18-case replacement. During repetition 2, the E-core monitor exited when a disappearing `/proc` entry raised an uncaught `ProcessLookupError`; BenchExec continued until the fail-closed stop. Reviewed r9 code `4cbe547881` authenticates the exact 146-file r8 tree, preserves repetition 1, accepts only 13 fully monitored repetition-2 rows and reruns 257. The r9 recovery was deliberately paused when another user sustained high P-core load. Its 207-file failure manifest remains valid, but frozen r9 rejects the root XML state `error="interrupted"` and therefore certifies no reuse partition. Sealed forensic audit `5b2ac7be...6a2b` rejects direct recovery; a diagnostic-only parser run finds 67 untainted complete and 190 tainted/incomplete rows. A new reviewed recovery must make interrupted replacement shards first-class without rewriting the raw XML.
- **Dataset v2 cap-16:** The frozen 254-task Athena screen is accepted from its single original benchmark attempt: 224 analysis survivors, 19 correct-fast and 11 verifier-failure rows, with zero wrong, infrastructure, tainted or replacement cases. The preserved raw XML remains `555eabee...caf6`; the authenticated portable Phase-A package has 87 files and aggregate `b0ce4f33...5dee`. Athena rebooted during formal repetition 1 after 50 completed rows, then again during r6's exact 174-case replacement after three authenticated XML rows. Reviewed r7 and r8 successively hardened that recovery. Immutable r8 release `361451951` passed publication verification; its first stage lacked saved Git history, while the rebuilt stage recovered the marker and then exposed a 174-versus-224 subset-render bug before attempt 2 or any benchmark task. Independent audit preserved three reusable rows and exact 171 pending. Reviewed r9 code `e7ec28f8e7` authenticated the exact prior replacement subset and launched attempt 2. Athena rebooted again at 12:25 after 12 structurally complete, uncontended rows; cumulative reusable is 15 and exact pending is 159 (`7696dd52...42c3`). Sealed audit `3b138573...9e6d` rejects direct r9 recovery. Independently accepted minimal r10 code `30b7484f09` freezes the exact attempt-2 identity, preserves attempt-1 semantics, disables final-log-only reuse for attempt 2 and renders exactly the 159 pending tasks in an isolated test. Immutable release `361543458` and independent postpublication audit `2a7607da...1111` verify all 13 assets, tag/code and exact fresh bytes; a new authenticated Athena stage and immediate 434/12/159 gate remain mandatory before launch. Independently accepted code `c55326eb20` integrates hardened Phase C onto the current formal lineages; both Phase-B aggregate placeholders still keep Phase C disabled. Phase-D preparation `e2a91cbf62` remains disabled by its Phase-C aggregate placeholders.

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
