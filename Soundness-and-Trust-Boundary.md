# Soundness and Trust Boundary

Model output is untrusted. It cannot directly declare a program safe or unsafe, suppress a counterexample, replace an SMT result, or bypass native refinement.

Candidates pass all of these gates:

1. strict JSON object shape and exact schema version;
2. configured per-agent candidate bound;
3. exact loop-head ID from CPAchecker's `LoopStructure`;
4. JavaSMT parsing through CPAchecker's `AbstractionManager`;
5. rejection of `true` and `false` constants;
6. formulas must contain at least one variable, contain no uninterpreted functions, and use only CFA-classified allowed variables with exact sorts;
7. conversion to CPAchecker `AbstractionPredicate`;
8. installation only into `PredicatePrecision` for the next exploration.

Removing a precision predicate can change performance but not the verifier's soundness. Native CPAchecker remains responsible for every verdict. Any wrong verdict blocks a paper claim.

CFA-native compiler candidates follow the same verdict boundary. An arbitrary
Boolean predicate may soundly extend the abstraction vocabulary, but a fact
preserved on one observed ARGPath is not thereby true on every path reaching
the target. Its certificate proves only the stated provenance and transport
condition. Unless a separate entailment proof is checked, compiler output is
restricted to `PRECISION_ONLY` and must not be used as `ENTAILED` evidence or
to strengthen an interpolant.

Provider, transport or response-schema failure terminates the augmented analysis explicitly. There is no silent model substitution, role omission, replay, cached response, or stock fallback under an augmented label. Running with `vguide.enable=false` is an explicitly separate stock configuration.
