# Experiment Registry

Every formal experiment receives an immutable entry containing:

- hypothesis and preregistered primary metric;
- code commit and clean upstream ancestor;
- task/data/BenchExec/config hashes;
- model, endpoint runtime and prompt/schema revision;
- machine manifest and affinity policy;
- Wiki commit;
- raw artifact location and SHA-256 manifest;
- exact command;
- outcome, wrong-result audit and deviations.

## Registered foundation

Current clean implementation revision: `0fafda6f835850671bf29635dea5117cfa90e805` (draft PR #15), rooted at upstream `1848f9eb597ca99a170fd98af8aad716743a2bfe`. Dataset measurement used `a654149ffc05ae8dc9658e225df0eb006b70e215`; `0fafda6f...` adds the outcome-independent license audit without rewriting raw results. Baseline-v1 data pins are CPAchecker `1848f9eb...`, sv-benchmarks `9cf91981...`, benchmark-definitions `22caeaa1...` and BenchExec `edb95ed3...`.

| ID | Status | Purpose |
|---|---|---|
| `baseline-v1-stock-loops-20260722` | rejected before measurement | Unit-test coverage target required an unavailable Jacoco Ant library. Retained artifact aggregate: `e1cb8ac7...`. |
| `baseline-v1-stock-loops-20260722-r2` | rejected before measurement | All upstream gates passed; BenchExec tool-info container inherited a working directory hidden by `/home`. Retained artifact aggregate: `65320644...`. |
| `baseline-v1-stock-loops-20260722-r3` | rejected calibration pilot | Container and sanitized result environment passed. The first hash-first calibration repetition had eight correct results and two stock timeouts; the run was stopped during repetition two before full-corpus measurement. Retained artifact aggregate: `c97fa4c8...`. |
| `baseline-v1-stock-loops-20260722-r4` | measurement complete; acceptance rejected | Three calibration repetitions passed and all 764 tasks completed. Result SHA-256 `ea91fe30...`; 498 correct, 265 unsolved, one explained/quarantined wrong, zero infrastructure failures. Raw artifact aggregate `1b873493...`. |
| `baseline-v1-stock-loops-20260722-r4-validation-audit` | complete; fail-closed | Official V2 validators confirmed 317/498 and failed on 181. The audit also explains the quarantined `duplets.yml` false positive. Artifact aggregate `404e4256...`. |
| `clean-v1-hook-off` | passed on micro integration check; full baseline pending | Disabled factory hook returns the exact stock refiner object; five stock and five hook-off runs all returned TRUE, with equal 0.262 s median analysis time. |
| `clean-v1-smoke` | passed | ReachSafety smoke completed three refinement rounds, nine provider calls, three validated activations, TRUE verdict, zero wrong. |
| `hard-case-dataset-v1-stock-screen` | complete | Two complete repetitions of 391 stock-only candidates: 17 stable hard-solved, 334 stable unsolved, 36 fast, one mixed and three wrong-quarantined. Raw aggregate `fe5b95b2...`. |
| `hard-case-dataset-v1-license-audit` | complete | Outcome-independent evidence audit quarantined 11 tasks and froze a 380-candidate, 341-hard paper view. Audited manifest `4f014fa7...`; paper hard portfolio `f2306697...`. |
| `hard-case-dataset-v1-cegar-probe` | complete | Full 351-task screen-hard census and 341-task paper view completed with a deterministic zero-candidate provider. Paper strata: 293 eligible, 39 no-event, seven hook/no-loop and two infrastructure failures. Consolidated aggregate `094cf282...`. |
| `hard-case-dataset-v1-publication` | complete | Four release assets plus checksums were published and downloaded again successfully at tag `hard-case-dataset-v1-20260727`. |
| `future-stock-rebaseline` | optional, not scheduled | Created only by a future explicit paper-preparation decision. |
