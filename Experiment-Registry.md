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

Current clean implementation revision: `9701fce2b28672ba6da91ea2b1b10df3f715d6ba` (draft PR #15), rooted at upstream `1848f9eb597ca99a170fd98af8aad716743a2bfe`. Dataset measurement used `a654149ffc05ae8dc9658e225df0eb006b70e215`; `0fafda6f...` adds the outcome-independent v1 license audit, `f0bff04b...` preregisters the strict v2 screen, `99bc3800...` records thermal/swap deltas as evidence, and `9701fce2...` reroutes only the persistently blocked Cthulhu shard before any Cthulhu or augmented measurement. Baseline-v1 data pins are CPAchecker `1848f9eb...`, sv-benchmarks `9cf91981...`, benchmark-definitions `22caeaa1...` and BenchExec `edb95ed3...`.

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
| `hard-case-dataset-v2-discovery-screen` | r3 original Athena/Valkyrie runs active | License-audited cap-8 universe `e867aa7d...` minus audited v1 `4f014fa7...` freezes 320 new SV tasks as incremental manifest `6b5b997c...`; original shards are Athena 107 (`5b0224af...`), Cthulhu 107 (`40bda9c7...`) and Valkyrie 106 (`64f25378...`). Phase A runs once at 120/130/140 s CPU/hard-CPU/wall limits; only explicit timeout/OOM/UNKNOWN survivors with parseable CPU/wall metrics proceed to two same-host 900-second runs. Host thermal/swap deltas are recorded warnings, while malformed/cross-host counters, container/cgroup failures and result failures remain fail-closed. Incomplete attempts remain evidence only. |
| `hard-case-dataset-v2-cthulhu-reroute` | preregistration r4 pending | Six unrelated Cthulhu jobs occupied P-cores for 41–53 days; no Cthulhu measurement launched. Before consulting Phase-A outcomes, the frozen Cthulhu 107-task shard was deterministically repartitioned with the same algorithm to Athena 53 (`477374a2...`) and Valkyrie 54 (`6c5e9d46...`). Effective totals are 160/160 with no overlap, omission or changed row. Each survivor remains bound to its actual Phase-A host. |
| `future-stock-rebaseline` | optional, not scheduled | Created only by a future explicit paper-preparation decision. |
