# VGuide Research Wiki

This Wiki is the active research narrative for the clean, upstream-based VGuide implementation. The code branch starts directly from CPAchecker `1848f9eb597ca99a170fd98af8aad716743a2bfe`; it does not merge the legacy fork.

## Current foundation

- **Baseline:** frozen SV-COMP 2027 snapshot baseline v1, C ReachSafety Loops, 764 tasks, resolved on 2026-07-22.
- **Trust boundary:** models and agents propose candidates; CPAchecker and JavaSMT remain the only verification gate.
- **Implementation:** one post-native-refinement decorator, versioned context, strict response schema, loop-head validation, replacement of prior-round model predicates, fixed role portfolio, provider-neutral interface.
- **Status:** hard-case dataset v1 is frozen and published. The paper view contains 341 family-split hard tasks from SV-Benchmarks, ESBMC and SeaHorn: 293 CEGAR eligible, 39 no-event within the frozen probe, seven hook/no-loop and two explicit infrastructure failures. The original 764-task measurement remains fail-closed evidence rather than an accepted competition baseline. Dataset v1 is a hardware/configuration-conditional research corpus, not an official SV-COMP result.
- **Dataset v2 discovery:** Issue #16 preregisters a strict 320-task, SV-only cap-8 expansion. All three Valkyrie Phase-A packages are accepted: 106 → 91, 54 → 45 and 160 → 134 survivors, for 270 survivors total. Two reboot-interrupted Athena attempts remain excluded. Thermal-throttle and swap-I/O deltas remain provenance warnings. See [Results](Results#hard-case-dataset-v2-phase-a-discovery-complete).
- **Dataset v2 formal freeze:** r6 freezes the authenticated 270-task Phase-B manifest and a Valkyrie-only runner for two sequential 900/910/920-second stock repetitions. After pre-task r6/r7 failures, reviewed r8 code `558e54c5da5982db46ffb8fbca4704f4b6e03f21` introduced per-case contention recovery and was published and remotely verified. Attempt 2 completed repetition 1, including its exact clean 18-case replacement. During repetition 2, the E-core monitor exited when a disappearing `/proc` entry raised an uncaught `ProcessLookupError`; BenchExec continued until the fail-closed stop. Reviewed r9 code `4cbe547881` authenticates the exact 146-file r8 tree, preserves repetition 1, accepts only 13 fully monitored repetition-2 rows and reruns 257. The r9 recovery was deliberately paused when another user sustained high P-core load. Its 207-file failure manifest remains valid, but frozen r9 rejects the root XML state `error="interrupted"` and therefore certifies no reuse partition. Sealed forensic audit `5b2ac7be...6a2b` rejects direct recovery; a diagnostic-only parser run finds 67 untainted complete and 190 tainted/incomplete rows. Accepted cap-8 r10 code `d107f5fed3` makes the frozen r9 interrupted replacement a first-class authenticated partial result without rewriting raw XML: 67 rows are reusable and 190 are rerun sequentially; a zero-progress shard is preserved and fails closed instead of looping. Independent correctness and clean-code re-reviews passed. Immutable packaging and fresh publication audit remain required before launch.
- **Dataset v2 cap-16:** The frozen 254-task Athena screen and portable Phase-A package remain accepted. Formal Phase B has 65 previously authenticated reusable rows. Immutable r10 release `361543458` passed publication, stage and launch audits, recovered attempt 2 and started the exact 159-task attempt 3. Athena rebooted abruptly at 15:42 +08: one additional row (`c/array-tiling/nr4.yml`) is structurally complete and uncontended, while 158 are interrupted. Frozen r10 correctly rejects attempt 3 because it was not preregistered; sealed forensic report `0d5b7236...55ed` and seal `fd7e6ced...134a` preserve the stable 65/1/158 partition. R10 must not be retried. Accepted r11 code `10650fd03e` freezes only that exact attempt-3 identity, retains `nr4`, keeps final-log-only completion disabled and renders exactly 158 tasks as attempt 4; independent correctness and clean reviews passed. Immutable packaging and fresh publication/stage audits remain required before launch. Phase C remains disabled by both Phase-B aggregate placeholders; Phase D remains disabled by its Phase-C aggregate placeholders.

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
