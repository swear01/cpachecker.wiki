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

| ID | Status | Purpose |
|---|---|---|
| `stage-a-stock-loops-20260722` | infrastructure validation | Provisional stock baseline for issues #12/#13. |
| `clean-v1-hook-off` | passed on micro integration check; full baseline pending | Disabled factory hook returns the exact stock refiner object; five stock and five hook-off runs all returned TRUE, with equal 0.262 s median analysis time. |
| `clean-v1-smoke` | passed | ReachSafety smoke completed three refinement rounds, nine provider calls, three validated activations, TRUE verdict, zero wrong. |
| `stage-b-stock-svcomp27` | blocked on official freeze | Final paper baseline. |
