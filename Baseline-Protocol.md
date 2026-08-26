# Baseline Protocol

## Evidence tiers and resource-control scope

The strict resource controls on this page apply to formal population, timing and PAR-2 claims.
They are not a universal launch gate for every predicate experiment.

| Tier | Question | Resource rule | Accepted claim |
|---|---|---|---|
| Capability | Can an injected predicate make a previously unsolved task reach the correct verdict? | Record host, limits, load and provenance; idle-ready placement is optional. Replicate the verdict transition. | Correct verdict and bounded capability only; timing is descriptive. |
| Mechanism | Which predicate, location or later refinement changes the trajectory? | Keep commit, configuration, limit and replay artifacts matched. Record load; rerun near-timeout or visibly asymmetric cases. | Predicate/refinement attribution; no precise speedup or population claim. |
| Performance | Does the method improve a population-level solve count, time or PAR-2? | All affinity, idle-host, calibration, isolation and validation gates below are mandatory. | Formal comparative performance. |

A non-isolated run is therefore not globally invalid or generically "contaminated." It is invalid
for precise timing claims. A wrong verdict, crash/incomplete result or provenance mismatch still
invalidates the affected semantic evidence. A correct replicated `UNKNOWN -> solved` transition
may be retained as capability evidence even when its timing cannot be compared precisely.

## Baseline v1 pins (frozen 2026-07-22)

| Component | Revision |
|---|---|
| upstream CPAchecker | `1848f9eb597ca99a170fd98af8aad716743a2bfe` |
| sv-benchmarks main snapshot | `9cf9198156e4c8a6c517e474770158e1bb0b566d` |
| SV-COMP benchmark-definitions | `22caeaa1e578d6464231e9d5ac0c8a316706452f` |
| BenchExec coherent submodule pin | `edb95ed3a8478366b8bb89f8cdd1d9a6c5fa8c84` (`3.35-dev`) |

No official SV-COMP 2027 freeze/tag existed at resolution time. These exact revisions are nevertheless frozen as baseline v1 for the current research. Reports must call it a pinned snapshot, not an official SV-COMP competition result.

## Scope

The paper mechanism targets loop invariants, so the preregistered scope is C ReachSafety `Loops.set` plus `VerifyThis-Loops.set`, filtered by `unreach-call.prp`: 764 tasks, 555 expected TRUE and 209 expected FALSE. The task definitions and sources in the latest snapshot are byte-identical to the coherent benchmark-definitions submodule snapshot for this scope.

## Resources

- stock `config/svcomp27.properties` only;
- 900 s CPU limit, 960 s hard limit, 1000 s wall limit, 15 GB memory;
- four physical P-cores per run;
- two concurrent runs over the eight i9-13900K P-cores;
- logical CPUs `0,2,4,6,8,10,12,14`, no SMT sibling and no E-core;
- BenchExec container isolation, cgroup accounting, explicit affinity;
- CPAchecker CI OpenJDK 21.0.11+10, container image manifest `sha256:d10cf689c1317a26b8639b851d1a5eed26252c48dd88460beaf1829a37334f95`.

## Gates

Before a Performance-tier launch, take five consecutive one-second `mpstat`
samples. A host is `idle_ready` only when every selected P-core has median busy
below 50%. Atomically claim the first qualifying valkyrie/athena/cthulhu host
and immediately recheck it. Process snapshots are diagnostic except for an
explicit conflicting CPAchecker/solver/BenchExec owner on the selected CPU set;
cumulative process `%CPU` and a process's last `PSR` must not veto a host. Save
the window samples, CPU isolation, and claim in `run_meta.json`.

Clean status, revision pins, configuration closure, compiled-class hash, machine topology and task manifest are checked before execution. A fixed 5 TRUE / 5 FALSE calibration set declared in `scripts/vguide/baseline.py` is run three times before the full run; per-task CPU/wall median, p95 and relative median absolute deviation are recorded. These tasks are fast stock-solvable infrastructure probes and neither select nor score the 764-task scientific corpus. The original hash-first pilot set was rejected before the full run because it contained two stock timeouts; its retained `r3` artifacts document that protocol failure. The two replacements were screened only for correct, fast stock execution and then pinned before the next baseline attempt. All calibration results must be correct. Infrastructure failures are not counted as verifier UNKNOWN. Any wrong result stops acceptance and paper interpretation; descriptive forensic reporting and quarantine remain required.

The full result is accepted only if its task names match the selection manifest exactly. The postprocessor reports overall and per-source-set counts plus CPU, wall and memory min/median/p95/max/mean distributions. It then emits hard-over-200-second and unsolved manifests.

Every correct result must have a non-empty YAML witness in BenchExec's retrieved result files. The runner hashes those witnesses, derives separate TRUE/correctness and FALSE/violation validation suites from the pinned official CPAchecker V2 validator definitions, and executes them as four parallel two-P-core slots. Every validator result must be correct. Missing witnesses, invalid witnesses, or incomplete validator result sets stop the run. Finally, every artifact is hashed; the artifact manifest is also attempted after a post-preflight failure without replacing the original failure status.

## Optional future rebaseline

A later SV-COMP freeze/RC/final tag does not block or automatically supersede baseline v1. If the project owner chooses to rebaseline during paper preparation, register a new immutable experiment, repeat every clean gate, and report both revisions without rewriting v1 provenance.

## `r4` protocol outcome

The first complete formal measurement passed the environment, calibration, manifest, and execution gates but failed the wrong-result acceptance gate. A separate audit recovered and ran the official validators after correcting the retrieved-witness path. Because 181/498 validations did not pass, `r4` remains rejected evidence. See [Results](Results) and [Decision Records](Decision-Records); this outcome does not weaken the protocol by retroactively accepting incomplete validation.
