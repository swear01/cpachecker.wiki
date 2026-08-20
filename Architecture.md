# Architecture

## Clean base

The clean branch is rooted at upstream CPAchecker `1848f9eb597ca99a170fd98af8aad716743a2bfe`. The legacy fork at `cf530884293dc7d7d8797a51ed077df016214a48` is read-only evidence. No merge or cherry-pick from that fork is part of the rewrite.

## Minimal vertical slice

```text
stock PredicateCPA refiner
  -> native feasibility check and refinement
  -> VGuideRefiner decorator (only when vguide.enable=true)
  -> vguide-context-v1 ContextPack
  -> fixed role-based AgentPortfolio
  -> CandidateProvider
  -> vguide-candidates-v1 strict parser
  -> loop-head / formula / variable validation
  -> active-precision replacement
  -> vguide-telemetry-v1 provenance
```

The only upstream integration point is `PredicateCPARefinerFactory`. With augmentation disabled the factory returns the original refiner object unchanged.

## Frozen clean-v1 contribution map

The inventory was taken from legacy commit `cf530884293dc7d7d8797a51ed077df016214a48` plus its preserved dirty research workspace. Concrete evidence included `src/.../predicate/vguide/`, `LLMConnector`, `VocabularyGuide`, the `config/vguide-experiment-*` matrix, `docs/vguided-cegar/`, and the STOP/positive-result ledger in `docs/plan.md`. The clean branch never executes or imports that workspace.

| Legacy area | Decision | Evidence and clean-v1 treatment |
|---|---|---|
| Structured CE/context | REWRITE | CE context was required by positive experiments; source-only prior was weaker. Versioned and bounded schema. |
| Per-loop-head contract | REWRITE | Core paper mechanism. Exact node IDs, strict scope and formula validation. |
| LLM client | REWRITE | Provider-neutral interface plus one explicit OpenAI-compatible adapter. No replay or fallback. |
| Native refinement context | REWRITE | The post-native precision delta is part of every request. |
| Prior CE accumulation | REWRITE | Bounded FIFO history, never raw unbounded logs. |
| Prior LLM predicate removal | REWRITE | Previous owned precision is subtracted before the next owned batch is installed. |
| Multi-agent portfolio | REWRITE | Fixed invariant, counterexample, and refinement roles. A failed role fails the round. |
| Leanstral comparison | PORT AS ADAPTER | Uses the same provider boundary and exact model ID; no model-specific verifier logic. |
| Stock-first / peel scheduling | WIKI-ONLY for clean-v1 | Positive historical evidence, but excluded from the minimal first rewrite pending isolated re-evaluation. |
| Adaptive/dual schedules and many config variants | DROP | Legacy experiment surface without a frozen clean-v1 claim. |
| Response replay/cache and frozen predicate loader | DROP | Not runtime paper logic; reproduction uses checksummed artifacts instead. |
| Source-only prior | DROP | Negative evidence relative to CE context. |
| Usefulness/shadow/NLA/termination hooks | WIKI-ONLY / DROP | Stopped or low-ceiling directions, not active paper scope. |
| Raw reports, logs and model responses | DROP FROM CODE | Artifacts are external and checksummed; narrative is in the Wiki. |

## Experimental transport parity

Prompt probes, A/B comparisons, and provider diagnostics must invoke the same Java
LLM adapter/client used by the verifier, either through a thin Java command-line
entry point or through the complete CPAchecker path. Independent Python or curl
HTTP clients are not valid experiment harnesses because their headers, request
construction, retry, cache, and error behavior can differ from production.

Issue #124 exposed this boundary: a temporary Python `urllib` probe was rejected
by the upstream Cloudflare layer with HTTP 403 because of its default User-Agent,
while a standalone invocation of the production Java client against the same
route returned HTTP 200. Both Python attempts are invalid and contain no model
inference evidence.

## Review boundaries

`src/.../predicate/vguide` owns orchestration, schemas and telemetry. Stock predicate classes remain authoritative for feasibility, native refinement, abstraction predicates and result reporting.
