# Baseline Protocol

## Stage A pins (resolved 2026-07-22)

| Component | Revision |
|---|---|
| upstream CPAchecker | `1848f9eb597ca99a170fd98af8aad716743a2bfe` |
| sv-benchmarks main snapshot | `9cf9198156e4c8a6c517e474770158e1bb0b566d` |
| SV-COMP benchmark-definitions | `22caeaa1e578d6464231e9d5ac0c8a316706452f` |
| BenchExec coherent submodule pin | `edb95ed3a8478366b8bb89f8cdd1d9a6c5fa8c84` (`3.35-dev`) |

No official SV-COMP 2027 freeze/tag existed at resolution time. Stage A is provisional.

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

Clean status, revision pins, configuration closure, compiled-class hash, machine topology and task manifest are checked before execution. A balanced deterministic 5 TRUE / 5 FALSE calibration sample is run repeatedly before the full run. Infrastructure failures are not counted as verifier UNKNOWN. Any wrong result stops interpretation.

## Stage B

After an official SV-COMP 2027 freeze/RC/final tag, resolve its official revisions, repeat all clean gates and rerun. Stage B replaces Stage A as the paper table; Stage A remains provenance.
