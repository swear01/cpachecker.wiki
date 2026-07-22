# Multi-Agent Design

Clean-v1 uses a fixed portfolio of three roles:

1. **invariant** — propose inductive loop-head relations;
2. **counterexample** — target the concrete spurious path;
3. **refinement** — complement predicates added by native CEGAR.

Every role receives the same versioned context and exact response contract. Candidates are unioned deterministically and deduplicated by loop-head ID plus predicate text before verifier validation.

A role/provider/schema failure fails the augmented round and therefore the analysis. It is never relabeled as a successful smaller portfolio. Portfolio variants belong in later preregistered experiments, not hidden runtime fallback.
