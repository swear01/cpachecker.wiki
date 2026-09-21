# Decision Records

## DR-024 — Repair proven conversion defects and distinguish work from solve gain

The retained-output audit's confirmed injection, legacy SMT/context and JSON
faults are corrected by PR274–277 under #273. Keep the existing JSON + `c:`
contract and native safety guards; do not build a general resolver/quantifier
system or weaken missing-state checks. Qualification includes original-failing
regressions, 110 combined tests and unchanged parser results for all 167 saved
responses. Distinct formula identity and actual successful bindings are the
basis for injection/dump/ownership accounting.

Native-only batches no longer extract unused legacy array templates. The fixed
1,000-binding flag-marking probe needs 1,000 formula equality checks instead of
500,500, with 2,000 hash calls; all-failed batches avoid reached-precision scans.
These deterministic work reductions justify the small changes, but do not
establish verifier timing or solve improvement. Existing missing-state and
global-array representation limits remain with #259/#103. No new provider or
benchmark run, no reopening of #269 or the native holds. Evidence:
`reports/essential-conversion-fixes-20260921/REPORT.md` and `check.py`.


## DR-023 — Preserve lexical declaration identity before changing the format

The full retained-output audit in [#271](https://github.com/swear01/cpachecker/issues/271)
found a real native-C scope gap: 24 rejected bindings at `zero_sum4` N29 despite
a visible inner variable. Function-wide lookup resolved bare `i` to the outer
declaration; the original-name ambiguity guard also rejected the generated
`i__1` alias. [PR #272](https://github.com/swear01/cpachecker/pull/272), merged as
`c8b7975552468c556ef264ff081f3c8631cf2bb7`, preserves the frontend's persistent
lexical name-to-declaration maps at each node and uses strict scope lookup.
Refresh reused successor nodes when leaving a block. Source names take priority
over generated aliases; expired/foreign names, missing metadata and changes to
SSA/pointer-target state remain rejected. This supersedes DR-021's conservative
rejection of valid same-name locals. The JSON plus `c:` contract stays unchanged.

Conversion and utility are separate obligations. Qualify declaration identity
with real CFA, then replay complete unchanged responses and verify actual local
precision before comparing full verdicts. Do not equate accepted counts or fewer
refinements with a solve gain. The original 167-response audit also read back
1,411/1,411 accepted predicates in actual precision; latent legacy SMT,
injection-accounting and JSON issues are tracked separately from this fix.

Existing array abstraction returned UNCHANGED on the original t05, while its
successful simple controls lost native scope metadata. The pinned quantified
MathSAT5/JavaSMT importer remains unqualified. These facts do not justify a new
resolver, IR or quantifier system. #269 remains stopped; #197/#215 holds and
Reserved44 are unchanged. Further experiments require a distinct concrete
representation/consumer hypothesis, rather than more draws on this one case.

The registered six-run comparison is complete: Stock/original/fixed each time
out twice at 600 CPU seconds; original/fixed injection is 34/36 in both repeats.
Native readback confirms 140/140 actual members and the recovered inner symbol.
There is no new solve. This closes the bounded implementation/comparison Goal,
not the broader research goal or the remaining #271 defect list. Zero new
provider calls; report `reports/issue271-native-shadowing-20260921/REPORT.md`.

## DR-022 — Converge on one bounded end-to-end decision

Owner decision on 2026-09-21: stop treating instrument coverage, accepted
predicates, or another single-case explanation as the research endpoint.
Use one frozen small development panel and common runtime to compare Stock,
one-shot generation, and refinement feedback under equal aggregate model and
verifier budgets. Preserve all outcomes and fix the expansion/pivot criteria
before launch. Known positive controls do not count as newly solved failures.

#182 owns coordination; #269 owns the experiment. #259/#103 offer only bounded
representative diagnosis, not a requirement to construct an adequate oracle
for every task before the batch can proceed. Deep #139 attribution, #170 compiler
expansion, model portfolios and orthogonal full-cohort ablations are deferred
or retired. No new provider budget is implied. Ordinary timeout is a retained
outcome; common integrity/provider failures stop only their affected scope.

Cancelled issues use NOT_PLANNED with successor/evidence links; a negative or
unmeasured hypothesis is not relabeled successful. #54/#56 correctness and
#197/#215 native holds remain unresolved. [Current goal](Research-Convergence)
controls priorities over older research-direction records, including DR-010
and DR-019; their historical technical evidence is preserved.

## DR-021 — Bounded native C candidates use the common validation and precision path

Issue #267 follows #265 native qualification; PR #268 merged at `8c3c82255f739098b9baf9736635b0bb1c3059de`. Explicit `c:` marks source-C
expressions within the existing per-head JSON string; it is not an invariant
certificate or a new assumption. Primary/repair prompts advertise this route
only with trace/block context. Source-prior keeps its existing SMT contract.
No failed tagged expression falls back to another grammar.

Reuse the configured C parser and path-formula manager. Reject raw AST
side effects, function calls, preprocessing, extra statements and conditional
control flow before conversion; require no hidden converter side assignments.
The fragment loader uses an empty include provider. Bind identifiers to the
named head's active declarations and actual parser declaration; reject absent
metadata, foreign/expired variables, ambiguous same-name locals and newly
introduced SSA/pointer-target state. Scope snapshots do not prove nearest
lexical shadowing order. Use the same last aligned trace occurrence as the
block formula, without falling back to an earlier occurrence if it is missing.

Common classification, repair retention and local precision injection remain
shared with untagged SMT. New native heap symbols come from the program encoder,
never from invented model aliases. Validation and precision insertion alone
are not entailment, solver usefulness or benchmark improvement.

Verification: initial 84 focused checks plus the final affected 31-test rerun after
missing-metadata and unexpected-error fixes, 87 distinct tests overall; narrow Error Prone/-Werror
build and checkstyle passed. A single root consumer probe of an exposed sorting
source rejects the preserved mixed-SMT string and accepts/inserts a manual
`c:` relation. Its constructed prefix is not feasibility-qualified, and no
new model output or solve result is claimed. Earlier worker helper-comparison
attempts are not substituted for this evidence. PR #268 and external report
`reports/issue267-native-production-20260920/` retain the exact checks and limits.
No new dependency, subject-provider request, reserved-set inspection or held
native reproduction is required by this integration.

## DR-020 — Qualify native expression encoding before extending the custom grammar

On 2026-09-20, the owner approved [#265](https://github.com/swear01/cpachecker/issues/265),
a bounded native-reuse qualification under #259/#103. Prefer existing
`CParser`/`CProgramScope`, `PathFormulaManager`/`ToFormulaVisitor`, and
`FormulaManagerView.parse` over another C or SMT parser implementation.

The current VGuide contract mixes SMT prefix syntax with source names and C
array shorthand, resolves names and implicitly extends bit widths. Standard
SMT parsing is therefore not a compatible one-line replacement. Native C
encoding needs the actual head's declarations, SSA and pointer-target context.
Acceptance requires actual formula/symbol/type/heap binding checks against
the same CFA context; parser acceptance alone is insufficient.

Do not inherit witness helpers' silent parse skipping or assignment-to-equality
rewrites at the proposal boundary. Keep unproved candidates in predicate
precision, never turn them into assumed invariants. If migration needs a new
input contract, deliver executable qualification and the precise gap before
changing production defaults; do not add an unused fallback or framework.

The exposed sorting manual encoding intervention improved acceptance from
10 to 11 bindings, but both executions timed out. This motivates encoding
qualification, not a new solve or generalized-gain claim. No paid generation,
reserved44 inspection, held native reproduction or full-cohort rerun is part
of #265. Plan and receipts: `reports/issue265-native-reuse-20260920/` in the
experiment checkout; source map: `reports/refinement-goal-20260920/translator-overview/NATIVE-REUSE.md`.

Executed qualification: four focused tests pass real same-CFA encoding/SMT
equivalence, heap/base and non-default SSA preservation, local shadowing,
C signed/unsigned promotion and an 8-bit carrier. Native fragment parsing
accepts an undeclared identifier with a null declaration; `x++` becomes an
expression statement containing a temporary. The real sorting source probe
also finds main::x through a different function scope's fallback. Therefore
parse success or expression-statement kind cannot certify visibility/purity.
Adopt the native encoder behind a future explicit contract and exact head
PathFormula context; retain these boundary checks. This delivery adds focused
qualification only, with no production adapter or new default.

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

## DR-008 — Retain `r4` as fail-closed evidence

The full 764-task stock run completed, but acceptance stopped on one explained stock false positive and the subsequent official V2 audit validated only 317 of 498 nominally correct witnesses. We publish the raw and audit artifacts rather than hide or relabel these outcomes. The measurement may define quarantined hard/unsolved candidates, but it is not an accepted green baseline and cannot support an unqualified soundness or comparative paper claim.

The original raw summary predates the correction that restricted hard cases to correct outcomes and excluded wrong outcomes from unsolved data. Dataset consumers must use the corrected postprocessed files from the validation-audit archive, whose provenance records formal runner `49e6e2d...`, witness-path correction `65ebfb2...`, and stratum correction `cc898db...`.

## DR-009 — Keep only the narrow congruence prompt cue

Boolean PredicateCPA can combine useful atomic candidates, so the generator should emit proof-relevant atoms rather than package a complete conjunction or disjunction. Quantifiers remain forbidden because no working quantified-array consumer exists.

Issue #136's production-Java/local-proxy paired generation probe produced the parity target in 3/3 guided versus 2/3 baseline draws, but the exact relational target in only 1/3 guided versus 2/3 baseline draws. Keep the repeated constant/unrolling/transition → stride, congruence or stable-difference cue; reject the generic lockstep-update → equality/difference/phase cue. This decision covers candidate generation only and makes no solve-count, refinement-count or PAR-2 claim.

## DR-010 — Prove trajectory-level marginal utility before population tuning

The active predicate research line begins with one frozen historical dynamic base case and treats the complete injection policy over the later CEGAR trajectory as the causal unit. Hierarchical round/head/family/formula removals precede hard-set or population-level tuning. Candidate-only failure does not reject an interaction effect; later counterexamples may diverge and must not be filled by an unregistered live model.

The first calibrated case, `nested9`, establishes that `i >= 0` alone changes the bounded endpoint from stock UNKNOWN to TRUE after seven later native refinements, while `k >= i` contributes only through interaction to the full set's immediate convergence. Complete nonempty location ablation further shows that `i >= 0` needs complementary local copies at all three nested-loop heads; every proper nonempty subset produces another counterexample. The replicated `bhmr2007` case isolates the minimum sufficient pair `{a+b=3*i, i<=n}`: neither predicate works alone, and removing either from the sufficient SAFE set destroys the solve. These are candidate/consumer and mechanism evidence, not yet LLM-specific or population-level evidence; both are recoverable by simple deterministic source rules. The next gate is a failure-signature-matched hard-218 panel with the rule baselines included. Full protocol: [Trajectory-Aware Predicate Attribution](Trajectory-Aware-Predicate-Attribution).

## DR-011 — Correct the observation layer before native-overlap attribution

Schema 9 and earlier serialized `precision_local_before` and `precision_global_before` from a mutable reached-set reference after native refinement and VGuide injection. They cannot establish whether an injected predicate was already native because the candidate can be compared with itself. The #138 count of 1,416/1,429 native-equivalent occurrences is invalidated. Corrected causal work requires schema 10 or later, an immutable pre-refinement precision snapshot, and an empty-response VGuide lifecycle control before full-versus-stock trajectory differences are attributed to predicate content. Tracked by [#140](https://github.com/swear01/cpachecker/issues/140).

The corrected hard-pilot rerun passed these gates: Stock and Empty were trajectory-identical, while nonempty generated arms diverged immediately and reproducibly. Schema 10 is therefore the minimum accepted observation layer for subsequent attribution; schema 9 and earlier remain historical-only for before/after precision claims.

## DR-012 — Scale resource controls to the claim

CPU isolation and idle-host refusal are mandatory for formal population, timing and PAR-2 claims,
not for every predicate experiment. Capability and mechanism runs may proceed on an available host
when they record host, limits, load and provenance, replicate the correct verdict transition, and
exclude precise timing from the claim. A non-isolated run is not globally invalid: wrong verdicts,
crashes/incomplete records and provenance mismatches invalidate semantic evidence; ordinary load
variation limits timing interpretation. The strict runner remains strict, while task-specific
harnesses carry the lighter capability/mechanism workflow. See [Baseline Protocol](Baseline-Protocol).

## DR-013 — Separate semantic novelty from predicate-basis effects

On `array_doub_access_init_const`, either N26 predicate `i<=100000` or `i<100000` alone produced the same 63-refinement trajectory, while exposing both produced a stronger 47-refinement trajectory. Since signed `<` already implies `<=`, the pair adds no semantic invariant information as a conjunction. We classify this as a PredicateCPA predicate-basis interaction, not LLM-specific semantic novelty. Population claims require solve gains that survive deterministic semantic baselines and this basis-effect distinction.

## DR-014 — Stop the selected-index array lattice after the reference capacity failure

After #143/PR #144 removed the validator blocker, correct N33 predicates `a[i]=0` and `a[i]>=0` were injected, persisted, and saw N33 in every CE row. Array-only arms changed the trajectory but did not solve; adding both array predicates to the replicated N26 scalar pair produced a trajectory exactly identical to N26-only. Therefore the current hard-array gap is not repaired by generating more predicates of the same selected-index shape. Stop this lattice rather than expand it across five more array families or build speculative quantified support.

The next comparison is structure-matched to the two already-established UNKNOWN-to-TRUE mechanisms: broadcast loop non-negativity (`nested9`) and affine conservation plus a bound (`bhmr2007`). Population tuning remains blocked until a matched hard subset shows solve gains beyond deterministic rules and predicate-basis effects.

## DR-015 — Hard-218 lacks complete matches for the proven solve mechanisms

The outcome-independent #145 source census verified all 218 source hashes and
found ten zero-init/unit-update nested-loop shape matches, but all ten have
array-content or array-derived aggregate properties rather than the scalar
counter/bound relation that made `i >= 0` useful on `nested9`. The affine gate
found no bounded loop with at least two constant-delta non-counter updates and
a common conserved linear form tied to the property. Both mechanism-complete
strata are empty.

Do not run a reference pilot on a superficial loop-only match or treat another
negative array task as evidence against the calibrated scalar predicates. The
hard-218 discrepancy is currently a theorem-structure population mismatch,
not a demonstrated generator regression. The next selection must search the
wider source corpus without outcomes, then stock-screen only frozen complete
matches. No population tuning resumes until a deterministic reference solves a
stock-hard matched task.

## DR-016 — Separate affine consumer capacity from historical generation quality

The outcome-independent wider-corpus census in #146 found a Stock-hard affine
match, `cggmp2005_variant`. Stock and valid structured-empty controls both
remain UNKNOWN at 33 refinements. Injecting only the preserved equality
`lo+2*mid=hi` at N36 reaches TRUE after three refinements, while injecting only
`mid>=0` remains UNKNOWN at 34. The predicate takes two later native
refinements to produce the verdict change.

Frozen historical model output repeatedly contains `mid>=0` but never the
causal equality and remains UNKNOWN despite multiple injection rounds. Classify
this case as verified consumer capacity plus a historical candidate-quality
failure, not a VGuide lifecycle failure. Because a deterministic affine rule
recovers the equality, it is not LLM-specific evidence.

On `hh2012-ex1b`, rejection of `j<=100@N24` before N24 occurs on the current
trace is a delayed-location scheduling limitation, not evidence that the
candidate is useless. The incomplete one-of-two arm is excluded from negative
predicate claims; #147 supplies the valid delayed intervention.

## DR-017 — Do not add a deferred queue for the hh2012 bound pair

Issue #147 used the existing `every_n` schedule to inject
`i<=100@N20` at refinement 1 and `j<=100@N24` at refinement 3. Exact replay
and injection gates passed with zero rejection. The N24 predicate changes the
next counterexample trajectory, but empty, both singleton arms and the complete
pair all remain UNKNOWN under the common CPU limit.

Classify this exact pair as `no_verdict_delta`: it is neither inert nor a
verified helpful solve. Endpoint refinement-count differences are not progress
evidence in a CPU-limited run. Because the production scheduler already
expresses the required delayed intervention, do not implement a new
deferred-predicate queue from this case. Resume work at the generation-quality
gate on consumer-positive calibrated tasks.

## DR-018 — Target cross-loop candidate selection, not the consumer

Issue #148 added only `i<=99@N24` to the #147 delayed pair. The #147 matched
control remained UNKNOWN after 131 refinements; both oracle replicates reached
TRUE after four refinements with exact schema-10 replay, expected N20/N24
injection and zero rejection. This is a conditional causal solve and establishes
that the current PredicateCPA consumer can use the missing predicate.

Three blind live model draws emitted no `i<100`/`i<=99` candidate at N24 even
though every reasoning trace considered the outer-variable fact at the inner
loop. Classify this base case `consumer-positive, generator-output-negative`.
The next treatment may generically request enclosing-loop facts preserved
through inner loops, but must not name the known formula, node or witness.
Require the generated final JSON—not hidden reasoning—to contain the causal
predicate and reproduce the solve before any corpus or performance expansion.

## DR-019 — Compile proof failures into precision, and stop incomplete consumer gates

Issue #170 treats predicate discovery as compilation from the authoritative
ARGPath, CFA and proof artifacts into native, exact-location precision deltas.
The first pass transports taken-branch facts across a same-function scalar
frame and lowers them only as `PRECISION_ONLY`. A path-preservation certificate
records provenance and relevance; it is neither an all-path invariant nor an
entailment proof, so compiler output must not enter `ENTAILED` or interpolant
strengthening without a separate proof.

The C3 mechanism replay recovered the exact formula and head placement on four
of five frozen fixtures. The missing `nested9` fact is assignment-derived and
remains the separately scoped #172 gap. In #173, `hh2012-ex1b` established a
fixture-level consumer positive: stock was UNKNOWN twice and compiler-only was
TRUE twice with zero model calls. The complete four-arm C4 matrix is not an
accepted result: three frozen roots encountered native aborts, and the final
JVM report locates a SIGSEGV in MathSAT `msat_make_term` through
`FormulaManagerView.instantiate`. The preregistered recovery budget is
exhausted, so C4 remains stopped pending #174 and no C5 pass is promoted from
the partial matrix.
