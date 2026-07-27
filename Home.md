# VGuide Research Wiki

This Wiki is the active research narrative for the clean, upstream-based VGuide implementation. The code branch starts directly from CPAchecker `1848f9eb597ca99a170fd98af8aad716743a2bfe`; it does not merge the legacy fork.

## Current foundation

- **Baseline:** frozen SV-COMP 2027 snapshot baseline v1, C ReachSafety Loops, 764 tasks, resolved on 2026-07-22.
- **Trust boundary:** models and agents propose candidates; CPAchecker and JavaSMT remain the only verification gate.
- **Implementation:** one post-native-refinement decorator, versioned context, strict response schema, loop-head validation, replacement of prior-round model predicates, fixed role portfolio, provider-neutral interface.
- **Status:** hard-case dataset v1 is frozen and published. The paper view contains 341 family-split hard tasks from SV-Benchmarks, ESBMC and SeaHorn: 293 CEGAR eligible, 39 no-event within the frozen probe, seven hook/no-loop and two explicit infrastructure failures. The original 764-task measurement remains fail-closed evidence rather than an accepted competition baseline. Dataset v1 is a hardware/configuration-conditional research corpus, not an official SV-COMP result.
- **Dataset v2 discovery:** Issue #16 preregisters a strict 320-task, SV-only cap-8 expansion. Cthulhu's persistently occupied 107-task shard is outcome-independently rerouted to Athena and Valkyrie; verifier crashes are quarantined, while thermal-throttle and swap-I/O deltas are retained as provenance warnings.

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
