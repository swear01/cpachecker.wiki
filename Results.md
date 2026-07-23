# Results

## Frozen baseline v1

Results are published only after clean build/test/calibration/full-run gates complete. The final table must include correct TRUE/FALSE, wrong, UNKNOWN, timeout, OOM, verifier error and infrastructure failure separately, plus CPU/wall/memory distributions and the >200 s manifest.

This page intentionally does not copy legacy positive numbers into the clean rewrite. Historical evidence is listed separately and must be remeasured on the frozen baseline.

## Clean-v1 verification gates

- clean implementation build: passed;
- final full unit suite in the pinned CPAchecker CI runtime: passed in 11 min 37 s (the preceding clean-rebuild run also passed in 12 min 8 s);
- integration suite: passed in 1 min 4 s (39 tests executed, 11 skipped across integration classes);
- dedicated Python/Wiki script suite: 17 tests passed;
- configuration checks: 3,760 tests, 0 failures, 0 errors, 720 skipped;
- formatter, Checkstyle, code-pattern and forbidden-API checks: passed;
- SpotBugs diff: build passed; it reported only the upstream optional Eclipse filesystem classes as missing;
- stock `svcomp27` smoke on `array_1-2.c`: expected TRUE, observed TRUE;
- augmented deterministic-provider ReachSafety smoke: expected TRUE, observed TRUE; three augmented rounds, nine role calls, three activated loop-head predicates, zero rejected, zero wrong.

Five alternating repetitions comparing the exact pinned stock checkout with the clean branch's hook explicitly disabled produced identical TRUE verdicts in all ten runs. Median total time was 2.029 s for stock and 2.054 s for hook-off (1.012x); median analysis time was 0.262 s for both; median process CPU time was 2.040 s versus 2.050 s (1.005x). This tiny integration check supports behavioral transparency of the disabled hook but is not a statistical performance claim.

Five alternating repetitions of the same tiny smoke program measured median total time 2.121 s with augmentation disabled and 2.935 s enabled (delta 0.814 s, 1.384x). Median analysis time was 0.291 s versus 0.510 s. This is a boundary/integration overhead check with a local deterministic provider, not a performance claim for hard tasks; formal overhead is measured on the frozen dataset.

## Formal 764-task stock measurement (`r4`)

The cgroup prerequisite was repaired without reboot. BenchExec then completed all three balanced calibration repetitions and the full corpus on two four-P-core slots. All 30 calibration results were correct. The maximum per-task relative MAD was 0.0678 for CPU time and 0.0545 for wall time.

| Outcome | Count |
|---|---:|
| Correct TRUE | 362 |
| Correct FALSE | 136 |
| Wrong | 1 |
| Timeout | 249 |
| Other verifier/resource error | 16 |
| Out of memory | 0 |
| Infrastructure/manifest failure | 0 |
| Total | 764 |

Overall CPU time had min/median/p95/max/mean 1.688/8.374/901.842/917.934/310.618 s. Wall time had 0.728/3.454/498.571/934.918/165.496 s. Memory had 227 MB/628.4 MB/3.766 GB/12.452 GB/1.195 GB using decimal presentation of the byte measurements.

The corrected postprocessor emits 13 correct hard-solved candidates above 200 CPU seconds and 265 stock-unsolved candidates. Wrong results are in neither stratum. Of the 13 hard candidates, the pinned official validators confirmed two FALSE witnesses; the remaining 11 are quarantined because nine correctness validations timed out, one correctness validation ran out of Java memory, and one violation validation timed out.

### Fail-closed audit

The formal driver stopped acceptance after `c/verifythis/duplets.yml` was reported FALSE although its expected verdict is TRUE. The witness requires nonzero `x == a[2]`, while `calloc` initializes `a[2]` to zero and the witness's two writes target other indices. The pinned stock portfolio and its official validator both accepted that infeasible path, so this is recorded as an explained and quarantined stock false positive; it is not evidence that the benchmark label is wrong.

Official V2 witness validation confirmed 317 of the 498 correct stock results and failed closed on 181: correctness witnesses 212/362 validated and violation witnesses 105/136 validated. The failures were 166 validator timeouts, five recursion errors, four validator wrong results, two Java-memory failures, two memory failures, one unknown, and one interpolation error. Consequently `r4` is a completed measurement but a **rejected acceptance attempt**. It must not support an unqualified soundness or performance claim.

Raw result SHA-256: `ea91fe308a801d8735cd03506be8beb7dcc64d17efde19b17b426c01d687a469`. Raw artifact aggregate: `1b873493b0770a194465b99dadaa2e70e45f2c50917c9bd30101f92db26c0ccb` (712 files). Validation-audit aggregate: `404e425668da42f337222264b6f6a98b4ad081307dd78dc2e0b76bdffcdc5283` (165 files). The checksummed evidence archives are published in the [baseline-v1 r4 prerelease](https://github.com/swear01/cpachecker/releases/tag/baseline-v1-20260722-r4-evidence).
