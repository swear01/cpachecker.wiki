# VGuide Research Wiki

This Wiki is the active research narrative for the clean, upstream-based VGuide implementation. The code branch starts directly from CPAchecker `1848f9eb597ca99a170fd98af8aad716743a2bfe`; it does not merge the legacy fork.

## Current foundation

- **Baseline:** frozen SV-COMP 2027 snapshot baseline v1, C ReachSafety Loops, 764 tasks, resolved on 2026-07-22.
- **Trust boundary:** models and agents propose candidates; CPAchecker and JavaSMT remain the only verification gate.
- **Implementation:** one post-native-refinement decorator, versioned context, strict response schema, loop-head validation, replacement of prior-round model predicates, fixed role portfolio, provider-neutral interface.
- **Status:** hard-case dataset v1 is frozen and published. The paper view contains 341 family-split hard tasks from SV-Benchmarks, ESBMC and SeaHorn: 293 CEGAR eligible, 39 no-event within the frozen probe, seven hook/no-loop and two explicit infrastructure failures. The original 764-task measurement remains fail-closed evidence rather than an accepted competition baseline. Dataset v1 is a hardware/configuration-conditional research corpus, not an official SV-COMP result.
- **Dataset v2 discovery:** Issue #16 preregisters a strict 320-task, SV-only cap-8 expansion. All three Valkyrie Phase-A packages are accepted: 106 → 91, 54 → 45 and 160 → 134 survivors, for 270 survivors total. Two reboot-interrupted Athena attempts remain excluded. Thermal-throttle and swap-I/O deltas remain provenance warnings. See [Results](Results#hard-case-dataset-v2-phase-a-discovery-complete).
- **Dataset v2 formal freeze:** r6 freezes the authenticated 270-task Phase-B manifest and a Valkyrie-only runner for two sequential 900/910/920-second stock repetitions. The r6 release is published and remotely verified, but its first launch was rejected before output initialization by a Bash positional-argument bug; zero formal tasks ran. r7 fixes arguments 10–15. Its first corrected attempt was stopped after unrelated P-core load appeared; neither started task completed. Code `f8b7a98079de11727a61a22eb3257c6d12bb950f` implements r8 recovery: complete untainted rows survive an interruption, while only explicitly tainted or incomplete cases are replaced through hashed repetition plans and per-row provenance. r8 preregistration and formal measurement remain pending.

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
