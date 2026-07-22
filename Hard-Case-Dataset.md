# Hard-Case Dataset

Hard cases are derived only from the clean stock baseline, never selected using augmented outcomes.

- **Hard-Solved:** stock result is correct and CPU time is greater than 200 seconds.
- **Stock-Unsolved:** stock status is UNKNOWN, timeout, out-of-memory, or verifier error; infrastructure failures are a separate stratum.
- **Wrong:** quarantined and investigated; never included as ordinary unsolved data.

The machine-readable outputs are `results.csv`, `hard-over-200s.csv`, `unsolved.csv`, `summary.json`, and the full task manifest with source hashes. Dataset construction must pin the baseline result hash, code revision, task revision and this Wiki revision.

Selection and train/development/held-out splits are performed after the Stage A result is complete and preregistered before augmented evaluation. The official paper dataset must be regenerated from Stage B.
