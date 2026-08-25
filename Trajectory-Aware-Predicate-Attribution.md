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

Frozen runtime `db031525020fb8d847c9e7450cc7305e82b27485` replayed the two original refinement-10 request hashes. All arms matched the same pre-injection refinements 1–10; no live fallback was allowed.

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

Current causal classifications:

- `i >= 0`: a bounded `direct_new_solve` candidate under the frozen broadcast injection policy. It is injected at refinement 10 and requires seven later native refinements before TRUE. Location-level complementarity and LLM-specific value remain unproven.
- `k >= i`: an interaction-dependent `convergence_effect`. Removing it destroys the full set's immediate refinement-10 convergence, but it is not sufficient alone and does not improve the `i >= 0`-only refinement count.

This establishes levels 1–2 for one historical task and validates delayed, interaction-aware evaluation. It does not establish levels 4–5.

Local evidence: `/home/swear01/cpachecker-experiments/runs/issue139_trajectory_causality_20260824/RESULTS.md`.

## Current execution order

1. `nested9` location ablation for `i >= 0` over N52/N57/N62.
2. Inspect the first changed CE/precision transition and later native refinements.
3. Compare `i >= 0` against native precision and a deterministic loop-counter/range rule.
4. Replicate the frozen dynamic protocol on `bhmr2007`.
5. Freeze a small hard-218 follow-up panel by the resulting failure signature.

## Stop conditions

- any wrong verdict or use of a model predicate as an unverified assumption;
- unreconstructable provenance or a different injection lifecycle presented as equivalent;
- request mismatch before the intended intervention;
- live-provider substitution after trajectory divergence;
- reference predicate fails the unchanged consumer capacity gate;
- formal timing run without required isolation/load evidence;
- population-level or LLM-specific claim before its corresponding evidence level is complete.
