# Results

## Frozen baseline v1

Results are published only after clean build/test/calibration/full-run gates complete. The final table must include correct TRUE/FALSE, wrong, UNKNOWN, timeout, OOM, verifier error and infrastructure failure separately, plus CPU/wall/memory distributions and the >200 s manifest.

This page intentionally does not copy legacy positive numbers into the clean rewrite. Historical evidence is listed separately and must be remeasured on the frozen baseline.

## Clean-v1 verification gates

- clean implementation build: passed;
- final full unit suite in the pinned CPAchecker CI runtime: passed in 11 min 37 s (the preceding clean-rebuild run also passed in 12 min 8 s);
- integration suite: passed in 1 min 4 s (39 tests executed, 11 skipped across integration classes);
- dedicated Python/Wiki script suite: 24 tests passed;
- configuration checks: 3,760 tests, 0 failures, 0 errors, 720 skipped;
- formatter, Checkstyle, code-pattern and forbidden-API checks: passed;
- SpotBugs diff: build passed; it reported only the upstream optional Eclipse filesystem classes as missing;
- stock `svcomp27` smoke on `array_1-2.c`: expected TRUE, observed TRUE;
- augmented deterministic-provider ReachSafety smoke: expected TRUE, observed TRUE; three augmented rounds, nine role calls, three activated loop-head predicates, zero rejected, zero wrong.

Five alternating repetitions comparing the exact pinned stock checkout with the clean branch's hook explicitly disabled produced identical TRUE verdicts in all ten runs. Median total time was 2.029 s for stock and 2.054 s for hook-off (1.012x); median analysis time was 0.262 s for both; median process CPU time was 2.040 s versus 2.050 s (1.005x). This tiny integration check supports behavioral transparency of the disabled hook but is not a statistical performance claim.

Five alternating repetitions of the same tiny smoke program measured median total time 2.121 s with augmentation disabled and 2.935 s enabled (delta 0.814 s, 1.384x). Median analysis time was 0.291 s versus 0.510 s. This is a boundary/integration overhead check with a local deterministic provider, not a performance claim for hard tasks; formal overhead is measured on the frozen dataset.

## Issue #173 CFA-native guard-transport consumer gate

Generation and the prerequisite gates completed, but the formal four-arm C4
matrix stopped fail-closed after three native aborts. The final preserved JVM
report identifies a SIGSEGV in MathSAT `msat_make_term`, called through
`FormulaManagerView.instantiate`; the recovery budget is exhausted pending
#174. Therefore no aggregate C4 solve-rate, timing, population or no-harm claim
is accepted.

The completed evidence does establish one fixture-level consumer positive.
On `hh2012-ex1b`, stock was UNKNOWN twice while compiler-only was TRUE twice
with zero external model calls; exact LLM-only and combined replays were TRUE
three times each. Completed compiler-only runs on `nest-if3`, `nested-1` and
`nested3-1` remained UNKNOWN, although native candidates were injected and
changed some trajectories. The 24 live generation slots produced 7 TRUE, 17
UNKNOWN and zero FALSE with all candidate sets retained. Generation composite
SHA-256 is `96c2fe5d02de7a31bde40a2aa290ac95fa0c95fca74938a49ebaa8e6fec88e5a`;
the final stop-ledger SHA-256 is
`f86968bb84eaf9db20dfc9cd07ce13813efbcf825bd676a6eac22d71fd628682`.
C5 is not promoted from this incomplete matrix, and #170 remains open.

## Formal 764-task stock measurement (`r4`)

The cgroup prerequisite was repaired without reboot. BenchExec then completed all three balanced calibration repetitions and the full corpus on two four-P-core slots. All 30 calibration results were correct. The maximum per-task relative MAD was 0.0678 for CPU time and 0.0545 for wall time.

| Outcome | Count |
|---|---:|
| Correct TRUE | 362 |
| Correct FALSE | 136 |
| Wrong | 1 |
| Timeout | 249 |
| Other verifier/resource error | 16 |
| Out of memory | 0 |
| Infrastructure/manifest failure | 0 |
| Total | 764 |

