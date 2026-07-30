# VGuide Research Wiki

This Wiki is the active research narrative for the clean, upstream-based VGuide implementation. The code branch starts directly from CPAchecker `1848f9eb597ca99a170fd98af8aad716743a2bfe`; it does not merge the legacy fork.

## Current foundation

- **Baseline:** frozen SV-COMP 2027 snapshot baseline v1, C ReachSafety Loops, 764 tasks, resolved on 2026-07-22.
- **Trust boundary:** models and agents propose candidates; CPAchecker and JavaSMT remain the only verification gate.
- **Implementation:** one post-native-refinement decorator, versioned context, strict response schema, loop-head validation, replacement of prior-round model predicates, fixed role portfolio, provider-neutral interface.
- **Status:** hard-case dataset v1 is frozen and published. The paper view contains 341 family-split hard tasks from SV-Benchmarks, ESBMC and SeaHorn: 293 CEGAR eligible, 39 no-event within the frozen probe, seven hook/no-loop and two explicit infrastructure failures. The original 764-task measurement remains fail-closed evidence rather than an accepted competition baseline. Dataset v1 is a hardware/configuration-conditional research corpus, not an official SV-COMP result.
- **Dataset v2 discovery:** Issue #16 preregisters a strict 320-task, SV-only cap-8 expansion. All three Valkyrie Phase-A packages are accepted: 106 → 91, 54 → 45 and 160 → 134 survivors, for 270 survivors total. Two reboot-interrupted Athena attempts remain excluded. Thermal-throttle and swap-I/O deltas remain provenance warnings. See [Results](Results#hard-case-dataset-v2-phase-a-discovery-complete).
- **Dataset v2 cap-8:** Repetition 1 is complete (267 reusable and three verifier failures); repetition 2 remains at 160 reusable and 110 pending. Attempt 8 completed all 16 rows, but its post-run validator rejected a legitimate millisecond-rounded contention boundary before writing a marker or ledger entry. Corrected v2 release `362329899` passed publication and preflight, then failed before any new benchmark task because complete XML with canonical normal teardown was routed through incomplete-recovery evidence. V2 remains immutable failed evidence; it created only an append-only versioned recovery namespace, with no marker, taint or ledger mutation. Outcome-independent code `977b509732` binds complete markerless XML only to the exact canonical normal teardown and incomplete XML only to versioned recovered teardown. Immutable v3 release `362580781` and its mandatory fresh numeric-ID verification now pass; counts remain 270/0 and 160/110. Only the seven reusable attempt-8 rows and nine affected/pending rows may be processed next.
- **Dataset v2 cap-16:** After Athena's second clean `N1/c4` recovery reboot, the owner approved pending-only migration to Valkyrie instead of a full rerun. The frozen Athena seed preserves 155 reusable and six verifier-failure repetition-1 rows; 63 repetition-1 and all 224 repetition-2 rows remain pending. Code `8fb50099c8`, protocol `7059921c...a846` and the exact 8-task shard partition freeze one four-core slot. Mixed-host solved runtimes are never compared: correct/correct becomes `cross_host_runtime_out_of_scope`; only repeated timeout/OOM/semantic UNKNOWN can remain primary `stable_analysis_unsolved`. Phase-C preparation now also fixes both cohorts to Valkyrie (`268a81fe60`) so no cap-16 task returns to Athena. Phase C and Phase D remain disabled until their exact upstream aggregates exist.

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
