# Hard-Case Dataset

Hard cases are derived only from the clean stock baseline, never selected using augmented outcomes.

- **Hard-Solved:** stock result is correct and CPU time is greater than 200 seconds.
- **Stock-Unsolved:** for dataset v2, both stock repetitions are UNKNOWN, timeout, or out-of-memory; verifier and infrastructure failures are separate strata.
- **Wrong:** quarantined and investigated; never included as ordinary unsolved data.

## Exploration clearance versus final confirmation

Dataset exploration does not require the entire host to be idle. It requires
no competing CPAchecker/BenchExec experiment and enough physical P-core
capacity for the assigned `N1/c4` or `N2/c4` run. Foreign load is recorded but
is not itself a pre-launch veto. A reboot preserves structurally complete
rows; only incomplete work is retried.

Relaxed-clearance rows remain exploratory until the existing row validator and
a final strict audit accept them for paper/runtime claims. Errors,
infrastructure failures and wrong verdicts remain quarantined. This operational
distinction does not allow augmented outcomes to select the dataset or weaken
the primary hard-case classifier.

Generic recovery evidence contains authenticated absolute process/result
identities and cannot be made valid by copying its output root. Continue from
the original authenticated root or create an explicitly separate screen.

The machine-readable outputs are `results.csv`, `hard-over-200s.csv`, `unsolved.csv`, `summary.json`, and the full task manifest with source hashes. Dataset construction must pin the baseline result hash, code revision, task revision and this Wiki revision.

Official competition witness validation is supplemental evidence. It is not a dataset-acceptance gate because its validator templates and resource limits answer the competition question, not this study's fixed-stock difficulty question. Ground-truth disagreement in a stock run still enters the wrong-result quarantine.

Selection and development/validation/held-out splits are performed after stock measurement and before augmented evaluation. Baseline v1 remains authoritative unless the project owner separately registers and approves a future rebaseline.

## Dataset-v2 strict outcome rule

Dataset v2 admits a stock-unsolved task only when both repetitions are timeout, out-of-memory, or UNKNOWN analysis outcomes. Verifier errors, exceptions, segmentation faults and other non-analysis failures enter `verifier_failure_quarantine`; missing harness or manifest results remain `infrastructure_failure`. Mixed and wrong results retain their existing quarantines. The frozen v1 release and its counts are unchanged.

The preregistered cap-8 universe contains 729 tasks and hashes to `f26d97455aaf90466a2da5e8c89a80a1ef32cee74c032cbae212c6cf624f9853`. The outcome-independent license audit retains 700 tasks (`e867aa7d...`). Subtracting the record-identical audited 380-task v1 manifest (`4f014fa7...`) produces 320 new SV-Benchmarks tasks, hash `6b5b997c424c8649d9492a84caae1b486b6936e2e843a1d43a22944cae39ac3c`. Derived manifests remove the parent's aggregate audit counts and instead carry an explicit `parent_license_audit` reference to `e867aa7d...`; per-task license evidence remains intact.

Sharding groups by `(family, seed_class, expected_verdict)`, processes larger strata first, orders tasks by SHA-256 and assigns each task to the lexicographically least host count for stratum, family, seed, verdict, total and fixed host order. The executable validator recomputes this assignment and rejects overlap, omission or changed task records.

| Original r3 host | Tasks | Manifest SHA-256 |
|---|---:|---|
| Athena | 107 | `5b0224af541b371fd8f882cf71099b774fdd33dc3187cf6dca31cc3c8ca55cef` |
| Cthulhu | 107 | `40bda9c755c88d9b617269aaa6e1c66ceea07fb818e0741f8a1f960536bd6d4b` |
| Valkyrie | 106 | `64f25378a401f1936fc836b5901c96d304f9c654f5c9d4cf17327e086463930d` |

Cthulhu remained occupied by six unrelated 95–96% CPU jobs that had already
run for 41–53 days. No Cthulhu measurement launched. Without using any
Phase-A outcome as an input, r4 applies the same stratified assignment
algorithm only to the frozen 107-task Cthulhu manifest with fixed target order
`(athena, valkyrie)`.

| r4 reroute host | Additional tasks | Manifest SHA-256 |
|---|---:|---|
| Athena | 53 | `477374a2bbab9fd8559e1945e6781b5484e26afec7808266332423c1db9cddd6` |
| Valkyrie | 54 | `6c5e9d46d83f9cb644cc37d9651511102cc27ce539bed7024e8b14f1698aae29` |

The original Valkyrie 106-task shard and its 54-task r4 reroute completed,
producing 91 and 45 survivors. Athena rebooted after 24/107 and 57/107 rows in
two attempts at its original shard; both partial measurements are excluded,
and the 53-task r4 Athena reroute was not launched there. r5 therefore merges
the frozen Athena 107-task and 53-task manifests in parent order, without
reading either partial result:

| r5 recovery host | Tasks | Manifest SHA-256 | Status |
|---|---:|---|---|
| Valkyrie | 160 | `59681ac7dbbf177ae6a4ce3cfd3bd5e5b45d57658c1d6ed467c74e1cd4f60f04` | accepted: 134 survivors |

