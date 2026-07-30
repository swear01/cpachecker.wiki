# Generic Formal Recovery Amendment

This is the single attempt-independent Dataset-v2 formal-recovery amendment.
It replaces revision-specific interrupted-attempt selectors without changing
task selection, stock CPAchecker semantics, resource limits, classifiers, or
the Phase-B cohorts.

## Frozen implementation

- Protocol source: `6d35de92f6c9de65a4a9b72cf54228b5f652ff61`
- Active immutable descendant: `cf5500ff52f3c26e143400c46e3e6abd79e31d64`
- Cap-8: `N2/c4`, 16-task deterministic micro-shards
- Cap-16: `N1/c4`, one case at a time, 8-task deterministic micro-shards
- P-cores: `0,2,4,6,8,10,12,14`
- Limits: 900 s CPU, 910 s hard CPU, 920 s wall, 15 GB memory, 10,000 MB heap
- Stock closure: CPAchecker `1848f9eb...`, SV-Benchmarks `9cf91981...`,
  BenchExec `edb95ed3...`, pinned JDK `867ff62e...`, MathSAT5

Each migration authenticates its parent manifest, exact task-set hash,
per-attempt runtime closure and worker count, host, result and evidence
hashes, boot identity, monitor evidence, and completion state. Rows are
classified independently as reusable, tainted, structurally incomplete,
verifier failure, or invalid evidence. Ambiguity, duplicate identities,
mutated evidence, mixed definitions, missing provenance, or incompatible
schema versions fail closed.

Pending work is derived only from settled `(repetition, task)` identities in
the append-only seed and ledger. Every new shard has an authorization,
definition, task-set hash, process descriptor, result, monitor evidence,
attempt marker, taint record, ledger entry, and completion state. A pre-task
launcher failure may be abandoned only with authenticated lifecycle evidence;
otherwise the same authorization is reused.

Historical definitions whose absolute prefix changed when their result tree
was preserved are accepted only by the migration validator. Their exact XML
hash, fixed topology, task-set basename, sibling task-set contents, parent
manifest, and task-set hash must still agree. Markerless legacy monitor gaps
taint every uncovered row. New authorized attempts retain complete-monitor
requirements.

## Actual interrupted-tree migration tests

| Cohort | Attempts replayed | Settled rows | Reusable | Verifier failure | Seed SHA-256 | Audit |
|---|---:|---:|---:|---:|---|---|
| cap-8 | 5 | 350 | 347 | 3 | `6b4f37c3...e2bc` | `abd8dc43...6eb7` |
| cap-16 | 5 | 97 | 93 | 4 | `48550c7a...97dd` | `66beaa67...6a28` |

Both host-local environment-gated tests replayed every migration against the
actual append-only interrupted trees and passed. The cap-8 counts are
repetition 1 = 270 and repetition 2 = 80. Its fifth legacy attempt completed
190 rows, but all are tainted by authenticated P-core contention and add no
settled row. The cap-16 table records the original migration seed; subsequent
accepted micro-shards are append-only ledger entries.

### Cap-8 activation correction

Two pre-task cap-8 activations ran zero benchmark tasks and failed closed.
Protocol v1 pinned the legacy runtime-closure digest instead of the closure
emitted by the immutable generic runner. Protocol v2 corrected that pin, then
actual-tree replay found that the seed still named the mutable legacy
`provenance/runtime-closure.txt` after the runner had archived it byte-for-byte.

Migration v3 binds the same 350 rows to the pre-existing immutable archive
`provenance/invocations/1785366914415336988/runtime-closure.txt`. Row
identities, classifications, results and task outcomes are unchanged.
Actual-tree replay passes with migration `53dc2201...0014`, seed
`6b4f37c3...e2bc`, and audit `abd8dc43...6eb7`. Frozen protocol
`f77b1a55...3e3a` then replays 270/80 settled and 0/190 pending, with the same
eleven 16-task shards and final 14-task shard. Rejected protocol copies remain
byte-preserved; no benchmark task was authorized under them.

## Operational corrections

A new preregistration is required for task selection, host policy,
concurrency, limits, classification, acceptance, recovery trust boundaries,
benchmark code, configuration closure, or artifact schema. A logged
pre-task correction does not require a new experimental revision when proof
shows zero benchmark tasks ran, including a launcher path, D-Bus environment,
missing historical Git object, pinned-JDK path, or clean-checkout repair.

## Immutable publication

Prerelease [`hard-case-dataset-v2-generic-formal-recovery-prereg-v1-20260730`](https://github.com/swear01/cpachecker/releases/tag/hard-case-dataset-v2-generic-formal-recovery-prereg-v1-20260730) is release `361958562` with GitHub `immutable=true`. Annotated tag object `fe898b54cb42705972807620181c950907ec0118` peels to the frozen code above. Archive and outer-checksum hashes are `e6044665ce258ed44cbd9d87733efaa2a1bc90777b8a08db924b4dbf63217ec4` and `0f4ad27c9f890e8c69528cd65e6f40fd7cdad6329a22a617d62b295aeed46aee`.

Mandatory fresh download verification passed all seven remote assets, both checksum layers, safe 31-member extraction, exact nine-file code closure, exact Wiki protocol, and 63 tests with three environment-gated skips. Verification summary SHA-256 is `45df31d142986bc1cbbd3486c0e2e4e83774a76c37158853a4a943ea298d9e56`. The amendment is authorized for new append-only attempts; historical evidence remains unchanged.
