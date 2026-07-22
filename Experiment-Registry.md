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

Current clean implementation revision: `49e6e2d55c0b6da194916bce11659ebac466cc46` (draft PR #15), rooted at upstream `1848f9eb597ca99a170fd98af8aad716743a2bfe`. Baseline-v1 data pins are CPAchecker `1848f9eb...`, sv-benchmarks `9cf91981...`, benchmark-definitions `22caeaa1...` and BenchExec `edb95ed3...`. The Wiki revision and artifact manifest are filled with the remote Wiki commit after initial publication; no pre-publication identifier is represented as remote provenance.

| ID | Status | Purpose |
|---|---|---|
| `baseline-v1-stock-loops-20260722` | rejected before measurement | Unit-test coverage target required an unavailable Jacoco Ant library. Retained artifact aggregate: `e1cb8ac7...`. |
| `baseline-v1-stock-loops-20260722-r2` | rejected before measurement | All upstream gates passed; BenchExec tool-info container inherited a working directory hidden by `/home`. Retained artifact aggregate: `65320644...`. |
| `baseline-v1-stock-loops-20260722-r3` | rejected calibration pilot | Container and sanitized result environment passed. The first hash-first calibration repetition had eight correct results and two stock timeouts; the run was stopped during repetition two before full-corpus measurement. Retained artifact aggregate: `c97fa4c8...`. |
| `baseline-v1-stock-loops-20260722-r4` | registered, pending | Frozen stock snapshot baseline for issues #12/#13 using the fixed fast-solvable 5 TRUE / 5 FALSE infrastructure calibration. |
| `clean-v1-hook-off` | passed on micro integration check; full baseline pending | Disabled factory hook returns the exact stock refiner object; five stock and five hook-off runs all returned TRUE, with equal 0.262 s median analysis time. |
| `clean-v1-smoke` | passed | ReachSafety smoke completed three refinement rounds, nine provider calls, three validated activations, TRUE verdict, zero wrong. |
| `future-stock-rebaseline` | optional, not scheduled | Created only by a future explicit paper-preparation decision. |
