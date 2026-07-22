# Results

## Frozen baseline v1

Results are published only after clean build/test/calibration/full-run gates complete. The final table must include correct TRUE/FALSE, wrong, UNKNOWN, timeout, OOM, verifier error and infrastructure failure separately, plus CPU/wall/memory distributions and the >200 s manifest.

This page intentionally does not copy legacy positive numbers into the clean rewrite. Historical evidence is listed separately and must be remeasured on the frozen baseline.

## Clean-v1 verification gates

- clean implementation build: passed;
- final full unit suite in the pinned CPAchecker CI runtime: passed in 11 min 37 s (the preceding clean-rebuild run also passed in 12 min 8 s);
- integration suite: passed in 1 min 4 s (39 tests executed, 11 skipped across integration classes);
- dedicated Python/Wiki script suite: 15 tests passed;
- configuration checks: 3,760 tests, 0 failures, 0 errors, 720 skipped;
- formatter, Checkstyle, code-pattern and forbidden-API checks: passed;
- SpotBugs diff: build passed; it reported only the upstream optional Eclipse filesystem classes as missing;
- stock `svcomp27` smoke on `array_1-2.c`: expected TRUE, observed TRUE;
- augmented deterministic-provider ReachSafety smoke: expected TRUE, observed TRUE; three augmented rounds, nine role calls, three activated loop-head predicates, zero rejected, zero wrong.

Five alternating repetitions comparing the exact pinned stock checkout with the clean branch's hook explicitly disabled produced identical TRUE verdicts in all ten runs. Median total time was 2.029 s for stock and 2.054 s for hook-off (1.012x); median analysis time was 0.262 s for both; median process CPU time was 2.040 s versus 2.050 s (1.005x). This tiny integration check supports behavioral transparency of the disabled hook but is not a statistical performance claim.

Five alternating repetitions of the same tiny smoke program measured median total time 2.121 s with augmentation disabled and 2.935 s enabled (delta 0.814 s, 1.384x). Median analysis time was 0.291 s versus 0.510 s. This is a boundary/integration overhead check with a local deterministic provider, not a performance claim for hard tasks; formal overhead is measured on the frozen dataset.

The 764-task baseline-v1 table remains unpublished because the host's systemd user service currently delegates only `memory` and `pids`, not BenchExec's required `cpuset` and `cpu` controllers. No affinity-only numbers are substituted.