Overall CPU time had min/median/p95/max/mean 1.688/8.374/901.842/917.934/310.618 s. Wall time had 0.728/3.454/498.571/934.918/165.496 s. Memory had 227 MB/628.4 MB/3.766 GB/12.452 GB/1.195 GB using decimal presentation of the byte measurements.

The corrected postprocessor emits 13 correct hard-solved candidates above 200 CPU seconds and 265 stock-unsolved candidates. Wrong results are in neither stratum. Of the 13 hard candidates, the pinned official validators confirmed two FALSE witnesses; the remaining 11 are quarantined because nine correctness validations timed out, one correctness validation ran out of Java memory, and one violation validation timed out.

### Fail-closed audit

The formal driver stopped acceptance after `c/verifythis/duplets.yml` was reported FALSE although its expected verdict is TRUE. The witness requires nonzero `x == a[2]`, while `calloc` initializes `a[2]` to zero and the witness's two writes target other indices. The pinned stock portfolio and its official validator both accepted that infeasible path, so this is recorded as an explained and quarantined stock false positive; it is not evidence that the benchmark label is wrong.

Official V2 witness validation confirmed 317 of the 498 correct stock results and failed closed on 181: correctness witnesses 212/362 validated and violation witnesses 105/136 validated. The failures were 166 validator timeouts, five recursion errors, four validator wrong results, two Java-memory failures, two memory failures, one unknown, and one interpolation error. Consequently `r4` is a completed measurement but a **rejected acceptance attempt**. It must not support an unqualified soundness or performance claim.

