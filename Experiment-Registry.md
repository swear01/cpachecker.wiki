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

Current clean implementation revision: `16253c29cc6566c67c5acee9149d34c2493a0f0c` (draft PR #15), rooted at upstream `1848f9eb597ca99a170fd98af8aad716743a2bfe`. Dataset measurement used `a654149ffc05ae8dc9658e225df0eb006b70e215`; `0fafda6f...` adds the outcome-independent v1 license audit, `f0bff04b...` preregisters the strict v2 screen, `99bc3800...` records thermal/swap deltas as evidence, `9701fce2...` freezes the Cthulhu reroute, `9c8776e1...` freezes the outcome-independent Athena recovery manifest, and `45398816...` freezes the formal Phase-B runner and its closure. Baseline-v1 data pins are CPAchecker `1848f9eb...`, sv-benchmarks `9cf91981...`, benchmark-definitions `22caeaa1...` and BenchExec `edb95ed3...`.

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
| `hard-case-dataset-v2-discovery-screen` | complete; three Valkyrie packages accepted | The original 106-task shard produced 91 survivors, the 54-task r4 reroute produced 45, and the 160-task r5 recovery produced 134: 270 Phase-A survivors total. Exact r4 postprocessing authenticated the complete r3 raw XML, host and manifest without changing the measurement. Two Athena reboots left only 24/107 and 57/107 completed rows; neither partial attempt is accepted or used for selection. |
| `hard-case-dataset-v2-cthulhu-reroute` | Valkyrie half accepted; Athena half recovered by r5 | Before consulting outcomes, the Cthulhu 107-task shard was repartitioned to Athena 53 (`477374a2...`) and Valkyrie 54 (`6c5e9d46...`). Valkyrie's complete r4 run produced 45 survivors. The Athena half was not measured there and is included unchanged in r5. |
| `hard-case-dataset-v2-athena-recovery` | accepted | r5 concatenated the frozen original Athena 107 tasks and r4 Athena 53 tasks in parent order, without reading partial results or augmented outcomes. The preregistered Valkyrie-only 160-task manifest `59681ac7dbbf177ae6a4ce3cfd3bd5e5b45d57658c1d6ed467c74e1cd4f60f04` produced 134 survivors, 16 correct-fast and 10 verifier-failure results, with zero wrong or infrastructure failures. |
| `hard-case-dataset-v2-phase-b-r7` | corrected preregistration verified; first execution attempt rejected | The remotely verified r6 release remains immutable, but its first launch was rejected before output initialization because unbraced Bash positional parameters 10–15 were parsed as `$1` plus a digit. Zero formal tasks ran. Code `16253c29cc6566c67c5acee9149d34c2493a0f0c` braces all multi-digit arguments and adds a regression assertion; formal manifest `e8aed1d2...855`, package `a2079734...efef` and the two sequential 900/910/920-second repetitions are unchanged. r7 archive `64fdf349...854d` was published and remotely verified before retry. The corrected attempt was interrupted with exit 130 after two tasks started because startup provenance showed persistent unrelated P-core load; neither task completed, so it contains zero reusable case outcomes. |
| `hard-case-dataset-v2-phase-b-r8` | preregistration verified; formal repetition 1 running | Code `558e54c5da`, preregistration Wiki `d5928e079c`, release `hard-case-dataset-v2-formal-prereg-r8-20260728`, archive `c2288138...79fb`. An initial launcher ran zero tasks because its sanitized environment omitted the user D-Bus address. Attempt 2 restored only the two required bus variables, passed closure/build/machine/load preflight and started repetition 1 at 2026-07-28 10:27:23 Asia/Taipei. A foreign process is sustained contention only at ≥50% of one CPU equivalent on P-core logical CPUs for 10 consecutive seconds; later intervals taint only active cases. |
| `hard-case-dataset-v2-cap16-athena-screen` | accepted | r5 postprocessing authenticated the single preserved 254-row raw attempt without BenchExec or replacements: 224 analysis survivors, 19 correct-fast, 11 verifier failures, zero wrong/infrastructure. Raw `555eabee...caf6`; source survivor `a39cf6d4...cad4`; source artifact aggregate `95e08bf1...51ca`. |
| `hard-case-dataset-v2-cap16-phase-a-portable-r1` | published and remotely verified | Release `hard-case-dataset-v2-cap16-phase-a-r1-20260728`; archive `9bf58723...e31a`; outer checksums `e4c73e6d...4ebf`. Two independent package builds and the downloaded relocated archive validate. Portable result `ad88bffd...df01`, survivor `7ad21cb5...49f`, 87-file aggregate `b0ce4f33...5dee`; code/tag `2e2f8e7694`. |
| `hard-case-dataset-v2-cap16-phase-b-r1` | preregistration prepared; publication pending | Code `2e2f8e7694` authenticates only the 224-task portable Phase-A aggregate `b0ce4f33...5dee`; two sequential Athena stock repetitions use 900/910/920-second limits, P-cores `0,2,4,6,8,10,12,14`, two four-core slots and authenticated per-case recovery. Zero formal tasks have started. |
| `future-stock-rebaseline` | optional, not scheduled | Created only by a future explicit paper-preparation decision. |
