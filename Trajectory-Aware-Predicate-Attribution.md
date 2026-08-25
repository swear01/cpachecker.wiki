# Trajectory-Aware Predicate Attribution

Status: active research line, tracked by [cpachecker#139](https://github.com/swear01/cpachecker/issues/139). Parent discrepancy question: [#101](https://github.com/swear01/cpachecker/issues/101). Consumer-capacity context: [#138](https://github.com/swear01/cpachecker/issues/138).

## Core research objective

Determine whether model-generated predicates provide verifier-usable marginal information beyond native CPAchecker interpolation and simple non-LLM generation, identify when and where that information changes the complete CEGAR trajectory, and then measure whether the mechanism occurs often enough to explain historical gains and improve the hard-case population without wrong verdicts or unacceptable cost.

This is an empirical question, not a presumption that LLM predicates help. The target claim has five levels:

1. **Consumer effect:** the existing sound PredicateCPA consumer can use an injected candidate.
2. **Candidate marginal utility:** a frozen generated candidate or group causally improves a task-level verifier endpoint relative to its removal.
3. **Mechanism:** the responsible refinement round, predicate family, interaction, consumer location, and later native refinements are explained.
4. **LLM-specific value:** the useful information is not obtained equally well by native precision or a simpler deterministic rule/reference generator.
5. **Generalization and net benefit:** the mechanism replicates across tasks/families and produces a clean population-level gain after generation, validation, injection, and solver costs.

Evidence at one level must not be promoted to a stronger level. In particular, one useful predicate is an existence proof, not a hard-set performance claim; a simple range predicate demonstrates consumer/candidate utility but does not by itself demonstrate unique LLM capability.

## Causal unit

The treatment is a frozen injection policy over a complete CEGAR trajectory, not an isolated formula interpreted as a standalone invariant.

A candidate is identified by task, recorded request/round, trigger refinement, normalized formula, validation result, target loop head, and semantic family. After injection, later counterexamples and native interpolants are allowed to diverge naturally. A predicate may contribute only after several native refinements or through interaction with other predicates.

The primary paired contrast is `all generated candidates` versus `remove the target group`. `candidate-only` is sufficiency evidence; failure of a candidate-only arm does not refute an interaction effect.

## End-to-end workflow

### 0. Freeze the question and provenance

- State the exact task-level hypothesis and endpoint before launch.
- Freeze source, property, CPAchecker commit, config, solver, machine model, trigger schedule, resource limits, prompt/request hashes, response cache, and output path.
- Use the original dynamic lifecycle. Do not substitute initial precision for late injection and call it equivalent.
- Separate verdict/refinement evidence from timing evidence; timing claims require the formal CPU-isolation protocol.

### 1. Reproduce stock and full policy

- Run stock with no VGuide injection.
- Replay the complete recorded candidate policy with no live model and no provider latency.
- Require the pre-injection trajectory and exact request hashes to match the frozen run.
- Stop if provenance, trigger point, verdict correctness, or replay identity differs.

### 2. Hierarchical causal attribution

Run the smallest useful hierarchy, stopping when a group is already shown irrelevant:

1. remove one recorded round/profile;
2. remove one loop-head consumer group;
3. remove one semantic family or solver-equivalent cluster;
4. remove one formula only inside an effective group;
5. run candidate-only and minimal-combination arms to separate sufficiency from interaction.

Never call a live model after an intervention changes the trajectory. A later uncached request is recorded as trajectory divergence, not silently filled.

### 3. Explain the trajectory

For each refinement, compare the CE fingerprint, loop-head visits, native interpolants, local/global precision before and after injection, injected predicates, next CE, abstraction/SMT cost, and final verdict.

Classify each effect as one of:

- `direct_new_solve` within the frozen resource bound;
- `convergence_effect` through interaction or escape from a repeated CE family;
- `local_progress` without a final solve;
- `speedup_only`;
- `injected_no_effect` or native redundancy;
- `harmful`;
- `backend_ceiling`;
- `not_attributable`.

### 4. Test simpler explanations

- Ablate consumer locations to find where a useful formula is actually consumed.
- Compare against native precision and solver-equivalent predicates at the same head.
- Run a deterministic rule/reference generator for the same fact.
- Reserve “LLM-specific contribution” for cases where the model recovers useful information that the simpler baselines do not recover comparably.

### 5. Replicate before generalizing

- Repeat the protocol on a second historical useful case, initially `bhmr2007`.
- Prefer a different predicate family or interaction pattern.
- Preserve negative replications instead of selecting a replacement task after seeing the outcome.

### 6. Explain old-versus-hard discrepancy

Select a small hard-218 panel by the successful stock failure/trajectory signature, not by benchmark name alone. Classify each task:

1. signature present, useful family absent: generation/context problem;
2. candidate generated but rejected: contract/validator problem;
3. candidate injected but removal has no delta: ineffective or native-redundant;
4. verifier-backed reference also has no delta: consumer/backend ceiling;
5. reference helps but generated candidate does not: candidate-quality problem;
6. generated candidate changes convergence but still times out: remaining budget/backend bottleneck.

### 7. Population-level performance only after mechanism evidence

Only after replication and hard-panel classification, preregister a clean paired population experiment with correct ground truth, formal CPU isolation, provider/transport accounting, 0-wrong gate, task-level attribution, and total cost including LLM latency. Do not infer general performance from the base case.

## Current calibrated base case: `nested9`

Frozen runtime `db031525020fb8d847c9e7450cc7305e82b27485` replayed the two original refinement-10 request hashes. Location arms used experimental filter commit `7b31e4c0b174158f9a75fb262fc89f7606b69e9f`. All arms matched the same pre-injection refinements 1–10; no live fallback was allowed.

| Arm | Injected local predicates | Outcome |
|---|---:|---|
| stock | 0 | UNKNOWN at the 300 s CPU limit, 15 refinements |
| full SAFE+BUG | 24 | TRUE, 10 refinements |
| SAFE only | 15 | TRUE, 12 refinements |
| BUG only | 15 | trajectory divergence at refinement 20 |
| full minus `k >= i` | 21 | trajectory divergence at refinement 20 |
| only `k >= i` | 3 | trajectory divergence at refinement 20 |
| only `i >= 0` | 3 | TRUE, 17 refinements |
| `i >= 0` + `k >= i` | 6 | TRUE, 17 refinements |

The `i >= 0` consumer-location lattice is complete. N52, N57, and N62 are respectively the outer `i`, middle `j`, and inner `k` loop heads.

| Allowed heads | Outcome | First post-injection distinction |
|---|---|---|
| N52+N57+N62 | TRUE, 17 refinements | no refinement 18 |
| each single head | trajectory divergence at refinement 20 | stock-shaped through refinement 20 |
| N52+N57 | trajectory divergence at refinement 20 | CE length changes at refinement 18 |
| N52+N62 | trajectory divergence at refinement 20 | stock-shaped through refinement 20 |
| N57+N62 | trajectory divergence at refinement 20 | CE length changes at refinement 20 |

All seven location arms have byte-identical native interpolants and abstraction-state sequences through refinements 10–17 after projecting out selected precision keys. Only the three-head broadcast eliminates the next abstract counterexample after native refinement 17. Therefore `{N52,N57,N62}` is the unique sufficient location set among the seven nonempty subsets under this frozen policy. N57 participates in both partial subsets that alter the later counterexample shape, but no one head is sufficient.

Current causal classifications:

- `i >= 0`: a bounded `direct_new_solve` candidate under the frozen broadcast injection policy. It is injected at refinement 10 and requires seven unchanged native refinements plus complementary local copies at all three nested-loop heads before TRUE. Location-level complementarity is established; LLM-specific value remains unproven.
- `k >= i`: an interaction-dependent `convergence_effect`. Removing it destroys the full set's immediate refinement-10 convergence, but it is not sufficient alone and does not improve the `i >= 0`-only refinement count.

This establishes levels 1–3 for one historical task and validates delayed, interaction-aware evaluation. The exact fact is also recoverable by a deterministic counted-loop rule, so it does not establish levels 4–5.

Local evidence: `/home/swear01/cpachecker-experiments/runs/issue139_trajectory_causality_20260824/RESULTS.md`.

## Replicated interaction base case: `bhmr2007`

The same frozen runtime and original refinement-10 SAFE/BUG request hashes reproduce a second dynamic case. Stock reaches UNKNOWN at the 300 s CPU limit after 16 refinements; full replay injects 10 deduplicated predicates at N38 and reaches TRUE at refinement 10. SAFE-only is sufficient; BUG-only diverges.

The complete five-formula SAFE single/leave-one-out lattice identifies a unique minimum-cardinality sufficient subset:

| SAFE treatment | Outcome |
|---|---|
| each formula alone | trajectory divergence at refinement 20 |
| remove `a+b=3*i` | trajectory divergence at refinement 20 |
| remove `i<=n` | trajectory divergence at refinement 20 |
| remove `i>=0`, `a>=0`, or `b>=0` | TRUE, refinement 10 |
| only `{a+b=3*i, i<=n}` | TRUE, refinement 10 |

This is a formula-interaction `direct_new_solve`: the conservation relation supplies `a+b=3*i`, while the loop bound connects it to the exit assertion `a+b=3*n`. Neither predicate is sufficient alone. The exact pair is also recoverable by deterministic affine-conservation and guard-closure rules, so this establishes another consumer/candidate mechanism but not LLM-specific value.

Local evidence: `/home/swear01/cpachecker-experiments/runs/issue139_bhmr2007_trajectory_causality_20260825/RESULTS.md`.

## Hard-218 schema-10 pilot and attribution

The frozen hard-218 manifest was screened without reading augmented outcomes beyond the preregistered eligibility fields. Eligible tasks are expected TRUE, Stock UNKNOWN with at least 15 parsed refinement rows, a repeated/increasing final-ten-state signature, and an Augmented timeout that reached the model hook and injected at least one predicate. Twenty-eight tasks across six array families passed. The frozen panel takes the lexicographically first task in each family:

1. `array-cav19/array_doub_access_init_const.yml`
2. `array-crafted/bAnd3.yml`
3. `array-examples/sorting_bubblesort_ground-1.yml`
4. `array-industry-pattern/array_of_struct_ptr_flag_init.yml`
5. `array-multidimensional/copy-2-u.yml`
6. `array-programs/copysome2-1.yml`

Panel SHA-256: `a9d8ac32c48292c2dc27d9496858c4935bf6e9b772de73ca901492186bac2c7c`. Local freeze: `/home/swear01/cpachecker-experiments/runs/issue139_hard218_signature_panel_20260825/panel.json`.

The initial pilot exposed [#140](https://github.com/swear01/cpachecker/issues/140): schema 9 and earlier stored a mutable `ARGReachedSet` as the alleged before state, then serialized it after native refinement and VGuide injection. Its `precision_local_before` already contained the eight injected candidates and equaled `precision_local_after`. The #138 count of 1,416/1,429 native-equivalent occurrences is therefore invalidated by self-comparison. Historical `precision_*_before` fields do not support native-overlap or before/after attribution.

Runtime `2ceb36fd3e41106253cc038ce9e6dc09ad298f6c` adds only the schema-10 immutable pre-refinement snapshot to the historical hard-task base. Exact fail-closed replay on `array_doub_access_init_const` produced:

| Arm | Injected | Outcome |
|---|---:|---|
| Stock | 0 | UNKNOWN, 103 refinements |
| empty VGuide lifecycle | 0 | UNKNOWN, 103 refinements |
| full SAFE+BUG | 8 | UNKNOWN, 47 refinements |
| SAFE only | 4 | UNKNOWN, 47 refinements |
| BUG only | 6 | UNKNOWN, 63 refinements |

Stock and Empty have identical metric and alpha-normalized counterexample trajectories. Full and SAFE also match exactly. Thus predicate content, not merely enabling the VGuide lifecycle, causes immediate and reproducible `local_progress`; it still does not solve the task.

The generated SAFE predicates were `i <= 100000` and `i < 100000` at N26, plus `i <= 200000` and `i < 200000` at N33. Head ablation and clean replication showed that the N26 pair alone reproduces the complete 47-refinement SAFE effect. N33 alone inserts one repeated CE and then exactly resumes the 103-row Empty trajectory.

Formula splitting showed that either N26 formula alone produces the same 63-refinement trajectory as BUG-only. The pair first diverges from either single at refinement 3 and produces the stronger 47-refinement ladder. Because signed `i < 100000` semantically implies `i <= 100000`, exposing both as separate abstraction predicates adds no new invariant information but does change PredicateCPA's basis and trajectory. This is consumer-mechanism evidence, not LLM-specific semantic evidence.

The task initializes `a[2*i]` and `a[2*i+1]` in one loop and later proves `a[i] >= 0`. Scalar thresholds reorganize the unrolling ladder but do not express this cross-loop array-content fact. Timing remains excluded from all of these mechanism runs.

The selected-index reference gate first exposed [#143](https://github.com/swear01/cpachecker/issues/143): `ArrayTermTranslator` created `__ADDRESS_OF_main::a`, then the generic scope validator rejected it. [PR #144](https://github.com/swear01/cpachecker/pull/144) now admits only heap/address variables extracted from the trace template for translated array candidates. The exact historical replay preflight then injected both N33 references with zero rejection.

Four frozen 300 s arms tested `a[i]=0`, `a[i]>=0`, their pair, and that pair combined with the replicated N26 scalar driver:

| Treatment | Injected | Outcome |
|---|---:|---|
| N33 `a[i]=0` | 1 | UNKNOWN, 105 refinement rows |
| N33 `a[i]>=0` | 1 | UNKNOWN, 104 refinement rows |
| N33 array pair | 2 | UNKNOWN, 104 refinement rows |
| N26 scalar + N33 array pairs | 4 | UNKNOWN, 47 refinement rows |

Every predicate remained in final local precision, and N33 occurred in every recorded CE row. The array-only arms first diverged from Empty at refinement 2, so the consumer is not inert, but none improved the verdict. `array_ge` and the array pair have identical full metric and CE trajectories. More decisively, N26+array is exactly metric- and alpha-normalized-CE-identical to N26-only across all 47 rows. The selected-index array pair is therefore conditionally a causal no-op once the scalar driver is present.

This rejects the simple explanation that the hard task fails only because generation omitted a correct selected-index predicate. The remaining limitation is consumer/expressiveness: a local `a[i]` abstraction dimension at the second loop head does not summarize the unbounded writes of the first loop. Quantified or cross-loop array reasoning is outside the current contract and is not added speculatively.

Local evidence: `/home/swear01/cpachecker-experiments/runs/issue139_hard218_schema10_causality_20260825/RESULTS.md`.

## Hard-218 mechanism-complete source census

Issue #145 screened the frozen 218-task manifest and source files without
reading Augmented outcomes, generated candidates, prompts or replay responses.
All source hashes matched the manifest. A post-close wider-corpus audit fixed
the shared AST sibling-loop stack and required an actual comparison for the
explicit-bounded-loop gate. The latter changed per-task feature fields but not
eligibility or the stop decision. The final source-only census is
`408303710382186e88840b749539a9c77031fb99c37ff00993a22a597f5273d2`.

The nested-loop screen deliberately separates superficial loop shape from the
actual `nested9` proof mechanism. Ten tasks have entry-function nested integer
loops with zero-initialized, unit-increment induction chains: all eight
`array-multidimensional` tasks and `array20_pattern`/`array22_pattern`. None has
a scalar property relating the induction variables or loop bound. Eight need
array-content reasoning; two assert an array-derived aggregate unrelated to a
counter/bound relation. They are partial structural matches, not valid tests of
the causal `i >= 0` mechanism.

The affine screen found no task with one explicit bounded loop, at least two
constant-delta non-counter updates, and a common conserved linear form tied to
the property. The 13 coarse syntax hits reduce to conditional counters in
separate array loops, conditional tensor indices, or increments in separate
controller paths.

Both mechanism-complete strata are therefore empty. The preregistered stop rule
applies: no reference pilot, generated replay or additional array-panel run was
launched. The old-versus-hard discrepancy is upstream of candidate quality in
this population: hard-218 does not contain the theorem shapes solved by the two
calibrated predicates. Local evidence:
`/home/swear01/cpachecker-experiments/runs/issue145_structure_matched_census_20260825/RESULTS.md`.

## Wider-corpus matched-mechanism result

Issue #146 applied the same source-only gates to 245 safe integer-loop tasks
across twelve benchmark families. Before any runtime outcome was read, it froze
12 affine and 10 nested complete matches. The source census SHA-256 is
`7b4ec6ad2da35977e873c7db9279ef34b02081fc4949ef409bdf24d04dbfdfd8`.
The complete 22-task Stock screen produced 10 TRUE, six explicit UNKNOWN and
six forced-timeout-incomplete records, with zero wrong verdicts. Its SHA-256 is
`205b1dd2f21d54aaf3945503e74a03ea2215ee5619297d4f3fd7e2107cd3f034`.

The lexicographically first affine Stock-UNKNOWN task,
`cggmp2005_variant`, provides a new direct capability base case under runtime
`05d4ce68ccc9305b5d646511b034686251a944bb`:

| Arm | Injected at N36 | Outcome |
|---|---:|---|
| Stock | 0 | UNKNOWN, 33 refinements |
| structured empty | 0 | UNKNOWN, 33 refinements |
| source-derived pair | 2 | TRUE, 2 refinements |
| `lo + 2*mid = hi` only | 1 | TRUE, 3 refinements |
| `mid >= 0` only | 1 | UNKNOWN, 34 refinements |

The equality is initialized by `lo=0, hi=2*mid` and preserved by
`lo'=lo+1, mid'=mid-1, hi'=hi-1`; at loop exit it connects `mid=0` to
`lo=hi`. It is injected at refinement 1 and reaches TRUE only after two later
native refinements, so this is delayed trajectory utility rather than an
instant invariant check. The bound is not the causal component.

Only after this reference solve, ten frozen historical responses were opened.
They contain 18 unique predicates and propose `mid >= 0` nine times, but never
the preserved equality. The historical gate-off run injected 41 predicates
over five rounds and remained UNKNOWN; gate-on injected 26 over three rounds
and also remained UNKNOWN. For this task, the observed failure is candidate
quality: the consumer can solve from the right affine predicate, while the
frozen model output does not contain it. The useful fact is also obtainable by
a deterministic affine rule, so this establishes evidence levels 1–3 but not
LLM-specific value or population benefit.

The first nested Stock-UNKNOWN task, `hh2012-ex1b`, initially exposed a
measurement defect rather than a predicate result: at refinement 1,
`i<=100@N20` was injected, while `j<=100@N24` was rejected as
`head_not_on_trace`. Issue [#147](https://github.com/swear01/cpachecker/issues/147)
resolved that defect without a production change by using the existing
`every_n` schedule at refinements 1 and 3:

| Arm | Injected at refinements 1, 3 | Outcome |
|---|---:|---|
| structured empty | `[0, 0]` | UNKNOWN, 135 refinements |
| `i<=100@N20` only | `[1, 0]` | UNKNOWN, 128 refinements |
| delayed `j<=100@N24` only | `[0, 1]` | UNKNOWN, 99 refinements |
| complete pair | `[1, 1]` | UNKNOWN, 131 refinements |

All four arms used exact trajectory-specific replay hashes and had zero
candidate rejections. The complete pair first diverges from the `i`-only arm
in both refinement metrics and alpha-normalized counterexamples at refinement
4, immediately after the N24 injection; `j`-only also diverges from empty in
the refinement-4 counterexample. The delayed predicate is therefore accepted
and causally trajectory-changing, but this exact pair produces no verdict
delta. Classify it `no_verdict_delta`, not `injected_no_effect`, and do not
interpret endpoint refinement counts under the shared CPU limit as progress.
The existing scheduler is sufficient for this intervention, so this case does
not justify a production deferred-predicate queue.

Issue [#148](https://github.com/swear01/cpachecker/issues/148) then isolated
the missing cross-loop component. A blind production-Java prompt exposed the
source and the N20/N24 source-loop mapping but no known predicate,
counterexample relation, witness, solver result, or preservation hint. Three
live `deepseek-v4-pro` draws produced zero final candidates equivalent to
`i<100` or `i<=99` at N24. All three reasoning traces nevertheless recognized
that `i` remains constrained inside the inner loop, then localized final `i`
predicates to N20 and `j` predicates to N24.

The matched oracle changed only the refinement-3 SAFE response by adding
`i<=99@N24` beside `j<=100@N24`; refinement 1 remained `i<=100@N20`. Under
the same runtime, schedule, request hashes and CPU limit, the #147 pair was
UNKNOWN after 131 refinements, while two oracle replicates both reached TRUE
after four refinements with exact injection heads `[[N20], [N24, N24]]` and
zero rejection. This establishes a conditional causal solve: the consumer can
exploit the cross-loop outer bound at the inner head, but blind final-candidate
selection omitted it. Classify the case **consumer-positive,
generator-output-negative**, not an LLM solve or population-performance result.

Stage-3 result SHA-256:
`5fc33397b24ea6223795de2c06e0bf945f8805b94bb379212e405a4694d03d1e`.
Local evidence:
`/home/swear01/cpachecker-experiments/runs/issue146_wider_corpus_mechanism_census_20260825/`.
Issue #147 result SHA-256:
`66aac582efd7b88be86963c374323f8566f31703cf014d1c146ad8ddd2bf52de`.
Local evidence:
`/home/swear01/cpachecker-experiments/runs/issue147_delayed_loop_head_20260825/`.
Issue #148 result SHA-256:
`57481a7bb2354be7ebd91df7e997cbf4943bbc5ce9b106ae13f16cc05e83c382`.
Local evidence:
`/home/swear01/cpachecker-experiments/runs/issue148_blind_hh2012_llm_20260826/`.

## Current execution order

1. Keep the selected-index array lattice and hard-218 complete-match census closed; do not substitute array-only partial matches.
2. Treat `cggmp2005_variant` as a third calibrated consumer/mechanism base case, with `lo+2*mid=hi` as the causal component and the frozen generated output as a candidate-quality negative.
3. Keep the #147 two-bound result as verdict-neutral, but calibrate `hh2012-ex1b` with the #148 causal cross-loop addition `i<=99@N24`.
4. Test an answer-free generation cue that asks for enclosing-loop facts preserved through inner loops; a final N24 candidate and replicated consumer solve are required, while naming `i<=99`, N24, or the known witness is forbidden.
5. Replicate only mechanisms that survive deterministic-rule comparison, and test population performance only after a generated candidate—not only a manual rule/reference—produces a replicated solve gain.

## Stop conditions

- any wrong verdict or use of a model predicate as an unverified assumption;
- unreconstructable provenance or a different injection lifecycle presented as equivalent;
- request mismatch before the intended intervention;
- live-provider substitution after trajectory divergence;
- reference predicate fails the unchanged consumer capacity gate;
- formal timing run without required isolation/load evidence;
- population-level or LLM-specific claim before its corresponding evidence level is complete.