Raw result SHA-256: `ea91fe308a801d8735cd03506be8beb7dcc64d17efde19b17b426c01d687a469`. Raw artifact aggregate: `1b873493b0770a194465b99dadaa2e70e45f2c50917c9bd30101f92db26c0ccb` (712 files). Validation-audit aggregate: `404e425668da42f337222264b6f6a98b4ad081307dd78dc2e0b76bdffcdc5283` (165 files). The checksummed evidence archives are published in the [baseline-v1 r4 prerelease](https://github.com/swear01/cpachecker/releases/tag/baseline-v1-20260722-r4-evidence).

## Hard-case dataset v2 Phase-A discovery (complete)

All three complete Phase-A packages are accepted on Valkyrie. They cover all
320 preregistered tasks exactly once and produce 270 survivors.

| Package | Status | Tasks → survivors | Raw XML SHA-256 | Survivor manifest SHA-256 | Artifact manifest SHA-256 / aggregate |
|---|---|---:|---|---|---|
| r3 original Valkyrie | accepted after authenticated r4 postprocessing | 106 → 91 | `c4e8b1d3d375c35f666f8b31c34ad7381be7119016071f739a873d817bcddca1` | `95e59919dbabe5c9a3e6de18b459214be7c849840191455b08794b91fb299b77` | `fb4b97b0f1bedc33e303ad5141b5f06a0151937eb1a9f4b542243e0ccd2ae8ad` / `e403b5e9a1efab6011295deeae69e088884146b4739f07c6856d7e10bd5f8a0f` |
| r4 Cthulhu reroute to Valkyrie | accepted | 54 → 45 | `3b0ba3c391523935f9470e2cadad2709c9249322ed25f70669c291d77c8ba6c3` | `21635e3fe3ad5ae80b4be4e7801cd400b88284aff1ce358ffd1a9c970e82da2b` | `306edd46a84d91927cf1327f15ed7bfdea719618a2b524d6ec4801c3a84be686` / `0876365c05b4689e01dedd3faa7402055be7a49bc79478966cf22ad19ccf4a92` |
| r5 Athena recovery on Valkyrie | accepted | 160 → 134 | `bfb0d1182a8e0797a6507b03942eb7f4fa3508931e5be84d70ca515e09d64ab2` | `235a4f5c70aa9322197329a572ea21af12ec36758e3afedb69fc8931ea27a628` | `151bb100c2446a01e19730a7d335e30fdc781e2c18ab11d067e64a661588c719` / `2623bd5aa145a850fb688107e810cd787fd85ed9f539c7d6767c91205a426fde` |

The r3 runner completed all 106 tasks but exited during its obsolete
official-only XML lookup. Exact r4 code then authenticated the single raw XML
hostname, CLI host and frozen manifest and wrote explicit postprocessing
provenance; the raw result was not rerun or changed. Its summary SHA-256 is
`6a9a67b4e861c48269d4b869192a46901115771fa963a9d21358340bd08f1e82`.
The native r4 summary SHA-256 is
`66929abd3df3e8ed499751123fe079c9c78428d68ef4cb6f41870867fd09fc7a`.

Athena rebooted during two attempts at its original 107-task shard. The first
has 24 complete rows and partial raw XML SHA-256
`07e7a8b0695d71b95edbec5a709bad828cd842e68b234592d8b3b413028dd98b`;
the second has 57 complete rows and partial raw XML SHA-256
`294e29e77c2face70c53a273ed07604f56e7f554f969cb4f102476ed38bfe0f5`.
Neither reached after-state, artifact-manifest or summary generation. Both are
excluded from survivor selection, and the r4 Athena 53-task reroute was never
launched there.

r5 instead merges the two frozen Athena inputs, 107 + 53, without reading any
partial result. Its outcome-independent Valkyrie-only manifest is
`59681ac7dbbf177ae6a4ce3cfd3bd5e5b45d57658c1d6ed467c74e1cd4f60f04`.
The [r5 preregistration](https://github.com/swear01/cpachecker/releases/tag/hard-case-dataset-v2-prereg-r5-20260727)
was published and remotely verified before execution; archive SHA-256 is
`d985a3e28c09da5727995fcd1dd0837a1161b7db7abf01085c5e29ee3a17b262`
and outer `SHA256SUMS` SHA-256 is
`afdd7e5ad2a59e2277eca303972c03e4233045919659b5a71a1c0ce550e3075e`.
The accepted r5 screen classified 134 analysis survivors, 16 correct-fast and
10 verifier-failure results, with zero wrong or infrastructure failures. Its
summary SHA-256 is
`5a177e431fccfe7b9d4bf2f6d72d985eeba5ec5d07d4fb8bd0addfbf2905f935`.
The recorded warning deltas are +19,557 package thermal-throttle events,
+63,678 ms package throttling time and +64 swap-in pages.

The artifact manifest is valid evidence for the captured files, but its
`provenance/candidate-manifest.json` copy is not a standalone input bundle
because the referenced relative property copy is absent beside it. The
released preregistered input contains that property, and the raw XML and
summary survivor bundle are verifiable. This is a packaging caveat only; it
does not alter classification or survivor selection. Thermal-throttle and
swap-I/O deltas remain warnings, not acceptance failures; complete metrics,
container/cgroup isolation, result correctness and host/manifest
authentication remain mandatory.

## Hard-case dataset v2 Phase-B formal freeze

Phase B is frozen locally but has **not** been formally executed. Code
`45398816634b556c6280b29a4cdf72762347afb9` authenticates the three exact
Phase-A manifest/raw-result/survivor evidence sets above and merges their
91 + 45 + 134 survivors in parent order:

| Frozen r6 artifact | SHA-256 |
|---|---|
| 270-task formal manifest | `e8aed1d26a0920bfef4964d495d86b69bbad666efb8d72e87462f297ca243855` |
| Package artifact manifest | `a20797345df1bef6d5be5356906ee106b75b374b0d6cd2adfbc56cc5c3e65fef` |
| Package aggregate | `6c4592e158e037179d431f161c87cb494c7a22b00a9774d689ebe9b94b58f14c` |

The frozen Valkyrie-only runner closes over the evidence, repositories,
formal package, build/runtime dependencies, semantic CPAchecker JAR and saved
runner scripts. It schedules two sequential repetitions at 900 s CPU, 910 s
hard-CPU and 920 s wall time. r8 replaces the record-only monitor with a
one-second `/proc` monitor over P-core logical CPUs 0–15. A foreign process is
sustained contention only at at least 50% of one CPU equivalent for 10
consecutive seconds; launch waits for no current sustained contender, and only
cases active during a later interval are tainted. A completely idle dedicated
host is not required. No formal result exists yet. The preregistration release
`hard-case-dataset-v2-formal-prereg-r6-20260727` was published and remotely
verified before either repetition; archive SHA-256
`e0a5421ff9cdc5147ce035e3df4dfbff201925ed4781ee712c8d7e8ef02ea590`.
Its first launch failed closed before output initialization because Bash
misparsed unbraced arguments 10–15; zero formal tasks ran. Corrected code
`16253c29cc6566c67c5acee9149d34c2493a0f0c` leaves the formal manifest and
protocol unchanged. The r7 preregistration release `hard-case-dataset-v2-formal-prereg-r7-20260727`
is published and remotely verified; archive SHA-256
`64fdf34992b5cec6577d425eb98d4a51a2775705ed52493377de437b1520854d`.
The first corrected attempt was intentionally interrupted with exit 130 after
two tasks started because startup provenance showed persistent unrelated
P-core load. The 270-row XML has `error="incomplete"` and no end time; it and
all empty rows are excluded. Neither started task completed, so the attempt
contains zero reusable case outcomes. Failure capture completed, with artifact
manifest SHA-256
`385d369692fa7ed31b753a234d9d150a14ef4586d6583f0157556538450183a6`.
Code `558e54c5da5982db46ffb8fbca4704f4b6e03f21` implements the r8 contention
monitor and recovery format. It retains complete, untainted rows from future
interrupted primaries, reruns only explicitly tainted or incomplete cases, and
rejects contaminated replacement attempts, with a hashed per-row provenance
map. Preregistration Wiki `d5928e079cc180bcf2bf7d1735649b6c8d75ddca`
and release `hard-case-dataset-v2-formal-prereg-r8-20260728` were published
before r8 execution. Remote download, both checksum layers, safe archive
topology, exact asset comparison and formal-package reconstruction passed.
Archive SHA-256 is
`c22881383c54d1d29b1af0215fdf49312393ce92606a801b18747b60f16f79fb`;
outer `SHA256SUMS` is
`d035a370129651cd2913d5ae5e9043e0a3a49731ea32b50d49bf477493470817`.
The first r8 launcher initialized failure evidence but ran zero tasks because
an over-sanitized environment omitted the user D-Bus address required by
`systemd-run`; this does not change the preregistered runner or protocol.
Attempt 2 retained the sanitized environment while explicitly restoring only
`XDG_RUNTIME_DIR` and `DBUS_SESSION_BUS_ADDRESS`. It passed runtime/cgroup
closure, the pinned build, stable machine preflight and the ten-sample load
gate, then began repetition 1 at 2026-07-28 10:27:23 Asia/Taipei. Repetition 1
completed all 270 primary rows and an exact 18-case replacement with zero
replacement taints. During repetition 2, the E-core monitor exited after an
uncaught `ProcessLookupError` while a `/proc` entry disappeared; BenchExec
continued until the run was stopped fail-closed. The preserved XML has 17
complete rows: 13 execution intervals are wholly before the last authenticated
monitor sample, two cross it and two completed after it. No repetition-2 row
is accepted until r9 authenticates the covered subset and reruns every
uncovered or incomplete task. The 146-file failure tree aggregate is
`5d36fc0fe6a867ec93b8bb437ede510c26279e66029de22dd68625ed8eacdf2c`.

## Hard-case dataset v1

Two complete repetitions of the frozen 391-task candidate screen produced:

| Classification | Count |
|---|---:|
| Stable hard-solved | 17 |
| Stable stock-unsolved | 334 |
| Stable solved-fast | 36 |
| Mixed | 1 |
| Wrong quarantine | 3 |

The stable-unsolved pairs were 291 timeout, 23 verifier error, 11 out-of-memory, four exception, two segmentation-fault, one Java-memory, one interpolation and one unknown pair. The mixed task timed out once and solved correctly once. All three repeated ground-truth disagreements are quarantined.

The outcome-independent publication license audit excluded 11 screen tasks, ten of which were in the screen-hard set. The paper view therefore has 380 candidates and 341 hard tasks:

| Paper stock classification | Count |
|---|---:|
| Stable hard-solved | 17 |
| Stable stock-unsolved | 324 |
| Stable solved-fast | 35 |
| Mixed | 1 |
| Wrong quarantine | 3 |

The 17 hard-solved tasks have repeated-run median CPU times from 205.735 to 643.686 seconds, with median 350.360 seconds. The paper hard portfolio contains 332 SV-Benchmarks, seven ESBMC and two SeaHorn tasks.

### No-candidate CEGAR probe

| Classification | Full 351-task screen-hard census | 341-task paper view |
|---|---:|---:|
| CEGAR eligible | 300 | 293 |
| No event / structurally unreachable within limit | 40 | 39 |
| Hook reached without loop-head visit | 9 | 7 |
| Infrastructure failure | 2 | 2 |

The 341-task split-level results are:

| Split | Eligible | No event | Hook/no loop | Infrastructure | Total |
|---|---:|---:|---:|---:|---:|
| Development | 252 | 34 | 2 | 2 | 290 |
| Validation | 33 | 4 | 2 | 0 | 39 |
| Held-out | 8 | 1 | 3 | 0 | 12 |

All three source runs used the deterministic zero-candidate provider and physical P-cores on Valkyrie. The first run contributed 51 frozen completed tasks; the remaining 300 were split into 151- and 149-task balanced shards. `shard-athena.csv` records the planned assignment, but its machine manifest proves that it ran on Valkyrie because Athena's nested cpuset delegation still failed preflight. No cgroup-free fallback was used.

BenchExec reported CPU thermal throttling and system swapping during the stock and probe runs. Those warnings, the missing second stock post-run snapshot caused by the long-running shell-edit deviation, and both pre-telemetry Java-heap failures are retained in the release audit. They limit cross-machine timing claims but do not hide or change dataset membership.

The verified release assets and hashes are:

| Asset | SHA-256 |
|---|---|
| Compact paper dataset | `cddac915a15b9d6dbf43c31c7b8c3fb43cd419d409824a8d6e74775cffca12e0` |
| Candidate evidence | `fe961a0f1427b6cd50981b591637bd06b43e4d6630308d7b6aa27f70ca549fce` |
| Stock evidence | `e8c5f21e8e42dd0eea9d7f77f5176f9bb5a73d74e985f867827a61365e690ced` |
| CEGAR evidence | `e3754a23f423355b3c8eb646b85242a7fbc1b95de8cd7b47653a8ba1449afc96` |

All assets were downloaded again from GitHub and passed `sha256sum -c`. See the [formal dataset release](https://github.com/swear01/cpachecker/releases/tag/hard-case-dataset-v1-20260727).

## Cap-16 Phase-A acceptance and portable freeze

The published r5 recovery exited 0 after authenticating the single preserved 254-row attempt; it launched no BenchExec process and created no replacement attempt. The taint manifest contains zero tasks and the screen plan contains zero replacements. Classification is 224 analysis survivors, 19 correct-fast and 11 verifier-failure quarantine rows, with zero wrong or infrastructure failures. The raw XML remains `555eabee8a10b9e033ebe342306f84557a3b7a6a014f5f370b5180bdc1a3caf6`; source survivor manifest is `a39cf6d42d616b79dd1b35f3e05729355160ce5f126fc8059906fbbc720cad4d`; source artifact manifest is `e283470b8ad9972fdadecbe10c3696b570e7977370fa9adf051199715ad506d9` with aggregate `95e08bf15d7a76fd492ff42bb9992734908e5706e9f28ee013381c409ed651ca`.

The formal-input packager produced two byte-identical packages, and a relocated copy validates independently. The portable package has 87 authenticated files: artifact manifest `e5a0d978e73278594d6dca14bd44922a9a581959091238138fcb3aa23eebc8cd`, aggregate `b0ce4f33ad505df816d559a4260d8cc75f96a9914b9396e214fe9c2e3ecf5dee`, result `ad88bffde522ab6a284a5182f643cae240284c1fe6f205b1aadcef79d439df01`, and survivor manifest `7ad21cb5ca4360689f00dca6f3a5eb7ec2385b9793315cfe5828892ded0ab49f`. Code `2e2f8e7694d5d827756c322f788f59ac3c07a39d` binds that exact aggregate and passes 61 tests with two expected skips plus production package authentication.

A completed-output reentry audit of immutable r5 exited 1 because it created an empty comparison sentinel instead of the authenticated `complete\n` bytes. Before/after hashes prove the accepted target tree remained byte-identical (`88321e4e3c2dd9ebedfc409f375ca714801158f350dc04c64d12a80490b1c7e9`). This optional reentry defect does not alter the accepted selection. Current code `67fbf99b6216978a9bea1b0652f1723ea4b00f3c` writes the exact sentinel and passed independent synthetic review.

Phase-A results release [`hard-case-dataset-v2-cap16-phase-a-r1-20260728`](https://github.com/swear01/cpachecker/releases/tag/hard-case-dataset-v2-cap16-phase-a-r1-20260728) is published and remotely verified. The deterministic archive is `9bf58723d5723f0024acdd8b66a24ab04bcba4cccead07fa2b3cc15b5525e31a`; outer `SHA256SUMS` is `e4c73e6df70fcb82632d7c92f5ca37924b322dde10dcb9ea6e929f603ec44ebf`; code/tag target is `2e2f8e7694d5d827756c322f788f59ac3c07a39d`. Fresh download verification passed byte comparison, all checksums, `xz`, 145-member safe topology and production package authentication.

## Cap-16 Phase-B formal preregistration r1

Before any cap-16 formal task, code `2e2f8e7694d5d827756c322f788f59ac3c07a39d` freezes the authenticated 224-task portable Phase-A package aggregate `b0ce4f33ad505df816d559a4260d8cc75f96a9914b9396e214fe9c2e3ecf5dee`. The runner accepts no separately supplied survivor manifest: it copies the complete package under `input/evidence/`, reauthenticates every file and derives the only formal manifest from its survivor evidence.

Athena runs two sequential stock repetitions at 900 s CPU, 910 s hard CPU and 920 s wall time, using two four-core slots on physical P-cores `0,2,4,6,8,10,12,14`. A foreign process is sustained contention only at at least 50% of one CPU equivalent on P-core logical CPUs for ten consecutive one-second samples. Complete untainted rows survive interruption; only active overlapping or incomplete cases enter authenticated replacement definitions. Each accepted repetition plan binds every row to one primary or replacement result, and the final summary keeps wrong, verifier failure, infrastructure failure and mixed cases outside the hard set. No augmented outcome is an input. The immutable r1 preregistration release had to be published and remotely verified before any cap-16 formal task; that gate passed before launch.

Formal preregistration release [`hard-case-dataset-v2-cap16-formal-prereg-r1-20260728`](https://github.com/swear01/cpachecker/releases/tag/hard-case-dataset-v2-cap16-formal-prereg-r1-20260728) is published and remotely verified before launch. Code/tag target is `2e2f8e7694d5d827756c322f788f59ac3c07a39d`; preregistration Wiki is `82119d8ef99e285d37566867d7f0e28ab65cb566`; deterministic archive is `9f826b030e1423f4a00642392c45e735ace05232826df9ed40b078aecc01d087`; outer `SHA256SUMS` is `6ba309a642d67e697b7ddb17889cc6fb7f884be643ec0af082c816ee1ef3ebc0`. Fresh download verification passed byte equality, both checksum layers, `xz`, 154-member safe topology, exact scripts/tag and production Phase-A authentication. No cap-16 formal task had started at publication.

Formal repetition 1 started on Athena at **2026-07-28 17:40:46 +08**, after preregistration Wiki `82119d8ef99e285d37566867d7f0e28ab65cb566` and the remotely verified release existed. Systemd invocation `494efec32ebc40f68ea938b5026b8eac` runs 224 tasks with BenchExec `-N 2 -c 4` on physical P-cores `0,2,4,6,8,10,12,14`; repetition 2 remains sequentially pending. This is an execution-status record, not a result.