Thus all 320 source tasks remain covered exactly once by three final
Valkyrie packages: accepted original 106, accepted reroute 54, and accepted
recovery 160. They yield 270 survivors total. The executable validators reject
overlap, omission, changed rows, order or provenance. See
[Results](Results#hard-case-dataset-v2-phase-a-discovery-complete)
for accepted and partial evidence hashes.

Phase A runs each task once with stock `svcomp27`, 120 CPU seconds, 130 hard-CPU seconds, 140 wall seconds, 15 GB and four cores. It fails closed if CPU or wall metrics are absent or unparsable. UNKNOWN survives only when BenchExec explicitly reports `unknown` as its status or category; an unrecognized fallback enters verifier-failure quarantine. It emits the five strata plus a hashed survivor manifest. Each survivor's two later 900-second stock repetitions remain on its Phase-A host. No augmented result participates in difference, shard or survivor selection.

Each host records a ten-second idle preflight and before/after screen snapshots. Package thermal-throttle and kernel `pswpin`/`pswpout` deltas are retained as provenance warnings but do not reject a shard. Cross-host snapshots and missing, non-integer or decreasing counters remain fail-closed; the failure path still emits the final machine snapshot and artifact manifest.

## Dataset-v2 Phase-B formal freeze

r6 authenticates the three accepted Phase-A evidence sets and merges their
270 survivors in original parent order; no augmented outcome participates.
The Valkyrie-only formal manifest is
`e8aed1d26a0920bfef4964d495d86b69bbad666efb8d72e87462f297ca243855`.
Its self-contained package has artifact-manifest SHA-256
`a20797345df1bef6d5be5356906ee106b75b374b0d6cd2adfbc56cc5c3e65fef`
and aggregate
`6c4592e158e037179d431f161c87cb494c7a22b00a9774d689ebe9b94b58f14c`.
Code `45398816634b556c6280b29a4cdf72762347afb9` freezes the runner for two
sequential 900 s CPU / 910 s hard-CPU / 920 s wall repetitions. The preregistration release
`hard-case-dataset-v2-formal-prereg-r6-20260727` was published and remotely
verified before formal execution; its deterministic archive SHA-256 is
`e0a5421ff9cdc5147ce035e3df4dfbff201925ed4781ee712c8d7e8ef02ea590`.
Formal execution remains pending. The first r6 launch was rejected before
output initialization: Bash interpreted unbraced positional parameters
`$10`–`$15` as `$1` plus a digit, so no BenchExec process or formal task
started. Code `16253c29cc6566c67c5acee9149d34c2493a0f0c` corrects those references
without changing any frozen input, limit, repetition or acceptance rule. The corrected r7 preregistration release
`hard-case-dataset-v2-formal-prereg-r7-20260727` was published and remotely
verified before retry; archive SHA-256
`64fdf34992b5cec6577d425eb98d4a51a2775705ed52493377de437b1520854d`.
The first corrected execution attempt started two tasks, then was intentionally
stopped and rejected because startup/process provenance showed a persistent
unrelated process on the experimental P-cores. Its XML is marked incomplete;
neither started task completed, so it contains no reusable outcome. Code
`558e54c5da5982db46ffb8fbca4704f4b6e03f21` implements the r8 monitor and
recovery format. One foreign process must consume at least 50% of one CPU
equivalent on P-core logical CPUs for 10 consecutive seconds before the
interval is contention. Only active cases are tainted; complete untainted rows
survive, exactly the tainted or incomplete cases are rerun, and repetition
plans plus per-row provenance authenticate the merge. r8 preregistration
release `hard-case-dataset-v2-formal-prereg-r8-20260728` is published and
remotely verified; archive SHA-256 is
`c22881383c54d1d29b1af0215fdf49312393ce92606a801b18747b60f16f79fb`.
Attempt 2 completed repetition 1: primary XML has 270 complete rows, the taint
set contains 18 tasks, and the exact 18-task replacement completed with zero
replacement taints. During repetition 2, the load monitor's first `/proc`
parent scan failed to catch `ProcessLookupError` when a process disappeared.
The monitor ended at 2026-07-29 06:27:24 +08 with 3,464 valid samples and zero
offenders; BenchExec continued until the run was stopped fail-closed. The
preserved XML has 17 complete rows, but only 13 intervals have full monitoring
coverage. No repetition-2 row is accepted yet. Failure capture contains 146
files with aggregate
`5d36fc0fe6a867ec93b8bb437ede510c26279e66029de22dd68625ed8eacdf2c`.
R9 must stop BenchExec promptly on monitor death, authenticate only fully
covered rows, and repair the frozen summarizer's exact generated-definition
path anchor before it may reuse repetition 1 or construct repetition 2
replacements.

### Phase-B recovery r9 preregistration

Branch `research/hard-case-dataset-v2-phase-b-r9-monitor-recovery-20260729` at `4cbe5478810fa3ccba8d4f11d251d4b7f383243c` implements the exact recovery. It authenticates the complete 146-file failure manifest and full directory topology, rejects extra empty directories, symlinks and special nodes, and copies the sealed r8 tree before any derived recovery artifact. The authentic `../../../../sv-benchmarks` result spelling is accepted only through its exact result-file-relative representation.

The saved repetition-1 primary, 18-task taint and clean replacement produce a regenerated path-bound 270-row plan without rerunning a task. Repetition 2 accepts only the 13 completed intervals wholly covered by the 3,464-sample zero-offender monitor and marks the other 257 tasks `missing_load_monitor_coverage` or incomplete. The replacement definition is therefore exactly 257 tasks.

The `/proc` race now catches `ProcessLookupError`. A watchdog binds the launcher PID to the exact named systemd scope and authenticated cgroup-v2 path. If the monitor dies, it stops the scope and directly terminates every remaining recursive cgroup member through TERM/KILL until `populated=0`; `setsid()` descendants cannot escape, and unrelated processes remain untouched. Authentication failure never signals an unverified scope. Full tests pass 53 with two environment-gated skips; frozen read-only validation reproduces 270 / 13 / 257 and preserves the tree.

Release `hard-case-dataset-v2-formal-prereg-r9-20260729` (ID `361442351`) is published as an immutable prerelease. Its annotated tag object `0af0756b7ea4e20c85c1e240fb21eb8e23e4c124` targets the reviewed code, archive SHA-256 is `317ea4084bf575aecc84a0b14801e81d967991477dd97ac016e9f390a6e42caf`, and outer checksums hash to `b54675ca3d594bfa5d1878c113e7ed43ae5b00ea3cae94d206f19da412fb1f37`. Independent draft and fresh postpublication audits passed, including the extracted 53-test suite and live 270 / 13 / 257 validation. The exact recovery invocation started on Valkyrie at 2026-07-29 08:24:31 Asia/Taipei as systemd invocation `38ed8db4eb664911867d75897360abb6`.

At 14:43 +08 another user sustained high CPU use on the formal P-cores, so the run was paused under the agreed per-case policy by signalling only the authenticated monitor PID. The watchdog stopped its named BenchExec scope; no matching benchmark or CPAchecker process survives and the foreign processes were not signalled. The failure tree has 207 files and verified aggregate `1e29c7f7a79f5e930529c4bd958f3dcf34dbd5e1c93a6d6dfbc6651b44126f7a`.

Frozen r9 cannot classify that tree because BenchExec closed the root XML with `error="interrupted"` while the frozen partial parser accepts only `error="incomplete"`. Sealed forensic audit `/var/tmp/cap8-r9-valkyrie-pause-forensic-audit-20260729.m3YBcy` therefore rejects a frozen-r9 reuse claim; seal SHA-256 is `5b2ac7be436f193915b7a860ef515797ae6a54d347378e28722cc34e47ff6a2b`. A diagnostic-only three-line parser change derives 257 rows = 67 untainted complete + 190 pending/tainted (182 incomplete and eight contention overlaps), but those sets are not accepted data yet. The next reviewed release must authenticate the exact raw interrupted replacement as a partial shard, persist its result/log/monitor hashes, and add only its untainted complete rows to the repetition plan without pruning or synthesizing XML.

## Baseline-v1 `r4` candidates

The corrected `r4` postprocessing yields:

- 13 Hard-Solved candidates, all stock-correct and above 200 CPU seconds;
- 265 Stock-Unsolved candidates: 249 timeouts and 16 other verifier/resource errors;
- one explained stock false positive, `c/verifythis/duplets.yml`, held only in the wrong-result audit and excluded from both strata.

Official witness validation confirmed two of the 13 Hard-Solved candidates under the stricter competition-validator templates and limits. The other 11 are not rejected for the research dataset on that basis. The complete candidate CSV files are in the `r4` validation-audit archive linked from [Results](Results); do not reconstruct a dataset from the original pre-fix `r4/summary` directory.

## Dataset-v1 preregistration

The final stock classification uses:

- frozen stock CPAchecker `1848f9eb597ca99a170fd98af8aad716743a2bfe`;
- frozen `sv-benchmarks` `9cf9198156e4c8a6c517e474770158e1bb0b566d`;
- stock `config/svcomp27.properties`, 900 CPU seconds, 15 GB and four cores per run;
- two independent repetitions, run as two simultaneous four-core jobs on the eight physical P-cores;
- `stable_hard_solved` only when both verdicts are correct and median CPU time is greater than 200 seconds;
- `stable_unsolved` only when both results are neither correct nor wrong;
- disagreement as `mixed`, and any wrong verdict as `wrong_quarantine`.
- missing harness or manifest results as `infrastructure_failure`, excluded from both research strata.

The frozen 391-task candidate screen contains 363 `sv-benchmarks`, 12 ESBMC, 14 SeaHorn and 2 CBMC tasks across 68 source/family groups. Of the 363 SV tasks, 278 come from baseline-v1 `r4`; 85 new tasks are a deterministic family/verdict/difficulty-stratum sample from the official CPAchecker-only SV-COMP 2026 measurements. The 28 external tasks are deterministic family/verdict samples and retain original source, ground-truth, repository revision and license provenance.

External compatibility is intentionally conservative: a task needs property-compatible binary ground truth, exactly one C source, a lexical loop and an explicit `reach_error` or `__VERIFIER_error` call. Generic failing CBMC/ESBMC descriptors are excluded because their failure may belong to another checked property; successful descriptors and SeaHorn's assertion-specific results are retained. Code2Inv and Verify-C-Common are inventoried but excluded because their checked-out revisions provide no distributable license; Ultimate examples are excluded from v1 because provenance, per-file licensing and duplicate normalization were not resolved before the freeze. No VGuide or other augmented result participates in candidate selection.

The manifest hash is `c6d914c113c1e7e5f66f1b76b3f3fab4d111b936b12c24a8a1a83bdff926803b`. Development, validation and held-out assignments are deterministic hashes of `source:family`; no family can cross splits.

CEGAR eligibility is measured only after the hard-portfolio set is frozen. The matched PredicateCPA configuration uses a local deterministic provider that returns zero candidates, so it cannot augment precision. Because PredicateCPA is single-threaded, the probe runs eight simultaneous one-core jobs on the eight physical P-cores. Instrumentation records whether a native spurious-counterexample refinement reached the hook and whether that counterexample path visited a loop head. At least one such event is `cegar_eligible`; no refinement event is `structurally_unreachable`; a hook event without a loop-head visit and missing telemetry are reported separately.

The executable preregistration is CPAchecker commit `a18733483c9b6144072360b0ca46d3786b7a66a6`; the single-threaded probe allocation correction is commit `a654149ffc05ae8dc9658e225df0eb006b70e215`.

## Dataset-v1 final publication

The preregistered 391-task screen remains immutable provenance. A stricter publication audit, performed without consulting any stock or augmented outcome, found 11 official source files with neither an inline license statement nor a same-directory license file at the pinned revision. They remain in the raw screen evidence but are quarantined from the paper dataset. The audited 380-task manifest contains hashed license evidence for every included task.

| Repeated stock classification | Paper-eligible tasks |
|---|---:|
| Stable hard-solved | 17 |
| Stable stock-unsolved | 324 |
| Stable solved-fast | 35 |
| Mixed | 1 |
| Wrong quarantine | 3 |
| Total | 380 |

The final hard portfolio contains 341 tasks: 332 from SV-Benchmarks, seven from ESBMC and two from SeaHorn. Its family-hashed splits are 290 development, 39 validation and 12 held-out tasks. No `(source, family)` group crosses a split.

The no-candidate PredicateCPA probe completed the full 351-task preregistered screen-hard census before the license-only filter. That census has 300 CEGAR-eligible, 40 no-event, nine hook-without-loop-head and two infrastructure-failure tasks. The paper view is:

| Probe classification | Paper-hard tasks |
|---|---:|
| CEGAR eligible | 293 |
| Structurally unreachable within the frozen probe | 39 |
| Hook reached without a loop-head visit | 7 |
| Infrastructure failure before telemetry | 2 |
| Total | 341 |

The two infrastructure failures exhausted the fixed 10 GB Java heap before refinement telemetry could be initialized: one while computing loop structure for `btor2c-lazyMod.unsafe_ridecore_array.yml`, and one while constructing the CFA for `psyco_cev_2.yml`. They are not silently folded into the no-event census.

### Frozen identifiers

- measurement code: `a654149ffc05ae8dc9658e225df0eb006b70e215`;
- publication and license-audit code: `0fafda6f835850671bf29635dea5117cfa90e805`;
- original 391-task screen manifest: `c6d914c113c1e7e5f66f1b76b3f3fab4d111b936b12c24a8a1a83bdff926803b`;
- license-audited 380-task manifest: `4f014fa7f6f06158f385cd296b15636780ad46d0da8014b888430377adee4bb2`;
- 341-task paper hard portfolio: `f230669756cd949177b1982e753631ac214fee4c8fce30936be808cf047b8283`;
- stock `svcomp27` configuration closure: `90c8da6caef2a934cf7316fb5a591bae58b243a18e6772089453b9c755cc441b`;
- consolidated CEGAR evidence aggregate: `094cf282850571912e586c81684c30e8a6a0c4f1dab6b2666f21c512082cd4dc`.

The compact dataset, both complete stock repetitions, all original probe shards, all 349 retrieved telemetry files, license notices and SHA-256 manifests are published in the [hard-case dataset v1 release](https://github.com/swear01/cpachecker/releases/tag/hard-case-dataset-v1-20260727).

### Claim boundary

`stock_unsolved` is conditional on the frozen stock portfolio and resource limit; it does not mean semantically unsolvable. `structurally_unreachable` means no qualifying native refinement event occurred within the frozen probe, not that such an event is impossible under other resources. BenchExec reported host thermal throttling and system swapping, so timing and event reachability are specific to the disclosed host state. The final paper dataset is suitable for the registered VGuide comparisons, not for an unqualified claim about all CPAchecker programs or an official SV-COMP score.

## Dataset-v2 cap-16 incremental preregistration

Before any cap-16 measurement, the official-family cap is increased from 8 to
16 with every other frozen inventory and ordering rule unchanged. The raw
cap-16 manifest has 988 tasks; the outcome-independent license audit removes
34 and retains 954. Subtracting the complete license-clean cap-8 700-task
manifest yields 254 previously unscreened SV-Benchmarks tasks from 22 families:
170 expected true and 84 expected false; 204 are unsolved seeds and 50 are
hard-solved seeds. No external, stock-result, VGuide or LLM outcome is an input
to this derivation.

Cthulhu had zero safe P-core capacity in the pre-measurement readiness snapshot
because of persistent foreign load. The preregistered assignment is therefore a
single Athena manifest containing all 254 tasks; the host decision precedes and
is independent of every cap-16 outcome. Athena uses physical P-cores
`0,2,4,6,8,10,12,14`, two four-core slots, and the existing strict Phase-A
classification. The screen is fixed at 120/130/140 seconds CPU/hard-CPU/wall.
Completed untainted cases survive interruption or later contention; only
incomplete or contention-overlapping active cases enter authenticated
replacement definitions, and a final hashed screen plan binds each accepted
row to its source result.

| Frozen cap-16 identifier | SHA-256 / value |
|---|---|
| Code | `ca1528b591ee2c30cb84bb4ed098ddf172834759` |
| Raw 988-task manifest | `68aec5cee4b23833cd967bf8fdd91c9f51aa4d0706fc6aac9ae64ee211bc2152` |
| License-audited 954-task manifest | `53c724adc5bbaecdc77b8ceb29989a39496b0da8b535a973f6d5e1327a3960ae` |
| Incremental 254-task manifest | `490f2337d68fba626f34eed05abb64c772c752289bab31689b354240d2146876` |
| Athena-only 254-task manifest | `16e5f9ff04ed08ef9c29d8674021c11de3eed87b9da6a8c1e2ef68c6847ec0bb` |
| Preregistration Wiki | `95a3385a85984fbd486357f8a9ebb6bc80a33f05` |
| Release | `hard-case-dataset-v2-cap16-prereg-r2-20260728` |
| Deterministic archive | `8b6bdf7fed66e14fad9171c228e5de8b4b512658a43462e37ed85f13c5fc280a` |
| Outer `SHA256SUMS` | `65c26a20deb6600e4f18e5fecbb8023d97d077858701d4b7e6ba4a55a6d3afe0` |

The r1 release was remotely verified, but a launch audit then found that the archive omitted sourced `run-stock-formal-dataset.sh` and the runtime closure pinned Valkyrie Python 3.10 instead of Athena Python 3.12. r1 is immutable failed preregistration evidence; zero cap-16 tasks ran. Corrected code `ca1528b591ee2c30cb84bb4ed098ddf172834759` pins Athena Python 3.12.3/PyYAML 6.0.1, includes the exact four-script closure, and passed an Athena zero-task runtime preflight plus two reproducible stock builds. The r2 release is published and remotely verified. Its first invocation failed manifest validation before output initialization because the shared Athena sparse SV-Benchmarks checkout had not materialized a candidate file; zero tasks ran. A new isolated checkout at the same frozen commit materializes 530 declared paths plus two license-symlink targets; parent/shard validation and runtime closure pass. Invocation 2 at 12:55:33 Asia/Taipei then supplied a nonexistent stage-local JDK path instead of the already verified sibling JDK path. Runtime closure rejected the empty-path digest before the cgroup check, P-core lock, output initialization or BenchExec; no output directory was created and zero tasks ran. The corrected absolute path `/var/tmp/swear01-cpachecker-paper/jdk-21.0.11-portable-v2` resolves to OpenJDK 21.0.11 and digest `867ff62e01a0936fc0a90ceae27338be1973559767ef0717896f8d64f780ece6`. An exact pre-output invocation passed manifest, runtime and cgroup checks and stopped only at a deliberately held P-core lock, still with no output or task. Invocation 3 uses no other measurement change and completed all 254 primary rows. The r2 shell then exited before finalizing the attempt because `local pipeline_status` reset Bash `PIPESTATUS` before index 1 was read. No taint, screen plan, summary or survivor manifest was accepted. Raw XML SHA-256 is `555eabee8a10b9e033ebe342306f84557a3b7a6a014f5f370b5180bdc1a3caf6`; load-monitor SHA-256 is `133dc588733706d2b54651291a8e8aaf39cf2a3e7d084a74655532aba7b0452c`. Code `10571980b30d442648d35a217f209e1fd46727de` captures both pipeline statuses immediately, accepts only the exact saved r2 runner `95b9250ab84014fec9fceb2e1805c0e0912bc395bbccd9c2e586031cec4a0480` for compatibility, and records both runner hashes. Safe replay of the preserved evidence gives 254 complete rows and zero taints, so resume performs no benchmark rerun. Recovery release `hard-case-dataset-v2-cap16-prereg-r3-20260728` was published and remotely verified: archive `ebd79bd62adbab2a1822e8bb25809c5e6a4ae7455a3a4d51c080216486b3fb73`, outer `SHA256SUMS` `fa6e84100445d390e8ab2f1f5517405ab6d66bc19099fb9a3fa91ddfec26d264`. Its recovery invocation authenticated the saved r2 runner, finalized `result.path`, zero-task taint and a no-replacement plan, then failed summary validation because the shared path validator omitted the exact `../../../../sv-benchmarks-cap16-athena-r2-20260728/...` BenchExec representation when a benchmark-definition path was supplied. Raw XML stayed unchanged, attempts stayed at one, and zero benchmark cases reran. r3 is immutable failed recovery evidence. Frozen r4 code `1ea5cc122273a9233862840d358c885f6a222b6a` keeps the absolute and definition-relative exact spellings and restores only the canonical BenchExec working-directory-relative spelling. Traversal and decoy paths remain rejected; independent Major-only review passed. A read-only actual-evidence preflight was run only after the commit was frozen and produced 224 analysis survivors, 19 correct-fast and 11 verifier-failure quarantine rows, survivor manifest `a39cf6d42d616b79dd1b35f3e05729355160ce5f126fc8059906fbbc720cad4d`. Its evidence `SHA256SUMS` is `8c4d98ff8abae4bc795f0ac253bd5bb0e9764ca6c6737cecd08312bcb6d0ddfd`. r4 release `hard-case-dataset-v2-cap16-prereg-r4-20260728` was published and remotely verified: archive `90d8c7694742f670f1524cb508b7f065bc8df9894b8b6d7b17b0bceb29fa71d0`, outer `SHA256SUMS` `d7402dbc5c530a5ddfcc7a01771cd5b5b772fe93cb1f41748ef868a5186f5a5c`. Its retry then failed saved-input authentication before output mutation because the exact archived `dataset.py` hash was not in the compatibility allowlist. The retry created no production invocation or attempt; raw data, zero-taint plan and selection status are unchanged. r4 is immutable failed recovery evidence.

Frozen r5 code `4aca51e2613afb336c1afab397c497a33e364df0` adds exact compatibility for archived r2 `dataset.py` SHA-256 `42dfec90d8fba702f5700cdde16c9bbd1b42d137a7d1ee58a9d335e7b2024d65` alongside the already frozen runner hash. The gate accepts identical scripts, runner-only, dataset-only or both exact archived files; wrong hashes, cross-name hashes, other changed scripts and missing files are rejected. Invocation evidence records saved and recovery hashes for both compatibility files. No path, classification, outcome, limit or rerun behavior changes. Full VGuide tests report 56 passed and two expected skips; independent Major-only review passed. At that point, r5 publication and remote verification were required before retry.

Release `hard-case-dataset-v2-cap16-prereg-r5-20260728` is published and remotely verified. Archive SHA-256 is `ed0dba318278fa4c74ad90bee3620c51475a12525e3dbb13644292202f19619c`; outer `SHA256SUMS` is `fd27ab99ff6f02016be4cf8bb36105e1521c22a998a738ecf0a6327ece323fde`; extracted internal `SHA256SUMS` is `adf623ce692dbbf92726220b284e070f4ddb6b9689f49e2c5a888dd793fc502a`. Recovery result and portable freeze follow.

### Cap-16 Phase-A acceptance and portable freeze

The published r5 recovery exited 0 after authenticating the single preserved 254-row attempt; it launched no BenchExec process and created no replacement attempt. The taint manifest contains zero tasks and the screen plan contains zero replacements. Classification is 224 analysis survivors, 19 correct-fast and 11 verifier-failure quarantine rows, with zero wrong or infrastructure failures. The raw XML remains `555eabee8a10b9e033ebe342306f84557a3b7a6a014f5f370b5180bdc1a3caf6`; source survivor manifest is `a39cf6d42d616b79dd1b35f3e05729355160ce5f126fc8059906fbbc720cad4d`; source artifact manifest is `e283470b8ad9972fdadecbe10c3696b570e7977370fa9adf051199715ad506d9` with aggregate `95e08bf15d7a76fd492ff42bb9992734908e5706e9f28ee013381c409ed651ca`.

The formal-input packager produced two byte-identical packages, and a relocated copy validates independently. The portable package has 87 authenticated files: artifact manifest `e5a0d978e73278594d6dca14bd44922a9a581959091238138fcb3aa23eebc8cd`, aggregate `b0ce4f33ad505df816d559a4260d8cc75f96a9914b9396e214fe9c2e3ecf5dee`, result `ad88bffde522ab6a284a5182f643cae240284c1fe6f205b1aadcef79d439df01`, and survivor manifest `7ad21cb5ca4360689f00dca6f3a5eb7ec2385b9793315cfe5828892ded0ab49f`. Code `2e2f8e7694d5d827756c322f788f59ac3c07a39d` binds that exact aggregate and passes 61 tests with two expected skips plus production package authentication.

A completed-output reentry audit of immutable r5 exited 1 because it created an empty comparison sentinel instead of the authenticated `complete\n` bytes. Before/after hashes prove the accepted target tree remained byte-identical (`88321e4e3c2dd9ebedfc409f375ca714801158f350dc04c64d12a80490b1c7e9`). This optional reentry defect does not alter the accepted selection. Current code `67fbf99b6216978a9bea1b0652f1723ea4b00f3c` writes the exact sentinel and passed independent synthetic review.

Phase-A results release [`hard-case-dataset-v2-cap16-phase-a-r1-20260728`](https://github.com/swear01/cpachecker/releases/tag/hard-case-dataset-v2-cap16-phase-a-r1-20260728) is published and remotely verified. The deterministic archive is `9bf58723d5723f0024acdd8b66a24ab04bcba4cccead07fa2b3cc15b5525e31a`; outer `SHA256SUMS` is `e4c73e6df70fcb82632d7c92f5ca37924b322dde10dcb9ea6e929f603ec44ebf`; code/tag target is `2e2f8e7694d5d827756c322f788f59ac3c07a39d`. Fresh download verification passed byte comparison, all checksums, `xz`, 145-member safe topology and production package authentication.

## Cap-16 Phase-B formal preregistration r1

Before any cap-16 formal task, code `2e2f8e7694d5d827756c322f788f59ac3c07a39d` freezes the authenticated 224-task portable Phase-A package aggregate `b0ce4f33ad505df816d559a4260d8cc75f96a9914b9396e214fe9c2e3ecf5dee`. The runner accepts no separately supplied survivor manifest: it copies the complete package under `input/evidence/`, reauthenticates every file and derives the only formal manifest from its survivor evidence.

Athena runs two sequential stock repetitions at 900 s CPU, 910 s hard CPU and 920 s wall time, using two four-core slots on physical P-cores `0,2,4,6,8,10,12,14`. A foreign process is sustained contention only at at least 50% of one CPU equivalent on P-core logical CPUs for ten consecutive one-second samples. Complete untainted rows survive interruption; only active overlapping or incomplete cases enter authenticated replacement definitions. Each accepted repetition plan binds every row to one primary or replacement result, and the final summary keeps wrong, verifier failure, infrastructure failure and mixed cases outside the hard set. No augmented outcome is an input. The immutable r1 preregistration release had to be published and remotely verified before any cap-16 formal task; that gate passed before launch.

Formal preregistration release [`hard-case-dataset-v2-cap16-formal-prereg-r1-20260728`](https://github.com/swear01/cpachecker/releases/tag/hard-case-dataset-v2-cap16-formal-prereg-r1-20260728) is published and remotely verified before launch. Code/tag target is `2e2f8e7694d5d827756c322f788f59ac3c07a39d`; preregistration Wiki is `82119d8ef99e285d37566867d7f0e28ab65cb566`; deterministic archive is `9f826b030e1423f4a00642392c45e735ace05232826df9ed40b078aecc01d087`; outer `SHA256SUMS` is `6ba309a642d67e697b7ddb17889cc6fb7f884be643ec0af082c816ee1ef3ebc0`. Fresh download verification passed byte equality, both checksum layers, `xz`, 154-member safe topology, exact scripts/tag and production Phase-A authentication. No cap-16 formal task had started at publication.

Formal r1 was then launched on Athena only after the release and preregistration record above existed. The preregistration Wiki commit `82119d8ef99e285d37566867d7f0e28ab65cb566` predates the first task start at **2026-07-28 17:40:46 +08**. Release/tag/target are [`hard-case-dataset-v2-cap16-formal-prereg-r1-20260728`](https://github.com/swear01/cpachecker/releases/tag/hard-case-dataset-v2-cap16-formal-prereg-r1-20260728) / `hard-case-dataset-v2-cap16-formal-prereg-r1-20260728` / `2e2f8e7694d5d827756c322f788f59ac3c07a39d`. The output, stage and invocation paths are `/var/tmp/swear01-cpachecker-paper/hard-case-v2-cap16-athena-formal-r1-attempt1`, `/var/tmp/swear01-cpachecker-paper/cap16-formal-r1-stage-20260728` and `/var/tmp/swear01-cpachecker-paper/cap16-formal-r1-invocation-20260728`; systemd invocation ID is `494efec32ebc40f68ea938b5026b8eac`. Overall systemd unit `vguide-cap16-formal-r1-20260728.service` launched repetition-1 scope `vguide-cap16-repetition-1-ae1230beb914.scope`. Each of the two sequential repetitions contains 224 tasks with 900 s CPU / 910 s hard CPU / 920 s wall limits, physical P-cores `0,2,4,6,8,10,12,14`, and BenchExec `-N 2 -c 4`. The first two started tasks were `array-cav19/array_doub_access_init_const.yml` and `array-cav19/array_init_both_ends_multiple_sum.yml`. Launcher evidence hashes are `launch.sh` `addd840ed71542b1562a457942433086c98a662d668e27733eae9be2fbe733b2`, `supervisor.sh` `fe9dc6062633c5cb2b89e5231266633abdfff7b91081fa50d2a70b83b457a61b`, and `preregistration.txt` `b449429b95c78fa4d5256adde5b042af6ee6fe50280a533e4866e628cdd112f6`.

## Dataset-v2 Phase-C implementation preparation

Code `c55326eb203e62593c1ff4e036f9cc468ea15ec0` on branch `research/hard-case-dataset-v2-phase-c-prepin-r4-20260729` prepares the deterministic EMPTY-provider census without reading any augmented result. Fixed profiles authenticate the immutable r9 cap-8 recovery closure on Valkyrie and the cap-16 r9 closure on Athena; the cap-8 adapter reproduces the saved `4cbe547881` summary byte-for-byte, while the cap-16 adapter preserves version-4 and legacy-v3 marker authentication and exact replacement subsets. Both profiles pin runtime code `a80db518765174c582e2574eee1f527eff18c910`, `lib/java` digest `eea0df06...6f9d` and JAR-content digest `34953059...5a69`, then use BenchExec `-N 8 -c 1` on each host's eight physical P-cores. Completed untainted rows survive ordinary or markerless interruptions; only missing, in-flight or contended rows enter authenticated replacements. Strict telemetry validation requires the deterministic EMPTY model and response hashes with zero activated candidates, then partitions every hard input into CEGAR-eligible, no-event, hook-without-loop-head or infrastructure.

The runners deliberately contain `PENDING_AFTER_CAP8_R8_FORMAL_COMPLETION` and `PENDING_AFTER_CAP16_FORMAL_COMPLETION` for the required Phase-B artifact aggregates. Authentication fails before output creation, build, P-core locking or launch until both formal measurements finish and their aggregates are independently reviewed. The integrated implementation passed 87 tests with two expected production-artifact skips, Python compilation, shell syntax, diff checks and independent review with zero Major/Minor findings. Two clean Valkyrie builds of the pinned runtime reproduced JAR digest `34953059...5a69`; evidence inventory is `ea8ba080...004b`. Phase C still requires a new immutable preregistration release and fresh remote verification. No Phase-C task has started.

## Dataset-v2 Phase-D finalizer preparation

Code `e2a91cbf62b0c1f90beb57ebd6924e3de3693220` on branch `research/hard-case-dataset-v2-phase-d-prep-20260728` prepares the non-executing finalizer. It accepts only completed authenticated cap-8 and cap-16 strict probe closures and reads only their frozen manifests and CEGAR-eligible strata. The canonical identity is the ordered source-hash tuple, unreach-call property hash, exact `true` or `false` verdict string, and data model; any duplicate fails rather than selecting a representative.

The finalizer preserves complete task and license records, requires identical repository and corpus provenance across both inputs, copies the declared corpus files, and splits only by the existing deterministic `source:family` rule. Development, validation and heldout manifests must have exact union with no task or family overlap; augmented outcomes never adjust heldout membership. Full draft topology, artifact hashes and byte reproduction are validated before `.complete` is written atomically, so an acceptance failure leaves no completion sentinel.

`PENDING_AFTER_CAP8_PHASE_C_COMPLETION` and `PENDING_AFTER_CAP16_PHASE_C_COMPLETION` reject finalization before output creation. Verification passed 85 tests with two environment-gated skips, Python compilation, Bash syntax, diff checks, a pending-gate smoke test and independent adversarial review. No Phase-D output has been created.

## Cap-16 formal reboot and recovery correction

Athena rebooted at 2026-07-28 21:25:17 +08 during cap-16 repetition 1. The incomplete pre-reboot XML contains 50 completed rows: 49 timeouts and one out-of-memory result. It is preserved under the formal output's authenticated abandoned-evidence tree with SHA-256 `6cad08833bc31ce47e071af7af043275b801523b98abcd27f05c3a9e64916967`.

The frozen runner correctly rejected a missing atomic attempt marker but implemented that rejection by archiving the whole incomplete result and starting all 224 tasks again. This contradicted the required per-case policy. The unintended rerun was stopped with zero completed rows; its incomplete XML remains preserved at SHA-256 `de61373424e90c41d0b06d620a114bcdfa4e7c6887302b0f9584396b4ec9a665`. The service is inactive, its detached scope has no live process, and no attempt marker, repetition plan, summary or completion sentinel exists.

The 50 completed rows remain measurement evidence, but they are not accepted into a formal closure yet. Execution stays paused until a reviewed recovery authenticates process death and both incomplete attempts, restores the original primary, marks every missing/in-flight case for replacement, proves exact row union without overlap, and is published in a new preregistration before any further task starts.

### Reviewed per-case recovery implementation

Branch `research/hard-case-dataset-v2-cap16-formal-recovery-r2-20260728` at `6b78ae338c687c32d905679243fb1d3a3f916733` implements the recovery without changing the frozen measurement configuration. It pins the full selected and displaced result/provenance inventories, authenticates the reboot using the legacy process start times and current uptime, and accepts reserved recovery exit 125 only for this exact incomplete Athena attempt.

The crash-resumable restore transaction moves the 50-row attempt back to the canonical primary location, moves the zero-row rerun into a fixed quarantine, and records an exact-one selection ledger. The original `input/research` remains byte-identical to code `2e2f8e7694`; current recovery code is captured and verified separately under `input/recovery-research`. Standard taint and iterative cap-16 planning then classify exactly 174 rows as `interrupted_incomplete` and render only those replacements. Existing completed rows cannot be silently rerun or overwritten.

Read-only execution against the Athena evidence passed both pinned inventories, the 224/50 selected and 224/0 displaced topology, reboot proof and exact 174-row taint derivation. The full VGuide suite passed 64 tests with two environment-gated skips; Python compilation, Bash syntax, diff checks and independent adversarial review passed. No live output mutation or benchmark launch occurred. A new immutable recovery preregistration release and fresh remote verification remain mandatory before applying the transaction or starting a replacement.

Recovery prerelease [`hard-case-dataset-v2-cap16-formal-prereg-r2-20260728`](https://github.com/swear01/cpachecker/releases/tag/hard-case-dataset-v2-cap16-formal-prereg-r2-20260728) is now published with GitHub `immutable=true` and freshly verified. Its deterministic archive is `0c45db2fd175b86735ec948713705c06edd34703557bcf10e96d7fbc30233e0d`; outer `SHA256SUMS` is `2574b8d0e39cdb3e76eb9c9236ae74e391a0b9d7c88f2981f5a60893c396a282`; inner `SHA256SUMS` is `5ca2025b728563fc972c41e356929b8fbeb4d2691a40c600d0993ac11ca26f09`. All nine remote assets, the 158-member safe archive, exact four-script closure, annotated tag and parent/Phase-A pins passed fresh verification.

The independent remote audit again reproduced Athena's selected inventory `9b21755b...6bd1`, displaced inventory `3ef00f06...af73`, and unchanged 216-entry aggregate `f194e922...8072`; service and benchmark processes remained stopped and the P-core lock was available. At that verification point the formal output had no recovery selection, attempt marker, plan, summary or completion sentinel.

The r2 invocation then applied only the authenticated restore transaction: the 50-row primary is canonical, the zero-row rerun is quarantined, and the exact selection ledger is present. It failed closed before creating the recovered attempt marker because the pre-reboot and post-reboot machine snapshots reported `memory_bytes` as `134795411456` and `134795423744`, a 12,288-byte Linux `MemTotal` difference. All other fixed machine identity fields matched.

Invocation ID `a927a9b7627a4f8b862d9776e2597572` exited 1. No taint, repetition plan, summary, completion sentinel, replacement scope or new benchmark task exists. The restore transaction is valid and idempotent; r2 remains immutable failed recovery evidence. A minimal r3 must stop treating reboot-dependent `MemTotal` as fixed machine identity, retain the remaining hardware/runtime identity and reboot/process proof, and be published and freshly verified before reentry.

### Recovery r3 preregistration

Branch `research/hard-case-dataset-v2-cap16-formal-recovery-r3-20260728` at `9b79494439b4215e7e5223b02e252986e049cd29` removes only `memory_bytes` from the recovered snapshot equality check. It continues to require exact hostname, platform, kernel, CPU model, online CPUs, allowed physical P-cores and Java identity, plus the existing reboot, process-death, inventory and replacement-set authentication. No tolerance or compatibility option was added.

The 65-test suite passes with two environment-gated skips, including the exact Athena 12,288-byte difference, arbitrary larger `MemTotal` differences, and adversarial changes to every retained identity field. Python compilation, Bash syntax, diff checks and independent review pass.

Patched read-only preflight on Athena validated the durable r2 selection ledger twice, preserved the formal output inventory, and derived all 174 remaining tasks as `interrupted_incomplete`. Result evidence SHA-256 is `67b3f98f73338e35ec22410f880f62fed918b51fe63e0f042f23545cbd3eb535`. No recovered marker, taint, plan or benchmark launch occurred.

Immutable prerelease [`hard-case-dataset-v2-cap16-formal-prereg-r3-20260728`](https://github.com/swear01/cpachecker/releases/tag/hard-case-dataset-v2-cap16-formal-prereg-r3-20260728) is published and freshly verified. GitHub reports `immutable=true`; annotated tag object `e1b56fdfddc346eb079dd278e712d4044e585c8d` peels to r3 code. Archive SHA-256 is `64ddba05be7418bfb7f500c69a5158511ac27bc2cecf1e7c79a6d038224e8b2e`, outer checksums are `9af81c91fc1fe8525be7d7965419415e56519e775ec4fb9a7fa3b851e43ba236`, and inner checksums are `330453d37d7316c9a89f6620f7280bd59355e8b91a6b6e6973ce94d9b564c297`.

Fresh download verification reproduced all nine assets, the safe 158-member archive, 97 inner checksums, exact four-script closure, 224-task Phase-A validation and all r2/r1 pins. The final live Athena audit found the P-core lock free, no matching process, the durable selection ledger unchanged, and no marker, taint, plan, summary or sentinel. Formal inventory is 249 entries with aggregate `b2bddce1b398b6cb2300f0cf2917a1254b6f60d68d109370b1666f55210bd0cf`.

The packaged r3 prelaunch then failed closed before systemd unit creation. `activate_formal_research_provenance()` found the immutable r2 recovery code already stored at `input/recovery-research` with head `6b78ae338c...`, while r3 required head `9b79494439...` at the same location. Exact provenance verification rejected the conflict; overwriting the r2 evidence would be invalid, so no fallback was used.

Blocker evidence SHA-256 is `64f276d68a467cc00a7da78044452014486824dc1b6408b8cdf4de099dc337ba`. The formal output remains the exact 249-entry aggregate above; selection ledger is unchanged and marker, taint, plan, summary, sentinel and replacement task remain absent. A new reviewed recovery must preserve r2 provenance and store the current recovery revision at a distinct deterministic path before another immutable preregistration.

### Recovery r4 preregistration

Branch `research/hard-case-dataset-v2-cap16-formal-recovery-r4-20260729` at `58d9d944530ae8e4ecf7bec298b6cce70477c97c` fixes the provenance lifecycle without overwriting evidence. The existing `input/recovery-research` must remain the exact r2 closure at `6b78ae338c687c32d905679243fb1d3a3f916733`; each later cap-16 recovery uses `input/recovery-research-<full-research-head>`.

Activation and teardown verify the original closure, fixed r2 closure and every revision-addressed closure against exact node topology, a recomputed inventory and its Git object. Missing legacy provenance, extra or modified nodes, path/head mismatch, symlinks, non-directory conflicts, prior-revision tamper and use by cap-8 all fail closed. Process descriptors accept a revision path only when its full-head suffix and saved head agree.

The full suite passes 66 tests with two environment-gated skips; Python compilation, Bash syntax, diff checks and independent review pass. Athena read-only preflight keeps the 249-entry aggregate `b2bddce1b398b6cb2300f0cf2917a1254b6f60d68d109370b1666f55210bd0cf`, validates ledger `7faf2061...52d1`, and derives exactly 174 `interrupted_incomplete` cases. It creates no r4 provenance, marker, taint, plan or task. Evidence SHA-256 is `60af7280350a3979327b2cad8282efca7eb7ce716ed133d409e0b3ef6d950c9b`. Immutable r4 publication and fresh remote verification are required before execution.

On authorized reentry, all existing state is authenticated before the first new write. That write is the atomic capture of the clean r4 closure at its revision-addressed path; it changes neither saved results nor prior provenance. The already-completed r2 restore transaction is then validated idempotently before any recovered marker, taint, plan or benchmark process can exist.

Immutable prerelease [`hard-case-dataset-v2-cap16-formal-prereg-r4-20260729`](https://github.com/swear01/cpachecker/releases/tag/hard-case-dataset-v2-cap16-formal-prereg-r4-20260729) is published and freshly verified. GitHub reports `immutable=true`; annotated tag object `9d205df65f1595d8118f4136abdf913ca95b0de5` peels to r4 code. Archive SHA-256 is `69f7018d12fb0a30a06b5883dc4224303e2a2f7bbbea5449843e7be5db22e3ca`, outer checksums are `10d210b284be74c5e4e1ec016308dc711a71cb69703450649557c64daf169f6f`, and authoritative inner checksums are `8a74225c5fe94fb249b7ed8dcfb74b3830b543ae6d16cdaaa301f9b4de2a91a8`.

The published body explicitly identifies the inherited Phase-A nested `generated/SHA256SUMS` as stale and non-authoritative; actual files are authenticated by the 97-entry r4 inner layer, pinned Phase-A artifact manifest and 224-task production validator. Fresh post-publication audit `/var/tmp/cap16-r4-postpublish-audit-20260729-CkHFB5` passed 37 checks; report SHA-256 is `0304a99f2e6af22c080d49d8da8742ef5e6b425ecfa23a610b13fd1754ffe61a`. Athena still has the exact 249-entry state, no r4 path or derived artifact, no process, free lock and zero sustained load offenders.

The first r4 invocation captured the exact revision-addressed provenance, then Athena rebooted during the pinned clean Java build before any marker, taint, plan or benchmark task. The one allowed exact retry passed release, dependency, Phase-A, machine and load gates and completed the clean build, but failed while authenticating the frozen r2 result topology.

Every historical XML run uses the authentic result-file-relative spelling `../../../sv-benchmarks-cap16-athena-r2-20260728/...`. R4 accepts absolute, corpus-relative, definition-relative and one hard-coded legacy representation, but omitted this emitted spelling. It therefore raised `RuntimeError: result task path is not exact` before marker or replacement creation. Unit invocation `0bba8e7c0d2745619518b1f79d4d50ce` exited 1; no process survives.

Read-only failure evidence is `/var/tmp/cap16-r4-runtime-failure-audit-20260729`. Postfailure formal inventory contains 282 entries with aggregate `95ff87352ddab26f221b1e4f9c71a9623555c0af135ed4fc3e82c42f8c26824d`; the additional authenticated evidence and r4 provenance do not change generated definitions, results, original/r2 provenance, selection ledger or the 50 completed rows. Marker, taint, plan, replacement and sentinel remain absent. Do not retry r4; a reviewed compatibility correction must derive and accept only the exact result-file-relative spelling while preserving traversal/decoy rejection.

Independent retry audit `/var/tmp/cap16-r4-live-retry1-audit-20260729-HyrcRS` confirms the failure occurred before BenchExec and no whole rerun; report SHA-256 is `38b5219f8830b5dad47467dee7c4612f8e12bbdb7fa49547580ecd789758976a`.

### Recovery r5 preregistration

Branch `research/hard-case-dataset-v2-cap16-formal-recovery-r5-20260729` at `5b2fc73527c169b1c4dc229612815172aa3cdcbc` adds one representation to the existing exact set: `os.path.relpath` from the resolved expected task, source or property to the resolved actual result XML parent. It does not accept a prefix, normalize the supplied string or add a compatibility flag. The authentic triple-parent spelling passes; wrong depth, wrong corpus, lexical traversal, symlink aliases and decoys remain rejected. R4 provenance behavior is unchanged.

The full suite passes 67 tests with two environment-gated skips; Python compilation, Bash syntax, diff checks and independent adversarial review pass. Fresh final Athena preflight validates all 224 historical rows, partitions them into 50 complete plus the exact 174-task set `0a1a6ac866744f89f71827e2cb6775ad6651fde297f8215e2a2e3eb90de1a034`, and leaves the 282-entry aggregate `95ff87352ddab26f221b1e4f9c71a9623555c0af135ed4fc3e82c42f8c26824d` unchanged. No marker, taint, plan, replacement or task exists. Preflight report SHA-256 is `2c84b908cfd4d51622842eca406e7e8b75ddec9fe5aa3ec50e41cfca31c19917`.

A preliminary inspection accidentally imported the frozen r4 `dataset.py` without `PYTHONDONTWRITEBYTECODE`, creating one `__pycache__` directory and two `.pyc` files inside the r4 provenance copy. The existing fail-closed inventory detected the three entries before final preflight. Only those generated entries were removed; their exact hashes and the correction are recorded at SHA-256 `bfbb4d33922d62268c503b39e528990043cee10a1aaa68279660bf188b98e181`. Independent postcheck proves the canonical 282-entry aggregate is restored with no residual temporary path. Immutable r5 publication and fresh remote verification remain mandatory before execution.

Immutable prerelease [`hard-case-dataset-v2-cap16-formal-prereg-r5-20260729`](https://github.com/swear01/cpachecker/releases/tag/hard-case-dataset-v2-cap16-formal-prereg-r5-20260729) is published and freshly verified. GitHub reports `immutable=true`; annotated tag object `98a4a39e8c4652776313890011c669a29ae9eb57` peels to r5 code. Archive SHA-256 is `f708602125dad1f69b3d792de612b696b3cc4c7b98b58562b1666f327c93a677`, outer checksums are `cd01fb28070a517ebca34f6f4a094361a81244c192954c7e0269b525d3566196`, and authoritative inner checksums are `c4a866d7e2ae8ed3de7e1507ab9f4294a9de878c42cd9a1c7a978e1e31727cd3`.

Fresh public-download and deterministic-rebuild audit passed 1,107 checks. Combined postpublication report `/var/tmp/cap16-r5-postpublish-public-audit-20260729-EY3Hr5/FINAL-AUDIT.json` has SHA-256 `6c568da08961160c8b2192d041ad988c90e4887bf7d926a2dbe1e1471f6a881e`. Athena prelaunch evidence `91f1f7281c88c84868b3086aa19f3ebdb94800375e71c29b4cab9c7a4df5cabb` reproduces 282/95ff, ledger, 50+174, exact r4 provenance, no r5 path/artifact/process, free P-core lock and zero sustained load offenders.

The r5 launch captured its exact revision-addressed provenance and passed clean build and machine gates, then failed closed in `write_recovery_evidence` before marker creation. Fixed path `provenance/machine-check-repetition-1.json` already contains the authenticated r4 record with `recovery_uptime_ticks=45707`; every later invocation recomputes a larger current uptime, so its otherwise identical JSON cannot be byte-identical.

Unit invocation `357b31e9dee94b198b41b007a5e9d24a` exited 1 with no surviving process. No marker, taint, plan, replacement or benchmark task exists. Read-only failure evidence is `/var/tmp/cap16-r5-runtime-failure-audit-20260729`. Postfailure formal inventory contains 309 entries with aggregate `46c898d9d046998ae35aa8ca58e3d04fb14d015b7353cf8715a5468ffe405bf9`; added invocation/provenance evidence does not change generated definitions, results, prior provenance, ledger or completed rows. Do not retry r5. A new reviewed correction must preserve the first machine-check bytes, validate that saved proof semantically against current boot/process evidence, and avoid rewriting dynamic evidence at a fixed path.

Independent caller/consumer trace `1be5e833a6959f0df0cde3dc56880c6ac197f1b0728125af8f38554b93135718` and final audit `7741904a03bc3f0711307f8f08e4066d72ea1c2cefae936eb5b7bafefaaee03e` recommend storing new recovery evidence under the repetition label plus authenticated research head. A same-version retry must validate and reuse its stored binding; the atomic attempt marker must hash the actual versioned paths and remain the last recovery write before downstream planning.

### Recovery r6 preregistration

Branch `research/hard-case-dataset-v2-cap16-formal-recovery-r6-20260729` at `0506395f81ec0c31c0823656cb3de301ba3bd5a4` implements that lifecycle. Recovery evidence lives at `provenance/recoveries/<canonical-label>/<authenticated-research-head>/` with exactly `monitor-stopped`, `machine-after.json` and `machine-check.json`. The runner validates the active clean research closure before deriving the namespace.

First creation builds and fsyncs a deterministic hidden preparation directory, validates it, then atomically publishes the whole namespace. A recognized partial preparation is rebuilt; a complete preparation is authenticated and promoted without resampling. Published partial, extra, symlinked, tampered or path/head-mismatched evidence fails closed. Same-head retry validates and byte-reuses the stored boot/process binding instead of recapturing uptime or machine state. A different head gets a distinct namespace.

The recovered version-4 marker hashes the actual versioned paths and is the final recovery write. Reentry checks exact namespace topology and the authenticated saved research head before any taint or planning. Exact historical fixed paths referenced by prior markers remain read-only compatible; arbitrary relocated evidence is rejected.

The full suite passes 67 tests with two environment-gated skips; Python compilation, Bash syntax, diff checks, crash/marker regressions and independent adversarial review pass. Fresh Athena preflight preserves the 309-entry aggregate `46c898d9d046998ae35aa8ca58e3d04fb14d015b7353cf8715a5468ffe405bf9`, derives exactly 174 `interrupted_incomplete` tasks, and creates no namespace, marker, taint, plan or task. Report SHA-256 is `61689ea629c7a578dadaba0d3a7e544b2342666aea0c64fb74bf247b20b9ac5c`. Immutable r6 publication and fresh remote verification remain mandatory.

Immutable prerelease [`hard-case-dataset-v2-cap16-formal-prereg-r6-20260729`](https://github.com/swear01/cpachecker/releases/tag/hard-case-dataset-v2-cap16-formal-prereg-r6-20260729) is published and freshly verified. GitHub reports `immutable=true`; annotated tag object `93accd1416a13a1b234cc9cc803a6b59edba572a` peels to r6 code. Archive SHA-256 is `63cbae70241673f00b750a73f064bbe0b2b8dc51ce0da83cfd3a181f17caebe5`, outer checksums are `25c502c70d7c779e6bfd8d1cd1926184281b8d5122765fc72975a08c219152b7`, and authoritative inner checksums are `17c32bffe20d7af75b8d4e3a60dd0f5e14384a500a16f2076520a4c4171f4b14`.

Fresh postpublication report `/var/tmp/cap16-r6-postpublish-independent-GgGzhr/FINAL-REPORT.json` has SHA-256 `b71ec2f0ef02c6800862280cb64a6079acfee819a6a8a4d66266e6bde08c9c79`. Public downloads, 163-member topology, 102 inner entries, deterministic reconstruction, scripts, Phase-A and all parent pins pass. Athena prelaunch report `3f3331943e1f45d2b91a391b575ba9f32b42da3799771541af903ccf063e0410` reproduces 309/46c898, ledger, 50+174, r4/r5 provenance and fixed evidence, no r6 path/artifact/process, free lock and zero sustained load offenders.

The first r6 invocation was externally interrupted by an Athena reboot 15 seconds after start, before build, recovery namespace, marker, taint or benchmark task. Its exact r6 research provenance remained complete. The one allowed exact retry passed immutable release, dependency, Phase-A, current-state, AppArmor, lock and fresh 11-sample load gates.

Retry unit `vguide-cap16-formal-recovery-r6-published-retry1-20260729.service`, InvocationID `f81f202534eb4e9f8a1079a2a1917068`, atomically published the exact three-file recovery namespace and then wrote marker and taint in the preregistered order. Independent filesystem observation saw a hidden preparation containing only `monitor-stopped`; 30.641 ms later it disappeared as the complete three-file namespace appeared, followed by marker, taint, replacement root, descriptor and outputs. No partial published topology was observed.

Independent live report `/var/tmp/cap16-r6-live-observer-0H4zcq/retry-live-audit.json` has SHA-256 `e8eb5c9db53d80714fa934cb496f61d95fa72e16fb318652bce8ef3d37ed41ac`; all 21 assertions pass. Marker is version 4 and hashes all versioned evidence. Taint and replacement definition contain the same exact 174 tasks, all `interrupted_incomplete`, aggregate `0a1a6ac866744f89f71827e2cb6775ad6651fde297f8215e2a2e3eb90de1a034`; their intersection with the 50 completed primary rows is empty. Two four-core scopes used exactly `0,2,4,6` and `8,10,12,14`; the monitor used E-cores. At that observation point replacement repetition 1 was running, with no plan yet by design and zero load offenders; the later reboot is recorded below.

Athena then rebooted a second time during that replacement. Read-only post-reboot audit `/var/tmp/cap16-r6-retry1-second-reboot-audit-20260729` is sealed by `SHA256SUMS` SHA-256 `242d7b2d118d5ccd54001a83e6fc328412f5d6ae9922e72ec9802579a9d53f06`. The 361-entry formal tree is preserved. Its replacement XML hashes to `06b98488f825be43a0fde6f4dc81993f3bafcd8459daaea316bd97c266aa0040` and has exactly three nonempty `TIMEOUT` rows. The BenchExec console log records four completions, including `array22_pattern.yml`, but that fourth outcome has no authenticated XML row. The separate load-monitor file ends with an interrupted trailing fragment containing 1,341 NUL bytes. The primary marker and taint remain valid; replacement marker, replacement taint, both repetition plans and summary are absent.

r6 correctly fails closed because its XML/log completion sets differ. No further r6 restart or formal-output mutation occurred. The conservative recovery policy is that only structured XML rows are reusable formal outcomes. In an authenticated interrupted recovery, a log-only completion absent from XML is incomplete and must run again; it is not imported as a result. Preserving the three XML rows leaves exactly 171 pending tasks with aggregate `ed8394bca8332bad6f88385a5288a277bd943f5c03104e107ffd628c281adbca`. Tolerance is limited to log completions being a strict superset of complete XML rows under the authenticated recovery path; missing starts, missing logged XML completions, duplicates, unknown tasks, or any normal-run mismatch remain errors. New reviewed and preregistered recovery code is required before resumption.

### Recovery r7 preregistration

Branch `research/hard-case-dataset-v2-cap16-formal-recovery-r7-20260729` at `6a59e2eea4c9a9ddb49132a4cb1ad33788e19b2a` implements only the frozen second-reboot recovery. Authorization pins the replacement label, role, repetition, captured boot, nine evidence files, two closure files, exact result-directory set and the regular-file digest `e2180b2dd7a9826616cc55455542add6f0694120bf99642a60019008e6ff5155`. Extra directories, symlinks, FIFOs, sockets, devices and other special nodes fail closed.

The reusable-result oracle remains structured XML. The exact interrupted attempt may have one additional console-only completion, which remains pending; console NULs, missing starts, missing logged XML completions, duplicates, unknown tasks, completion-before-start and events after the monitor end are rejected. Trailing NUL padding is permitted only in the separately authenticated load monitor. Legacy, normal, screen and other recovery paths retain exact XML/log equality.

The full VGuide suite passes 69 tests with two environment-gated skips. Python compilation, code-pattern checks, diff checks and independent adversarial review pass. Final read-only Athena preflight `/var/tmp/cap16-r7-final-stdin-prereg-preflight-20260729` is sealed by `SHA256SUMS` SHA-256 `af118c10e7c97b74f9a3d209b565a186fd0bd337c3f01e5d80c8bf88566b8b38`. It reproduced the 361-entry formal tree aggregate `38ab51880bc8abe01f86afa6c1f84aa3e0c94543cd365dd310c77fc4f44299e7`, the three reusable rows, the exact 171 pending tasks and aggregate `ed8394bca8332bad6f88385a5288a277bd943f5c03104e107ffd628c281adbca`, while creating no file, unit or task.

Publication review rejects raw journal tails, boot history, environment-bearing launch artifacts and the whole final-preflight directory, whose invocation evidence contains a local username, LAN address and machine paths. The public delta preregistration may contain only the audited 20-file sealed subset (`bb30c662e29764b2af60fbd1aae15687db3920b63107de6bfdc740319cd46f5e`), 11-file policy subset (`e9f756b565d1281e50342c5a78e7756b5db4b8ca831d66e649b5b706eb77f210`), checksum-listed final validation evidence and a derived path-free preflight summary. It hash-pins the immutable r6 release rather than re-embedding r6's environment-bearing Phase-A payload. Do not execute r7 before that release is immutable and a fresh download passes verification.

Immutable delta release [`hard-case-dataset-v2-cap16-formal-prereg-r7-20260729`](https://github.com/swear01/cpachecker/releases/tag/hard-case-dataset-v2-cap16-formal-prereg-r7-20260729) is now published and freshly verified. GitHub reports `immutable=true`; annotated tag object `1a57bc031f4dbf668f4042862829cd082fa47638` peels to r7 code. Archive SHA-256 is `ce8bb8b17cde66eb7c5dad3b0e1d19a6884db62f555563a520b7fbce98c79285`, outer checksums are `dc9bebf0b4c642595a4102cf2a98abd406151e7320c7a983f37e2ceb8e02a223`, and inner checksums are `8ce65e213029c2c8c2df4b485cf408cf4f5f8c2ddf0a54ecf596bfdcd0be935b`.

Fresh postpublication audit `/var/tmp/cap16-r7-postpublish-independent-20260729-A45HMO` is sealed by `SHA256SUMS` SHA-256 `9a35c51e34f485b76f9e2d354f1272ed4748d5d0cf82dc92e00df13e1c44f77e`. Its 186 package checks, deterministic reconstruction, exact immutable r6 parent and privacy audit pass. Fresh stdin-only Athena gate `330646ec37806f1f9215ae2fbe92d9cc8e62d9c302f84802c6df3dab8ded5236` again preserves 361 entries / `38ab5188...e7`, authorizes only the exact frozen attempt and derives three reusable plus 171 pending. No remote file, service, task or formal mutation occurred.

The subsequent guarded r7 invocation failed closed before any formal-output write. Unit `vguide-cap16-formal-recovery-r7-published-20260729.service`, InvocationID `4d7d51bd806146da94e23abac1102445`, exited 1 on the frozen Python distribution closure: `/usr/lib/python3/dist-packages` changed from expected digest `c7831aae147cc850f67958d070d122bf9e3c72c31a090fd497ff50177b84d189` to `07ae223d7b1b75b4ad97c3b22de9a5861da75aaf9352e47643f19bc9c6862129` after Samba generated new `__pycache__/*.cpython-312.pyc` files. No recovery namespace, marker, taint, attempt-2 definition/result, load monitor or benchmark task exists. Postfailure report `14aa1854fbbaf86ef4cdf840132d968afcad15c552c7e368dd4ef605d7b18db8` and seal `8d9ba48dbb1be9367fcd356ba739c78a050f7f6b1ce72a128cb9918113a6e001` preserve the exact 361-entry tree and 3/171 split. Do not retry r7 or delete system caches; a reviewed r8 must bind the required Python runtime/package sources while excluding volatile interpreter caches.

### Recovery r8 runtime-closure correction

Branch `research/hard-case-dataset-v2-cap16-formal-recovery-r8-20260729` at `e06accd67260e020ae5d6768797a46a0e761c04f` replaces the rejected whole distribution-tree digest with the exact required Python source/package closure. Every formal helper and BenchExec launch begins before imports with `-I -S -B -X pycache_prefix=/dev/null`, loads only the pinned PyYAML package roots, bypasses `site`, `.pth` and `sitecustomize`, and rejects sourceless `.pyc`/`.pyo` that could shadow authenticated source. Only real `__pycache__` directories and their cache files are excluded from source digests. Legacy process-descriptor loading remains limited to the two exact frozen r6 artifacts.

Independent review has no Major or Minor finding. Athena E-core verification passed 71 tests with two environment-gated skips, Bash syntax, Python AST compilation and an exact BenchExec 3.35/PyYAML startup smoke. Final stdin-only read-only audit report SHA-256 `068e8251acefe6f0a3003488253821105ff1c9aa4aaa17cc65da33d0c5aefe28` preserves 361 entries / `38ab5188...e7`, three reusable rows and exact 171 pending / `ed8394bc...dbca`; it created no remote file, service or task.

Immutable release [`hard-case-dataset-v2-cap16-formal-prereg-r8-20260729`](https://github.com/swear01/cpachecker/releases/tag/hard-case-dataset-v2-cap16-formal-prereg-r8-20260729) is published as release `361451951`. Tag object `da7c9508438514d0528cf8cb07e5035e78cc2910` peels to the reviewed code. Archive, outer and inner SHA-256 values are `f65777db135ae7588666fb5b5ba7545679114b45325e2b0ce429cc6fe6b82699`, `cb3174db81d6cf8865443b8754da57092c61aaf1182bb74c3d5456c553ecea4c` and `fd512135bfcdc237e724964fee0905c39214792ed861b87ad22202079a3dd097`. Independent draft audit passed before publication; mandatory fresh postpublication report `f25f1df2b81191a7f3140b55ac8d98765669bc41d7cc05cd328d7ebbc93cdb0a` used only new downloads and confirmed `immutable=true`. Execution remains paused for the final fresh Athena no-mutation gate; no r8 service or task exists.

The first r8 stage passed the fresh release chain and immediate no-mutation gate, then unit `vguide-cap16-formal-recovery-r8-published-v2-20260729.service` (InvocationID `c5d2df056b3a47f7be71aed25c44a267`) exited 128 before formal mutation. Its clean research checkout fetched only the r6/r7/r8 tags at depth 1 and contained three commits; released provenance verification requires the saved heads `2e2f8e...`, `6b78ae...`, `58d9d9...`, `5b2fc7...` and `050639...`. Git rejected the first missing commit before creating r8 recovery evidence or a task. Postfailure report `1fe36d88e2f53ea4d76051137bc76d9e0e9b0c90decc65f95fdd1e4e74c2863c` again preserves 361 / `38ab5188...e7` and 3/171. Do not retry or modify the failed stage; a new stage must fetch and authenticate the exact required ancestry.

The rebuilt stage fetched and authenticated those exact heads, then passed the immutable-release gate, clean build and Athena machine preflight. Unit `vguide-cap16-formal-recovery-r8-published-v3-20260729.service` (InvocationID `b4c57c9493d84c228ada62656bff06c7`) recovered and hash-validated the interrupted replacement marker, its 174-task definition, result and monitor evidence. It then exited 1 before creating attempt 2 or starting a benchmark because `command_render_formal_replacement` parsed that 174-row replacement XML against the full 224-task parent manifest.

Fresh independent read-only audit `/var/tmp/cap16-r8-v3-launch-postfailure-independent-audit-20260729-3bVj5y` has report SHA-256 `6e3327ca80181924b0cc42a5a92f5d2137af8edba93d345e61d0a095aba2aa06` and seal `f242df30bc1a96d92a93ced046d248ab78043e186068869b3c70c24705e2b1d9`. Two inventory reads reproduce 395 entries / `0248a6f075f2eba2b8f06f70dc89f6d6d8a8cf77e028ea0aeeaa374460805cb2`. All 12 marker references and 293 artifact-manifest entries match; the XML remains `06b98488...0040` with three reusable TIMEOUT rows and 171 incomplete rows, pending aggregate `ed8394bc...dbca`. There is no attempt-2 path, live matching unit or surviving cap-16/BenchExec process. Freeze both r8 stages and do not retry the release. A new reviewed release must authenticate the exact prior replacement definition/task set and parse only that subset; normal full-manifest validation and completed-but-contended replacement recovery remain strict.

### Recovery r9 replacement-subset correction

Branch `research/hard-case-dataset-v2-cap16-formal-recovery-r9-20260729` at `e7ec28f8e7a0439cec12be2f283b695ba03f8e37` fixes the renderer at the trust boundary rather than weakening the shared strict parser. A cap-16 result from canonical `results/repetition-[12]-replacement-attempt-N` topology must pass its exact version-4 attempt marker, result path, definition, task set, host, mode, manifest and evidence hashes before its subset is parsed. This rule also covers a complete 224-task replacement that later becomes tainted by sustained contention. Original full primary results and every cap-8 result retain the full-manifest path.

The first proposed change was rejected because it authenticated only reduced replacements and let a complete 224-task replacement take the full-manifest fast path. The corrected commit classifies the canonical replacement topology first. Independent re-review accepted it with zero Major or Minor findings. Athena CPUs 16–23 passed 72 checks with two environment-gated skips; final log SHA-256 is `f353399ce101879be14565a49a5011d342698aa2548454044b29209dfccce237`. A fresh isolated read-only render against the actual e06 marker and taint produced exactly 171 tasks: XML `740134e1785960985b4987938a1d0d5af5a24ff2fad93fbe521190b170ec7809`, task set `fe5b7bd2d204d314d206ce53cd7f2386c307c7545d56d565bf7166398501443f`, log `f9a14dd1771116c6028248f603d6d19ed485dee2138915be9795c5ad92427cd2`. Formal inventory remains 395 / `0248a6f0...5cb2`, and attempt 2 remains absent. Package, immutable publication, fresh download audit and a new immediate no-mutation Athena gate are still required before launch.

Immutable prerelease [`hard-case-dataset-v2-cap16-formal-prereg-r9-20260729`](https://github.com/swear01/cpachecker/releases/tag/hard-case-dataset-v2-cap16-formal-prereg-r9-20260729) is published as release `361478587` / `RE_kwDOSgQXyM4Vi7m7`. Annotated tag object `0ea3adb1dc652793ecf20f49dff697ed8a0c1f40` peels to the reviewed code. Two deterministic builds and an independent canonical reconstruction are byte-identical: archive `50f843eafe1c2f391f421a669131ea9835c45a67d7518cce4b1c205c25fbd586`, outer checksums `a6717329e6e1d9a62cbb4355aea5b33d3f6bebd2ee4141c132e1b2398cafb4ed`, inner checksums `fc0c77c25574b7f6c0b384e012c9c42d2e1a5d9245d64abd6d5c7dc94cad61c3`, 13 assets and 32 safe members.

Mandatory fresh postpublication audit `/var/tmp/cap16-r9-postpublication-independent-audit-20260729-D6kMIv` accepted execution with zero Major/Minor findings. Report SHA-256 is `250eda949668ea0c8fd7e5570141d84c03e6a0f5a837e635cd08ff87634ffb6a`; seal is `505989f221a0fd6712a42195e1cf02c5bbb9605d21add1432e8fa17def1752dc`. It used new downloads only, reproduced both checksum layers and the canonical archive, reran 74 extracted tests on Athena E-cores with 72 pass/two skip, and reconfirmed 395 / `0248a6f0...5cb2` with no attempt 2. A fresh clean stage and immediate no-mutation gate remain mandatory before the first r9 task.

The separately reviewed stage package passed with zero Major/Minor findings: report `c3134fd4b5d981b6a293679afacdf26527b209b2de27a092c6bef496e7cbe545`, seal `3754d52415d81146248617df537cbe6a1ab89288db26a4b336a40ed54af0ee71`. It reconstructed immutable r9 through r6, fetched all six saved provenance heads and 24 exact script blobs, and reran the 395/3/171 gate immediately before launch. Unit `vguide-cap16-formal-recovery-r9-published-v1-20260729.service` started under InvocationID `5d05a08501934fd6ba57e7c0adb73f32`. The runner created only `repetition-1-replacement-attempt-2`, whose definition contains the exact 171 pending tasks; BenchExec began two four-core slots at 2026-07-29 11:16:51 +08 while the monitor ran on E-cores. Attempts 0 and 1 remain read-only.

Athena rebooted at 2026-07-29 12:25 +08 during attempt 2. Fresh sealed read-only audit `/var/tmp/cap16-r9-postreboot-independent-audit-20260729.qxfA2p` has report SHA-256 `3b1385734a961695c28f568118862e63b2cad5ea8d6b55235977d2e7e7649e6d`, seal `bb1e78660415df599dec94eee6d3242ef79d10adf06110ca6c7bc1b6226ab2a3` and 444/444 verified hashes. The XML has exactly 12 structurally complete, uncontended rows (11 `TIMEOUT`, one `SEGMENTATION FAULT`) and 159 `interrupted_incomplete` rows; current reusable, cumulative reusable and pending task-set hashes are `50a861d6...9aa6`, `fa875fb7...8f0` and `7696dd52...42c3`. All 3811 monitor samples have zero offenders. Formal inventory is stable at 434 entries / `19bddaae...cf76`; attempt-2 marker/taint, both plans, summary and sentinel are absent, the boot changed, old processes are gone and the unit is not found. Existing r9 must not be retried: its markerless selection deliberately freezes only attempt 1 and rejects attempt 2. The next minimal reviewed release must freeze this exact attempt-2 identity and render only the 159 pending tasks as attempt 3.

### Recovery r10 exact attempt-2 selection

Branch `research/hard-case-dataset-v2-cap16-formal-recovery-r10-20260729` at `30b7484f09b77b32eb85d251c5e2b6785abb099b` extends only the markerless selection table with the exact attempt-2 boot, result topology and evidence hashes. Attempt-1 selection and its final-log-only exception remain unchanged; attempt 2 explicitly returns `allow_final_log_only_completion=false`. Every other label, mixed schema/boot, mutation, extra node, symlink and special node remains rejected.

Independent review `/var/tmp/cap16-r10-independent-review-20260729.o69zIq` accepted the code with zero Major/Minor findings. Report SHA-256 is `805e41309b10c2c78360333720164197b293e9b1ef36fe5fdaf2967ecaba9b3c`; seal is `652585a13e7a09944948aa9418ebc72698533476c1cf46dc843f5ca8abe02066`. Athena Python 3.12 ran 75 tests with 73 pass/two environment skips; Valkyrie Python 3.10 repeated the relevant suite. Compilation, shell syntax and diff checks pass. A live read-only gate preserves 434 / `19bddaae...cf76`, derives 12 reusable and 159 pending, and renders an isolated exact 159-task attempt 3 (set `3c42ea76...cf1b`, XML `813fa07a...5d86`). No r10 provenance, marker, taint, attempt-3 path or benchmark task exists. Execution remains disabled until deterministic packaging, independent draft review, immutable publication and fresh remote verification complete.

That publication gate now passes. Release [`hard-case-dataset-v2-cap16-formal-prereg-r10-20260729`](https://github.com/swear01/cpachecker/releases/tag/hard-case-dataset-v2-cap16-formal-prereg-r10-20260729) is immutable prerelease `361543458`, node `RE_kwDOSgQXyM4VjLci`; tag object `825d4476f866f767b1e82e743be9f8393abdcfa5` peels to code `30b7484f09b77b32eb85d251c5e2b6785abb099b`. Archive, outer and inner hashes are `8b6d34dee8cf520183b32fef0abb9652a5917c8bf495ba32385fc22855749427`, `9d99dd851e48d1e6574b15c554bf3e2e3ebdef2d7c4ad8a5de5f10f3e532e61b` and `80fd60f08362af32b3e2e9b052a989428698849abb1d674b5aa3d38f6ff09f31`.

Independent draft audit `/var/tmp/cap16-r10-independent-numeric-id-draft-audit-20260729.3uy9SE` accepted all 13 assets with zero Major/Minor findings and seal `5a0be08c96eb4a7bed429d1f0810001d2f0fb041e0be6a9e07f75d40d3a993fe`. The sole release mutation was one guarded numeric-ID PATCH. Independent postpublication audit `/var/tmp/cap16-r10-independent-postpublication-id361543458-audit-20260729.vum7ir` then verified the 34-file capture manifest `b0d673b0...b3e`, immutable state, tag/code, exact asset IDs/digests and fresh bytes; report and seal are `2a7607da52e1001b5dd0afd2242b2c335b43b32a05986962656b46b843671111` and `7b6117533530b5f28d796ca0f1b1b68606a49007d5ac6239485c0d350fae7842`. Athena still has 434 entries / `19bddaae...cf76` and no r10 process or output. A separately authenticated stage and immediate 434/12/159 no-mutation gate remain mandatory before launch.

A fresh Athena stage reconstructed all five immutable releases, 13 r10 assets, six saved provenance heads and 24 exact script blobs. Exact-stage audit `/var/tmp/cap16-r10-athena-exact-stage-independent-audit-20260729.59pqNx` accepted its 9,951-entry tree and clean code/tag checkout; report and seal are `bb60103c28eef4f7d591e67e6ac9572ed7720f22c9b482533d5794075479eee2` and `85a0a8506a77d953361ff425be1a5a1f228ac7d2db1f9500a18559509a728c44`. After the six hash-bound launch files were copied, final launch-readiness audit `/var/tmp/cap16-r10-independent-athena-launch-readiness-audit-20260729.MxZR1R` reverified exact 434 / 12 / 159 state, idle P-cores, AppArmor user namespaces and effective cpuset delegation; report and seal are `bb5521d10d3d3b57f321e45523199554c71e32f4df90f75377255b968afdf053` and `c5e77887eb6a99a12ef1eff69e0d2f44da82d395b596e3d5c5b13d3e1d7a63d0`.

The authorized one-time launch created unit `vguide-cap16-formal-recovery-r10-published-v1-20260729.service`, InvocationID `913915fecd4841939b89dca5f9337b72`. The reproducible build and machine gate passed with zero throttle/swap warnings. R10 authenticated attempt 2, wrote its marker and taint, rendered exactly the 159 pending tasks and started `repetition-1-replacement-attempt-3` at 2026-07-29 15:35:44 +08 using two four-core P-core slots. Attempts 0–2 remain read-only.

Athena rebooted abruptly at 2026-07-29 15:42 +08 during attempt 3. Do not invoke r10 again. Sealed read-only audit `/var/tmp/cap16-r10-postfailure-forensic-20260729.Pdrkyk` has final report SHA-256 `0d5b72361545b788e05482c3231410f37a9fa2b93d3e37351dc3af103a9c55ed`, evidence manifest `76824d7ce29e0acd5ff6d5274956556e18f7098b43306c8c7b3e1e85bf04557b` and audit seal `fd7e6ced93fe065176ef6f67ec67b574723fb56e7e9abb76e199f793a08e134a`. The prior boot journal ends without a wrapper or BenchExec exit; no process or unit survives. Two full inventories are identical. Attempt-3 XML `ea628808...6be4` contains 159 rows: only `c/array-tiling/nr4.yml` is structurally complete and uncontended (`SEGMENTATION FAULT`, an unsolved/error observation, not a proof), and 158 are `interrupted_incomplete` with task-set SHA-256 `610fadae664ea0898f2df72163b13629925099cbe9f1ee1094fa641a840e572b`. The monitor has 34,293 valid JSON bytes plus 383 crash-padding NUL bytes and zero contention intervals. Existing authenticated reusable rows total 65. Frozen r10 correctly rejects markerless attempt 3, so the complete `nr4` row is not yet reusable. Minimal r11 must freeze only this exact attempt-3 boot, topology and evidence identity, keep `allow_final_log_only_completion=false`, then preserve `nr4` and render exactly the 158 pending tasks as attempt 4.

### Cap-8 recovery r10 authenticated partial replacement

Accepted branch `research/hard-case-dataset-v2-phase-b-r10-partial-recovery-20260729` at `d107f5fed391af67f46accfaef50d6207117e29b` authenticates the immutable r9 failure tree without editing its interrupted XML. The exact live partition is 257 attempted, 67 accepted and 190 pending; artifact-manifest file SHA-256 is `0a4e978e90fd4c969c61fe6c4d8a7e475ef939933b642aeaffe2c21500fe92a1`. Each subsequent replacement consumes only its authenticated remainder. Writer, loader and executable shell orchestration each reject a replacement that accepts zero tasks, preserving that attempt's result, BenchExec log, monitor and taint evidence before failing closed instead of retrying indefinitely.

The original correctness review rejected missing loader regression coverage even though the production guard was correct. Test-only commit `d107f5fe...e29b` adds the direct all-tainted loader rejection. Correctness re-review `/var/tmp/cap8-r10-rereview-20260729.tktYyp` accepted with report `bb1a85ba97c749a53b8cc55ac0d05f5766c7883a3a07cd5842716406b91b92d3` and seal `bf0f4c950150023d8a4eca00ea2725f98be4fc53e93d69221240bec1a923c5f4`; independent clean delta review `/var/tmp/cap8-r10-d107-delta-clean-review-20260729.rGWE46` accepted with report `c2aa854755029ab0355493579599121368500477c5880664ef3a1c63aed5223e`. Immutable prerelease [`hard-case-dataset-v2-formal-prereg-r10-20260729`](https://github.com/swear01/cpachecker/releases/tag/hard-case-dataset-v2-formal-prereg-r10-20260729) is release `361609334`. Fresh postpublication audit `/var/tmp/cap8-r10-postpublication-audit-20260729.8JfY3w` accepted all 12 numeric-ID assets, deterministic reconstruction, 55 tests with two environment skips, and exact live 257/67/190; report and seal are `a5246b83a1492f0e9d1cdfdbc587cd2262f216c535ee14465c8fcb0e52546e13` and `be52b75bb4bfaab28aa0e136ded5ef3e71f8452190615854396db38fde96e3e8`. Exact production stage `/var/tmp/swear01-cpachecker-paper/hard-case-v2-cap8-valkyrie-r10-published-stage-v1-20260729` passed 371 checks with 9,789-entry inventory `accffde194af50240ef79be6ee744cc59bcf0a758a28b90b077a66f4e6a1969e`; independent stage report and seal are `7bb62c15e5dcda0fe44a5f8dd7f441fcd46956ca6c1417a690ea5d9b55bcfa0c` and `b6318c0e9f820deaa0066c49b6819d1abafd1c025cb8416ed594efa5cc3a3015`. Final readiness audit `/var/tmp/swear01-cpachecker-paper/hard-case-dataset-v2-discovery/cap8-r10-valkyrie-launch-readiness-audit-20260729.5rtksV` waited through real load and accepted one exact launch with report/seal `c28ad883487fd90e28da42789f1a0af14f892b290881850d56c423a9d4c5ddcf` / `c740cacb1e9fab6f9e90dacbf87405e5c04d970c7112b417b0af08387ada5ae1`. The runner authenticated 67 reusable + 190 pending, waited again under the production monitor, and started exact 190-task replacement attempt 2 at 2026-07-29 19:06:40 +08 on P-core sets `0,2,4,6` and `8,10,12,14`. Foreign contention after launch is captured per task interval for authenticated replacement; no foreign process is touched.

### Recovery r11 exact attempt-3 selection

Accepted branch `research/hard-case-dataset-v2-cap16-formal-recovery-r11-20260729` at `10650fd03e2e62184fc52334864f6b1ba2470213` is a minimal three-file evolution of immutable r10. Production code adds one exact `repetition-1-replacement-attempt-3` frozen selector and one existing-validator table entry with `allow_final_log_only_completion=false`; attempt-1 `True`, attempt-2 `False`, the attempt-1-only log exception and every common validation branch are unchanged. The selector binds captured boot `c1551052-e3fb-4d61-850d-04817c261bee`, result-directory digest `7bebd0da3e0bfff4af8a4d5c6890294bf9514e8e5aedb41b15bd3e5cd8feb882`, exact directory topology, nine evidence files and three predecessor closure files.

Live read-only validation against the unchanged Athena tree passes owned-process-gone and cross-boot checks, retains only structurally complete/uncontended `c/array-tiling/nr4.yml`, and taints exactly 158 `interrupted_incomplete` rows with set SHA-256 `610fadae664ea0898f2df72163b13629925099cbe9f1ee1094fa641a840e572b`; attempt 4 renders exactly those 158. Independent clean review `/var/tmp/cap16-r11-independent-clean-review-20260729.56ouPB` accepted with report `a617b4df827e066784dac605fb58ee62608cadd11e500b78a5fdb3d834dc5f84`; independent fast correctness review `/var/tmp/cap16-r11-fast-independent-review-20260729.omTfO5` accepted with report `10ed9f5960f4721860fddfae34b72ef0b01d0d32b44a2844b6fad21141c62829` and seal `2fc11e2e27fd731403b105a979bc28ef4779df2f55e874bf54e0bed7faad3c42`. Immutable prerelease [`hard-case-dataset-v2-cap16-formal-prereg-r11-20260729`](https://github.com/swear01/cpachecker/releases/tag/hard-case-dataset-v2-cap16-formal-prereg-r11-20260729) is release `361616435`. The populated-draft audit authorized only the single publication PATCH; mandatory fresh postpublication audit `/var/tmp/cap16-r11-independent-postpublication-id361616435-audit-20260729.4pTIZQ` accepted all 12 numeric-ID assets, deterministic reconstruction, source/privacy closure, exact 65+1+158 selector and the unchanged 479-entry Athena tree. Its report and seal are `dfb18a33f953b81fee1b4bf20bfe64a7c16b17c4f45f9bd4937d5310728e7c1d` and `ffa6accc42604c494f9fdd8182491f9514f9f7a98da751fea5987e4af8998ce1`. Clean Athena stage `/var/tmp/swear01-cpachecker-paper/hard-case-v2-cap16-athena-r11-published-stage-v1-20260729` passed independent audit with 10,009 entries / `24dc4a7a0a98fd87a81dc039713aaf77ed9607ba12210a6bfbff7963ad0b7c3c`; audit report and seal are `4c963bab95023baf372c411afe2f7b4b10dc3c15d228b18987d0a907065d466e` and `de4d5258f2f8726074c6faef561325eeea57a24ce4225d647c01225968b1e98b`. Independent immediate launch audit `/var/tmp/cap16-r11-independent-launch-closure-audit-20260729.yeTQjK` authorized one exact start with report `841fd9d0b139fb85c6a99cc4ff574df8b91da7e14517712f071d34ad82412ab0` and seal `a0a7baa0a9fb5e4ed65245764ff23d957005c9fc055a633d911c5c852f467d7d`. Unit `vguide-cap16-formal-recovery-r11-published-v1-20260729.service`, InvocationID `52f5146ea3cf4bf0b51778342396817d`, started exact 158-task attempt 4 at 2026-07-29 18:02:06 +08 on P-core sets `0,2,4,6` and `8,10,12,14`; prior attempts remain read-only and initial monitoring found zero sustained contention. Athena rebooted at about 19:34 +08 while attempt 4 was active; do not invoke r11 again. Independent audit `/var/tmp/cap16-r11-attempt4-postreboot-independent-audit-20260729.cmoxss` accepted the forensic state with report `74757f6103297dc6f2ef2386fa045738b1bf7e89b560bd2c91b5ca22c66c07c4` and seal `db0bc6a28b87f0acbb621a7c50aa5b465db6f622987ac8620f4c840697cca6e8`. The exact 158-task XML has 31 structurally complete/uncontended candidates and 127 incomplete tasks (`05a7d3db63d4d55979d226fcf1f51fbbf533a371d377a99a43d3f1aaa6d2cf5d`); monitor 5,110 samples contain zero sustained contention. Cumulative next state is 97 reusable + 127 pending, but current r11 accepts none of the new 31 because attempt4 is not frozen. Minimal r12 must add only selector `f12f124b59c926ecdeabc0c3ec1b687f5dea37e4642a0752132f831dcddafa82`, preserve `allow_final_log_only_completion=false`, and render exact attempt 5.

Accepted cap-16 r12 branch `research/hard-case-dataset-v2-cap16-formal-recovery-r12-20260729` at `3dbb3804b531fc8bf15985b17b5de5744cace24e` is the minimal attempt-4 recovery. Production changes consist only of the sealed selector literal and one existing-validator tuple entry with `allow_final_log_only_completion=false`; removing them makes the executable dataset AST identical to r11. Selector canonical SHA-256 is `f12f124b59c926ecdeabc0c3ec1b687f5dea37e4642a0752132f831dcddafa82`. Live read-only Athena validation retains the 31 complete/uncontended attempt-4 rows, produces 97 cumulative reusable and exact 127 pending attempt-5 tasks (`05a7d3db63d4d55979d226fcf1f51fbbf533a371d377a99a43d3f1aaa6d2cf5d`), and preserves the 566-entry inventory `975dc5913db2d73af3ba6966994d2d23ddd8c1ba0812ada6bb789f7e1b1843ed`. Independent reviews `/var/tmp/cap16-r12-independent-worktree-review-20260729.fmPmcO` and `/var/tmp/cap16-r12-independent-adversarial-review-20260729.yLs4r9` accepted with zero findings; seals are `1c3f0ecd0ad4ebd2582b6b6cdc9d1727918deea53dfd9824551fc1872b839b12` and `2d1bd799c3bf226fe379254aa61156626d089376f217a89f0a68ba8cac2407ac`. Immutable prerelease [`hard-case-dataset-v2-cap16-formal-prereg-r12-20260729`](https://github.com/swear01/cpachecker/releases/tag/hard-case-dataset-v2-cap16-formal-prereg-r12-20260729) is release `361745643` / `RE_kwDOSgQXyM4Vj8zr`, with archive, outer and inner SHA-256 values `c379d9916368bcd0df6cbc59d849746467d58dd2aca3c9b49431d2790c203bcb`, `c51d1a21df9df6a8b7f4a02393af98744200ca272d737a4dd2cab998288448f8` and `d5bc3a52d1211751e870e5627ccfff69333820b465de3f700dc1f69dcd868542`. Mandatory fresh postpublication audit `/var/tmp/cap16-r12-independent-postpublication-id361745643-audit-20260729.sDez8n` accepted all 12 numeric-ID downloads, reconstruction, tests, privacy and the exact 31/97/127 closure; report and seal are `13df2f18ffa57cc49453c73eebb488c584e91c920aff7795f8b69445fd4b263e` and `b2f25b939799078d6dbaac139505e8f00d1ed7b6e99308505bc000a58bc6a362`. Execution remains disabled until a separate clean-stage audit and immediate Athena no-mutation gate pass.

Clean r12 stage and launch gates then passed. Athena-native stage inventory is 10,150 entries / `edcf6ec666b16faab9dff10a3e91ae4855295af21131ccbbf3763ade2d962a50`; independent package audit `/var/tmp/cap16-r12-independent-package-audit-20260729.63gsrM` accepted with report `f5f9b994d71379910a022c68d855259a6578ba5c83f582e45f05847c9dfb9ed8` and seal `758164b60f0c9bde447883a6ac8bb35cff2e179bfafba7d8b0e37d57962c45ac`. Final exact-only live authorization `/var/tmp/cap16-r12-independent-final-launch-authorization-20260729.ROXWdK` passed AppArmor, user namespaces, cgroup/cpuset, P-core topology, disk and a 12-second foreign-load sample; report and seal are `8ff1e3eecfcd74903f735bfbf6b3558057f9ac49073180e074e1d7d7a3c20166` and `3d80633dc43684107dd01190b6272ca4e87be307899df20f2627aecf65302454`. The sole authorized start created `vguide-cap16-formal-recovery-r12-published-v1-attempt5-20260729.service` with InvocationID `accff5df86894324b08d6ce9a289a32b`. The clean build and machine-stability gates passed, and BenchExec started the exact 127-task `repetition-1-replacement-attempt-5` at 2026-07-29 22:07:48 +08 using two four-core slots on `0,2,4,6,8,10,12,14`; initial monitor samples contain no foreign offender. R12 must not be invoked again while active.

Athena rebooted again at about 2026-07-29 22:27 +08 while r12 attempt 5 was active. R12 is frozen and must not be retried. Sealed forensic audit `/var/tmp/cap16-r12-attempt5-postreboot-forensic-20260729.mOK9mo` accepted with report `61dea0e87cb83bb108839e90eaa0d7bf863a2486108406f5cd702854241b380d` and seal `dc0dd0da987a0d3ce340c407cab765faec62932c38b5b196490ceb9fc9146356`. The boot changed from `81ffe4f0-858e-4028-983b-242c16b56907` to `585f8dad-8af5-49e2-92ce-5fa9af7dfcb2`; no unit, scope or owned process survived. Of the exact 127 attempt-5 rows, six are structurally complete and uncontended (five out-of-memory and one segmentation-fault observation); `Problem102_label23` has only a final log line and is correctly rejected because final-log-only completion remains disabled. The remaining 121-task set is `ea0f93cf8bac65eaa03b3f4ebfec6e3a46181e21ffffc2aa5a8ae9782d8186e8`; cumulative reusable is 103. The monitor has 1,074 valid samples, zero offenders or contention intervals and 192 trailing NUL bytes. Minimal r13 selector is `97c6a7e4bcf013eef8ddc855b939f28ba223f630d2e088654f1eda533770ac54` and the next label is attempt 6. Because repeated abrupt reboots are now load-correlated, r13 reduces the fixed cap-16 execution from two concurrent four-core cases to one four-core case; host, stock CPU-time limits, task selection and classification remain unchanged, and the change does not use result outcomes.

Accepted cap-16 r13 branch `research/hard-case-dataset-v2-cap16-formal-recovery-r13-20260729` at `c67d9251b4bc995054a65fd8ee6d13585672e234` authenticates exact attempt 5 with selector canonical SHA-256 `97c6a7e4bcf013eef8ddc855b939f28ba223f630d2e088654f1eda533770ac54`. The exact final BenchExec log event for `c/eca-programs/Problem102_label23.yml` is accepted only as authenticated interrupted evidence and remains pending; it is never promoted to a completion. Read-only validation retains six attempt-5 rows, yields 103 cumulative reusable and renders exact 121-task attempt 6 with SHA-256 `ea0f93cf8bac65eaa03b3f4ebfec6e3a46181e21ffffc2aa5a8ae9782d8186e8`. The shared runner fixes formal workers internally by existing mode: cap-8 remains `-N 2 -c 4`, cap-16 becomes `-N 1 -c 4`; there is no user option, and cap-16 screening is unchanged. Independent audit `/var/tmp/cap16-r13-c67d-independent-code-review-20260729.DgNJG9` accepted zero Major/Minor findings with report `54fe0bf66f1617e2112c7ffb7249242242ee09d04c375b136eed9e4be4b867e0` and seal `2cf6c16a172c10aa58a4f9d6c3de17b9a7825211a0bc55c67d41f4dfeae65a01`; 79 tests passed and two external-evidence tests were skipped. No r13 task may start until deterministic packaging, independent populated-draft verification, immutable publication, fresh numeric-ID postpublication reconstruction, clean Athena staging and the exact live launch gate all pass.

Immutable prerelease [`hard-case-dataset-v2-cap16-formal-prereg-r13-20260729`](https://github.com/swear01/cpachecker/releases/tag/hard-case-dataset-v2-cap16-formal-prereg-r13-20260729) is release `361859249` / `RE_kwDOSgQXyM4VkYix`, published at `2026-07-29T15:34:38Z`. Archive, outer and inner SHA-256 values are `e3f955e999991d3760937d37af449852ded6f73e1a9f806c96834c1fd0e60466`, `ca3957da7ab5ccc6d41f43e9ff805d058f68304731ece8ccbecfda7063c270fa` and `0daf4780c89c984e8bd1e8297c167001ea2c4968166c4a2fd42981ebd82d214b`. Independent populated-draft audit authorized only the single publication PATCH. Mandatory fresh postpublication audit `/var/tmp/cap16-r13-independent-postpublication-id361859249-audit-20260729.wvU29H` accepted 395 checks, all 12 numeric-ID downloads, deterministic reconstruction, exact immutable/not-latest state, source/privacy closure, the 6/103/121 partition and 79 tests with two skips; seal, evidence and result hashes are `43f1942c9251f235cf10e109dd0e5a5c5c2fd2ad9eea6affffc29defff6a4dd6`, `87dc1e63f48303dfcf0ea6fcbd83e178765a886e2893f27557746393db08d169` and `295d794eda9e170b4137331c52fe129257ebabd843712c67bb16f52d62cc6bc8`. One earlier postpublication invocation used a mistyped transient predecessor directory and failed closed without verdict or mutation; the audit-generated `latest-postpublication-audit.path` pointer, not a hand-copied temporary suffix, identifies the authoritative evidence above. Publication does not authorize staging or execution.

Outcome-independent Phase-C integration remains on branch `research/hard-case-dataset-v2-phase-c-prepin-r5-cap16-r11-20260729`, now at `7a68c4ddbda722141e50d955a92e59ef7ac61721`. It ports the exact attempt-4 selector byte-semantics onto the prior reviewed integration without importing cap-8 producer recovery. Independent audit `/var/tmp/cap16-phase-c-integration-independent-review-20260729.TtBMKs` accepted zero findings; report and seal are `1caa12aa17d02ff05aad861ee15d7eee59a0366e6444a8fc1a741eff1f62a6ad` and `3cac401f4c166e81773f65c4d86a55990714779da249578a21d903af75eb5344`; 69 tests pass with two external-evidence skips. Final Phase-B aggregate and cap-8 saved-head/inventory constants remain fail-closed placeholders; no Phase-C task has started.

## Generic attempt-independent formal recovery

Code `6d35de92f6` replaces per-interruption selectors with one append-only
recovery protocol. Actual-tree migration replay passed for cap-8 (350 settled
rows: 347 reusable, three verifier failures) and cap-16 attempts 0–4
(97 settled rows: 93 reusable, four verifier failures). The frozen remaining
work uses 16-task cap-8 and 8-task cap-16 micro-shards; cap-16 remains
single-case `N1/c4`. See [[Generic Formal Recovery Amendment]].

The generic amendment prerelease [`hard-case-dataset-v2-generic-formal-recovery-prereg-v1-20260730`](https://github.com/swear01/cpachecker/releases/tag/hard-case-dataset-v2-generic-formal-recovery-prereg-v1-20260730) is immutable release `361958562`. Archive SHA-256 is `e6044665ce258ed44cbd9d87733efaa2a1bc90777b8a08db924b4dbf63217ec4`; outer checksums are `0f4ad27c9f890e8c69528cd65e6f40fd7cdad6329a22a617d62b295aeed46aee`. Mandatory fresh download verification passed both checksum layers, safe extraction, exact code/Wiki pins and 63 tests; summary `45df31d142986bc1cbbd3486c0e2e4e83774a76c37158853a4a943ea298d9e56`. New append-only micro-shard recovery attempts are now authorized.

## Load-monitor duration serialization amendment

Cap-8 repetition-2 attempt 8 completed all 16 structural XML rows, then failed
before its completion marker, taint manifest or ledger mutation because the
loader compared a rounded `10.0`-second duration to the contention boolean.
The producer had measured `9.999520` seconds and correctly emitted
`contended=false`. Result, BenchExec log and monitor SHA-256 values are
`6fda96c4...12f5`, `3b6f35fc...bb04` and `b13d206e...cd7f`;
postfailure state `cac98d6b...ee9` still reports repetition 2 as 160 accepted
and 110 pending.

Reviewed code `f0649300aa9b865641f180b72f93155e91b0dd40` fixes the shared
trust boundary without naming an attempt. It accepts either contention boolean
only in the canonical millisecond bin that straddles exactly ten seconds,
requires finite canonical numeric evidence, and bounds the independent
wall/monotonic comparison to half a millisecond plus ten microseconds. Values
outside that bin still fail closed. Both bounded reviewers approved the final
diff; 116 tests pass with three environment skips. Read-only replay taints nine
contention-overlapping rows and leaves seven structurally complete rows
eligible for authenticated reuse, but no row may be accepted until this
outcome-independent amendment is published immutably and freshly downloaded
and verified.

Immutable v1 preregistration release `362322120` and its mandatory numeric-ID
fresh replay passed (`1e035783...cf7`), but the subsequent pre-run production
state validation stopped before the runner, benchmark task or output mutation.
Integrated
Phase-C code had accidentally made markerless legacy missing-monitor coverage
reject instead of conservatively tainting uncovered rows. After restoring that
documented rule, actual-tree replay exposed a maximum authenticated
wall/monotonic delta of 0.539 ms in an older monitor, slightly above v1's
0.510 ms comparison bound. No task, marker, taint or ledger entry was created.
V1 remains immutable failed preflight evidence and is never used.

Corrected code `0a9f6e75014dacffd574a4b3571adc050691e4b1` retains strict
rejection for current complete-monitor attempts, restores conservative
`missing_load_monitor_coverage` classification only for authenticated
markerless legacy evidence, and changes only the independent clock-comparison
epsilon from 10 to 50 microseconds. Canonical millisecond, finite-number and
exact threshold-bin checks are unchanged. Actual cap-8 seed/ledger replay again
returns 270/0 and 160/110 byte-equivalent state; 116 tests pass with three
environment skips. Both bounded reviewers approved. V2 immutable publication
and fresh numeric-ID verification were required before production replay.

Corrected immutable v2 preregistration is release `362329899`; outer checksums
are `07490dc2...4449`. Mandatory numeric-ID download, safe extraction, exact
code/Wiki pins, both targeted tests, attempt-8 taint replay and the full actual
production seed/ledger replay passed with report `5d30932d...159d`. The
subsequent lock-held production preflight stopped at the expected P-core lock
with byte-identical state before/after; report `fd6e7ec4...b13c`, zero tasks.
Unit `vguide-cap8-load-monitor-rounding-v2-wait-20260730.service` is launched
and waits for unrelated P-core load to clear before authenticating the saved
attempt and continuing its fixed pending shard.

The v2 gate later passed and the stock build and machine checks completed, but
recovery stopped before any new benchmark task. The generic recovery command
had synthesized incomplete-attempt teardown and reserved exit `125` even
though attempt 8 already had structurally complete XML and canonical normal
monitor/machine teardown. The completion validator correctly rejected that
mixed state. The failed invocation created only its append-only
revision-addressed recovery-evidence namespace; no attempt marker, taint,
replacement plan or aggregate-ledger row was written. The production state
remains cap-8 270/0 and 160/110, while the cap-16 waiter remains queued.

Outcome-independent correction `977b509732437e12956a6f50a12f1428948debaf`
does not name attempt 8 or change any task, limit, classifier, host, concurrency
or acceptance criterion. A markerless complete XML result may reuse only all
three exact canonical normal teardown files. A markerless incomplete result
must use all three versioned recovered files. Partial, symlinked, relocated,
mixed, malformed or conflicting evidence fails closed. If the failed v2
versioned namespace already exists, it is authenticated but is not substituted
for the canonical normal teardown of the complete attempt; every prior byte is
preserved. Actual-tree read-only replay selects the canonical evidence and
leaves the 983-entry production digest unchanged. Both bounded reviewers
approved; 116 tests pass with three configured external-evidence skips
(`e8d08657...b29c`). Immutable prerelease
[`hard-case-dataset-v2-load-monitor-rounding-prereg-v3-20260731`](https://github.com/swear01/cpachecker/releases/tag/hard-case-dataset-v2-load-monitor-rounding-prereg-v3-20260731)
is release `362580781` / `RE_kwDOSgQXyM4VnIst`; outer checksums are
`2c3baace...7558`. Mandatory fresh numeric-ID download verified all 18 assets,
the annotated tag and code pin, 116 tests, the 17-page Wiki archive, unchanged
production state and the canonical attempt-8 teardown selection. Verification
report and postpublication audit hashes are `f090f998...d05` and
`0cbca8e9...bb88`. Only affected or pending tasks run; accepted rows are never
rerun.

The first postpublication waiter ran zero benchmark tasks and produced no launch
authorization. Its availability gate observed only the eight measurement CPUs,
so it could miss foreign work on their sibling SMT threads. It was stopped
before the runner and replaced under the frozen pre-task operational-correction
policy. Invocation `7fd71a72...8ff5` keeps measurement CPUs
`0,2,4,6,8,10,12,14` unchanged but observes every P-core logical CPU `0-15`.
A separate 60-second availability monitor now records Valkyrie, Athena and
Cthulhu without changing the frozen host assignment or touching foreign
processes. Its corrected v2 readiness view checks persistent user-manager
delegation, available controllers and AppArmor rather than requiring an
inactive `benchexec.slice` to retain `cpuset`. A zero-task transient probe
confirmed that systemd enables `cpuset cpu memory pids` when a
`Delegate=yes` scope starts and removes the idle controller state after the
scope stops. Formal execution still requires its exact in-scope BenchExec
preflight.
The v2 monitor runs under Invocation `b91e9814...2c0e`; its script and
operational-correction report are `523477b5...6d53` and
`568b7e70...923d`. The v1 script and final log remain preserved.

A persistent Valkyrie user timer,
`vguide-three-host-capacity-check-30min.timer`, also invokes the same
three-host snapshotter at every wall-clock `:00` and `:30`. It is pinned to
Valkyrie with `ConditionHost=valkyrie`, survives logout and reboot through
the enabled user timer, and writes a separate append-only 30-minute log plus
an atomic latest snapshot. The check observes all three independent hosts.
On Valkyrie it also summarizes a completed structural shard and launches the
next frozen-order exploratory shard only when no CPAchecker/BenchExec process
is active and four sibling-complete physical P-cores are below 50% usage.
Shards 003--007 are frozen as 16/16/16/16/14 tasks from pending-manifest
indices 32--109. Ambiguous, interrupted or malformed evidence fails closed;
these runs remain exploratory and cannot enter the formal ledger directly.

The first generated definitions for shards 003 and 004 incorrectly stored
the `--heap` and `--timelimit` arguments in XML `value` attributes. BenchExec
accepts argument values as element text, so both attempts ended structurally
but every row was `ERROR (1)` before CPAchecker started. All 32 rows are
quarantined as configuration failures and are never accepted or used for
selection. Their bytes remain append-only. The timer was stopped before a
third affected launch; unlaunched definitions 005--007 were corrected with
zero tasks run, and the generic scheduler now rejects ERROR/INVALID/EXCEPTION
summaries and prepares same-task append-only retries. Shard 003 retry 1 is
complete. At 2026-08-02 15:30 +08:00, all seven valid shards covered the
frozen 110-task pending population exactly once: 66 TIMEOUT, 15 OOM, two Java
OOM, one timeout with Java OOM, two segmentation faults, 13 correct false and
11 correct true. Aggregate `788847e6...3be` verifies every result and monitor
hash plus exact frozen task order. The two original 16-row configuration-failure
attempts remain quarantined, and the formal ledger remains unchanged.

## Post-hoc relaxed-evidence amendment

The owner [approved](https://github.com/swear01/cpachecker/issues/16#issuecomment-5156789439)
stopping cap-8 formal reruns and composing the final candidate dataset from the
authenticated formal rows plus the completed relaxed-monitored rows. This is a
post-hoc evidence-acceptance change, not a mutation or relabeling of the old
formal ledger. Foreign load, thermal-throttle counters and swap activity are
advisory; exact task identity, complete result columns, frozen runtime closure,
result and monitor hashes, and per-row monitor coverage remain mandatory.
Wrong results, segmentation faults, ERROR, exception, signal, parser,
configuration and infrastructure failures remain excluded.

Policy `190265a5...e2e` deterministically composes all 270 cap-8 candidates.
The result contains 26 stable hard-solved and 222 stable-unsolved tasks in the
248-task primary candidate set, plus 19 solved-fast tasks and three verifier
failures outside it. Classification and hard-portfolio hashes are
`d317e13e...acac` and `63bb7f34...1150`; the formal ledger is byte-unchanged.

Cap-16 uses the same relaxed-monitored acceptance boundary for only the frozen
63 repetition-1 and 224 repetition-2 pending tasks. The original 155 reusable
and six verifier-failure Athena rows remain preserved. Valkyrie still runs one
`N1/c4` case at a time in the existing deterministic eight-task shards. A
three-host scheduler checks capacity at wall-clock `:00`, `:15`, `:30` and
`:45`, but launches only on Valkyrie and only on a four-core subset whose four
physical P-core sibling pairs are below 50% usage. Invalid or conflicting
evidence blocks the scheduler. Every UTC quarter-hour permits at most one
externally journal-anchored authorization, which binds the task inventory,
runtime closure, scheduler, selected cores, boot and systemd unit before
launch. Same-boot abnormal termination is never retryable. Boot-change row
recovery additionally requires the exact systemd invocation, a lifecycle
heartbeat within 60 seconds of the previous boot boundary and confines any
systemd teardown record to that authenticated boundary; only structurally complete, monitor-covered rows are
retained before retrying the remaining task identities.
Attempt inputs are staged durably and atomically published after external
authorization. Terminal evidence is also atomically published with a
create-only per-attempt anchor. A clean authenticated finish remains normal
completion even if the scheduler first summarizes it after a later reboot.

### Pre-task cap-16 launcher correction

The first Valkyrie cap-16 authorization at 2026-08-02 22:15 +08:00 ran zero
benchmark tasks. Its systemd unit exited before lifecycle start, monitoring,
BenchExec or result initialization because the relative `SHA256SUMS` entries
were checked from the scheduler working directory instead of the attempt
directory. Attempt `r1-r1-s000-1ceca25345a4-a001` remains byte-preserved and
is classified as pre-task abandonment; its eight task identities remain
pending. Evidence `77c509c6...f9f3` and a frozen operational-correction
registry authenticate the predecessor runtime. Future attempts run the same
inventory check with the attempt directory as `cwd`. No task, runtime limit,
verifier configuration, acceptance rule or measured output changed, so the
frozen operational-correction policy requires neither an experimental
revision nor a release.

The second authorization at 2026-08-03 06:30 +08:00 also ran zero tasks. The
benchmark definition referenced a byte-identical stage-local copy of
`unreach-call.prp`; BenchExec matches each YAML task property by file identity,
so all eight tasks were unselected and its result statistics reported `0
Files`. Attempt `r1-r1-s000-1ceca25345a4-a002` remains byte-preserved and its
eight identities remain pending. Evidence `92c48dba...593b` authenticates the
predecessor runtime, journals, output inventory, and zero-row result. Future
definitions use the same frozen property directly from the pinned
SV-Benchmarks checkout. This pre-measurement path correction changes no task,
property content, verifier, limit, classifier, or measured row, and creates no
experimental revision or release.

Attempt `r1-r1-s000-1ceca25345a4-a003` completed all eight stock rows, but its
load monitor exited when a process disappeared between `/proc` enumeration and
reading `/proc/<pid>/status`. Six rows end within the authenticated monitor
interval; the last two do not. Evidence `e6d3e38c...7781` freezes the complete
result, monitor prefix, traceback, predecessor runtime, and exact six/two
partition. Generic row-level recovery accepts only the six structurally
complete, fully monitored rows and leaves the uncovered two pending. Future
monitors reuse the existing `ProcessLookupError` guard already present in the
later reviewed dataset code. Task selection, verifier behavior, resource
limits, and row-classification rules remain unchanged.

Attempt `r2-r2-s000-1f2c050d6103-a001` completed all eight stock rows with exit
status 0, but two lifecycle heartbeat `MESSAGE` values were stored as adjacent
journal fragments that shared PID and realtime timestamp.
`attempt_lifecycle_entries` decoded each fragment independently and
fail-closed with `attempt lifecycle journal entry is malformed`, so no
`summary.json` could be written and the scheduler remained blocked. Evidence
`f5b7a1a1...f840` freezes the split journal pairs, unit journal, attempt
inventory, and predecessor runtime. The correction reassembles exactly two
such fragments when concatenation decodes to a lifecycle dict and otherwise
keeps fail-closed. The authenticated complete summary is terminal
`21487260...94b2` with anchor `4d35aee5...37e1`; ledger pending is now
`0 + 216`. No task, verifier, limit, classifier, or measured row changed; no
experimental revision or release is created.

Attempt `r2-r2-s007-3e1a04c146fd-a001` completed all eight stock rows with exit
status 0, but summarize failed closed on
`formal load-monitor offender is inconsistent`. The writer set `contended`
from the unrounded monotonic duration while persisting
`duration_seconds=round(duration, 3)`; one offender had unrounded duration
slightly below 10.0 s, rounded `duration_seconds=10.0`, and `contended=false`
(the same class of threshold-bin mismatch previously seen on formal Cap-8
attempt 8). Evidence `7c2433fb...afa6` freezes that boundary sample, journals,
attempt inventory, and predecessor runtime. The correction derives `contended`
from the same rounded `duration_seconds` that is written and accepts only that
historical threshold-bin mismatch when validating existing monitors. The
authenticated complete summary is terminal `75fb4fa7...a91e` with anchor
`6d320576...187e`; ledger pending is now `0 + 160` with settled campaign rows
`63 + 64`. No task, verifier, limit, classifier, or measured row changed; no
experimental revision or release is created.

## Cap-16 pending-only host migration preregistration

Athena's second reboot under clean cap-16 `N1/c4` micro-shard execution
triggered the frozen migration gate. The owner chose pending-only migration
to Valkyrie: authenticated Athena rows remain byte-preserved, and neither
completed repetition-1 rows nor the full cohort are rerun. The frozen seed
contains 161 settled repetition-1 rows (155 reusable and six verifier
failures); exactly 63 repetition-1 and 224 repetition-2 rows remain pending.
The pending order is the unchanged 224-task parent manifest and is partitioned
into eight and 28 deterministic 8-task shards.

The stock CPAchecker, SV-Benchmarks, BenchExec, JDK, solver, property,
configuration closure and 900/910/920-second limits are unchanged. Valkyrie
runs one four-core cap-16 case at a time and only after cap-8 releases the
experiment P-cores. Host-stratified classification never applies the
200-second threshold across hosts: mixed-host correct/correct is
`cross_host_runtime_out_of_scope`; repeated timeout, OOM or semantic UNKNOWN
may be `stable_analysis_unsolved`; correct/unsolved is `mixed`; verifier,
wrong-result and infrastructure failures remain excluded or quarantined.

The frozen implementation is `8fb50099c89afb3c557f765e20a20e89dd1aa392`.
Manifest, export, migration, seed and protocol SHA-256 values are
`7ad21cb5...49f`, `31151a15...c4`, `6e9ab8ab...253`,
`77b88336...e6e` and `7059921c...a846`; the package inventory is
`e621fc42...7f8`. Local full-evidence replay passed with report
`3b1661c1...e00f`; live-state snapshot `40d3c1aa...f7084` records cap-8
160/110 and cap-16 161/63 + 0/224 before publication. Failed exporter
development attempts were preprocessing-only, preserved append-only and ran
zero benchmark tasks. The Wiki commit, immutable prerelease `362273889` and
mandatory fresh numeric-ID replay `0e31a627...e58f5` all passed; migrated
execution remains queued behind the active cap-8 run.

## Phase-C Valkyrie host alignment

Phase-C preparation `268a81fe60` supersedes the never-executed Athena
cap-16 probe profile. The already-triggered hardware migration gate fixes both
strict EMPTY-provider cohorts to Valkyrie, `/usr/bin/python3.10`, PyYAML 5.4.1,
the Valkyrie P-core lock, and BenchExec `N8/c1`. This changes no task,
classification, limit, CPAchecker runtime, provider, telemetry rule or
downstream split; it only prevents cap-16 Phase C from returning to the host
that crossed the frozen reboot threshold. The combined Phase-B/Phase-C/Phase-D
branch is `issue16-phase-cd-host-migration-integration`.

The cap-16 probe identity, plan, result, process descriptor and markerless
recovery fixtures now authenticate Valkyrie and reject the superseded host
profile. Full verification passed 115 tests with three expected
environment-dependent skips; log SHA-256 is
`f73ab9463822ff3d2173a6dbcaf9f758da03d8442a458490a32ec3933b6d0e0c`.
All Phase-B aggregate pins remain pending, so no Phase-C output can be created
and no Phase-C benchmark task has started.
