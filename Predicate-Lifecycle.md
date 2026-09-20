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

## Explicit native C candidates

For C CFA analyses, trace-context primary/repair candidates may use `c: a[x] <= a[x+1]` in the
existing predicate string. The parser accepts only the bounded pure-expression
contract; it rejects calls, writes, preprocessing and conditional control flow.
The actual CFA head declarations and last aligned path context bind names,
widths, signedness, SSA and memory. Unknown or ambiguous declarations and new
SSA/pointer-target state are rejected with native-path diagnostics. Untagged
SMT keeps the existing route; tagged failures do not fall back.

The resulting formula enters the shared validation/precision pipeline. A
successful native parse or insertion does not assert an invariant, add a
program assumption, or establish solver usefulness. See DR-021 and issue #267
for tests and the limited constructed-context consumer probe.

The existing repair-trigger allowlist is unchanged: native_c_rejected and native_c_context_unavailable are observable but do not by themselves trigger a paid repair request. Repair prompts can express tagged C when an existing eligible rejection triggers repair. A future repair-policy change must distinguish fixable syntax/scope from unsupported context; no extra calls are implied by this integration. Source: VGuideRefinementBridge.repairFeedback.

Actual production follow-up (2026-09-21, #259/#103): on one exposed sorting case,
the native adjacent relation is validated/injected at the real first-spurious
N45 context and observed in11 bounded downstream definitionPush/AllSAT/return
calls. Same-runtime baseline10 bindings and treatment11 bindings both time
out; no solve or model-discovery claim. Initial recorded context fields match.
The diagnostic budget exhausts, so later absence is unobserved. Native memory
encoding alone neither proves C access bounds nor supplies the missing global
array/cross-loop obligation. PRECISION_ONLY remains a partitioning formula,
not an assumed invariant. Raw results and the report-only checker correction
are preserved in `reports/issue259-native-refinement-20260921/`.

A separate fresh-generation positive case (#151, 2026-09-21) supplies the actual
native `c:` relation `hi = lo + 2*mid` from six complete Muse responses on exposed
`cggmp2005_variant`. All whole responses validate/inject and solve; unchanged
first-draw repeats solve and affine-family removals time out while remaining
candidates still inject. Empty control also times out, affine+bound reference
solves. This is one generated relation with useful consumer outcomes, contrasting
with the sorting negative above. It neither promotes PRECISION_ONLY to an
assumption nor establishes cue superiority/generalized gain. Exact response
mapping, derivative-cache removal, and count-confound boundaries are in
`reports/issue151-fresh-generation-20260921/FINAL-REPORT.md`.
