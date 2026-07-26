# Hard-Case Dataset

Hard cases are derived only from the clean stock baseline, never selected using augmented outcomes.

- **Hard-Solved:** stock result is correct and CPU time is greater than 200 seconds.
- **Stock-Unsolved:** stock status is UNKNOWN, timeout, out-of-memory, or verifier error; infrastructure failures are a separate stratum.
- **Wrong:** quarantined and investigated; never included as ordinary unsolved data.

The machine-readable outputs are `results.csv`, `hard-over-200s.csv`, `unsolved.csv`, `summary.json`, and the full task manifest with source hashes. Dataset construction must pin the baseline result hash, code revision, task revision and this Wiki revision.

Official competition witness validation is supplemental evidence. It is not a dataset-acceptance gate because its validator templates and resource limits answer the competition question, not this study's fixed-stock difficulty question. Ground-truth disagreement in a stock run still enters the wrong-result quarantine.

Selection and development/validation/held-out splits are performed after stock measurement and before augmented evaluation. Baseline v1 remains authoritative unless the project owner separately registers and approves a future rebaseline.

## Baseline-v1 `r4` candidates

The corrected `r4` postprocessing yields:

- 13 Hard-Solved candidates, all stock-correct and above 200 CPU seconds;
- 265 Stock-Unsolved candidates: 249 timeouts and 16 other verifier/resource errors;
- one explained stock false positive, `c/verifythis/duplets.yml`, held only in the wrong-result audit and excluded from both strata.

Official witness validation confirmed two of the 13 Hard-Solved candidates under the stricter competition-validator templates and limits. The other 11 are not rejected for the research dataset on that basis. The complete candidate CSV files are in the `r4` validation-audit archive linked from [Results](Results); do not reconstruct a dataset from the original pre-fix `r4/summary` directory.

## Dataset-v1 preregistration

The final stock classification uses:

- frozen stock CPAchecker `1848f9eb597ca99a170fd98af8aad716743a2bfe`;
- frozen `sv-benchmarks` `9cf9198156e4c8a6c517e474770158e1bb0b566d`;
- stock `config/svcomp27.properties`, 900 CPU seconds, 15 GB and four cores per run;
- two independent repetitions, run as two simultaneous four-core jobs on the eight physical P-cores;
- `stable_hard_solved` only when both verdicts are correct and median CPU time is greater than 200 seconds;
- `stable_unsolved` only when both results are neither correct nor wrong;
- disagreement as `mixed`, and any wrong verdict as `wrong_quarantine`.
- missing harness or manifest results as `infrastructure_failure`, excluded from both research strata.

The frozen 391-task candidate screen contains 363 `sv-benchmarks`, 12 ESBMC, 14 SeaHorn and 2 CBMC tasks across 68 source/family groups. Of the 363 SV tasks, 278 come from baseline-v1 `r4`; 85 new tasks are a deterministic family/verdict/difficulty-stratum sample from the official CPAchecker-only SV-COMP 2026 measurements. The 28 external tasks are deterministic family/verdict samples and retain original source, ground-truth, repository revision and license provenance.

External compatibility is intentionally conservative: a task needs property-compatible binary ground truth, exactly one C source, a lexical loop and an explicit `reach_error` or `__VERIFIER_error` call. Generic failing CBMC/ESBMC descriptors are excluded because their failure may belong to another checked property; successful descriptors and SeaHorn's assertion-specific results are retained. Code2Inv and Verify-C-Common are inventoried but excluded because their checked-out revisions provide no distributable license; Ultimate examples are excluded from v1 because provenance, per-file licensing and duplicate normalization were not resolved before the freeze. No VGuide or other augmented result participates in candidate selection.

The manifest hash is `c6d914c113c1e7e5f66f1b76b3f3fab4d111b936b12c24a8a1a83bdff926803b`. Development, validation and held-out assignments are deterministic hashes of `source:family`; no family can cross splits.

CEGAR eligibility is measured only after the hard-portfolio set is frozen. The matched PredicateCPA configuration uses a local deterministic provider that returns zero candidates, so it cannot augment precision. Because PredicateCPA is single-threaded, the probe runs eight simultaneous one-core jobs on the eight physical P-cores. Instrumentation records whether a native spurious-counterexample refinement reached the hook and whether that counterexample path visited a loop head. At least one such event is `cegar_eligible`; no refinement event is `structurally_unreachable`; a hook event without a loop-head visit and missing telemetry are reported separately.

The executable preregistration is CPAchecker commit `a18733483c9b6144072360b0ca46d3786b7a66a6`; the single-threaded probe allocation correction is commit `a654149ffc05ae8dc9658e225df0eb006b70e215`.
