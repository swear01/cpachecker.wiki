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
compact rows without explicit `starting` records.

## Frozen correction

- Code: `10bc2aac1591e1b6038e1ff79babb62f985868dc`
- Parent immutable release:
  `hard-case-dataset-v2-generic-formal-recovery-prereg-v1-20260730`
- Intended corrective release:
  `hard-case-dataset-v2-generic-formal-recovery-prereg-v2-20260730`

The parser applies these rules:

1. A logged path token must match the authenticated shard task identity
   exactly.
2. A token with no directory may resolve by basename only when exactly one
   authenticated shard task has that basename. Zero or multiple matches fail
   closed.
3. If any explicit `starting` record exists, the log uses concurrent grammar:
   every unmarked task row must pair with an explicit start, and mixed
   unpaired rows fail closed.
4. If no explicit `starting` record exists, the log uses sequential compact
   grammar: each task-row timestamp is its start. A structurally complete
   row's end is start plus the authenticated XML wall time. An incomplete row
   receives no derived completion.
5. XML/log row-set equality, monitor coverage, timeline bounds, duplicate
   detection, and contention classification remain unchanged.

The correction never derives a verdict or reusable row from a console status.
Authenticated structured XML remains the only completion/outcome oracle.

## Verification before use

The 63-test suite passed with three environment-gated external-evidence skips;
log SHA-256 is
`8ed5c21507aa97f456ed1c821f73b7488ac1a813f0adc5a05d77086a4b800b98`.
The tests include nested unique and ambiguous basenames, concurrent
start/completion records, and sequential compact rows whose ends are bounded
from XML wall time.

A zero-benchmark-task diagnostic against the preserved attempt first exposed
the compact-row condition (`command.stderr`
`f545ca96fe17293e3eff2d8462da56def0505b4a84f28d9dd031c83318aa66e0`).
The final code then parsed the same immutable inputs with zero tainted rows;
diagnostic report SHA-256 is
`c71f55cb1de240b601f70de0e5c8ae6141d4976d462c5fd5ef79e64d8c3025b4`.

No attempt-6 row may be accepted and no further cap-16 shard may launch until
the corrective release is immutable and a mandatory fresh download verifies
the code, this preregistration, checksums, tests, and diagnostic evidence.
