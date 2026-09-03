# Predicate Lifecycle

Each augmented round has three precision provenance classes conceptually:

- native precision, owned by CPAchecker refinement;
- current LLM precision, owned by one VGuide round;
- compiled precision, produced from authoritative CFA/path/proof artifacts.

After native refinement, clean-v1 computes native context by subtracting the previous owned LLM precision. Once a new validated batch is ready, every active reached-set predicate precision is transformed as:

```text
new = (current - previous_llm_owned) union new_llm_owned
```

Thus LLM predicates do not accumulate in active precision. Native predicates remain. The same previous/new ownership objects are applied to every reached state so state iteration cannot change ownership.

Compiled predicates are native formulas installed at exact CFA locations
through the existing precision injector. They are recorded separately from
LLM ownership and are never printed and reparsed. The first compiler pass uses
only `PRECISION_ONLY`; its preservation certificate does not turn a path fact
into an invariant or an entailed assumption.

The next context also excludes prior LLM predicates from its native-predicate field. Prior counterexamples remain in the bounded CE history; this separates behavioral memory from active predicate ownership.

If native refinement later produces an abstraction predicate identical to an owned candidate, CPAchecker's predicate cache gives it the same abstraction object. Clean-v1 conservatively treats that object as owned until replacement. This can remove a performance aid but cannot validate an incorrect verdict; the limitation is tracked for provenance-aware precision representation work.
