# Reproduction

新實驗適用 [持續 LLM 使用授權](Research-Convergence#持續-llm-使用授權--2026-09-23)；下列歷史 packet 的精確呼叫上限與唯讀重現指令維持原意，不是後續研究的付費批准關卡。

## Issue 278 fresh direct-generation qualification

After explicit owner authorization on2026-09-23, the prepared3production requests were executed without changing system/user text. All3complete raw answers were replayed unchanged through the existing verifier; two solved and one timed out. The fixed first answer was then replayed twice in full versus twice with exactly its three loop-index/tracked-index relations removed, preserving the other seven candidates. FullTRUE twice versus removedtimeout twice is a single-case relation-group contrast, not proof of individual necessity or population benefit.

Use `reports/predicate-representation-goal-20260922/next-generation/check_fresh.py` for a read-only audit. It authenticates the3HTTP starts, zero retries,6329total tokens, response/cache/consumer identities, exact removed candidate set, seven verdicts and62actual precision members. Runtime/source/config and exact commands are in the frozen plans; the four additional causal runs have a separate prospectiveCAUSAL-PLAN and no model calls. `FINAL-REPORT.md` maps each Goal requirement to retained evidence. No launch/retry follows from running the checker.

The earlier manual-reference recipe below is preserved as a distinct checkpoint, not relabelled as model generation. The current route still needs automatic C export and normal reparse; direct nesting in an unreparsed CFA remains unqualified. JSON+c: stays unchanged, and no general prose/quantifier translator was added.

## Issue 278 array reference route

The qualified route uses existing array abstraction, built-in C export, and normal C reparse before VGuide. It does not install a quantifier solver or bypass native scope/SSA guards. Original source and raw LLM response remain unchanged. Use the exact frozen runtime, source, spec, resource limit and replay metadata in `reports/predicate-representation-goal-20260922/`; `python3 check.py` is read-only and launches no experiment.

1. Run the original source with `predicateAnalysis-arrayAbstraction.properties`, Linux32 and the reachability specification. The qualified export preparation used5CPU seconds and `cpa.arg.export=false`, and wrote `abstracted-arrays.c`; require `Array abstraction status: PRECISE`. Its UNKNOWN is an export-stage outcome, not the final solve. Turning off ARG visualization avoids a retained nested ARGStatistics NPE after interrupted analysis and does not disable C export or verification.
2. Reparse the generated C under `predicateAnalysis-vguide.properties`. The captured first-spurious request exposes N24 and real `__array_index_a` / `__array_value_a` scope. Direct CFA nesting still lacks rebuilt AST scope and is not this route.
3. Use the existing `loop-head-candidate-v1` JSON envelope. Both comparison arms share `c: N == 100000`, `c: (0 <= i) & (i <= N + 1)`, `c: (0 <= __array_index_a) & (__array_index_a < 2*N+2)` at that actual head. The treatment adds:

```json
{"predicate":"c: (!((0 <= __array_index_a) & (__array_index_a < 2*i))) | (__array_value_a == 0)","loop_head":"N24","role":"supporting"}
```

These pure scalar comparisons return0/1, so bitwise composition is valid here; this is not a general replacement for C short-circuit operators. The current pure-expression contract rejects `&&`, `||` and `?:`. Index-domain bookkeeping must survive projection. All candidates are PRECISION_ONLY features, not assumptions.

The experiment's `auto-witness/setup/request-1.json` is the actual production request; `auto-witness-domain/outcome-plan.json` freezes exact candidate contents/cache hash/command/config/limits. It uses replay-only operation without API credentials, one round, one sample, compiler/repair/L3/usefulness gate disabled, and60CPU/90wall/2G per comparison. Both repeats confirm TRUE with the prefix and timeout without it. Fourteen native formula readbacks match actual local precision. The final prototype02 C export equals prototype01 byte for byte and the254 predicate consumer classes are identical, so later integer-promotion hardening does not substitute a different consumer result.

This packet explicitly uses a **human projection of a saved LLM relation**, not fresh model generation or an automatic prose translator. Stage files with `witness-domain` are earlier manual scalar-source controls; do not pool them with `auto-witness-domain` or claim multiple benchmark solves. The existing #269 experiment is not reopened by these commands. For new runs, capture actual head/context and preregister their separate resource limits before executing.

## Workspace layout

```text
WORK/
  cpachecker/          clean implementation branch
  cpachecker-stock/    detached clean upstream worktree
  sv-benchmarks/       pinned sparse checkout containing c/
  bench-defs/          pinned benchmark definitions
  benchexec/           pinned BenchExec
```

Use the CPAchecker CI JDK 21 image pinned by digest:

```text
registry.gitlab.com/sosy-lab/software/cpachecker/test:jdk-21
sha256:d10cf689c1317a26b8639b851d1a5eed26252c48dd88460beaf1829a37334f95
OpenJDK 21.0.11+10 (Ubuntu build)
```

## Build

```bash
ant -Divy.disable=true
```

The full unit suite passes in that exact CI image. Temurin 21.0.10 on the host crashed in Z3 4.12.5, and forcing the bundled Z3 or changing only `libstdc++` did not fix it. Those host runs are rejected; they are not evidence against the code. This correction is why the exact CI runtime is pinned instead of documenting a generic JDK 21 path.

On a large-memory host, JavaBDD's automatic initial-table calculation can overflow before `configuration-checks` runs. The formal runner therefore sets `JAVA_TOOL_OPTIONS=-Xmx4g` only for that gate; the setting is not inherited by calibration, the full baseline or witness validation.

`config/predicateAnalysis-vguide.properties` is safe-by-default and leaves `vguide.enable=false`. An augmented run must explicitly supply all three values:

```text
--option vguide.enable=true
--option vguide.endpoint=http://127.0.0.1:8000/v1/chat/completions
--option vguide.model=<exact-model-id>
```

## Baseline

```bash
env -u DEEPSEEK_API_KEY -u OPENAI_API_KEY \
  JAVA_HOME=/path/to/extracted-ci-image/usr/lib/jvm/java-21-openjdk-amd64 \
  scripts/vguide/run-stock-baseline.sh \
  "$WORK/cpachecker-stock" "$WORK/sv-benchmarks" \
  "$WORK/bench-defs" "$WORK/benchexec" "$WORK/baseline-v1"
```

The runner checks all four revisions, clean stock status, forbidden LLM environment, P-core topology, config closure, compiled classes, task hashes, an empty output directory and the exact OpenJDK 21.0.11 runtime before BenchExec. The runtime comes from upstream's pinned CI image (`sha256:d10cf689c1317a26b8639b851d1a5eed26252c48dd88460beaf1829a37334f95`); absolute image-root symlinks are materialized as byte-identical files, producing the required JDK tree SHA-256 `867ff62e01a0936fc0a90ceae27338be1973559767ef0717896f8d64f780ece6`. The runner rejects any other tree. It first performs a clean JAR build, the full unit suite, configuration checks and integration tests, with P-core affinity and retained logs. It then performs three repetitions of the fixed balanced ten-task infrastructure calibration declared in `scripts/vguide/baseline.py` before the full run and captures machine state before execution, after calibration, after the full run and after witness validation.

Every BenchExec scope changes to the stock checkout before container setup, exposes only that checkout through an ephemeral overlay, keeps the remainder of `/` read-only and hides `/home`. This prevents a caller working directory below `/home` from disappearing during tool-info initialization while preserving writable, captured witness output without host writes. BenchExec is started with a fixed minimal environment (`HOME`, locale, `PATH`, `JAVA`, and `PYTHONPATH`) so its result XML cannot persist unrelated credentials or session-specific variables from the invoking account.

BenchExec's preflight must report `cpuset`, `cpu`, and `memory` cgroups. On
this host,
`/etc/systemd/system/user@1058.service.d/90-benchexec-delegate.conf`
persistently delegates `cpu cpuset memory pids`. Systemd enables these
controllers dynamically while the launcher-created
`systemd-run --user --scope --slice=benchexec -p Delegate=yes` scope is
active and may remove them again after the scope stops. Consequently, an
idle or absent `benchexec.slice`, or an empty idle
`benchexec.slice/cgroup.subtree_control`, is not a readiness failure.

The exact `python3 -m benchexec.check_cgroups --no-thread` preflight must pass
inside the delegated transient scope before a benchmark starts. A manual
`subtree_control` write, an idle-slice file check, or an affinity-only run is
not an accepted substitute.

## Result processing

```bash
scripts/vguide/baseline.py summarize \
  --result baseline-v1/results/<result.xml.bz2> \
  --task-manifest baseline-v1/generated/svcomp27-loops-stock.manifest.json \
  --output-dir baseline-v1/summary
```

The formal runner invokes this automatically, verifies exact manifest membership, produces overall/per-set resource distributions and dataset strata, and then validates every correct YAML witness. `hard-over-200s.csv` contains only correct results above the CPU threshold; `unsolved.csv` contains only UNKNOWN/resource/verifier failures; wrong verdicts are quarantined from both. BenchExec preserves CPAchecker's relative `output/` directory when retrieving results, so witness discovery and generated validator requirements use `${taskdef_name}/output/witness.yml`. It renders separate validation definitions from the pinned official `cpachecker-validate-correctness-witnesses-v2.xml` and `cpachecker-validate-violation-witnesses-v2.xml` files; the resulting evidence is written to `provenance/witness-validation-manifest.json` and `summary/witness-validation.json`. The `provenance/artifact-manifest.json` file is written last, including on a post-preflight failure when possible.

## Hard-case dataset v1

The v1 release tag retains the frozen 391-task runner. The current discovery
branch intentionally advances `run-stock-dataset.sh` to v2.

## Hard-case dataset v2 discovery

Capture every full Git revision with `git rev-parse HEAD`; never expand an abbreviated hash by hand in provenance or release assets.

Create the outcome-independent incremental and per-host manifests:

```bash
scripts/vguide/dataset.py difference \
  --manifest /path/to/cap8/candidate-manifest-license-audited.json \
  --exclude-manifest /path/to/v1/candidate-manifest-license-audited.json \
  --sv-benchmarks "$WORK/sv-benchmarks" \
  --output-dir /path/to/incremental-screen-manifests
```

Verify the three shards by recomputing their assignment:

```bash
scripts/vguide/dataset.py validate-shards \
  --manifest /path/to/incremental-screen-manifests/candidate-manifest.json \
  --shard-manifest /path/to/incremental-screen-manifests/candidate-manifest-athena.json \
  --shard-manifest /path/to/incremental-screen-manifests/candidate-manifest-cthulhu.json \
  --shard-manifest /path/to/incremental-screen-manifests/candidate-manifest-valkyrie.json \
  --sv-benchmarks "$WORK/sv-benchmarks"
```

Because the frozen Cthulhu host remained persistently occupied, generate and
validate its fixed outcome-independent r4 reroute:

```bash
scripts/vguide/dataset.py reroute-cthulhu \
  --manifest /path/to/candidate-manifest-cthulhu.json \
  --sv-benchmarks "$WORK/sv-benchmarks" \
  --output-dir /path/to/cthulhu-reroute
scripts/vguide/dataset.py validate-reroute \
  --manifest /path/to/candidate-manifest-cthulhu.json \
  --reroute-manifest /path/to/cthulhu-reroute/candidate-manifest-athena.json \
  --reroute-manifest /path/to/cthulhu-reroute/candidate-manifest-valkyrie.json \
  --sv-benchmarks "$WORK/sv-benchmarks"
```

Use r3 code `99bc3800cce4da16ec0cbf108af6197595a54ff3` for the
original shards and r4 code
`9701fce2b28672ba6da91ea2b1b10df3f715d6ba` only for the two Cthulhu
reroute manifests. Athena's two original-shard attempts were interrupted by
reboots and are not reused. Generate and independently validate the
outcome-independent r5 recovery with code
`9c8776e1c3493e3153a7d0b0fc036a915b4b2679`:

```bash
scripts/vguide/dataset.py athena-recovery \
  --athena-manifest /path/to/r3/candidate-manifest-athena.json \
  --athena-reroute-manifest /path/to/r4/candidate-manifest-athena.json \
  --sv-benchmarks "$WORK/sv-benchmarks" \
  --output-dir /path/to/r5-athena-recovery
scripts/vguide/dataset.py validate-athena-recovery \
  --athena-manifest /path/to/r3/candidate-manifest-athena.json \
  --athena-reroute-manifest /path/to/r4/candidate-manifest-athena.json \
  --manifest /path/to/r5-athena-recovery/candidate-manifest-valkyrie.json \
  --sv-benchmarks "$WORK/sv-benchmarks"
```

The only valid r5 output is the Valkyrie-only 160-task manifest
`59681ac7dbbf177ae6a4ce3cfd3bd5e5b45d57658c1d6ed467c74e1cd4f60f04`.
Its [r5 preregistration](https://github.com/swear01/cpachecker/releases/tag/hard-case-dataset-v2-prereg-r5-20260727)
was remotely downloaded and verified before execution. Run each pinned
Phase-A manifest once in a distinct output directory:

```bash
env -u VGUIDE_LLM -u DEEPSEEK_API_KEY -u OPENAI_API_KEY \
  JAVA_HOME=/path/to/pinned-jdk-21 \
  scripts/vguide/run-stock-dataset.sh \
  "$WORK/cpachecker-stock" "$WORK/sv-benchmarks" "$WORK/benchexec" \
  /path/to/candidate-manifest-$(hostname -s).json /path/to/stock-output
```

A sparse SV-Benchmarks checkout must also include `c/properties/` and
`c/eca-rers2018/properties/`. Before launch, load every selected YAML with the
pinned BenchExec task-definition parser and resolve all input, required and
property-file patterns. Git revision and clean-status checks alone do not
prove that a sparse worktree materialized those tracked dependencies.

The runner rejects a manifest assigned to another host. It renders 120 s CPU,
130 s hard-CPU and 140 s wall limits. Its screen summary emits the five
outcome strata and `candidate-manifest-analysis-survivors.json`. The two
subsequent 900-second stock repetitions use that manifest on the same host;
Phase A itself is not passed to the two-repetition summarizer.
The r4 runner authenticates the result XML hostname against both its CLI host
and manifest provenance. It accepts exactly one combined or official-only
result XML, compressed or uncompressed; this corrects the r3 postprocessing
lookup without changing completed raw measurements.
The runner records package thermal-throttle and kernel swap-I/O counter
deltas during a ten-second preflight and across the screen. Nonzero deltas are
provenance warnings, not acceptance failures. Cross-host snapshots and
missing, non-integer or decreasing counters remain fail-closed.
Failures after output initialization retain after-state and an artifact
manifest without replacing the original nonzero exit status.

### Phase-A host launch notes

The accepted original 106-task, r4 reroute 54-task and r5 recovery 160-task
packages all ran on Valkyrie and produced 91, 45 and 134 survivors: 270 total.
Athena rebooted during two attempts after 24/107 and 57/107 complete rows;
both are evidence only and never enter survivor selection. Exact accepted and
partial hashes are centralized in
[Results](Results#hard-case-dataset-v2-phase-a-discovery-complete).

The r5 run output's `provenance/candidate-manifest.json` is a provenance copy,
not a standalone input bundle: its relative
`corpus/properties/unreach-call.prp` was not copied beside it. Use the released
preregistered input, which includes that relative property copy, for reruns.
The raw XML and the summary survivor bundle (including
`summary/corpus/properties/unreach-call.prp`) remain independently verifiable;
this packaging caveat does not alter classification or survivor selection.

Package thermal-throttle and kernel swap-I/O deltas are disclosed provenance
warnings rather than acceptance failures. Container isolation, P-core
cgroups, complete results, parseable CPU/wall metrics, correctness checks and
host/manifest authentication remain mandatory.

## Hard-case dataset v2 Phase B

Code `45398816634b556c6280b29a4cdf72762347afb9` freezes the three accepted
Phase-A manifest/raw-result/survivor triples listed in
[Hard-Case Dataset](Hard-Case-Dataset#dataset-v2-strict-outcome-rule) and
[Results](Results#hard-case-dataset-v2-phase-a-discovery-complete). It
reauthenticates their task topology, exact evidence hashes and 91 + 45 + 134
survivor counts before producing the parent-ordered 270-task formal package:

| Phase-B r6 artifact | SHA-256 |
|---|---|
| `candidate-manifest-valkyrie-formal.json` | `e8aed1d26a0920bfef4964d495d86b69bbad666efb8d72e87462f297ca243855` |
| Package `artifact-manifest.json` | `a20797345df1bef6d5be5356906ee106b75b374b0d6cd2adfbc56cc5c3e65fef` |
| Package aggregate | `6c4592e158e037179d431f161c87cb494c7a22b00a9774d689ebe9b94b58f14c` |

`scripts/vguide/run-stock-formal-dataset.sh` is Valkyrie-only. Its arguments
are the clean stock, SV-Benchmarks and BenchExec checkouts; the frozen formal
package and 320-task parent; the three ordered Phase-A
manifest/result/survivor triples; and a new output directory. It renders
900 s CPU, 910 s hard-CPU and 920 s wall limits, then runs exactly two
sequential four-P-core BenchExec repetitions.

The runner fails closed on evidence, repository, package-topology or runtime
drift. Its closure pins the stock/SV-Benchmarks/BenchExec revisions, JDK, Ant,
system Python and Python libraries, stock `lib/java`, semantic CPAchecker JAR,
formal package and saved research scripts; it rechecks them during success
and failure teardown. LLM-related environment variables, a nonempty or
overlapping output path, loose compiled classes and a non-Valkyrie host are
rejected.

The cooperative P-core lock excludes only another compliant VGuide runner.
For r8, a standard-library monitor on E-core CPUs 16–23 samples `/proc` once
per second, excludes the formal runner process tree, groups all other thread
CPU deltas by process and observes P-core logical CPUs 0–15. The preregistered
contention threshold is at least 50% of one CPU equivalent for 10 consecutive
seconds by one foreign process. Launch waits until ten samples exist and the
latest has no sustained contender; smaller or shorter background activity
does not block the experiment. The preregistration release
`hard-case-dataset-v2-formal-prereg-r6-20260727` was published from code
`45398816634b556c6280b29a4cdf72762347afb9` and preregistration Wiki
`09b9d924f71d6c3042b30c0f8d8a6439011d8487` before either repetition. Its
deterministic archive is
`e0a5421ff9cdc5147ce035e3df4dfbff201925ed4781ee712c8d7e8ef02ea590`;
outer `SHA256SUMS` is
`887de28b6cb787c31a8f6062b233a55f135ed81f289c74a41702fe5fb6d125bb`.
Remote-download verification passed both checksum layers, safe archive-member
validation, direct-asset comparison, tag resolution, manifest validation and
byte-identical formal-package reconstruction from the downloaded evidence.

The first r6 invocation failed at the pre-output overlap gate and wrote only a
sibling launcher log/exit status; it did not initialize the formal output,
start BenchExec or run a task. The cause was Bash parsing `$10`–`$15` as `$1`
followed by a digit. Code `16253c29cc6566c67c5acee9149d34c2493a0f0c`
changes all six references to `${10}`–`${15}` and adds a regression assertion
that rejects any unbraced multi-digit positional parameter. Formal inputs,
limits, repetitions and classification are unchanged. The corrected release
`hard-case-dataset-v2-formal-prereg-r7-20260727` was published from code
`16253c29cc6566c67c5acee9149d34c2493a0f0c` and preregistration Wiki
`5adb3382f8fa5f9fc35affe0c99288a9fb012391`, then remotely verified before
retry. Archive SHA-256 is
`64fdf34992b5cec6577d425eb98d4a51a2775705ed52493377de437b1520854d`;
outer `SHA256SUMS` is
`07c5afbc52c33771ffadd5ef6d10f91aa1e45c44fd5139220037a24adec1f942`.

The first corrected launch passed cgroup, runtime, build and machine preflight,
but startup monitoring showed an unrelated process persistently scheduled on
the P-core set. It was stopped after two tasks started. Exit 130 teardown
cleanly stopped the monitor, reverified research/runtime closure, captured the
after-state and wrote artifact manifest
`385d369692fa7ed31b753a234d9d150a14ef4586d6583f0157556538450183a6`.
The result XML is incomplete and excluded. Before rerun, the unrelated user
slice must be stopped or temporarily restricted to E-cores 16–31. Neither
started task produced a completed XML row, so this particular attempt contains
zero reusable case outcomes.

The proposed unattended 1.00%-CPU/ten-minute gate was withdrawn before it
launched a formal attempt: it rejected harmless background activity and would
have discarded completed cases after later contention. No result was produced
under that policy.

Code `558e54c5da5982db46ffb8fbca4704f4b6e03f21` implements the r8 monitor and
recovery format. The monitor records its fixed policy, timestamps, process
identity, measured percentage and streak duration as JSON lines. BenchExec
start/completion events map each sustained-contention interval to only the
active case or cases. The plan retains every complete primary row not named by
a sorted taint manifest. An incomplete primary is accepted only through a
hashed repetition plan: every missing row must be tainted, only tainted rows
may be replaced, and each complete replacement result must use an authenticated
subset definition containing exactly its declared tasks. A completed but
contaminated replacement is retained as evidence and rerun from a new
directory; earlier completed cases remain valid. `row-provenance.json` binds
every accepted row to its primary or replacement result hash and reason.
Result artifacts cannot be reused across repetitions. r8 was preregistered from code
`558e54c5da5982db46ffb8fbca4704f4b6e03f21` and Wiki
`d5928e079cc180bcf2bf7d1735649b6c8d75ddca` in release
`hard-case-dataset-v2-formal-prereg-r8-20260728`. The remotely verified
deterministic archive is
`c22881383c54d1d29b1af0215fdf49312393ce92606a801b18747b60f16f79fb`;
outer `SHA256SUMS` is
`d035a370129651cd2913d5ae5e9043e0a3a49731ea32b50d49bf477493470817`.
Verification covered the direct assets, internal and external checksum
layers, safe archive members, exact tag target and byte-identical formal
package reconstruction.

Attempt 2 completed repetition 1 with a 270-row primary, 18-task taint set and
clean 18-task replacement. Repetition 2 then exposed a monitor race:
`dataset.py`'s first `/proc/*/status` parent scan did not catch
`ProcessLookupError`, although its second scan did. The monitor PID disappeared
at 2026-07-29 06:27:24 +08 after 3,464 valid zero-offender samples; no
`.stopped` marker exists. BenchExec was stopped through the owning tmux once
the failure was detected. Runner, BenchExec, Java and monitor processes are
gone; both outer exit statuses are 130.

The repetition-2 XML has 270 nodes and 17 complete rows. Exactly 13 completed
execution intervals are wholly covered by the monitor; two cross the last
sample, two completed after it, two more post-monitor tasks were interrupted,
and 251 never started. Treat all but the 13 covered rows as pending; do not
accept even those 13 until a reviewed recovery authenticates their intervals
and the full frozen evidence. The 146-file failure tree aggregate is
`5d36fc0fe6a867ec93b8bb437ede510c26279e66029de22dd68625ed8eacdf2c`,
and artifact manifest SHA-256 is
`6f737f3c48f9632a844367c3f3c4f9286150f520756ce5e09423f73b9ca00ecb`.
The saved repetition-1 plan validates 270 accepted rows and 18 replacements,
but the old end-to-end summarizer rejects the authentic
`../../../../sv-benchmarks` generated-definition spelling. R9 must repair that
exact anchor and make monitor death stop active BenchExec promptly before any
resumption.

Reviewed r9 code is `4cbe5478810fa3ccba8d4f11d251d4b7f383243c` on `research/hard-case-dataset-v2-phase-b-r9-monitor-recovery-20260729`. It authenticates the exact r8 file and directory topology, preserves repetition 1 through a regenerated path-bound 270-row plan, accepts exactly 13 fully monitored repetition-2 rows and renders exactly 257 replacements. The authentic result path is admitted only as the exact result-file-relative spelling.

Monitor death now stops the exact named BenchExec scope. The runner verifies the systemd `Id`, canonical `ControlGroup`, cgroup-v2 mount and launcher membership, then recursively terminates all cgroup members through TERM/KILL until empty. A descendant that calls `setsid()` remains in the owned cgroup and is terminated; an unrelated process survives. If scope/cgroup authentication fails, the runner reaps only the exact launcher and records termination as unverified rather than signalling an untrusted target. Full tests pass 53 with two environment-gated skips; Bash syntax, Python compilation, diff checks, live cgroup integration and frozen 270/13/257 validation pass.

Immutable release `hard-case-dataset-v2-formal-prereg-r9-20260729` (ID `361442351`) binds annotated tag object `0af0756b7ea4e20c85c1e240fb21eb8e23e4c124` to the reviewed code. Archive SHA-256 is `317ea4084bf575aecc84a0b14801e81d967991477dd97ac016e9f390a6e42caf`; outer checksums hash to `b54675ca3d594bfa5d1878c113e7ed43ae5b00ea3cae94d206f19da412fb1f37`. Independent draft and fresh postpublication downloads reproduced every asset, both checksum layers, the extracted 53-test suite and the live frozen 270 / 13 / 257 state. Only after those gates passed, Valkyrie started the exact recovery at 2026-07-29 08:24:31 Asia/Taipei under systemd invocation `38ed8db4eb664911867d75897360abb6`.

## Dataset v1 publication audit and probe

Apply the outcome-independent publication license audit:

```bash
scripts/vguide/dataset.py license-audit \
  --manifest /path/to/candidate-manifest.json \
  --sv-benchmarks "$WORK/sv-benchmarks" \
  --external-root /path/to/frozen-source-checkouts \
  --output-dir /path/to/audited-candidate-corpus
```

The frozen screen hashes to `c6d914c1...`; the audited 380-task manifest hashes to `4f014fa7...`. The audit outputs complete and quarantined CSV files and fails if repository revisions or task/source hashes drift.

The no-candidate probe command is:

```bash
env -u VGUIDE_LLM -u DEEPSEEK_API_KEY -u OPENAI_API_KEY \
  JAVA_HOME=/path/to/pinned-jdk-21 \
  scripts/vguide/run-cegar-probe.sh \
  "$WORK/cpachecker" "$WORK/sv-benchmarks" "$WORK/benchexec" \
  /path/to/candidate-manifest.json /path/to/hard-portfolio.csv \
  /path/to/probe-output
```

PredicateCPA is single-threaded, so the runner uses eight one-core jobs on physical P-cores `0,2,4,6,8,10,12,14`. It rejects any LLM credential, validates cgroups and hashes, and records an empty telemetry file before analysis so zero-event tasks remain observable.

Verify the published release:

```bash
gh release download hard-case-dataset-v1-20260727 \
  --repo swear01/cpachecker --dir hard-case-v1
(cd hard-case-v1 && sha256sum -c SHA256SUMS)
tar -xJf hard-case-v1/hard-case-dataset-v1-paper.tar.xz
python3 scripts/vguide/dataset.py validate \
  --manifest paper-dataset/candidates/candidate-manifest-license-audited.json \
  --sv-benchmarks "$WORK/sv-benchmarks"
```

## Wiki integrity and backup

Clone the Wiki, run `scripts/vguide/wiki.py check <wiki-dir>`, then create a mirror bundle with `scripts/vguide/wiki.py backup <wiki-url> <bundle>`.

## Hard-case dataset v2 cap-16 incremental screen

Recreate the outcome-independent cap-16-minus-cap-8 cohort and its single-host
assignment:

```bash
scripts/vguide/dataset.py difference \
  --manifest /path/to/cap16/candidate-manifest-license-audited.json \
  --exclude-manifest /path/to/cap8/candidate-manifest-license-audited.json \
  --sv-benchmarks "$WORK/sv-benchmarks" \
  --output-dir /path/to/cap16-minus-cap8 \
  --host athena
scripts/vguide/dataset.py validate-shards \
  --manifest /path/to/cap16-minus-cap8/candidate-manifest.json \
  --shard-manifest /path/to/cap16-minus-cap8/candidate-manifest-athena.json \
  --sv-benchmarks "$WORK/sv-benchmarks" \
  --host athena
```

The only accepted input is the frozen Athena-only 254-task manifest
`16e5f9ff04ed08ef9c29d8674021c11de3eed87b9da6a8c1e2ef68c6847ec0bb`. Run it on Athena with the pinned JDK and Ant:

```bash
env -u VGUIDE_LLM -u DEEPSEEK_API_KEY -u OPENAI_API_KEY \
  JAVA_HOME=/path/to/pinned-jdk-21 \
  ANT_HOME=/path/to/pinned-ant \
  scripts/vguide/run-stock-cap16-dataset.sh \
  "$WORK/cpachecker-stock" "$WORK/sv-benchmarks" "$WORK/benchexec" \
  /path/to/candidate-manifest-athena.json /path/to/new-output
```

The runner rejects other hosts, manifest drift, a non-clean or wrong stock
checkout, forbidden LLM/VGuide environment variables, bad cgroups, and a
an output directory whose frozen saved inputs or completed evidence do not match. The same output directory is the only accepted recovery target after interruption. It uses physical P-cores
`0,2,4,6,8,10,12,14`, BenchExec `-N 2 -c 4`, and fixed 120/130/140-second
CPU/hard-CPU/wall limits. Its load monitor taints only incomplete or active
cases overlapping sustained foreign P-core contention. It retains complete
untainted rows and repeatedly renders only the tainted subset into a new
replacement directory. The final `screen-plan.json` and row provenance bind
all 254 accepted rows without cross-attempt ambiguity.

Before launch, download `hard-case-dataset-v2-cap16-prereg-r2-20260728` and verify both checksum layers, safe archive members, tag resolution, exact manifests, the exact four-script closure, and a byte-identical reconstruction. Corrected code is `ca1528b591ee2c30cb84bb4ed098ddf172834759`, preregistration Wiki is `95a3385a85984fbd486357f8a9ebb6bc80a33f05`, archive is `8b6bdf7fed66e14fad9171c228e5de8b4b512658a43462e37ed85f13c5fc280a`, and outer `SHA256SUMS` is `65c26a20deb6600e4f18e5fecbb8023d97d077858701d4b7e6ba4a55a6d3afe0`. Remote byte comparison, both checksum layers, safe topology, tag target, exact four-script closure, preflight evidence and manifest reconstruction passed before launch.


### Cap-16 r1 preregistration rejection

`hard-case-dataset-v2-cap16-prereg-r1-20260728` passed archive and manifest verification but was rejected by the pre-launch audit before any task: the archive omitted the sourced `run-stock-formal-dataset.sh`, and the runner inherited Valkyrie Python 3.10 closure pins while Athena provides Python 3.12. Do not launch r1. Corrected r2 must include every sourced script, pin the measured Athena runtime closure, and pass remote hardware preflight before measurement.


### Cap-16 r2 first-invocation rejection

The first r2 invocation at 2026-07-28 12:42:42 Asia/Taipei exited 1 during pre-output manifest validation: the shared Athena SV-Benchmarks sparse checkout had no materialized `c/array-cav19/array_doub_access_init_const.yml`. No output directory was created and zero benchmark tasks ran. The release, manifest and outcome rules remain unchanged. A retry must use a new isolated checkout at the same SV-Benchmarks commit, materialize every task/source/license/property declared by the frozen manifest, validate it before launch, and preserve the failed launcher log as evidence.


Before r2 retry, isolated checkout `/var/tmp/swear01-cpachecker-paper/sv-benchmarks-cap16-athena-r2-20260728` at the same frozen commit materialized 530 manifest/YAML paths and two license-symlink targets. Every relevant Git object, non-skip-worktree path, parent manifest, Athena shard and runtime closure passed. Evidence inventory SHA-256 is `2fb43034020d5600a731b033ada030267c0e4534745bcfbf8f58c8c4bbc3bf13`; evidence `SHA256SUMS` SHA-256 is `4946739edf2ebf035bc592fca5c7bab84a9b303f53c23d2790f79de81b649357`. Retry had not started at this publication.

### Cap-16 r2 second-invocation rejection and invocation-3 correction

Invocation 2 at 2026-07-28 12:55:33 Asia/Taipei used the validated isolated SV-Benchmarks checkout but the launcher supplied the nonexistent path `hard-case-v2-cap16-athena-stage-20260728/jdk-21.0.11-portable-v2`. Runtime closure therefore produced the empty-tree digest and exited 1 before the cgroup check, P-core lock, output initialization or BenchExec. No output directory was created and zero tasks ran. Launcher SHA-256 is `db03936b4d4999d5b1874e4dac00799ed4ef14910edf5c2a3c8b821ff656309a`; launcher-log SHA-256 is `02ccbc7c90f94ecdbfb3b59bc50712680428fa3f0bee808efe254bf5b50ddf90`. The pinned runtime and r2 release were not changed: the previously verified JDK is `/var/tmp/swear01-cpachecker-paper/jdk-21.0.11-portable-v2`, OpenJDK 21.0.11, digest `867ff62e01a0936fc0a90ceae27338be1973559767ef0717896f8d64f780ece6`.

Before invocation 3, the exact corrected command passed manifest validation, full runtime closure and the BenchExec cgroup check, then exited only because `/var/tmp/vguide-athena-pcores.lock` was deliberately held; it created no output and ran zero tasks. Pre-output evidence `SHA256SUMS` has digest `6d53e7e34b3d3645d913c9f65fb47ff41424183a327dd86dd520bf56a7221d92` and contains `preoutput.sh` `8ce31522be15a69a9e2b70527b6d8abf4e62699c98037fbfe40b689b1e31d282`, `preoutput.log` `fb056b645d7461a0351a6a3485d992104de15a84872acb1aa17870da4e956c4b` and `result.txt` `a4c7dc0be80ba70ab391bfb2efaa18152215b6f1264969092ae227d688127041`. Invocation 3 changes only the launcher JDK path and uses a new output directory; the r2 release, frozen manifest, isolated SV checkout, limits, host and outcome rules remain unchanged. It subsequently passed closure, build and machine preflight and began the 254-task primary screen at 2026-07-28 13:04:44 Asia/Taipei. Host-local launcher SHA-256 is `9999016fabb63b0d815e68fd8674207559da107b0318af27735cb85fb2956dd6`; supervisor SHA-256 is `327d4873c5ba4d512ced40ccc7761c147ea5b37d4703b2604a70184177ad78d6`.

### Cap-16 r2 invocation-3 post-measurement bookkeeping rejection

Invocation 3 completed all 254 primary rows between 2026-07-28 13:04:44 and 15:08:02 Asia/Taipei. BenchExec reported 254 files and returned normally, but `run-stock-cap16-dataset.sh` then executed `local pipeline_status` before copying Bash `PIPESTATUS`; the declaration reset the array and `${pipeline_status[1]}` aborted under `set -u`. The supervisor recorded exit 1. No `result.path`, taint manifest, screen plan, summary, survivor manifest or `.complete` sentinel was produced, so no Phase-A selection is accepted yet. Preserved hashes: raw XML.bz2 `555eabee8a10b9e033ebe342306f84557a3b7a6a014f5f370b5180bdc1a3caf6`, BenchExec log `39bb04408309326e0253f3b7a4430b7723310194fd74ce1d40a813c62935c7a1`, load monitor `133dc588733706d2b54651291a8e8aaf39cf2a3e7d084a74655532aba7b0452c`, launcher log `4ac67b1fbd8ddc36221d4e808504b00111fabbf499227252147b802ec9f4a312`. The monitor contains zero sustained-contention samples; thermal warnings remain accepted provenance under the frozen owner policy.

Corrected code `10571980b30d442648d35a217f209e1fd46727de` declares status variables before the pipeline and copies both pipeline statuses in the immediately following command. All saved scripts except the runner are still byte-identical. Recovery accepts only the exact archived r2 runner SHA-256 `95b9250ab84014fec9fceb2e1805c0e0912bc395bbccd9c2e586031cec4a0480`; every other mismatch fails closed, and the recovery invocation records both old and current runner hashes. Safe replay of `screen-taint` against an evidence copy authenticates all 254 complete rows and produces zero taints, so the recovery path finalizes the preserved XML and runs no benchmark case. The manifest, host, limits, classification and outcome rules are unchanged. r3 release publication and remote verification must precede the recovery invocation.

Recovery release `hard-case-dataset-v2-cap16-prereg-r3-20260728` was published and downloaded again before invocation. Remote verification passed byte equality for all seven assets, outer and extracted checksum layers, `xz` integrity, safe normalized archive topology, exact tag target, exact four-script source closure, unchanged manifests, and the frozen recovery metadata. Archive SHA-256 is `ebd79bd62adbab2a1822e8bb25809c5e6a4ae7455a3a4d51c080216486b3fb73`; outer `SHA256SUMS` is `fa6e84100445d390e8ab2f1f5517405ab6d66bc19099fb9a3fa91ddfec26d264`; extracted internal `SHA256SUMS` is `3c72b50b338b408b7995ca5c62646939d5e54de40bf3d79b4532a097c69ed1cb`.

The r3 recovery invocation exited 1 during `screen-summary-plan`, after producing authenticated `result.path`, zero-task taint and a no-replacement screen plan but before summary completion. The result rows use the exact BenchExec working-directory-relative spelling `../../../../sv-benchmarks-cap16-athena-r2-20260728/...`; the shared validator accepted that spelling when no benchmark definition was supplied but accidentally omitted it when summary validation supplied the definition path. Attempts remain one, raw XML remains `555eabee8a10b9e033ebe342306f84557a3b7a6a014f5f370b5180bdc1a3caf6`, and zero benchmark cases reran. Do not retry r3 or modify the result XML; a new preregistered revision must repair the shared exact-path allowlist.

Frozen r4 code `1ea5cc122273a9233862840d358c885f6a222b6a` changes only the shared representation set: the exact absolute and canonical BenchExec working-directory-relative spellings are always present, and the exact benchmark-definition-relative spelling is added when applicable. Traversal-prefixed task, property and source-file decoys remain rejected. Full VGuide tests report 55 passed and two expected skips; independent Major-only review passed. After the commit was frozen, a read-only `screen-summary-plan` preflight against the preserved evidence succeeded outside the production output and produced 224 analysis survivors, 19 correct-fast and 11 verifier-failure quarantine rows. Survivor manifest SHA-256 is `a39cf6d42d616b79dd1b35f3e05729355160ce5f126fc8059906fbbc720cad4d`; preflight `SHA256SUMS` is `8c4d98ff8abae4bc795f0ac253bd5bb0e9764ca6c6737cecd08312bcb6d0ddfd`. Production remains incomplete and unchanged after the preflight. r4 publication and remote verification must precede retry.

Release `hard-case-dataset-v2-cap16-prereg-r4-20260728` was published and downloaded again before retry. Nine downloaded assets were byte-identical to the build; outer and extracted checksum layers, `xz` integrity, safe normalized 80-entry topology, exact tag target, full stock-to-r4 patch, four-script closure, unchanged manifests and structured r3/preflight evidence all passed. Archive SHA-256 is `90d8c7694742f670f1524cb508b7f065bc8df9894b8b6d7b17b0bceb29fa71d0`; outer `SHA256SUMS` is `d7402dbc5c530a5ddfcc7a01771cd5b5b772fe93cb1f41748ef868a5186f5a5c`; extracted internal `SHA256SUMS` is `836f24f3630a1d1c742c8319670e323f13c436995d33fa10cf630ed9ffdaeb95`. At publication time, retry had not started.

The r4 retry exited 1 during saved-input authentication, before clean build or production output mutation. r4 necessarily changes `dataset.py`, but the existing compatibility gate admitted only the exact archived runner mismatch. Saved r2 `dataset.py` is `42dfec90d8fba702f5700cdde16c9bbd1b42d137a7d1ee58a9d335e7b2024d65`; r4 is `3aacbd3302858e3c422578e37dc706e56dee5ddc3f655aea543e1b3cfdeccacf`. Baseline and formal runner remain byte-identical. The failed retry created no new production invocation or attempt and ran no benchmark case. Do not retry r4; a new preregistered revision must admit only the exact archived dataset hash in addition to the exact archived runner hash.

r5 code `4aca51e2613afb336c1afab397c497a33e364df0` permits only two name-bound legacy mismatches: runner `95b9250ab84014fec9fceb2e1805c0e0912bc395bbccd9c2e586031cec4a0480` and dataset `42dfec90d8fba702f5700cdde16c9bbd1b42d137a7d1ee58a9d335e7b2024d65`. Either, both or neither may be present; every wrong, cross-name, missing or unrelated mismatch fails. Evidence writes actual saved/current hashes for both files. The functional actual-byte matrix, 56 VGuide tests, syntax checks and independent Major-only review pass. r5 must be published and remotely verified before retry.

Release `hard-case-dataset-v2-cap16-prereg-r5-20260728` was published and downloaded again before retry. Eleven assets were byte-identical; outer and extracted checksum layers, `xz` integrity, safe normalized 82-entry topology, exact tag, full stock-to-r5 patch, four-script closure, unchanged manifests, r3/r4 structured failures, read-only summary preflight and actual-Athena compatibility preflight all passed. Archive SHA-256 is `ed0dba318278fa4c74ad90bee3620c51475a12525e3dbb13644292202f19619c`; outer `SHA256SUMS` is `fd27ab99ff6f02016be4cf8bb36105e1521c22a998a738ecf0a6327ece323fde`; internal `SHA256SUMS` is `adf623ce692dbbf92726220b284e070f4ddb6b9689f49e2c5a888dd793fc502a`. Recovery subsequently completed as recorded below.

### Cap-16 Phase-A acceptance and portable freeze

The published r5 recovery exited 0 after authenticating the single preserved 254-row attempt; it launched no BenchExec process and created no replacement attempt. The taint manifest contains zero tasks and the screen plan contains zero replacements. Classification is 224 analysis survivors, 19 correct-fast and 11 verifier-failure quarantine rows, with zero wrong or infrastructure failures. The raw XML remains `555eabee8a10b9e033ebe342306f84557a3b7a6a014f5f370b5180bdc1a3caf6`; source survivor manifest is `a39cf6d42d616b79dd1b35f3e05729355160ce5f126fc8059906fbbc720cad4d`; source artifact manifest is `e283470b8ad9972fdadecbe10c3696b570e7977370fa9adf051199715ad506d9` with aggregate `95e08bf15d7a76fd492ff42bb9992734908e5706e9f28ee013381c409ed651ca`.

The formal-input packager produced two byte-identical packages, and a relocated copy validates independently. The portable package has 87 authenticated files: artifact manifest `e5a0d978e73278594d6dca14bd44922a9a581959091238138fcb3aa23eebc8cd`, aggregate `b0ce4f33ad505df816d559a4260d8cc75f96a9914b9396e214fe9c2e3ecf5dee`, result `ad88bffde522ab6a284a5182f643cae240284c1fe6f205b1aadcef79d439df01`, and survivor manifest `7ad21cb5ca4360689f00dca6f3a5eb7ec2385b9793315cfe5828892ded0ab49f`. Code `2e2f8e7694d5d827756c322f788f59ac3c07a39d` binds that exact aggregate and passes 61 tests with two expected skips plus production package authentication.

A completed-output reentry audit of immutable r5 exited 1 because it created an empty comparison sentinel instead of the authenticated `complete\n` bytes. Before/after hashes prove the accepted target tree remained byte-identical (`88321e4e3c2dd9ebedfc409f375ca714801158f350dc04c64d12a80490b1c7e9`). This optional reentry defect does not alter the accepted selection. Current code `67fbf99b6216978a9bea1b0652f1723ea4b00f3c` writes the exact sentinel and passed independent synthetic review.
Recreate the portable input only with the frozen packaging code and a complete authenticated Phase-A output:

```bash
python3 scripts/vguide/dataset.py package-cap16-phase-a \
  --phase-a-output /path/to/completed-cap16-phase-a \
  --sv-benchmarks /path/to/sv-benchmarks \
  --output-dir /path/to/new-portable-package
python3 scripts/vguide/dataset.py validate-cap16-phase-a \
  --phase-a-output /path/to/new-portable-package \
  --sv-benchmarks /path/to/sv-benchmarks
```

The validator must report Athena, 224 tasks and survivor `7ad21cb5...49f`,
while internally authenticating package aggregate `b0ce4f33...5dee`; a
nonempty output, changed file, missing `complete\n` sentinel or different
aggregate fails closed.

Phase-A results release [`hard-case-dataset-v2-cap16-phase-a-r1-20260728`](https://github.com/swear01/cpachecker/releases/tag/hard-case-dataset-v2-cap16-phase-a-r1-20260728) is published and remotely verified. The deterministic archive is `9bf58723d5723f0024acdd8b66a24ab04bcba4cccead07fa2b3cc15b5525e31a`; outer `SHA256SUMS` is `e4c73e6df70fcb82632d7c92f5ca37924b322dde10dcb9ea6e929f603ec44ebf`; code/tag target is `2e2f8e7694d5d827756c322f788f59ac3c07a39d`. Fresh download verification passed byte comparison, all checksums, `xz`, 145-member safe topology and production package authentication.

## Cap-16 Phase-B formal preregistration r1

Before any cap-16 formal task, code `2e2f8e7694d5d827756c322f788f59ac3c07a39d` freezes the authenticated 224-task portable Phase-A package aggregate `b0ce4f33ad505df816d559a4260d8cc75f96a9914b9396e214fe9c2e3ecf5dee`. The runner accepts no separately supplied survivor manifest: it copies the complete package under `input/evidence/`, reauthenticates every file and derives the only formal manifest from its survivor evidence.

Athena runs two sequential stock repetitions at 900 s CPU, 910 s hard CPU and 920 s wall time, using two four-core slots on physical P-cores `0,2,4,6,8,10,12,14`. A foreign process is sustained contention only at at least 50% of one CPU equivalent on P-core logical CPUs for ten consecutive one-second samples. Complete untainted rows survive interruption; only active overlapping or incomplete cases enter authenticated replacement definitions. Each accepted repetition plan binds every row to one primary or replacement result, and the final summary keeps wrong, verifier failure, infrastructure failure and mixed cases outside the hard set. No augmented outcome is an input. The immutable r1 preregistration release had to be published and remotely verified before any cap-16 formal task; that gate passed before launch.
After downloading and verifying the preregistration release, invoke only the packaged scripts and portable evidence:

```bash
env -u VGUIDE_LLM -u DEEPSEEK_API_KEY -u OPENAI_API_KEY \
  JAVA_HOME=/path/to/pinned-jdk-21 ANT_HOME=/path/to/pinned-ant \
  /path/to/release/scripts/run-stock-cap16-formal-dataset.sh \
  /path/to/cpachecker-stock /path/to/sv-benchmarks /path/to/benchexec \
  /path/to/release/phase-a /path/to/new-cap16-formal-output
```

The output directory must be absent or an authenticated incomplete recovery target. The runner rejects a different host, package aggregate, code/runtime/cgroup closure, dirty checkout, forbidden model environment, active owned attempt or unsupported summary state. It never uses an affinity-only or no-container fallback.

Formal preregistration release [`hard-case-dataset-v2-cap16-formal-prereg-r1-20260728`](https://github.com/swear01/cpachecker/releases/tag/hard-case-dataset-v2-cap16-formal-prereg-r1-20260728) is published and remotely verified before launch. Code/tag target is `2e2f8e7694d5d827756c322f788f59ac3c07a39d`; preregistration Wiki is `82119d8ef99e285d37566867d7f0e28ab65cb566`; deterministic archive is `9f826b030e1423f4a00642392c45e735ace05232826df9ed40b078aecc01d087`; outer `SHA256SUMS` is `6ba309a642d67e697b7ddb17889cc6fb7f884be643ec0af082c816ee1ef3ebc0`. Fresh download verification passed byte equality, both checksum layers, `xz`, 154-member safe topology, exact scripts/tag and production Phase-A authentication. No cap-16 formal task had started at publication.

Formal r1 was then launched on Athena only after the release and preregistration record above existed. The preregistration Wiki commit `82119d8ef99e285d37566867d7f0e28ab65cb566` predates the first task start at **2026-07-28 17:40:46 +08**. Release/tag/target are [`hard-case-dataset-v2-cap16-formal-prereg-r1-20260728`](https://github.com/swear01/cpachecker/releases/tag/hard-case-dataset-v2-cap16-formal-prereg-r1-20260728) / `hard-case-dataset-v2-cap16-formal-prereg-r1-20260728` / `2e2f8e7694d5d827756c322f788f59ac3c07a39d`. The output, stage and invocation paths are `/var/tmp/swear01-cpachecker-paper/hard-case-v2-cap16-athena-formal-r1-attempt1`, `/var/tmp/swear01-cpachecker-paper/cap16-formal-r1-stage-20260728` and `/var/tmp/swear01-cpachecker-paper/cap16-formal-r1-invocation-20260728`; systemd invocation ID is `494efec32ebc40f68ea938b5026b8eac`. Overall systemd unit `vguide-cap16-formal-r1-20260728.service` launched repetition-1 scope `vguide-cap16-repetition-1-ae1230beb914.scope`. Each of the two sequential repetitions contains 224 tasks with 900 s CPU / 910 s hard CPU / 920 s wall limits, physical P-cores `0,2,4,6,8,10,12,14`, and BenchExec `-N 2 -c 4`. The first two started tasks were `array-cav19/array_doub_access_init_const.yml` and `array-cav19/array_init_both_ends_multiple_sum.yml`. Launcher evidence hashes are `launch.sh` `addd840ed71542b1562a457942433086c98a662d668e27733eae9be2fbe733b2`, `supervisor.sh` `fe9dc6062633c5cb2b89e5231266633abdfff7b91081fa50d2a70b83b457a61b`, and `preregistration.txt` `b449429b95c78fa4d5256adde5b042af6ee6fe50280a533e4866e628cdd112f6`.

## Dataset-v2 Phase-C preparation

Branch `research/hard-case-dataset-v2-phase-c-prepin-r4-20260729` at `c55326eb203e62593c1ff4e036f9cc468ea15ec0` contains fixed cap-8/Valkyrie and cap-16/Athena wrappers over one reviewed strict zero-candidate runner. The cap-8 adapter authenticates the immutable r9 recovery package, three Phase-A inputs, saved `4cbe547881` scripts and byte-reproduced legacy summary; the cap-16 adapter preserves r9 version-4 and legacy-v3 marker authentication, including exact prior replacement subsets. Both use a separate clean runtime checkout at `a80db518765174c582e2574eee1f527eff18c910`, reject model credentials or non-EMPTY telemetry, and use eight one-core slots with authenticated per-case recovery. Missing, in-flight, contended and infrastructure rows cannot become no-event silently.

Do not package or invoke Phase C yet. The code intentionally rejects both `PENDING_AFTER_CAP8_R8_FORMAL_COMPLETION` and `PENDING_AFTER_CAP16_FORMAL_COMPLETION` before creating output or building CPAchecker. After each Phase B completes, independently validate its native closure and replace only the matching placeholder with the accepted artifact aggregate. Then run the full tests again, preregister and publish an immutable release, verify a fresh remote download, and only then invoke the packaged wrappers on their fixed hosts. Two Valkyrie clean builds already reproduced JAR-content digest `34953059634f4a708ef0fc9f9bd288d6d4f0172c980b95033fd8d75229535a69`; build evidence inventory is `ea8ba08067541f7f0b4c55c9e8abbede560d5ea6af7dca40a25f1faf286b004b`. No Phase-C task has started.

## Dataset-v2 Phase-D preparation

Branch `research/hard-case-dataset-v2-phase-d-prep-20260728` at `e2a91cbf62b0c1f90beb57ebd6924e3de3693220` contains the offline finalizer and validator. Do not invoke finalization while `PENDING_AFTER_CAP8_PHASE_C_COMPLETION` or `PENDING_AFTER_CAP16_PHASE_C_COMPLETION` remains. A pending pin fails before output creation.

After both strict probes complete, independently validate each native closure and replace only its matching aggregate placeholder. Re-run the full VGuide suite, preregister and publish the immutable Phase-D finalizer, verify a fresh remote download, then run:

```bash
scripts/vguide/dataset.py finalize-phase-d \
  --cap8-probe-output /path/to/completed-cap8-probe \
  --cap16-probe-output /path/to/completed-cap16-probe \
  --sv-benchmarks /path/to/frozen-sv-benchmarks \
  --output-dir /path/to/phase-d

scripts/vguide/dataset.py validate-phase-d \
  --cap8-probe-output /path/to/completed-cap8-probe \
  --cap16-probe-output /path/to/completed-cap16-probe \
  --sv-benchmarks /path/to/frozen-sv-benchmarks \
  --output-dir /path/to/phase-d
```

The validator reauthenticates both inputs, exact topology, artifact hashes, source backlinks, repository/corpus provenance, standard split manifests and byte reproduction. `.complete` is the last artifact operation. No Phase-D output exists yet.

## Cap-16 reboot recovery hold

Do not resume `/var/tmp/swear01-cpachecker-paper/hard-case-v2-cap16-athena-formal-r1-attempt1` with the frozen r1 runner. Athena rebooted after 50 completed repetition-1 rows, and that runner archived the incomplete primary instead of constructing a per-case replacement. Its subsequent whole-attempt rerun was stopped with zero completed rows.

The preserved primary XML SHA-256 is `6cad08833bc31ce47e071af7af043275b801523b98abcd27f05c3a9e64916967`; the stopped rerun XML SHA-256 is `de61373424e90c41d0b06d620a114bcdfa4e7c6887302b0f9584396b4ec9a665`. Recovery must authenticate both files and the gone process identities, preserve the original 50 rows, quarantine the zero-row rerun as interruption evidence, and render replacements only for the missing/in-flight task set. A new reviewed preregistration and fresh remote verification must precede relaunch.

Reviewed recovery code is frozen at `6b78ae338c687c32d905679243fb1d3a3f916733` on `research/hard-case-dataset-v2-cap16-formal-recovery-r2-20260728`. Do not run it directly from the branch. First publish a draft recovery preregistration containing the exact script closure and evidence inventory, verify every asset and checksum, publish immutably, and repeat verification from a fresh download.

Only after that gate may the packaged cap-16 wrapper resume the same output. The r2 invocation's first measurement/selection mutation was the authenticated restore transaction, and that transaction is already complete. A later reviewed revision first reauthenticates the current 249-entry state, then may atomically capture its clean code under the revision-addressed provenance path before idempotently validating the existing restore ledger. That capture cannot alter saved results or prior provenance and must precede marker, taint, plan and BenchExec creation. The expected read-only audit is 224 total rows, 50 completed selected rows, zero completed displaced rows and exactly 174 `interrupted_incomplete` replacements. Any different hash, topology, task set, process binding or open prepared transaction must fail before BenchExec starts.

Repository-level GitHub release immutability was enabled on 2026-07-28 before the recovery release. It applies to future published releases: build every asset on a draft, verify the complete draft, and publish only once. After publication, verify both the release's immutable state and a fresh remote download before executing packaged code.

That publication gate passed for [`hard-case-dataset-v2-cap16-formal-prereg-r2-20260728`](https://github.com/swear01/cpachecker/releases/tag/hard-case-dataset-v2-cap16-formal-prereg-r2-20260728). GitHub reports `immutable=true`; the archive SHA-256 is `0c45db2fd175b86735ec948713705c06edd34703557bcf10e96d7fbc30233e0d` and outer checksums SHA-256 is `2574b8d0e39cdb3e76eb9c9236ae74e391a0b9d7c88f2981f5a60893c396a282`. Fresh verification used `/var/tmp/cap16-prereg-r2-remote-verify-20260728-2888948` and passed all assets, both checksum layers, safe archive topology, exact tag/scripts, Phase-A validation, parent pins and live read-only Athena inventories.

Resume only from the freshly downloaded package at commit `6b78ae338c687c32d905679243fb1d3a3f916733`. The canonical SV-Benchmarks commit `9cf9198156e4c8a6c517e474770158e1bb0b566d` is fetched from its official GitLab repository; the GitHub mirror does not contain that commit. Before launch, recheck the immutable release, clean fixed dependencies, stopped old processes, unchanged Athena aggregate `f194e922...8072` and available P-core lock.

Do not re-run r2. Its restore transaction completed, but marker authentication rejected a 12 KiB post-reboot `MemTotal` difference and exited before any replacement task. Current required state is: selection ledger present; selected primary canonical; zero-row rerun quarantined; recovered attempt marker, taint, plan, summary and `.complete` absent.

Reviewed r3 code is `9b79494439b4215e7e5223b02e252986e049cd29` on `research/hard-case-dataset-v2-cap16-formal-recovery-r3-20260728`. It removes only `memory_bytes` from recovered reboot identity equality and keeps exact host, platform, kernel, CPU model, online/P-core sets, Java, reboot/process proof, inventories and 174-case replacement derivation. The Athena read-only preflight evidence SHA-256 is `67b3f98f73338e35ec22410f880f62fed918b51fe63e0f042f23545cbd3eb535`; it created no marker, taint, plan or task.

The r3 publication gate passed. Release [`hard-case-dataset-v2-cap16-formal-prereg-r3-20260728`](https://github.com/swear01/cpachecker/releases/tag/hard-case-dataset-v2-cap16-formal-prereg-r3-20260728) is `immutable=true`; archive `64ddba05be7418bfb7f500c69a5158511ac27bc2cecf1e7c79a6d038224e8b2e`, outer checksums `9af81c91fc1fe8525be7d7965419415e56519e775ec4fb9a7fa3b851e43ba236`, inner checksums `330453d37d7316c9a89f6620f7280bd59355e8b91a6b6e6973ce94d9b564c297`. Fresh verification root `/var/tmp/cap16-r3-postpublish-audit-20260729-9lajvK` passed all nine downloads, deterministic reconstruction, exact scripts/tags/parents, Phase-A validation, and live Athena state.

Do not invoke r3 again. Its packaged prelaunch rejected the existing r2 `input/recovery-research` because exact verification cannot replace saved head `6b78ae338c...` with r3 head `9b79494439...`. Evidence SHA-256 is `64f276d68a467cc00a7da78044452014486824dc1b6408b8cdf4de099dc337ba`; no unit or output mutation occurred. The next recovery must retain the existing directory byte-for-byte and use a distinct deterministic current-recovery provenance path, then repeat review, immutable publication and fresh verification.

Reviewed r4 code is `58d9d944530ae8e4ecf7bec298b6cce70477c97c` on `research/hard-case-dataset-v2-cap16-formal-recovery-r4-20260729`. It hard-pins the existing r2 closure and stores subsequent cap-16 revisions at `input/recovery-research-<full-head>`, with exact topology, inventory and Git-object verification throughout activation and teardown. Read-only Athena preflight evidence SHA-256 `60af7280350a3979327b2cad8282efca7eb7ce716ed133d409e0b3ef6d950c9b` validates the unchanged 249-entry formal state and exact 174-case derivation without creating a path or task.

The r4 publication gate now passes. Release [`hard-case-dataset-v2-cap16-formal-prereg-r4-20260729`](https://github.com/swear01/cpachecker/releases/tag/hard-case-dataset-v2-cap16-formal-prereg-r4-20260729) is `immutable=true`; archive `69f7018d12fb0a30a06b5883dc4224303e2a2f7bbbea5449843e7be5db22e3ca`, outer checksums `10d210b284be74c5e4e1ec016308dc711a71cb69703450649557c64daf169f6f`, inner checksums `8a74225c5fe94fb249b7ed8dcfb74b3830b543ae6d16cdaaa301f9b4de2a91a8`. Fresh verification root `/var/tmp/cap16-r4-postpublish-audit-20260729-CkHFB5` passed all assets, reconstruction, parent pins, validator and live state; report SHA-256 `0304a99f2e6af22c080d49d8da8742ef5e6b425ecfa23a610b13fd1754ffe61a`. Guarded execution may use only this freshly verified package and must capture that report/hash in invocation provenance.

Do not invoke r4 again. Its first invocation ended in an Athena reboot during the clean build; the single exact retry then failed before marker or task because the result validator did not accept the frozen XML's exact `../../../sv-benchmarks-cap16-athena-r2-20260728/...` spelling. Failure evidence is `/var/tmp/cap16-r4-runtime-failure-audit-20260729`; formal postfailure aggregate `95ff87352ddab26f221b1e4f9c71a9623555c0af135ed4fc3e82c42f8c26824d`. Generated definitions, results, ledger and prior provenance are unchanged; r4 provenance is complete, and marker, taint, plan, replacement and sentinel remain absent. A new reviewed release must accept only the path obtained by exact relative normalization from the result XML location and continue to reject traversal and decoy prefixes.

Reviewed r5 code is `5b2fc73527c169b1c4dc229612815172aa3cdcbc` on `research/hard-case-dataset-v2-cap16-formal-recovery-r5-20260729`. It adds only the exact representation derived from resolved expected paths relative to the resolved result XML parent; it does not normalize supplied XML strings. Final preflight report SHA-256 `2c84b908cfd4d51622842eca406e7e8b75ddec9fe5aa3ec50e41cfca31c19917` validates 224 authentic rows, 50 complete plus exact 174 incomplete, with the 282-entry aggregate unchanged and no marker or task.

The preflight correction record `bfbb4d33922d62268c503b39e528990043cee10a1aaa68279660bf188b98e181` discloses and authenticates removal of exactly two generated `.pyc` files and their `__pycache__` directory after a preliminary import omitted `PYTHONDONTWRITEBYTECODE`. Final inventory and an independent postcheck reproduce the pre-inspection aggregate. Do not execute r5 until a new immutable preregistration release embeds both the correction and final preflight evidence and is freshly verified.

The r5 publication gate now passes. Release [`hard-case-dataset-v2-cap16-formal-prereg-r5-20260729`](https://github.com/swear01/cpachecker/releases/tag/hard-case-dataset-v2-cap16-formal-prereg-r5-20260729) is `immutable=true`; archive `f708602125dad1f69b3d792de612b696b3cc4c7b98b58562b1666f327c93a677`, outer checksums `cd01fb28070a517ebca34f6f4a094361a81244c192954c7e0269b525d3566196`, inner checksums `c4a866d7e2ae8ed3de7e1507ab9f4294a9de878c42cd9a1c7a978e1e31727cd3`. Public verification root `/var/tmp/cap16-r5-postpublish-public-audit-20260729-EY3Hr5` passed all assets, deterministic rebuild, parent pins, validator and Athena prelaunch; combined report SHA-256 `6c568da08961160c8b2192d041ad988c90e4887bf7d926a2dbe1e1471f6a881e`. Guarded execution may use only this verified package and must capture the report/hash in invocation provenance.

Do not invoke r5 again. It captured exact r5 provenance, then fixed-path recovery evidence rejected the pre-existing r4 machine-check because the saved uptime tick cannot equal a later invocation's current tick. Failure evidence is `/var/tmp/cap16-r5-runtime-failure-audit-20260729`; formal postfailure aggregate `46c898d9d046998ae35aa8ca58e3d04fb14d015b7353cf8715a5468ffe405bf9`. Results, generated definitions, ledger and prior provenance are unchanged; marker, taint, plan and replacement remain absent. The next recovery must store evidence under repetition label plus authenticated research head, validate/reuse the stored binding on same-version retry, and make the atomic marker hash those actual versioned paths as the last recovery write before planning. It must then repeat review and immutable publication.

Reviewed r6 code is `0506395f81ec0c31c0823656cb3de301ba3bd5a4` on `research/hard-case-dataset-v2-cap16-formal-recovery-r6-20260729`. It creates the three-file versioned namespace through a fsynced preparation directory and atomic rename; same-head retry semantically validates and byte-reuses stored evidence without resampling. The marker hashes those exact paths and is the last recovery write before taint/planning. Fresh Athena preflight report `61689ea629c7a578dadaba0d3a7e544b2342666aea0c64fb74bf247b20b9ac5c` preserves 309/46c898 and exact 174 with no output mutation. Do not execute r6 before immutable preregistration and fresh verification.

The r6 publication gate now passes. Release [`hard-case-dataset-v2-cap16-formal-prereg-r6-20260729`](https://github.com/swear01/cpachecker/releases/tag/hard-case-dataset-v2-cap16-formal-prereg-r6-20260729) is `immutable=true`; archive `63cbae70241673f00b750a73f064bbe0b2b8dc51ce0da83cfd3a181f17caebe5`, outer checksums `25c502c70d7c779e6bfd8d1cd1926184281b8d5122765fc72975a08c219152b7`, inner checksums `17c32bffe20d7af75b8d4e3a60dd0f5e14384a500a16f2076520a4c4171f4b14`. Fresh verification root `/var/tmp/cap16-r6-postpublish-independent-GgGzhr` passed release, reconstruction, parent pins and Athena prelaunch; report SHA-256 `b71ec2f0ef02c6800862280cb64a6079acfee819a6a8a4d66266e6bde08c9c79`. Guarded execution may use only this verified package and must capture the report/hash.

The first r6 unit was lost to an Athena reboot before recovery evidence or task. The single exact retry is `vguide-cap16-formal-recovery-r6-published-retry1-20260729.service`, InvocationID `f81f202534eb4e9f8a1079a2a1917068`. Independent live audit `e8eb5c9db53d80714fa934cb496f61d95fa72e16fb318652bce8ef3d37ed41ac` verifies atomic namespace publication, marker-last recovery ordering, exact 174-only replacement set, zero overlap with 50 completed rows, exact P-core cpusets and clean load. Do not interrupt or restart while this replacement is healthy; the runner writes the plan only after it closes.

That retry was interrupted by a second Athena reboot. Do not invoke r6 again. Audit `/var/tmp/cap16-r6-retry1-second-reboot-audit-20260729` is sealed by `SHA256SUMS` SHA-256 `242d7b2d118d5ccd54001a83e6fc328412f5d6ae9922e72ec9802579a9d53f06`: replacement XML has three complete rows, while the console log names four; the separate load monitor ends in trailing NUL padding. No replacement marker, replacement taint, repetition plan or summary exists. Recovery must preserve only the three structured XML outcomes, treat the log-only `array22_pattern.yml` outcome as interrupted, and retry exactly 171 tasks with aggregate `ed8394bca8332bad6f88385a5288a277bd943f5c03104e107ffd628c281adbca`. Mismatch tolerance is limited to an authenticated interrupted recovery whose logged completion set is a strict superset of complete XML rows; missing starts, missing logged XML completions, duplicates, unknown tasks, and all normal-run mismatches remain fail-closed. Resume only after reviewed code, immutable preregistration and fresh verification.

Reviewed r7 code is `6a59e2eea4c9a9ddb49132a4cb1ad33788e19b2a` on `research/hard-case-dataset-v2-cap16-formal-recovery-r7-20260729`. Its compatibility rule is not general: it pins the exact r6 replacement label, boot, evidence files, closure files and result-directory digest `e2180b2dd7a9826616cc55455542add6f0694120bf99642a60019008e6ff5155`. Only the three complete XML rows are reusable; the console-only fourth remains one of the exact 171 pending tasks. Extra directories, symlinks and special nodes fail closed, and every normal or legacy execution retains strict XML/log equality.

Final read-only Athena preflight `/var/tmp/cap16-r7-final-stdin-prereg-preflight-20260729` is sealed by `SHA256SUMS` SHA-256 `af118c10e7c97b74f9a3d209b565a186fd0bd337c3f01e5d80c8bf88566b8b38`. Before and after inventories are identical at 361 entries / `38ab51880bc8abe01f86afa6c1f84aa3e0c94543cd365dd310c77fc4f44299e7`; no formal file, service or task was created. Public packaging must exclude raw boot history, journal tails, environment-bearing launch artifacts, raw policy `result.xml`, generated bytecode and the full final-preflight directory; publish only audited subsets and a derived path-free preflight summary. The r7 package is a delta that hash-pins the immutable r6 release instead of duplicating its environment-bearing Phase-A payload. Do not execute r7 before its Wiki commit and code/evidence closure are published immutably and verified again from a fresh download.

That gate now passes. Release [`hard-case-dataset-v2-cap16-formal-prereg-r7-20260729`](https://github.com/swear01/cpachecker/releases/tag/hard-case-dataset-v2-cap16-formal-prereg-r7-20260729) is `immutable=true`; tag object `1a57bc031f4dbf668f4042862829cd082fa47638` peels to code `6a59e2eea4c9a9ddb49132a4cb1ad33788e19b2a`. Archive, outer and inner SHA-256 values are `ce8bb8b17cde66eb7c5dad3b0e1d19a6884db62f555563a520b7fbce98c79285`, `dc9bebf0b4c642595a4102cf2a98abd406151e7320c7a983f37e2ceb8e02a223` and `8ce65e213029c2c8c2df4b485cf408cf4f5f8c2ddf0a54ecf596bfdcd0be935b`.

Fresh postpublication audit is sealed by `9a35c51e34f485b76f9e2d354f1272ed4748d5d0cf82dc92e00df13e1c44f77e`; fresh Athena gate `330646ec37806f1f9215ae2fbe92d9cc8e62d9c302f84802c6df3dab8ded5236` preserves the exact 361-entry tree and 3/171 recovery split without writes or launch. Guarded launch must use only the freshly downloaded r7 delta and r6 parent bound by handoff `1608afd8623628d98b2bedb93eca3e162ad0f5f8b7f4b645f614b53c13097b44`, recreate its absent stage/invocation directories, rerun the no-mutation gate immediately, and then start the recorded systemd unit.

That exact launch was attempted once. Unit `vguide-cap16-formal-recovery-r7-published-20260729.service`, InvocationID `4d7d51bd806146da94e23abac1102445`, exited 1 after five seconds on a silent runtime-closure guard, before formal writes or benchmark launch. The frozen `/usr/lib/python3/dist-packages` digest was `c7831aae147cc850f67958d070d122bf9e3c72c31a090fd497ff50177b84d189`; current digest is `07ae223d7b1b75b4ad97c3b22de9a5861da75aaf9352e47643f19bc9c6862129` because Samba created new Python 3.12 bytecode caches before launch. All earlier executable/version/repository/JDK/Ant/stdlib guards matched.

No recovery namespace, marker, taint, attempt-2 definition/result, load monitor or benchmark task was created. Postfailure read-only report `14aa1854fbbaf86ef4cdf840132d968afcad15c552c7e368dd4ef605d7b18db8`, sealed by `8d9ba48dbb1be9367fcd356ba739c78a050f7f6b1ce72a128cb9918113a6e001`, reproduces 361 / `38ab5188...e7` and three reusable / 171 pending. Do not rerun r7 or restore/delete system caches. The next reviewed revision must authenticate the required Python distribution sources and package versions without hashing volatile `__pycache__`/`.pyc` artifacts.

Reviewed r8 code is `e06accd67260e020ae5d6768797a46a0e761c04f` on `research/hard-case-dataset-v2-cap16-formal-recovery-r8-20260729`. Formal Python starts with `-I -S -B -X pycache_prefix=/dev/null` before any import. The runner disables `site` startup, explicitly loads only the pinned PyYAML package roots for BenchExec, hashes required source while excluding only real `__pycache__` cache nodes, and rejects sourceless root `.pyc`/`.pyo`. The only legacy process descriptors accepted are the two exact hash-pinned r6 files.

Athena E-core verification passed 71 tests with two environment-gated skips; Bash syntax, Python AST compilation and exact BenchExec 3.35/PyYAML startup passed. Full-suite log SHA-256 is `7dbc765230b9f93c539df64675fd0fb175f0cc7833808e8a82e115a9a993c1d3`; startup-smoke output is `5077f395cc308a60fa7f092d9542d1e604035266772280306f103f4ec74ac6c1`. Final stdin-only audit report `068e8251acefe6f0a3003488253821105ff1c9aa4aaa17cc65da33d0c5aefe28` reproduced the unchanged 361-entry formal tree, three reusable rows and exact 171 pending tasks without a remote write, service or task.

Release [`hard-case-dataset-v2-cap16-formal-prereg-r8-20260729`](https://github.com/swear01/cpachecker/releases/tag/hard-case-dataset-v2-cap16-formal-prereg-r8-20260729) is now `immutable=true` with ID `361451951`; tag object `da7c9508438514d0528cf8cb07e5035e78cc2910` peels to `e06accd67260e020ae5d6768797a46a0e761c04f`. Archive, outer and inner hashes are `f65777db135ae7588666fb5b5ba7545679114b45325e2b0ce429cc6fe6b82699`, `cb3174db81d6cf8865443b8754da57092c61aaf1182bb74c3d5456c553ecea4c` and `fd512135bfcdc237e724964fee0905c39214792ed861b87ad22202079a3dd097`. Fresh postpublication audit `f25f1df2b81191a7f3140b55ac8d98765669bc41d7cc05cd328d7ebbc93cdb0a` used new downloads only. Before launch, reconstruct the clean tagged checkout from fresh public assets, rerun the stdin-only Athena gate and require the unchanged 361-entry / 3-reusable / 171-pending state.

That exact gate passed, but the first fresh stage fetched only the r6/r7/r8 tags with `--depth=1`. Unit `vguide-cap16-formal-recovery-r8-published-v2-20260729.service`, InvocationID `c5d2df056b3a47f7be71aed25c44a267`, exited 128 on `fatal: Not a valid commit name 2e2f8e7694d5d827756c322f788f59ac3c07a39d`. The released runner verifies every saved research provenance directory with `git merge-base` and `git show`; the shallow checkout lacked four required historical objects. The error occurred before r8 recovery evidence, marker, taint, definition, monitor or benchmark task. Postfailure gate and report `1fe36d88e2f53ea4d76051137bc76d9e0e9b0c90decc65f95fdd1e4e74c2863c` preserve the exact 361-entry / 3-reusable / 171-pending state. Freeze the failed stage and rebuild a new one with all exact saved ancestry objects before repeating the immediate gate.

The rebuilt stage obtained and verified the exact saved heads, then passed release, no-mutation, build and machine gates. Unit `vguide-cap16-formal-recovery-r8-published-v3-20260729.service`, InvocationID `b4c57c9493d84c228ada62656bff06c7`, authenticated the existing 174-task replacement definition/result and published its recovered marker. It exited 1 before attempt 2 or a benchmark task because `render-formal-replacement` called the strict result parser with the full 224-task parent manifest. The retained XML hash is `06b98488f825be43a0fde6f4dc81993f3bafcd8459daaea316bd97c266aa0040`: exactly three complete TIMEOUT rows and 171 incomplete rows.

Independent read-only audit `/var/tmp/cap16-r8-v3-launch-postfailure-independent-audit-20260729-3bVj5y` passed with report `6e3327ca80181924b0cc42a5a92f5d2137af8edba93d345e61d0a095aba2aa06` and seal `f242df30bc1a96d92a93ced046d248ab78043e186068869b3c70c24705e2b1d9`. Current formal inventory is 395 entries / `0248a6f075f2eba2b8f06f70dc89f6d6d8a8cf77e028ea0aeeaa374460805cb2`; all marker and artifact-manifest references match, pending remains 171 / `ed8394bc...dbca`, and no attempt-2 artifact or matching process survives. Do not retry r8. The next preregistered revision must bind the marker to the exact previous replacement subset, while preserving strict full-manifest and completed-but-contended replacement behavior.

Reviewed r9 code is `e7ec28f8e7a0439cec12be2f283b695ba03f8e37` on `research/hard-case-dataset-v2-cap16-formal-recovery-r9-20260729`. It recognizes canonical cap-16 replacement-result topology before the full-manifest fast path, authenticates the exact version-4 marker and definition task set, then supplies only that authenticated subset to the unchanged strict parser. A complete 224-task replacement therefore cannot bypass marker authentication when contention requires another replacement. Original full primary and cap-8 results remain strict against the complete manifest.

Independent review rejected an earlier revision that omitted the complete-replacement case, then accepted the corrected commit with zero Major/Minor findings. Athena E-core tests passed 72 with two skips; log SHA-256 is `f353399ce101879be14565a49a5011d342698aa2548454044b29209dfccce237`. Fresh read-only execution against the current e06 marker/taint preserved 395 / `0248a6f0...5cb2` and rendered exactly 171 tasks into an isolated external directory; XML, task-set and log hashes are `740134e1...809`, `fe5b7bd2...443f` and `f9a14dd1...cd2`. Attempt 2 remains absent. Do not launch r9 until a deterministic preregistration package is independently audited, published immutably, freshly downloaded and followed by an immediate no-mutation Athena gate.

That publication gate now passes. Release [`hard-case-dataset-v2-cap16-formal-prereg-r9-20260729`](https://github.com/swear01/cpachecker/releases/tag/hard-case-dataset-v2-cap16-formal-prereg-r9-20260729) is `immutable=true`, ID `361478587`, node `RE_kwDOSgQXyM4Vi7m7`; tag object `0ea3adb1dc652793ecf20f49dff697ed8a0c1f40` peels to `e7ec28f8e7a0439cec12be2f283b695ba03f8e37`. Archive, outer and inner hashes are `50f843eafe1c2f391f421a669131ea9835c45a67d7518cce4b1c205c25fbd586`, `a6717329e6e1d9a62cbb4355aea5b33d3f6bebd2ee4141c132e1b2398cafb4ed` and `fc0c77c25574b7f6c0b384e012c9c42d2e1a5d9245d64abd6d5c7dc94cad61c3`.

Fresh postpublication report `250eda949668ea0c8fd7e5570141d84c03e6a0f5a837e635cd08ff87634ffb6a`, sealed by `505989f221a0fd6712a42195e1cf02c5bbb9605d21add1432e8fa17def1752dc`, redownloaded every asset by ID, verified 13 assets/32 safe members, reconstructed the archive byte-for-byte and passed 72/74 extracted Athena E-core tests with two skips. Formal inventory remains 395 / `0248a6f0...5cb2`; attempt 2 remains absent. The launch must reconstruct a new clean checkout from the immutable r9/r8 chain, fetch all exact saved provenance heads, rerun the no-mutation 395/3/171 gate immediately, and record a new systemd unit before any task.

That launch gate passed from a separately sealed stage; independent stage report `c3134fd4b5d981b6a293679afacdf26527b209b2de27a092c6bef496e7cbe545` found zero Major/Minor issues. The starter repeated the exact 395/3/171 binding at 2026-07-29 11:14:18 +08, then started unit `vguide-cap16-formal-recovery-r9-published-v1-20260729.service`, InvocationID `5d05a08501934fd6ba57e7c0adb73f32`. After the reproducible stock build and zero-warning machine preflight, the runner created the exact 171-task `repetition-1-replacement-attempt-2` definition and BenchExec began at 11:16:51 +08 on P-core logical CPUs `0,2,4,6,8,10,12,14`, `-N 2 -c 4`; its load monitor runs on E-cores. No earlier attempt was rewritten or retried.

Athena rebooted at 12:25 +08. Do not rerun r9. Sealed read-only audit `/var/tmp/cap16-r9-postreboot-independent-audit-20260729.qxfA2p` (report `3b1385734a961695c28f568118862e63b2cad5ea8d6b55235977d2e7e7649e6d`, seal `bb1e78660415df599dec94eee6d3242ef79d10adf06110ca6c7bc1b6226ab2a3`) verifies exact formal inventory 434 / `19bddaae...cf76`, 12 new reusable rows, cumulative 15 reusable, and 159 pending / `7696dd52...42c3`. All 3811 monitor samples have zero offenders; no complete row is tainted. Attempt-2 marker/taint, attempt 3, plans, summary and sentinel are absent; no matching process or unit survives. Current r9 correctly rejects markerless attempt-2 recovery because only attempt-1 is frozen. A new minimal preregistered release must authenticate the exact attempt-2 definition/result/process/boot evidence with final-log-only completion disabled, then use the existing loop to create only the 159-task attempt 3.

Reviewed r10 code is `30b7484f09b77b32eb85d251c5e2b6785abb099b` on `research/hard-case-dataset-v2-cap16-formal-recovery-r10-20260729`. It adds only the exact attempt-2 frozen selection; attempt-1 logic remains unchanged and attempt 2 cannot use final-log-only completion. Independent report `805e41309b10c2c78360333720164197b293e9b1ef36fe5fdaf2967ecaba9b3c`, sealed by `652585a13e7a09944948aa9418ebc72698533476c1cf46dc843f5ca8abe02066`, found zero Major/Minor issues. The live read-only partition is 171 = 12 reusable + 159 pending (`7696dd52...42c3`), and the isolated attempt-3 render contains exactly those 159 tasks. Do not launch until a deterministic r10 package is independently audited, published immutably, freshly downloaded and followed by a new immediate no-mutation 434/12/159 Athena gate.

The first draft-creation workflow stopped after upload because GitHub's REST release-by-tag endpoint returns 404 for an unpublished draft. The draft itself remained exact and untouched. For draft workflows, use the authenticated numeric release database ID returned by creation for every subsequent GET and the sole publish PATCH; do not use a release-by-tag lookup until publication. A sealed recovery capture reverified release ID `361543458` and all 13 original assets before the independent audit authorized publication.

Release [`hard-case-dataset-v2-cap16-formal-prereg-r10-20260729`](https://github.com/swear01/cpachecker/releases/tag/hard-case-dataset-v2-cap16-formal-prereg-r10-20260729) is now immutable. Tag object `825d4476f866f767b1e82e743be9f8393abdcfa5` peels to `30b7484f09b77b32eb85d251c5e2b6785abb099b`; archive, outer and inner hashes are `8b6d34dee8cf520183b32fef0abb9652a5917c8bf495ba32385fc22855749427`, `9d99dd851e48d1e6574b15c554bf3e2e3ebdef2d7c4ad8a5de5f10f3e532e61b` and `80fd60f08362af32b3e2e9b052a989428698849abb1d674b5aa3d38f6ff09f31`. Prepublication audit seal `5a0be08c...93fe` authorized the one numeric-ID PATCH. Fresh postpublication report `2a7607da52e1001b5dd0afd2242b2c335b43b32a05986962656b46b843671111`, sealed by `7b6117533530b5f28d796ca0f1b1b68606a49007d5ac6239485c0d350fae7842`, verified exact immutable state, 34-file capture, 13 fresh asset downloads and unchanged 434-entry Athena state. It does not authorize launch: create and independently authenticate a new stage, then rerun the 434/12/159 gate immediately before starting the service.

The five-release stage was reconstructed at `/var/tmp/swear01-cpachecker-paper/hard-case-v2-cap16-athena-r10-published-stage-v1-20260729`. Independent exact-stage report `bb60103c28eef4f7d591e67e6ac9572ed7720f22c9b482533d5794075479eee2`, sealed by `85a0a8506a77d953361ff425be1a5a1f228ac7d2db1f9500a18559509a728c44`, verified the 9,951-entry tree, five releases, six saved provenance heads, 24 blobs, clean code/tag checkout and both Wiki bindings before authorizing only the six-file launch closure copy.

Final launch-readiness report `bb5521d10d3d3b57f321e45523199554c71e32f4df90f75377255b968afdf053`, sealed by `c5e77887eb6a99a12ef1eff69e0d2f44da82d395b596e3d5c5b13d3e1d7a63d0`, reran the exact 434 / 12 / 159 gate and checked P-core load, AppArmor/userns, cgroup delegation, closure modes/hashes, absent unit/supervisor/attempt 3 and wrapper ordering. It authorized exactly one launch with no retry. Unit `vguide-cap16-formal-recovery-r10-published-v1-20260729.service` started as InvocationID `913915fecd4841939b89dca5f9337b72`; after the frozen build and stable machine gate, BenchExec began the exact 159-task attempt 3 at 15:35:44 +08 on `0,2,4,6,8,10,12,14`, `-N 2 -c 4`.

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

### Cap-8 complete markerless teardown correction

Do not rerun the v2 unit. It exited before any new benchmark task after the
generic recovery path supplied incomplete-attempt teardown to attempt 8's
complete XML. Preserve its append-only versioned recovery namespace and the
canonical historical teardown byte-for-byte. Code `977b509732` accepts a
markerless complete result only with the exact canonical normal monitor stop,
machine-after and machine-check paths; a markerless incomplete result still
requires the exact versioned recovered trio. Partial, symlinked, relocated,
mixed or malformed evidence fails closed.

Immutable prerelease
[`hard-case-dataset-v2-load-monitor-rounding-prereg-v3-20260731`](https://github.com/swear01/cpachecker/releases/tag/hard-case-dataset-v2-load-monitor-rounding-prereg-v3-20260731)
is release `362580781`. Fresh numeric-ID download verified all 18 assets, the
annotated tag and exact code pin, 116 tests, the 17-page Wiki archive, unchanged
production digest `3eacb930...e7c1`, unchanged 270/0 + 160/110 state and the
canonical attempt-8 teardown selection without creating a marker. The outer
checksum file, verification report and postpublication audit hashes are
`2c3baace...7558`, `f090f998...d05` and `0cbca8e9...bb88`.

A clean v3 stage may now resume: accept the seven uncontended attempt-8 rows
atomically, rerun its nine affected rows, and continue only the deterministic
pending micro-shards.

The initial v3 waiter was stopped before authorization, runner entry or any
benchmark task because its inherited live gate sampled only the eight
measurement CPUs. Physical P-core siblings share execution resources, so the
replacement waiter observes logical CPUs `0-15` while leaving the fixed
measurement affinity `0,2,4,6,8,10,12,14` unchanged. Correction report SHA-256
is `a2e8607c...620c`; active InvocationID is `7fd71a72...8ff5`.

Fleet availability is independently sampled every 60 seconds by
`vguide-three-host-availability-monitor-20260731.service` on an E-core. Its
append-only JSONL covers Valkyrie, Athena and Cthulhu. This monitor is
informational: it neither launches work nor changes the preregistered host
policy.
