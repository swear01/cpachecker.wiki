# VGuide Research Wiki

This Wiki is the active research narrative for the clean, upstream-based VGuide implementation. The code branch starts directly from CPAchecker `1848f9eb597ca99a170fd98af8aad716743a2bfe`; it does not merge the legacy fork.

## Current foundation

- **Baseline:** frozen SV-COMP 2027 snapshot baseline v1, C ReachSafety Loops, 764 tasks, resolved on 2026-07-22.
- **Trust boundary:** models and agents propose candidates; CPAchecker and JavaSMT remain the only verification gate.
- **Implementation:** one post-native-refinement decorator, versioned context, strict response schema, loop-head validation, replacement of prior-round model predicates, fixed role portfolio, provider-neutral interface.
- **Status:** hard-case dataset v1 is frozen and published. The paper view contains 341 family-split hard tasks from SV-Benchmarks, ESBMC and SeaHorn: 293 CEGAR eligible, 39 no-event within the frozen probe, seven hook/no-loop and two explicit infrastructure failures. The original 764-task measurement remains fail-closed evidence rather than an accepted competition baseline. Dataset v1 is a hardware/configuration-conditional research corpus, not an official SV-COMP result.
- **Dataset v2 discovery:** Issue #16 preregisters a strict 320-task, SV-only cap-8 expansion. All three Valkyrie Phase-A packages are accepted: 106 → 91, 54 → 45 and 160 → 134 survivors, for 270 survivors total. Two reboot-interrupted Athena attempts remain excluded. Thermal-throttle and swap-I/O deltas remain provenance warnings. See [Results](Results#hard-case-dataset-v2-phase-a-discovery-complete).
- **Dataset v2 formal freeze:** r6 freezes the authenticated 270-task Phase-B manifest and a Valkyrie-only runner for two sequential 900/910/920-second stock repetitions. The r6 release is published and remotely verified, but its first launch was rejected before output initialization by a Bash positional-argument bug; zero formal tasks ran. r7 fixes arguments 10–15. Its first corrected attempt was stopped after unrelated P-core load appeared; neither started task completed. Code `558e54c5da5982db46ffb8fbca4704f4b6e03f21` implements r8 recovery and the fixed contention rule: a foreign process must use at least 50% of one CPU equivalent on P-core logical CPUs continuously for 10 seconds. Only overlapping active cases are tainted; complete untainted rows survive and replacements run until clean. The r8 preregistration release is published and remotely verified. Formal attempt 2 passed closure, build, machine and ten-sample load preflight and began repetition 1 on 2026-07-28 at 10:27:23 Asia/Taipei.
- **Dataset v2 cap-16:** The frozen 254-task Athena screen is accepted from its single original benchmark attempt: 224 analysis survivors, 19 correct-fast and 11 verifier-failure rows, with zero wrong, infrastructure, tainted or replacement cases. The preserved raw XML remains `555eabee...caf6`; the authenticated portable Phase-A package has 87 files and aggregate `b0ce4f33...5dee`. Athena rebooted during formal repetition 1 after 50 completed rows. Immutable r2–r5 successively restored evidence and fixed machine, provenance and path gates; r5 then exposed dynamic uptime at a fixed evidence path. Reviewed r6 code `0506395f81` atomically versions recovery evidence and reuses same-version binding without resampling. Athena rebooted 15 seconds into its first r6 build; its one exact retry passed all gates, atomically recovered the first 50 rows, and began only the exact 174 incomplete replacements. A second reboot interrupted that replacement after three authenticated XML rows; the console log names a fourth completion that never reached XML. No further r6 restart occurred. The formal state is paused while reviewed recovery code adopts the conservative rule that only structured XML rows are reusable and retries the exact remaining 171 tasks. Reviewed code `330e2f4ccc` prepares Phase C and `e2a91cbf62` prepares Phase D; their aggregate placeholders keep both later phases disabled.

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
