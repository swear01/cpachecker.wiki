# Decision Records

## DR-001 — Frozen snapshot, not a fictional SV-COMP 2027 tag

No official 2027 tag existed on 2026-07-22. Baseline v1 permanently pins the latest snapshots resolved on that date. It is the current paper baseline while remaining clearly described as a snapshot rather than an official competition result.

## DR-002 — Coherent BenchExec pin

Use BenchExec `edb95ed3a8478366b8bb89f8cdd1d9a6c5fa8c84`, the benchmark-definitions submodule revision, rather than an independently newer main commit. This preserves tool/definition coherence.

## DR-003 — Latest task snapshot with equivalence evidence

Use sv-benchmarks `9cf9198156e4c8a6c517e474770158e1bb0b566d`. The selected Loops task definitions and inputs are byte-identical to coherent submodule `ca46fe670b5dcbcd3495bd23689353a8ea1fb86b`.

## DR-004 — Decorate after native refinement

The clean hook wraps `ARGBasedRefiner` after the stock refiner is built. Native CEGAR remains first and authoritative; VGuide sees its result and prepares only the next precision.

## DR-005 — Replace active LLM predicates

Prior LLM predicates are removed from active precision and from the next native-predicate context. Bounded prior CE history remains because it is explicit research context, not active precision.

## DR-006 — No legacy architecture import

The legacy package and its ~50 classes, configs, response cache, frozen loader, stopped experiments and raw reports are not copied. Only the frozen contribution map is reimplemented.

## DR-007 — Future SV-COMP releases do not block baseline v1

On 2026-07-23, the project owner decided to freeze the current revisions as baseline v1. A later freeze/RC/final tag may motivate a separately registered rebaseline when preparing the paper, but it is not an acceptance dependency for issues #12 or #13 and does not replace v1 automatically.
