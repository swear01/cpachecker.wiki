# Hard-Case Dataset

Hard cases are derived only from the clean stock baseline, never selected using augmented outcomes.

- **Hard-Solved:** stock result is correct and CPU time is greater than 200 seconds.
- **Stock-Unsolved:** stock status is UNKNOWN, timeout, out-of-memory, or verifier error; infrastructure failures are a separate stratum.
- **Wrong:** quarantined and investigated; never included as ordinary unsolved data.

The machine-readable outputs are `results.csv`, `hard-over-200s.csv`, `unsolved.csv`, `summary.json`, and the full task manifest with source hashes. Dataset construction must pin the baseline result hash, code revision, task revision and this Wiki revision.

Selection and train/development/held-out splits are performed after baseline v1 is complete and preregistered before augmented evaluation. Baseline v1 remains authoritative unless the project owner separately registers and approves a future rebaseline.

## Baseline-v1 `r4` candidates

The corrected `r4` postprocessing yields:

- 13 Hard-Solved candidates, all stock-correct and above 200 CPU seconds;
- 265 Stock-Unsolved candidates: 249 timeouts and 16 other verifier/resource errors;
- one explained stock false positive, `c/verifythis/duplets.yml`, held only in the wrong-result audit and excluded from both strata.

Official witness validation confirmed only two of the 13 Hard-Solved candidates (`freire2_valuebound10.yml` and `nested_delay_notd2.yml`). The other 11 are quarantined from soundness-dependent evaluation until a registered validation protocol confirms them. The complete candidate CSV files are in the `r4` validation-audit archive linked from [Results](Results); do not reconstruct a dataset from the original pre-fix `r4/summary` directory.
