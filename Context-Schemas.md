# Context Schemas

## `vguide-context-v1`

A request contains:

- `refinementIndex`;
- loop heads: stable `N<node-number>` ID, function and bounded loop description;
- current structured counterexample steps: source, target, edge type, C code and loop-head visit;
- a bounded FIFO of prior structured counterexamples;
- current native predicate contexts with scope and location;
- native refinement outcome: spurious status and number of predicates added;
- CFA-classified allowed variables as exact `{name, smtSort}` pairs.

The current CE is capped at 120 final path edges, native predicate context at 200 entries, and history at zero to eight rounds (clean-v1 default three). Prior LLM-owned predicates are removed before native context is serialized.

## `vguide-candidates-v1`

The response has exactly two top-level fields:

```json
{
  "schema_version": "vguide-candidates-v1",
  "candidates": [
    {"loop_head_id": "N42", "predicate": "<SMT-LIB2 Boolean formula>"}
  ]
}
```

The transport body is capped at 1 MiB before JSON parsing. Extra fields, unknown versions, excessive candidates, unknown loop heads, unparsable formulas, variable-free formulas, uninterpreted functions and out-of-scope variables are rejected.
