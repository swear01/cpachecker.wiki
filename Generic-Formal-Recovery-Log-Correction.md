# Generic Formal Recovery Log Correction

This preregisters one outcome-independent correction to the immutable generic
formal-recovery amendment. It changes only authenticated BenchExec console-log
timeline parsing. Task selection, stock semantics, host policy, concurrency,
limits, classifiers, monitor policy, row eligibility, shard order, and the
frozen cap-8/cap-16 protocols remain unchanged.

## Trigger and preserved evidence

Cap-16 `repetition-1-replacement-attempt-6` completed its frozen eight-task
`N1/c4` shard and wrote a structurally complete version-4 marker before the
v1 taint parser failed closed. The attempt remains byte-preserved and
unaccepted.

- Marker: `bd50a24c660cd179866930af215eee6337e45431e51cffa864db8528ac1d777a`
- Result: `655c3061ec3db6fe0f7bc5dd693ec1cc5b241facc69574f64d33da5dbfd00ee7`
- Launch log: `fc068c8d336f49e3f9697229ea796e7cc492579f67955e27e605f148ef95089d`
- Existing recovery protocol: `959bd13a33b098dbbe218731b58bb3d38e16ae5fc7fe52d985418005e8211327`

The failure exposed two general `N1` log forms that the synthetic concurrent
tests did not cover: nested tasks shortened to a basename and sequential
compact rows without explicit `starting` records. Actual-tree replay then
exposed a third form: a canonical task path with only the leading `c/`
directory omitted.

## Frozen correction

- Code: `23b702d8186466b79331d523fbd96924cedbaefc`
- Parent immutable release:
  `hard-case-dataset-v2-generic-formal-recovery-prereg-v1-20260730`
- Intended corrective release:
  `hard-case-dataset-v2-generic-formal-recovery-prereg-v3-20260730`

The parser applies these rules:

1. A logged path token must match the authenticated shard task identity
   exactly.
2. A token may restore exactly one omitted leading canonical `c/` directory.
   Any other path rewrite fails closed.
3. A token with no directory may resolve by basename only when exactly one
   authenticated shard task has that basename. Zero or multiple matches fail
   closed.
4. If any explicit `starting` record exists, the log uses concurrent grammar:
   every unmarked task row must pair with an explicit start, and mixed
   unpaired rows fail closed.
5. If no explicit `starting` record exists, the log uses sequential compact
   grammar: each task-row timestamp is its start. A structurally complete
   row's end is start plus the authenticated XML wall time. An incomplete row
   receives no derived completion.
6. XML/log row-set equality, monitor coverage, timeline bounds, duplicate
   detection, and contention classification remain unchanged.

The correction never derives a verdict or reusable row from a console status.
Authenticated structured XML remains the only completion/outcome oracle.

## Verification before use

The 63-test suite passed with three environment-gated external-evidence skips;
log SHA-256 is
`690f2ac9f946064af62957965877c7df41739cfd8bf6f8a45de2d0d8b94c2834`.
The tests include canonical `c/` restoration, nested unique and ambiguous
basenames, concurrent start/completion records, and sequential compact rows
whose ends are bounded from XML wall time.

A zero-benchmark-task diagnostic against the preserved attempt first exposed
the compact-row condition (`command.stderr`
`f545ca96fe17293e3eff2d8462da56def0505b4a84f28d9dd031c83318aa66e0`).
The interim `v2` tag
`3fdd7f73726ce12c1881b223ca99275b3dd69190` was rejected before publication:
cap-8 and cap-16 actual-tree replays failed closed on the missing canonical
`c/` prefix. No release was created and zero benchmark tasks ran. The failed
replay logs are preserved with SHA-256
`cd6d6ee54d64868fbe9343a223ef4a680bef7b93a908bc293e48455bfbfa4861`
and
`06dd5d771fddacb603b40b8038b1da8a09b847ed1cf68b24be560fdefc1b96a3`.

The final code passed both actual-tree replays. The cap-8 log SHA-256 is
`58c9622fedb8c9583cf25349e11ecdc55531c0f823e16308fa8a2bdd4414a57e`.
The fresh cap-16 diagnostic report and actual-tree log SHA-256 values are
`7a1f63fac7999d8dd8f045338b8d1a95b5201398ca10b3e4da51f370a67f9f9d`
and
`8245fc7416b4aa55f361b880ce78daef8d6ea83ca32819e9bfc806c12bf8ad48`.
It parsed the immutable attempt inputs with zero tainted rows and ran zero
benchmark tasks.

The earlier cap-16 diagnostic directory at code `10bc2aac15` was modified
after its report when follow-up parser replays staged new source into it. Its
failed replay log remains evidence, but its directory checksum manifest and
report are invalid and excluded from the corrective release. Formal attempt
evidence was not modified.

No attempt-6 row may be accepted and no further cap-16 shard may launch until
the corrective release is immutable and a mandatory fresh download verifies
the code, this preregistration, checksums, tests, and diagnostic evidence.

## Publication

Release
`hard-case-dataset-v2-generic-formal-recovery-prereg-v3-20260730`
(`362002229`) is immutable. The archive SHA-256 is
`c66847fdef40663ea272c190b573b28758ac4d4a2313ceb6a97b59904370519f`
and its outer checksum manifest SHA-256 is
`220ce20112904865a29459e415255a8bd83d4bb6fe33dd91062b80a502f6d200`.

Mandatory fresh-download verification passed both checksum layers, safe
archive topology, exact code and preregistration pins, diagnostic evidence,
and all 63 tests with three environment-gated skips. The verification report
SHA-256 is
`eefa2ddf3ae73520a48d6658aa15e2a074a889d68140ada93a25af87d2a2642b`.

