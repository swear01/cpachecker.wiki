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

## Dataset-v1 final publication

The preregistered 391-task screen remains immutable provenance. A stricter publication audit, performed without consulting any stock or augmented outcome, found 11 official source files with neither an inline license statement nor a same-directory license file at the pinned revision. They remain in the raw screen evidence but are quarantined from the paper dataset. The audited 380-task manifest contains hashed license evidence for every included task.

| Repeated stock classification | Paper-eligible tasks |
|---|---:|
| Stable hard-solved | 17 |
| Stable stock-unsolved | 324 |
| Stable solved-fast | 35 |
| Mixed | 1 |
| Wrong quarantine | 3 |
| Total | 380 |

The final hard portfolio contains 341 tasks: 332 from SV-Benchmarks, seven from ESBMC and two from SeaHorn. Its family-hashed splits are 290 development, 39 validation and 12 held-out tasks. No `(source, family)` group crosses a split.

The no-candidate PredicateCPA probe completed the full 351-task preregistered screen-hard census before the license-only filter. That census has 300 CEGAR-eligible, 40 no-event, nine hook-without-loop-head and two infrastructure-failure tasks. The paper view is:

| Probe classification | Paper-hard tasks |
|---|---:|
| CEGAR eligible | 293 |
| Structurally unreachable within the frozen probe | 39 |
| Hook reached without a loop-head visit | 7 |
| Infrastructure failure before telemetry | 2 |
| Total | 341 |

The two infrastructure failures exhausted the fixed 10 GB Java heap before refinement telemetry could be initialized: one while computing loop structure for `btor2c-lazyMod.unsafe_ridecore_array.yml`, and one while constructing the CFA for `psyco_cev_2.yml`. They are not silently folded into the no-event census.

### Frozen identifiers

- measurement code: `a654149ffc05ae8dc9658e225df0eb006b70e215`;
- publication and license-audit code: `0fafda6f835850671bf29635dea5117cfa90e805`;
- original 391-task screen manifest: `c6d914c113c1e7e5f66f1b76b3f3fab4d111b936b12c24a8a1a83bdff926803b`;
- license-audited 380-task manifest: `4f014fa7f6f06158f385cd296b15636780ad46d0da8014b888430377adee4bb2`;
- 341-task paper hard portfolio: `f230669756cd949177b1982e753631ac214fee4c8fce30936be808cf047b8283`;
- stock `svcomp27` configuration closure: `90c8da6caef2a934cf7316fb5a591bae58b243a18e6772089453b9c755cc441b`;
- consolidated CEGAR evidence aggregate: `094cf282850571912e586c81684c30e8a6a0c4f1dab6b2666f21c512082cd4dc`.

The compact dataset, both complete stock repetitions, all original probe shards, all 349 retrieved telemetry files, license notices and SHA-256 manifests are published in the [hard-case dataset v1 release](https://github.com/swear01/cpachecker/releases/tag/hard-case-dataset-v1-20260727).

### Claim boundary

`stock_unsolved` is conditional on the frozen stock portfolio and resource limit; it does not mean semantically unsolvable. `structurally_unreachable` means no qualifying native refinement event occurred within the frozen probe, not that such an event is impossible under other resources. BenchExec reported host thermal throttling and system swapping, so timing and event reachability are specific to the disclosed host state. The final paper dataset is suitable for the registered VGuide comparisons, not for an unqualified claim about all CPAchecker programs or an official SV-COMP score.
