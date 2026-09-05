# VGuide Research Wiki

This Wiki is the active research narrative for the clean, upstream-based VGuide implementation. The code branch starts directly from CPAchecker `1848f9eb597ca99a170fd98af8aad716743a2bfe`; it does not merge the legacy fork.

## Current hard-218 checkpoint (2026-09-06)

The current comparable input is **218 = frozen 224 parent minus six #92 array
symbol-conflict tasks**. The exact row-by-row identity comparison, hashes,
exclusion list, and historical cohort boundaries are recorded in
[Current hard-218 manifest lineage](Current-Hard-218-Lineage). This replaces
older 217 `full_scalar` and broad 764 entries as the current evaluation entry
point; those remain historical evidence.

The next checkpoint is exploratory trend work under the owner-authorized
[override](https://github.com/swear01/cpachecker/issues/182#issuecomment-5553637419),
not formal timing or publication evidence. Current production facts are
`first_spurious`, SAFE-only, Meta `muse-spark-1.2-contributor`, minimal
reasoning, and dump schema 12. #178/#179 are runtime/evidence dependencies;
#173 remains STOPPED/incomplete; #174 is closed through PR #176; the six #92
tasks remain diagnostic until independently fixed and re-admitted.

## Current foundation

- **Baseline:** frozen SV-COMP 2027 snapshot baseline v1, C ReachSafety Loops, 764 tasks, resolved on 2026-07-22.
- **Trust boundary:** models and agents propose candidates; CPAchecker and JavaSMT remain the only verification gate.
- **Implementation:** one post-native-refinement decorator, versioned context, strict response schema, loop-head validation, replacement of prior-round model predicates, fixed role portfolio, provider-neutral interface.
- **Status:** hard-case dataset v1 is frozen and published. The paper view contains 341 family-split hard tasks from SV-Benchmarks, ESBMC and SeaHorn: 293 CEGAR eligible, 39 no-event within the frozen probe, seven hook/no-loop and two explicit infrastructure failures. The original 764-task measurement remains fail-closed evidence rather than an accepted competition baseline. Dataset v1 is a hardware/configuration-conditional research corpus, not an official SV-COMP result.
- **Dataset v2 discovery:** Issue #16 preregisters a strict 320-task, SV-only cap-8 expansion. All three Valkyrie Phase-A packages are accepted: 106 → 91, 54 → 45 and 160 → 134 survivors, for 270 survivors total. Two reboot-interrupted Athena attempts remain excluded. Thermal-throttle and swap-I/O deltas remain provenance warnings. See [Results](Results#hard-case-dataset-v2-phase-a-discovery-complete).
- **Dataset v2 cap-8:** Repetition 1 is complete (267 reusable and three verifier failures); repetition 2 remains at 160 reusable and 110 pending. Attempt 8 completed all 16 rows, but its post-run validator rejected a legitimate millisecond-rounded contention boundary before writing a marker or ledger entry. Corrected v2 release `362329899` passed publication and preflight, then failed before any new benchmark task because complete XML with canonical normal teardown was routed through incomplete-recovery evidence. V2 remains immutable failed evidence; it created only an append-only versioned recovery namespace, with no marker, taint or ledger mutation. Outcome-independent code `977b509732` binds complete markerless XML only to the exact canonical normal teardown and incomplete XML only to versioned recovered teardown. Immutable v3 release `362580781` and its mandatory fresh numeric-ID verification now pass; counts remain 270/0 and 160/110. Only the seven reusable attempt-8 rows and nine affected/pending rows may be processed next.
- **Dataset v2 cap-16:** Relaxed Valkyrie pending-only progress is repetition-1 complete (`settled 63 / pending 0`) and repetition-2 underway (`settled 64 / pending 160`). Attempt `r2-r2-s007-3e1a04c146fd-a001` finished 8 TIMEOUT rows but summarize was blocked by a load-monitor `duration_seconds=10.0` / `contended=false` rounding boundary; operational correction `load-monitor-duration-rounding-v1` (evidence `7c2433fb…afa6`) unblocked authenticated complete summary without rerunning tasks. Shard `r2-s008…` is active. Phase C and Phase D remain disabled until their exact upstream aggregates exist.
- **Predicate attribution:** Issue #139 freezes a base-case-first, trajectory-aware path from candidate utility to hard-set generalization. On `hh2012-ex1b`, adding the cross-loop `i<=99@N24` to the matched delayed pair turns UNKNOWN into replicated TRUE, while blind LM final output misses it 3/3 despite recognizing it in reasoning. The active gate is answer-free cross-loop candidate selection, not consumer implementation or population tuning. See [Trajectory-Aware Predicate Attribution](Trajectory-Aware-Predicate-Attribution).

## Pages

- [Architecture](Architecture)
- [Soundness and Trust Boundary](Soundness-and-Trust-Boundary)
- [Baseline Protocol](Baseline-Protocol)
- [Hard-Case Dataset](Hard-Case-Dataset)
- [Context Schemas](Context-Schemas)
- [Predicate Lifecycle](Predicate-Lifecycle)
- [Trajectory-Aware Predicate Attribution](Trajectory-Aware-Predicate-Attribution)
- [Multi-Agent Design](Multi-Agent-Design)
- [Model Comparison](Model-Comparison)
- [Experiment Registry](Experiment-Registry)
- [Results](Results)
- [Decision Records](Decision-Records)
- [Reproduction](Reproduction)
- [Historical and Stopped Directions](Historical-and-Stopped-Directions)
