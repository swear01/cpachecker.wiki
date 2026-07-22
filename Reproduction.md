# Reproduction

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

On a large-memory host, set `JAVA_TOOL_OPTIONS=-Xmx4g` for `configuration-checks`; otherwise JavaBDD's automatic initial-table calculation can overflow before the checked configuration runs.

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
  "$WORK/bench-defs" "$WORK/benchexec" "$WORK/stage-a"
```

The runner checks all four revisions, clean stock status, forbidden LLM environment, P-core topology, config closure, compiled classes and task hashes before BenchExec.

BenchExec's preflight must report `cpuset`, `cpu`, and `memory` cgroups. On a systemd host where they are not delegated, an administrator must configure `user@.service` with `Delegate=yes` and restart the user service before any calibration or formal run. An affinity-only run is not an accepted substitute.

## Result processing

```bash
scripts/vguide/baseline.py summarize \
  --result stage-a/results/<result.xml.bz2> \
  --output-dir stage-a/summary
```

## Wiki integrity and backup

Clone the Wiki, run `scripts/vguide/wiki.py check <wiki-dir>`, then create a mirror bundle with `scripts/vguide/wiki.py backup <wiki-url> <bundle>`.