## Source-ancestry correction

The first post-publication launch (`launch-002`) failed closed before output
initialization because the runner required the frozen protocol
`source_commit` (`6d35de92f6`) to equal the externally preregistered recovery
implementation (`23b702d818`). The launch ran zero benchmark tasks and
created no attempt 7. Its authorization and launch-log SHA-256 values are
`8802c08e9390e78107c7a5634053b1f1419f337d86504ddd268f4ea96ca23a3e`
and
`df63b7d063db7c77f922b7344f7289eecc5998718d8b8ae272092956ba350d30`.
The authenticated live-gate SHA-256 is
`09fa18021eeba6618649d09076e1e633c5a8359ba3ee494fdc5f42310388d090`.

This preregisters one minimal fail-closed correction:

- Code: `c8619b6c21dc018226da695f7c832ce375917d24`
- Intended release:
  `hard-case-dataset-v2-generic-formal-recovery-prereg-v4-20260730`
- The protocol `source_commit` must exist and be a Git ancestor of the exact
  revision-addressed active recovery implementation.
- A missing, unrelated, or malformed source commit fails closed.
- The exact active implementation remains pinned by saved research
  provenance and its immutable external release.

This changes no protocol byte, task, shard, stock closure, resource limit,
host, concurrency, classifier, result acceptance rule, monitor rule, or
artifact schema. The full 63-test suite passed with three environment-gated
skips; log SHA-256 is
`8a2e35a6a06f4357c864927875d42e15ad4db5c42f19e6dcffb2680b89406779`.
The test executes both an ancestor acceptance and an unrelated-commit
rejection. Use remains disabled until v4 is immutable and a mandatory fresh
download verifies it.

## Marker-addressed taint correction

Cap-8 `repetition-2-replacement-attempt-1` completed its frozen 16-task shard
with BenchExec exit zero and wrote a structurally complete marker, but ledger
acceptance failed closed before mutation. A legacy root-level taint file from
the preserved r10 attempt had the same attempt label and was therefore read
instead of a taint computed from the new marker.

- Marker: `3e6da73a446bcc42030522c1ad67e51f11e2a88a3c7dbdb88fcf1e6d493dd995`
- Result: `deabfa6349c2beed9ded19dc0bc6886fc36a82e37edaf550841addf58ed9a7b8`
- Stale legacy taint:
  `23f384bd4587fc59e590b30a023aad85f150575ac1ed512b1a526ab584a1c787`
- Rejection: `formal taint manifest identity does not match`
- Current state: 80 settled repetition-2 rows, 190 pending, one
  `invalid_evidence` attempt; the completed 16 rows are not yet accepted

This preregisters one attempt-independent correction at code
`cf5500ff52f3c26e143400c46e3e6abd79e31d64`:

1. A new formal taint path is addressed by the SHA-256 of its authenticated
   completion marker, so historical attempts sharing a human-readable label
   cannot alias it.
2. The generic allocator reserves attempt labels found in every supported
   historical artifact namespace, including root-level legacy taints and
   generated/result/provenance trees.
3. Unknown or malformed artifact names in those namespaces fail closed.
4. Historical artifacts remain byte-for-byte unchanged.

This changes the recovery artifact naming and allocator trust boundary only.
It changes no task selection or order, protocol bytes, shard size, stock
closure, resource limit, host, concurrency, classifier, monitor rule, or row
eligibility. A fresh read-only replay against the preserved marker produced
zero tainted rows and exact primary result hash
`deabfa6349c2beed9ded19dc0bc6886fc36a82e37edaf550841addf58ed9a7b8`;
audit SHA-256 is
`11552ceba0a58963422a71bd0b9d0c3f0264baabce8b6d378fdcd3c8c819ef6d`.
The 65-test suite passed with three environment-gated skips. Execution and
ledger acceptance remained disabled until the v5 immutable prerelease was
published and its mandatory fresh download was verified.

Release
`hard-case-dataset-v2-generic-formal-recovery-prereg-v5-20260730`
(`362164611`) is immutable. The archive and outer checksum-manifest SHA-256
values are
`3594f24bfde95f980f7b1c77e0c3b0005587cfae5b94dcc5a9d3324adaf9da08`
and
`c036db5ce5bef17670bd3cdb93003a9474e697dc74748f03f3af3b6fffefa37f`.
Mandatory fresh-download verification passed all seven remote assets, both
checksum layers, safe 32-member extraction, exact nine-file code and Wiki
pins, incident checks, and 65 tests with three environment-gated skips.
Verification SHA-256 is
`7aca362ae4839197b4365098140fffbeefc3abecda0cbaea2e368033eefbcb01`.
The correction is authorized for new append-only cap-8 recovery writes.

Release
`hard-case-dataset-v2-generic-formal-recovery-prereg-v4-20260730`
(`362012768`) is immutable. The archive and outer checksum-manifest SHA-256
values are
`6bd8bcc9033c4919b240dc720ff7e4f0d1d6250d97e65837ee59f3e49abe47a9`
and
`599783a5b1ab3ebf663e23283f013a79ebc07739621f3a924259fc7b1a9c6600`.
Mandatory fresh download passed both checksum layers, safe topology, exact
code/Wiki pins, pre-task evidence, and all 63 tests with three
environment-gated skips. Verification-report SHA-256 is
`227e9a20f07b5915a495fae6f3b14a2ad36bf5acae1056fc19a62603af3183dc`.
Use is enabled.
