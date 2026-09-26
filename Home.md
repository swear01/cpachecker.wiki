# VGuide Research Wiki

## 目前目標：三條路線追查原因並完成全集比較

使用者已要求三路各設持續 goal，不能在第一輪或單題結案；詳見[完整集合研究驗收](Three-Route-Fullset)。#281、#282、#287 均已恢復執行，以 hard218 與完整相關題族量化 new/lost/wrong/unknown，分開 LLM 與表示／配置貢獻。

## 優先路線 #281：pair-symmetr2 詳細計畫 — 2026-09-26

[詳細研究計畫](Shared-Index-Plan) 先查 global-bound eligibility，再沿用現成索引對齊並測 Stock；只有仍有未解證明與合法注入位置，才進入 20 份 LLM 回答及必要關係對照。舊字面常數診斷已能消除三個迴圈，不能預設需要新增 shared-index 抽象；Stock 自解與 LLM 增量分開記錄。後續已執行三條路線；[實測結果與歸因](Breakthrough-Execution)統一記錄新增verdict、輔助證明、錯誤控制與限制。七條路線分別追蹤於 [#280 總覽](https://github.com/swear01/cpachecker/issues/280)。

## 表示／生成突破研究 — 2026-09-23

[研究路線與局部檢查](Representation-Breakthrough)：優先探索「原程式證明分解＋性質導向的陣列關係表示＋完整方案搜尋」，並比較可驗證的程式簡化與 auxiliary backend。20 次 LLM 研究呼叫、5 個局部 SMT 檢查與有限反例檢查已保存；這是下一輪研究設計，沒有新 benchmark 解題。pair-symmetr2 的同索引關係與 sorting 的 guarded last-pass 是兩個具體切入點；跨題收益尚待驗證。

2026-09-23：[持續 LLM 使用授權](Research-Convergence#持續-llm-使用授權--2026-09-23) 已更新。研究需要時直接呼叫 LLM，數十萬／百萬 tokens 不再逐批請示；舊 packet 的呼叫上限不構成後續全域額度。

## LLM 直接輸出已接通並取得解題對照 — #278（2026-09-23）

使用者授權後，3次新的Muse原始回答未經人工改寫，直接經既有JSON＋`c:`／native encoder進入驗證器：**TRUE、UNKNOWN、TRUE**。全部28個主執行候選皆接受並注入；UNKNOWN是60CPU timeout，沒有被略去。

固定第一份回答做兩組重複對照：完整回答**TRUE兩次、各1refinement**；只移除3個迴圈索引／追蹤索引關係、其餘7個候選不改，則**timeout兩次、各54refinements**。七次執行共62/62公式確認為actual precision members，皆PRECISION_ONLY。這支持此關係組在固定回答／資源上限下有解題作用，不聲稱每條各自必要。

原始array_doub_access_init_const.c（N=100000未改）經已合入[PR279](https://github.com/swear01/cpachecker/pull/279)自動array abstraction／C export／reparse，取得實際scope後使用同一輸出格式。沒有重寫resolver、建立量詞引擎或人工轉寫本輪回答。這完成本Goal要求的具體必要關係落地與解題對照；#182的跨題泛化／整體收益仍是後續研究，不能由單例推論。

新呼叫恰3次、無重試；使用prompt4131＋completion2198＝6329tokens。另四次因果對照只有replay、無provider呼叫。所有原始回答、失敗、請求hash、usage與結果保留；#269停止格、#197/#215 holds、Reserved44不變。報告：`reports/predicate-representation-goal-20260922/next-generation/FINAL-REPORT.md`；只讀驗收：`next-generation/check_fresh.py`。本輪無新增產品碼；沿用PR279的7tests、qualified build/Checkstyle與Swear Review結果。

## 必要關係落地與解題對照 — #278（2026-09-22）

大目標是：**讓 LLM 提出的解題必要關係經輸出格式與轉換層，成為驗證器實際使用的 predicates，並以解題對照驗證效果。** #271/#273 的修補與工作量下降只是子成果。

[Issue #278](https://github.com/swear01/cpachecker/issues/278) 現已得到一個具體 reference 正例：[PR #279](https://github.com/swear01/cpachecker/pull/279) 修正現成 ArrayAbstraction 的 local bound 與多次 array writes，原始 `array_doub_access_init_const.c`（N=100000不改）可自動轉成保留兩次寫入的任意索引程式。使用既有 C 匯出／重新解析流程取得正確 scope，輸出格式維持 JSON＋`c:`。

| 同一自動轉換程式、runtime、60CPU上限 | 兩次結果 | refinements |
|---|---|---|
| 共用三個範圍條件＋初始化前綴 | TRUE / TRUE | 1 / 1 |
| 移除前綴、保留相同範圍條件 | UNKNOWN / UNKNOWN（timeout） | 86 / 86 |

14/14候選公式確認存在實際 precision。最終修補通過7個針對性測試、qualified build與Checkstyle；小型原始陣列正確／錯誤控制為TRUE／FALSE。初版與最終版在此案例匯出的C完全相同，254個predicate consumer class bytes也相同。

**關係來自預先選定的既有 slot06 LLM 回答，但 projected `c:` 是人工 reference 轉寫。** 這證明這項必要關係可以經現有表示與消費路徑改變解題結果；沒有證明 raw prose 自動轉換成功、新模型端到端成功、整體加速或population收益。直接把VGuide嵌在未重新解析的CFA仍缺scope；global／static bounds不在此次修補範圍。#182/#259/#103保留後續研究問題；#269停止格、#197/#215 holds、Reserved44均不變，0新外部模型呼叫。

[可重現路徑](Reproduction#issue-278-array-reference-route)。完整報告與只讀檢查：`reports/predicate-representation-goal-20260922/REPORT.md`、`check.py`。PR279已合入（e76bd0dc），Swear Review對最新head通過，無其他配置的CI checks。此為2026-09-22人工reference checkpoint；當時待授權的直接生成已於2026-09-23完成，見上方最新結果。

## Necessary conversion repairs complete — #273

[Issue #273](https://github.com/swear01/cpachecker/issues/273) is implemented in
[PR274](https://github.com/swear01/cpachecker/pull/274),
[PR275](https://github.com/swear01/cpachecker/pull/275),
[PR276](https://github.com/swear01/cpachecker/pull/276) and
[PR277](https://github.com/swear01/cpachecker/pull/277), all merged. These repair
predicate identity/success accounting, supported legacy SMT semantics,
head-specific symbol/array context, and JSON/empty-response handling while
keeping JSON + `c:`. Combined qualification: 110 focused tests, qualified build
and Checkstyle; all 167 full responses retain the same 1,687 parsed candidates
and rejection metadata, including one now correctly classified empty response.

Processing work is reduced: native-only validation skips unused legacy block
serialization/template extraction, all-failed injection skips precision scans,
and a fixed 1,000-binding dump probe reduces formula equality calls from
500,500 to 1,000 (plus 2,000 hash calls), preserving all flags. These are work
counts, **not measured verifier speedup or new solves**. No new verifier/model
runs; #269 stopped slots, #197/#215 holds and Reserved44 remain unchanged.
45 missing-state cases and quantified/global-array representation retain their
explicit evidence limits under #259/#103. The #271 audit and selected repair
checklist are complete; broader repeatable solve gain remains unresolved.
Report/checker: `reports/essential-conversion-fixes-20260921/REPORT.md`, `check.py`.


## Native scope repair and fixed-response result — 2026-09-21

[PR #272](https://github.com/swear01/cpachecker/pull/272) merged the real lexical
shadowing gap identified by [#271](https://github.com/swear01/cpachecker/issues/271).
With the same four original complete responses, zero_sum4's original/fixed
consumer inject 34/36 predicates in both repeats. All 140 accepted bindings are
members of actual post-injection precision; the two recovered formulas use
inner `main::i__1`. Stock, original consumer and fixed consumer each remain
UNKNOWN/timeout twice at 600 CPU seconds. **Conversion recovered; no new solve.**

All 6 separately registered slots completed; no new model calls, no modified
#269 slots, no change to #197/#215 holds or Reserved44. The bounded patch/review/
merge/comparison Goal completed at that checkpoint; the remaining selected defects
are now repaired by #273 above.
The broader repeatable-gain question remains unresolved. Stop this comparison;
no extra draws or expanded run is authorized by the result. Report and runnable
checker: `reports/issue271-native-shadowing-20260921/REPORT.md` and `check.py`.
Timing is descriptive only. [Representation decision](Decision-Records#dr-023--preserve-lexical-declaration-identity-before-changing-the-format).

## Research convergence decision — 2026-09-21

The owner has narrowed the active goal to a fixed small end-to-end comparison
under equal total budgets: current Stock, one-shot proposals, and refinement
feedback. **Repeated net correct solves decide expansion or a pivot.**
Only #182/#269 are the main track; #259/#103 provide bounded diagnosis when
a selected failure needs it. Problem14 deep attribution and compiler/model
expansion are not prerequisites. Existing correctness/native holds remain.

[Operational goal and issue map](Research-Convergence) supersede older dated
work queues below. Forty-two open issues have been consolidated into thirteen
retained issues and twenty-nine explicit cancellations/supersessions, not
twenty-nine fixes. No experiment or paid call is launched by this decision.
The platform still has an unfinished usageLimited goal and rejected replacement;
this Wiki/#182 goal does not falsely claim a platform reset or completed research.

## Fresh affine generation and useful consumer response — 2026-09-21

[#151](https://github.com/swear01/cpachecker/issues/151) completed six fresh Muse
responses on the exposed `cggmp2005_variant` case. Actual production context
contains `lo/mid/hi`; control and answer-free affine cue each solve 3/3 through
one unchanged native C runtime (`8c3c822`). Both first-draw full repeats solve;
removing all equivalent `hi = lo + 2*mid` candidates makes both time out at
300 CPU seconds despite the remaining candidates being accepted/injected.
Empty-response control times out; affine+bound reference solves. Six external
HTTP calls, 12,697 observed tokens; twelve outcome runs have zero provider calls.

This is evidence that this model can supply a useful coupled-variable relation
on one case. It does not establish cue superiority, general model capacity,
matched-count necessity, or additional hard218 solves. The old interrupted
DeepSeek cohort is retained separately. Source/model/runtime/prompt changes
prevent attributing recovery to a single fix. Historical hard218 stays
Stock 16 versus Augmented 18 correct, with 11 wrong each.
Report: `reports/issue151-fresh-generation-20260921/FINAL-REPORT.md`.
#151 remains open for a discriminating prespecified multi-case comparison.

## Native C in actual refinement — 2026-09-21

Under #259/#103, one common-runtime sorting pair is terminal: baseline10
validated/injected bindings versus11 with one manually added native C adjacent
relation. Both remain UNKNOWN at 600 CPU seconds,93 refinements, zero provider
calls/repairs. The added N45 relation participates in11 captured downstream
calls with definition push, AllSAT entry and return;10 have callbacks. Bounded
diagnostic exhaustion is explicit. This qualifies the production consumer
boundary beyond the earlier constructed-prefix probe, not a new solve or fresh
model discovery. A pointwise relation is not an adequate quantified/global
sorting oracle; arbitrary PRECISION_ONLY formulas need not be invariants.

The inherited post-run checker missed a descriptive receipt path field. Its
failure is preserved; a read-only adapter rehashes all runtime/JDK bytes and
reconciles unchanged records/context/caches. Exactly one expected cache-miss
setup and two outcome executions; no rerun. Report:
`reports/issue259-native-refinement-20260921/FINAL-REPORT.md`.
Historical hard218 remains16 versus18 correct/11 wrong each. #259/#103 remain
open for reference adequacy and generalization. The platform goal still reports
usageLimited; this turn's completed authorized work does not reset that state.
Prior dated sections are historical snapshots.

## Native C candidate integration — 2026-09-20

[#267](https://github.com/swear01/cpachecker/issues/267) / [PR #268](https://github.com/swear01/cpachecker/pull/268)
is merged at `8c3c82255f739098b9baf9736635b0bb1c3059de`, implementing the bounded production route following #265. The existing per-head
candidate schema accepts `c:` expressions; CPAchecker's parser and configured
path-formula manager own typing, SSA and memory encoding. Strict purity,
active-declaration and same-occurrence context checks precede the shared
validation and local precision path. Untagged SMT and source-prior remain on
their existing contracts. See [DR-021](Decision-Records#dr-021--bounded-native-c-candidates-use-the-common-validation-and-precision-path)
and [Predicate Lifecycle](Predicate-Lifecycle#explicit-native-c-candidates).

87 distinct focused checks passed across the initial suite and the affected
scope/error regression reruns. One exposed sorting consumer probe rejected
the preserved mixed-SMT array string but accepted a manually written `c:`
relation and inserted one real local precision binding. Its CFA prefix is
constructed and not feasibility-qualified; this is representation evidence,
not model-generation, solve, or downstream-causality evidence. The earlier
worker helper-comparison probe is separately disclosed and excluded from this
comparison. No subject-provider request or full benchmark was launched.
Historical hard218 remains Stock16/Augmented18 correct with 11 wrong in each.
Reports: `reports/issue267-native-production-20260920/`.

## Native encoding qualification — 2026-09-20

[#265](https://github.com/swear01/cpachecker/issues/265) executes a bounded
qualification of CPAchecker's existing C/SMT parsing and encoding paths before
replacing VGuide's custom translator. The owner approved plan, issue and
execution; [DR-020](Decision-Records#dr-020--qualify-native-expression-encoding-before-extending-the-custom-grammar)
records the input-contract and program-binding acceptance boundary.
Four focused native-encoding tests passed; the real-source parser probe exposed
scope fallback and permissive fragment parsing. These qualify reuse boundaries,
not a production replacement or a benchmark improvement. Historical hard218
remains Stock16 versus Augmented18 correct; the recent sorting encoding pair
accepted one additional binding but both runs timed out. #259/#103 remain open.
Detailed plan and execution receipts live in `reports/issue265-native-reuse-20260920/`.
The dated snapshots below remain historical, not the current session inventory.

## Current follow-up — 2026-09-12

[#253](https://github.com/swear01/cpachecker/issues/253) is complete through merged [PR #255](https://github.com/swear01/cpachecker/pull/255), merge `b3ce8d90cb0513b65a3ab0bffe5febeba124168a`. Existing FINEST initial-precision placement and one bounded plain-map lookup/handoff observation are available. Build/checkstyle and 22 focused tests passed. Its worker was archived and clean source worktree removed. This does not qualify historical reference runs or close parent #103.

| Tracked issue | Parents | Host/session | Current result or next work |
|---|---|---|---|
| [#254](https://github.com/swear01/cpachecker/issues/254) | #139/#105 | Valkyrie; completed session archived | CLOSED: six cells terminal and accepted; NUMERIC6 TRUE twice, LEQ3/GT3 timeout twice each; all24 selected first-use events passed |
| [#256](https://github.com/swear01/cpachecker/issues/256) | #103 | Cthulhu; preparation session archived | Four reference-only import/first-lookup cells prepared; NOT_ADMITTED, zero launched, packet/runtime preserved |

#254 ran exactly once in attached foreground session56077, launcher3512406, with balanced sequences R1 NUMERIC6->LEQ3->GT3 and R2 GT3->LEQ3->NUMERIC6, max two CPA. All six first attempts reached terminal evidence; no exceptions, sequence stops, retries, or new provider HTTP events. GT3 raw verdicts remain blank and scored CPU/wall remain null. The installed HAPI CLI lacked job support; the worker retained foreground ownership through completion. Its final memory/process/worktree check passed; root archived the session and retained the clean frozen runtime and raw evidence. [Root closeout](https://github.com/swear01/cpachecker/issues/254#issuecomment-5631165711).

Accepted #254 identities remain packet `aa1419f70d743a7e471541063fecd2ab2b8dde578089ec8123f2b634ae81f7d7`, runtime `068146e31cf42976d7247c9642271d56a7f702237c31d7ba3184021512ad2158`, runtime receipt `72ed6968bf6be5e5f5507dbf13ba3c6759ba765c33e11ec1148c55811809ef5a`. Root rechecked records, raw injection/consumer linkage and all retained trajectory rows. Final worker checker SHA `22ad865dbffe5b79f016f116977c1666d7b2f552a8331da7a221eda5e0bc0b32`; execution receipt SHA `c9d2dc2deca7badcb1ffbb1f4aa57868dd50f84cc5a6a876678da90a7230524e`. Reports: `reports/issue254-problem14-20260911/FINAL-REPORT.md`, `root-terminal-verification.json`, `root-retained-trajectory.json`, `root-abstraction-cost-observation.json`.

All24 selected bindings reached first matching `passed` at abstraction4/N1956, candidateCount8 versus5, with no missing/unobserved key. This is computeAbstraction entry before prover construction/push, not proof of successful solver consumption or causal usefulness. Initial preselection interpolant/block/abstraction/precision-before fields match textually; local-after differs by selection. Later rows retain structural evidence, with only R1-LEQ row3 absent; same node sequences or different serialized hashes are not solver equivalence. Both GT3 shutdown stacks are inside MathSAT allSat/Boolean abstraction; LEQ3 has observed max abstraction timers558.142/553.507 seconds. This narrows the next investigation to the costly downstream abstraction call, its exact input/ordered predicates and output or incomplete status. #139/#105 remain open; no solver cause or formal timing gain is claimed.

#256 remains preparation-only and is archived after a root read-only handoff. Packet `27dcd554523864789a0e3d26f87f4c9a61a7f42fd9c4906346419bbebfc14ebf`, runtime `3ec3f0fb6bb1d8fa88f362f539319d2d0fb5a5ac7b694448cbee7483f5c79fc1`. Clean narrow build retained Error Prone/-Werror with only IdentityHashMapUsage disabled. Actual batch/slot/helper/checker fixtures and root negatives passed. No run was admitted, so no import/lookup/solver-use outcome exists. Archive receipt: `reports/next-mechanism-batch-20260911/256-preparation-archive-receipt.json`; a new explicit admission is required before launch. [Root acceptance](https://github.com/swear01/cpachecker/issues/256#issuecomment-5623443048).

Historical hard218 remains Stock16 correct/11 wrong/191 unresolved versus Augmented18/11/189; no latest-stack full218 rerun. Token06 Stock and suppressed replay each solved twice in the later matched setting. #243 yielded ten timeouts/two recorded OOM and reference seeding remains unknown. Eleven wrong labels and #197/#215 native holds remain unchanged.

Scoped known inventory:92 sessions,92 archived/0 active, not a whole-Hub census. GitHub:41 open issues,0 open PRs. Workers used Codex Luna/medium/YOLO, Fast OFF requested, service tier unexposed. Six of ten planned cells are complete; four #256 cells remain unlaunched. Verified first-use-versus-solver-success lesson is synchronized in memory at `22c360b46ba70282a799a35b494f824a7190d782`; QMD refresh, newProverEnvironment query and post-QMD Git synchronization passed. No vector rebuild.

Snapshot UTC: 2026-09-12T09:49:00+00:00.

This Wiki records VGuide research decisions and dated evidence. The current fork checkpoint and its main-branch integration are summarized first; the older upstream-based rewrite and dataset campaigns remain separate historical records.

## Current hard-218 checkpoint (2026-09-08)

The current comparable input is **218 = frozen 224 parent minus six #92 array
symbol-conflict tasks**. The exact row-by-row identity comparison, hashes,
exclusion list, and historical cohort boundaries are recorded in
[Current hard-218 manifest lineage](Current-Hard-218-Lineage). This replaces
older 217 `full_scalar` and broad 764 entries as the current evaluation entry
point; those remain historical evidence.

The stopped #180 recovery contains **184 matched pairs**, plus two Stock-only
executions: **32 Stock + 34 Augmented executions remain absent**. Matched
Stock/Augmented outcomes are 16/17 officially correct, 11/11 officially wrong,
and 157/156 unresolved. This is partial exploratory trend evidence under the
[owner override](https://github.com/swear01/cpachecker/issues/182#issuecomment-5553637419),
not a completed 218-pair result or formal timing evidence.

The frozen runtime is `37064e4194a21b130b60f608e8b453a31a86a2db`, default
prompt, compiler OFF and L3 OFF. [#198](https://github.com/swear01/cpachecker/issues/198)
owns the census and pending-only plan; admission checks remain unresolved.
#203/#205 integration and #214 navigation are merged; #109 implementation is
complete. [#206](https://github.com/swear01/cpachecker/issues/206#issuecomment-5568691733)
is closed with accepted model-free qualification: four original fixtures and
8/8 offline empty-response control/treatment requests, including exact
trigger/context/replay/accounting evidence. This proves the mechanism, not live
model, predicate or solve quality. The separate #200 context A/B remains separate.

[#105](https://github.com/swear01/cpachecker/issues/105#issuecomment-5569033987)
completed six fixed-cache foreground runs with zero provider calls:
full-response TRUE 3/3 and Stock TRUE 3/3. The original sole additional correct
task therefore did not reproduce a solve-rate gain in this comparison.
This is whole-augmentation versus legal Stock evidence; the broader candidate
ablation remains open, with no isolated-causality or timing/population claim.

[#211](https://github.com/swear01/cpachecker/pull/211) is merged and closes
#210: truthful HTTP-attempt evidence is available, without changing request-budget
enforcement. [PR213](https://github.com/swear01/cpachecker/pull/213) is also merged:
nested capture cancellation was qualified before launch. On 2026-09-08 Taipei,
[#208 Stock24](https://github.com/swear01/cpachecker/issues/208#issuecomment-5573650210)
completed with verified integrity: **5 correct, 2 known official wrong, 11 timeout,
5 analysis failure, 1 native crash**. All 24 records are retained; zero LLM calls.
The Stock copysome2-1 MathSAT crash stopped the original stage gate. A single same-runtime
repeat in [#215](https://github.com/swear01/cpachecker/issues/215#issuecomment-5573846272)
ended UNKNOWN/CPU-timeout without a crash; this is non-reproduction, not a fix.
The independent [#216 preparation](https://github.com/swear01/cpachecker/issues/216#issuecomment-5573924016)
is accepted and closed. [#217 qualification](https://github.com/swear01/cpachecker/issues/217#issuecomment-5574152353)
is also accepted and closed: both builds and 14 focused tests per arm pass, as do
8 fresh request/prompt identities. Of 9 captures, 1 was a preserved setup failure;
6 qualified replays exited normally and 2 large replays timed out after the first request.
Dump commit metadata was navigation-CWD-derived; startup and actual runtime manifests
identify the qualified arms. [#218 live context16](https://github.com/swear01/cpachecker/issues/218#issuecomment-5574450402)
is accepted and closed: all 16 slots returned TRUE across four development fixtures,
two arms and two draws. Each of the 16 primary requests succeeded on its first HTTP
attempt; there were no retries or repairs. Each arm generated 61 candidate entries,
validated/injected 58 and rejected 3. Control used 11,950 provider-reported total
tokens; treatment used 12,921 (+8.1%). All request/prompt/runtime/attempt checks pass.
This small saturated sample does not establish a treatment solve advantage, useful
predicate rate, or hard218 gain. All six rejected candidates used array accesses;
[#219](https://github.com/swear01/cpachecker/issues/219#issuecomment-5578563363)
completed a model-free diagnosis: no recognized array template routes these permitted
C-syntax reads through scalar parsing. The diagnosis is accepted and closed; no
production fix or candidate usefulness claim is included in the frozen experiment.
The [prospective #208 continuation](https://github.com/swear01/cpachecker/issues/208#issuecomment-5578499529)
admits the 194 previously unlaunched Stock cells on the same frozen runtime and
65/65/64 shards; zero provider calls. Isolated fully captured/cleaned failures remain
outcomes while independent tasks continue. Original Stock24 and STOP receipts stay
unchanged; no outcome-based exclusion or repeated Stock24. The
[Augmented218 packet is approved](https://github.com/swear01/cpachecker/issues/208#issuecomment-5578780495)
for per-host continuation after that host's Stock completes, cleanup/integrity are verified
and cores are released. There is no all-host barrier or intermediate stage gate;
Full218 pairing is complete (436 arm cells):Stock16 correct/11 wrong/191 unresolved;
Augmented18 correct/11 wrong/189 unresolved. Two additional correct tasks and no
correctness losses were observed; the same11 official wrongs remain. All three paired
structural checks and exact cohort/log/execution hashes pass; frozen packet unchanged.
Actual160 logical/HTTP starts,151 usage-observed and9 unknown;1712 validated/injected
predicates do not prove usefulness. One Cthulhu HTTP200 empty-stream failure was recorded,
and that shard continued despite the admitted terminal-provider-stop rule. This operational
deviation is retained without reruns or exclusions; no clean stop-policy PASS is claimed.
All three experiment workers are archived. #220 is closed: PR #222 merged at main
`223ebaaf4452586950d6b9950805f4acbb745dd4` after 31 focused tests and exact-head review.
It reports unsupported C-array translation before scalar parsing; no array admission or
stride inference was added. #221 is closed: byte/hash checks confirm 8 incomplete JSON
responses after stream_success and 1 empty-content stream failure; finish reasons and
causes remain unknown. #223 is closed: PR #228 merged at main
`85812861ddc0aeef3267ef3fb68f43f926df5438`, with 21 focused client/dumper tests,
build and Checkstyle passing and an exact-head clean Swear Review. Bounded HTTP/SSE
terminal evidence and parser reasons now retain observed metadata even after a stream-close
failure. Historical missing values remain unknown. No benchmark remains active;
the frozen #208 runtime is unchanged.

The next research priority is #224: dedicated source/prompt/trajectory studies and
bounded model-free counterfactuals for the two Augmented-only solves. #225 builds a
218-row failure-layer census and a transparent six-case panel (two gain controls plus
four nearby/representative failures). Problem14 Phase A is accepted: exact source/response/head-binding evidence
and the bounded full/suppressed/family-removal design are documented. #226 implements
the shared replay-only post-validation injection control in a fresh worktree; existing
validated/injected flags are reused. Token-ring Phase A is also accepted; both completed
case-study sessions are archived. #225 is accepted and closed: 218 joined rows, full eligible
strata, a six-case panel and source/prompt/candidate comparisons for the two neighboring failures.
All 161 retained refinement files parse (3,084 JSON rows): 299 rejection entries; head-not-on-trace
affects 26 tasks, variable-not-in-scope 35, parse-error 14, contract-violation 1 (overlapping counts).
Problem13 has two numeric axes and sliced source context with its error57 guard still visible;
token_ring.11 has eleven transmit stages and an accepted +11 relation. Both injected usable
candidates and timed out; scaling/context/proof-search explanations remain hypotheses.
The completed #225, #223 and #226 sessions are archived, with clean task worktrees removed.
#226/PR #227 merged at accepted main `b3ad20052f6c3da7d5ad321f050a4cb0d18fce0c`:
40 injection/dumper tests and 17 client tests pass, with clean Gemini review on the exact
rebased head. The actual callback fixture covers fallback and cross-round selection;
actual replay arrays now confirm normal pending-dump selection; the text summary has the separate #230 defect.
The common #224 runtime remains frozen at `70f38b2c932d76e51361311094b2fdccf23f2afd97cbddab252ebbcc005f0e65`.
[The first causal contrast is root accepted](https://github.com/swear01/cpachecker/issues/224#issuecomment-5583754234):

| Task | FULL (two repeats) | SUPPRESS_ALL (two repeats) | Validated / injected per run |
|---|---|---|---|
| Problem14_label45 | TRUE, TRUE | timeout, timeout; verdicts blank | FULL 12/12, SUPPRESS 12/0 |
| token_ring.06.cil-2 | TRUE, TRUE | TRUE, TRUE | FULL 14/14, SUPPRESS 14/0 |

These are eight qualified terminal observations from ten total attempts. The original Athena
sequence had two HOST_REBOOT_INTERRUPTED attempts at 2026-09-08 09:55:46 UTC, preserved with
missing terminal sidecars; exactly two separately admitted supplemental attempts completed in
a new artifact root. Both modes have one completed observation before and one after the reboot;
nominal repeat pairs span that boundary. Reboot cause remains unknown. No original raw row was
replaced, and the original eight-attempt sequence is not called a clean completed run.

Problem14 supports a repeatable direct solve contrast for injection of this frozen response in
this runtime/resource envelope. This is not a population or prompt-improvement claim. token_ring.06
shows no injection necessity in these repeats; suppressed replay still validates the response,
so Stock equivalence and validation/LLM irrelevance are not established. Total terminal bindings:
104 validated, 52 injected; zero observed provider HTTP events. Report:
`reports/issue224-causal-packet-20260908/FIRST-STAGE-REPORT.md` and
`root-integrated-first-stage-summary.json`.

[#229](https://github.com/swear01/cpachecker/issues/229) is complete and closed: all eight neighboring
Problem13_label57/token_ring.11 replays timed out (two FULL Problem13 verdicts blank, six UNKNOWN),
116 validated/58 injected, zero provider HTTP events. No equivalence conclusion follows from
both arms timing out. Four stale text summaries and two attempt-vs-completed-dump counter
differences remain explicitly recorded. Root's v2 report adapter verifies all eight identities,
requests/cache bytes, bindings and terminal records without changing raw evidence. Report:
`reports/issue229-failure-controls-20260908/FINAL-REPORT.md`.

[#230](https://github.com/swear01/cpachecker/issues/230)/[PR231](https://github.com/swear01/cpachecker/pull/231)
is merged at `5e48cf9704b2281e706a8a108a397540527a18fd`: text outcome counts now use the actual
post-selection injection count. Build, Checkstyle and 16 focused tests pass; exact-head Gemini
review is clean. Swear failed for review infrastructure/model reasons with zero findings;
existing OR review policy accepted Gemini. Frozen runtime224 is unchanged. All four #224
SUPPRESS text defects remain visible through a separate v3 integration checker with explicit
original-six/supplemental-two mapping; every record-addressed dump hash is rechecked.

[#233](https://github.com/swear01/cpachecker/issues/233) is accepted/closed. Four token06 rows and
four token11 comparison rows are hash-checked; the six token06 refinement trajectories are indexed.
The token06 before snapshots contain serialized `token=local+6`; its origin and causal consumption
remain unknown. Suppressed replay still validates the response and is not Stock. Historical
[#105](https://github.com/swear01/cpachecker/issues/105) already has three truthful Stock TRUE results
on the same benchmark source, under older runtime `6e81ced1...`; root rehashed their command,
execution and log evidence. This is historical context, not a substituted matched runtime224
control. No duplicate Stock run is scheduled merely to rediscover those solves; a future
same-runtime contrast needs a concrete remaining question. Reports and a separate historical
receipt are in `reports/issue233-token-suppressed-diagnosis-20260908/`.

[#234](https://github.com/swear01/cpachecker/issues/234) is accepted/closed after correction of the
lexical representative selection. The checker recomputes299entries and all task populations;
root independently rehashed218actual benchmark source files. Inputs are67contributing raw
refinement files plus2scan/census files (69total). Selected head rejection is correct; selected
scope/parse examples are C-array spelling covered by existing #220/PR222; the sole contract
example is tautological. No new validator/SSA relaxation or schema change is justified. Other
scope payloads are not generalized from these examples. Completed233/234sessions are archived;
234navigation is retained because its checker pins two current-source files.

[#224](https://github.com/swear01/cpachecker/issues/224) and
[#232](https://github.com/swear01/cpachecker/issues/232) are accepted and closed.
Problem14 FULL solved twice, suppression timed out twice; numeric-only IDs7–12 solved twice
(3refinements), discrete-only IDs1–6 timed out twice. Timeout raw verdicts are blank, with
missing scored CPU/wall/refinement fields retained. All four232runs validate12/inject6;
known preselection text12 is labeled separately. The four232slots are qualified under frozen
packet `95c31961f8881cd2b032d554d4a2921bb87da683efb6c17170dfe68bcdfcf051`, runtime22470f38,
and zero observed HTTP/provider events. Total224+232 accounting is14attempts:12qualified
terminal rows and2preserved original reboot interruptions. No raw/runtime/checker mutation.

The response-local numeric family supports the Problem14 solve with native verification;
individual necessity, formal speed ratios and population/prompt improvement remain unproven.
Token06 FULL/SUPPRESS both solve twice, so its injection-necessary solve claim is not established.
Source/trajectory interpretation is in `reports/issue224-causal-packet-20260908/MECHANISM-CLOSEOUT.md`;
232exact hashes and outcomes are in `reports/issue232-problem14-family-20260908/root-final-summary.json`.
The completed execution session is archived and its clean navigation removed.

[#235 interruption](https://github.com/swear01/cpachecker/issues/235#issuecomment-5585246748):
Athena rebooted at 20:28:27 Taipei on 2026-09-08. The two launched three-split trials
(r01-LEQ, r02-GT) have preserved partial artifacts but no terminal sidecars or records;
two later slots never launched. There are **0 qualified terminal rows**, 2 interrupted
attempts and 2 unlaunched slots. No retry or replacement occurred. The original host receipt's
RUNNING value is stale historical evidence; root-host-reboot-interruption.json records the
new boot and zero owned processes separately. The execution session is archived; navigation
and partial artifacts remain preserved. A separate prospective continuation must account for
both interrupted and unlaunched slots; no result or cause is inferred from the interruption.

[#54 source/log diagnosis](https://github.com/swear01/cpachecker/issues/54#issuecomment-5598675327)
is accepted with root corrections; the completed worker is archived. All 11 wrong verdicts
remain unresolved. The nullable malloc branch is source-confirmed, but no concrete witness
establishes the cause or intended benchmark allocation contract. Six heap target checks
compare with NULL; one compares with an allocated sentinel variable named `null`. The three
arithmetic cases and reverse-copy retain unproved modeling hypotheses. All 11 fail in Stock;
all seven heap Augmented rows have zero LLM calls.

[#236 diagnostic and interpretation are complete](https://github.com/swear01/cpachecker/issues/236#issuecomment-5600322189).
All six executions passed provenance/terminal checks. Three allocation=false arms returned
FALSE with SMT formula/model/YAML, and three allocation=true arms returned UNKNOWN with
MathSAT ie-local interpolation failures. The FALSE paths concretely select NULL and then
dereference/write before assertion; these do not establish defined-C counterexamples or the
intended official allocation contract. No current11wrong is fixed; no generalization to the
remaining eight tasks. Root corrected the GraphML inventory: all three FALSE arms have
compressed `.graphml.gz` witnesses (default `compressWitness=true`); XML readability is
not independent witness validation. Both completed execution and
interpretation sessions are archived; frozen raw artifacts remain unchanged.

[#241 is complete and closed](https://github.com/swear01/cpachecker/issues/241#issuecomment-5615745059): all five prospectively admitted captures ran once to terminal, with UNKNOWN/timeout in each and zero provider events. The worker is archived. Hardware setup did not repeat its old immediate Java symbol-type exception. ECA replay qualified exact request/cache identity and preserved valid JSONL: one 663,014,820-byte refinement row, one llm_rounds row, and task_summary. No new solved task, general OOM cure, timing/causal improvement or oracle capacity is established. Root independently checked raw hashes and all five terminal records; receipt `reports/issue241-post240-qualification-20260910/root-terminal-acceptance.json`.

[#242 is accepted and closed](https://github.com/swear01/cpachecker/issues/242#issuecomment-5615825835). Its NEW ECA map corrects eleven `main::a*` names to file-scope globals; formula order/operators/constants/BV32/global placement are unchanged. Root independently checked the delta and offline checker, including16 source/task/map/export hashes and old-name rejection. The #241 export contains ten bare native declarations; bare a4 is not observed, while source scope for all11 is verified. Other three maps have no evidenced scope/type correction. This is static data correction, with no new solver run or oracle-capacity claim. Worker archived after terminal/hash/clean-nav/memory review. Report: `reports/issue242-oracle-global-scope-20260910/README.md`; map SHA `9bb954b4ebc84c51d8b164f95b73020911ce7d246d1632d3f29618e017ab316e`. #239's incorrect main-local wording is superseded; old artifacts remain immutable. Parent #103's next step is to qualify the corrected map and then define its capacity contrast.

[PR #240 is merged](https://github.com/swear01/cpachecker/pull/240) at `d195e94cc51f5f14f620d3a1c0c6cb906a12eb2f`; exact head `7e27c4c5ae0267c4e50e463d5813960c8764aab1` passed Swear Review with zero findings, build/checkstyle and five focused dumper tests. #238 is closed and its session archived. The fix removes the extra serialized JSONL String; the underlying JSON tree still occupies memory. #241's bounded observation above does not prove a general OOM cure.

[#237 is complete and closed](https://github.com/swear01/cpachecker/issues/237#issuecomment-5601986016): 16 terminal slots from 17 solver attempts, including one separately preserved Athena reboot interruption. Allocation=false produced eight FALSE/ok; allocation=true produced eight reported UNKNOWN (seven analysis failures and one timeout). Provider calls/failures are zero. The five recovery slots finished on Valkyrie; no completed slot was rerun. Original partial V237-08 and the separate zero-solver setup failure remain recorded. The execution JVM is OpenJDK 21.0.12, distinct from the old build JDK receipt; a full launch-time JDK-file receipt is unavailable. No timing comparison or correctness-fix claim follows. Canonical join/checker: `reports/issue237-valkyrie-recovery-20260909/root-combined-results.json` and `root-integrate-results.py`.

[#54 final-three interpretation is accepted](https://github.com/swear01/cpachecker/issues/54#issuecomment-5601985711). sll-01-1 selects NULL then writes list->next; sll-buckets-1 selects NULL then writes bucket->data; sll-circular-1 first allocates head, then selects NULL for a later allocation and writes x->next directly at x=0. Together with the previous eight cases, all11 diagnostic FALSE paths have observed allocation-failure selectors followed by NULL-dependent source operations. This does not prove a defined-C counterexample, official byte/model equality or a correctness fix. All11 official-wrong labels remain unchanged. Across #236/#237 the allocation=true diagnostic arms yield ten analysis failures and one timeout. Parent #54 remains open; #56 now has the separate official input audit below, while semantic/independent verification remains unresolved.

[#103 capture evidence is accepted](https://github.com/swear01/cpachecker/issues/103#issuecomment-5603371973): exactly eight terminal slots, six wall timeouts, one eca-replay Java heap OOM, and one hardware-setup Java symbol-type exception. The frozen `crash` classifier remains unchanged; it is not a native SIGSEGV claim. Four replay rows qualify exact request/cache identity only; no solver success or oracle-capacity claim. Root verified actual record/log/execution/run_meta hashes and preserved the delivered receipt before correcting one transcribed hash character. The execution worker is archived. Follow-up #238 is merged through PR #240; #239 static map preparation is accepted and closed. #241 completed the five bounded new-runtime captures above; #242 completed the static ECA scope correction above. Original runtime and outputs remain immutable. Receipt: `reports/issue103-import-replay-qualification-20260909/root-terminal-acceptance.json`.

[#239 map preparation is accepted and closed](https://github.com/swear01/cpachecker/issues/239#issuecomment-5603439615). Bakery declarations/constants now use C carrier BV8; reducer includes the observed renamed `main::i__1` symbol. Root checked exact map diffs and preserved source/task/parser/type/terminal hashes. Array/ECA formula content is unchanged apart from a trailing blank line. That static preparation made no fresh solver run. #241 subsequently retained transformed input formulas but all five captures timed out; its checker unknown fields remain preserved. ECA scope wording is superseded by #242; oracle capacity/usefulness remain open under #103. Worker archived; report `reports/issue239-oracle-map-types-20260909/` and root acceptance preserved.

[#56 official input scope is accepted](https://github.com/swear01/cpachecker/issues/56#issuecomment-5603372350): all11 task/source pairs match immutable final SV-Benchmarks commit `7efe28dd29576b46927b7a34e8f742bd90966a75`; root directly re-fetched and hash-checked all22 files. Four Arrays `.c` and seven Heap `.i` inputs declare the selected unreach-call property and ILP32. Category scope and the pinned CPAchecker non-NULL-allocation convention are documented. Public result rows remain name/property-only; this separate input-byte evidence does not establish those tools' runtime provenance, defined-C truth or a correctness fix. All11 wrong labels remain unresolved. No new experiment/config admission was made. Evidence worker archived; report/acceptance in `reports/issue56-official-input-provenance-20260909/`.

[#63 historical accounting is accepted and closed with the unexecuted remainder not planned](https://github.com/swear01/cpachecker/issues/63#issuecomment-5601843691): the exact nine missing inputs are knuth_valuebound1/2 and mannadiv_valuebound1/2/5/10/20/50/100. All were explicitly skipped as missing; the same 755 unique tasks appear in CSV, launch and completion logs. There were 502 non-UNKNOWN results and 253 UNKNOWN; recomputed PAR-2 is 209.8s with denominator 755. This is not full764 coverage or independently verified expected correctness. No old-provider rerun is planned; current hard218 remains separate. #39 was closed as superseded, and #73/#76/#90 for completed historical scope. #78/#79/#82/#88/#100/#115/#180 retain explicit acceptance gaps.

#104's acceptance matrix is reconciled; broader research umbrellas stay open. #201 confirms PR18 closed/unmerged and installed 0.29.0.6 matches the unpatched release; the dirty repair worktree is preserved with no live ACP test or deployment claimed. #139 still has no established downstream proof-search explanation for numeric-six versus three. #197/#215 holds remain unchanged.

[#235 continuation is complete and closed](https://github.com/swear01/cpachecker/issues/235#issuecomment-5599242036).
All four rows qualified: LEQ IDs7/9/11 twice timeout, GT IDs8/10/12 twice timeout;
each validates12/injects3 with zero provider/HTTP. Raw reported verdicts stay blank and
scored CPU/wall/refinements record fields stay null. Six total attempts include two preserved
historical reboot interruptions and four fresh terminal rows. The tested three-predicate
compression did not retain #232 numeric-six solving under this fixed response/runtime/budget;
mathematical necessity or an internal solver cause is not established. Both completed
execution sessions are archived and their clean navigation worktrees removed.

[#56 current29 audit](https://github.com/swear01/cpachecker/issues/56#issuecomment-5585100465) is accepted: Stock27 definite (16 correct/11 wrong),
Augmented29 (18 correct/11 wrong). All 29 public matches are **name/property-only**;
11 task names also occur in the historical local audit, which does not establish official
source-byte/data-model equality. Public raw definite results are 20 conflicting, 8 agreeing,
and 1 unanimously opposite to expected (`sll-01-1`), correcting the earlier no-result count.
Current 11 wrongs remain wrong; historical 12 disputes stay separate. #56 stays open for
stronger provenance/independent-verification disposition. Exact table and checker are in
`reports/issue56-current-verdict-crosscheck-20260908/`; root validation and hashes pass.

Root-owned dispatch ledger on 2026-09-10: all seven batch issues (#243–#248 and #252) accepted/closed, all eight batch worker sessions archived. Known inventory: 89 sessions, 89 archived and 0 active (86 archived direct children, 2 nested and 1 separately cited session). This is not an exhaustive Hub census.

All eight batch workers were verified as Codex gpt-5.6-luna / medium / service_tier=null (Fast OFF), danger-full-access/YOLO. No nested workers or new experimental provider draws are authorized. Ordinary outcomes continue without another checkpoint. Experiments use attached foreground owners because deployed HAPI 0.29.0.6 lacks Jobs.

| Issue | Work | Current state |
|---|---|---|
| [#243](https://github.com/swear01/cpachecker/issues/243) | four-task Stock/replay/reference contrast | Closed: 12/12 terminal, 10 timeout and 2 recorded OOM; no definite verdict; reference seeding remains unknown |
| [#244](https://github.com/swear01/cpachecker/issues/244) | predicate identity and first downstream use | [PR #250](https://github.com/swear01/cpachecker/pull/250) merged at 7a3df884; build/focused4/checkstyle and exact-head Gemini clean; no mechanism benchmark |
| [#245](https://github.com/swear01/cpachecker/issues/245) | token06 Stock versus replay+SUPPRESS_ALL | Closed: Stock TRUE2/2 and suppressed replay TRUE2/2, all six refinements; four Mazu terminal plus two preserved Athena interruptions |
| [#246](https://github.com/swear01/cpachecker/issues/246) | allocation semantics and independent witness design | Closed bounded diagnosis; independent witness validation remains unexecuted and all 11 wrong labels unchanged |
| [#247](https://github.com/swear01/cpachecker/issues/247) | scope prompt candidate | [PR #251](https://github.com/swear01/cpachecker/pull/251) merged; one rule in existing minimal profile and eight-task panel, no live evaluation |
| [#248](https://github.com/swear01/cpachecker/issues/248) | repeated block-formula serialization | [PR #249](https://github.com/swear01/cpachecker/pull/249) merged; schema/output preserved, no OOM-cure claim |
| [#252](https://github.com/swear01/cpachecker/issues/252) | HAPI reused-PID lock recovery | Closed: [HAPI PR #19](https://github.com/swear01/hapi/pull/19) merged with all CI and clean review; NOT released/deployed |

#243 completed exact admitted packet `c8deb228632861480ba79f5dd7df326e324d4e94da9b114abdfcea35272c7c0a`: all12 terminal, worker checker exit0/unsafe=false and independent root-check.py PASS. Root rehashed actual runtime/JDK/source/task/map/cache, logs, execution sidecars and all record-addressed dumps. Ten records are timeout and two ECA records are out_of_memory; ECA Stock's sidecar separately records wall_timeout/exit -9. Zero definite verdicts and zero provider failures/observed HTTP. All four replay requests matched their exact cached request/content identities. All four reference arms retain qualification_unavailable: source/type/import-path or retained text anchors do not prove expression equivalence or actual seeding. Array lacks literal bvsge/bvsle anchors; ECA lacks predmap; hardware/reducer retain selected anchors. No backend ceiling or causal failure attribution follows. Parent #103 remains open. Reports: `reports/issue243-capacity-20260910/ROOT-REPORT.md`, `root-terminal-acceptance.json`, `root-closeout.json`. This used runtime241 before PR249/250/251; it is not an evaluation of those improvements. Worker terminal receipt and fresh Cthulhu zero-owned scan passed; clean navigation worktree removed.

#245 is complete under NEW Mazu packet `a6d3907e646837c90374a0561d5daec03123f30f17f5eca24a44fbdea55328c7`, immutable runtime241 d195e94 / runtime SHA f874eb45..., 600 CPU/900 wall/10 grace/6000M, balanced order and eight P-core mask. Stock R1/R2 are TRUE with no LLM calls and 0 validated/0 injected; replay-suppressed R1/R2 are TRUE with one cached call each and 14 validated/0 injected. All four have six refinements and zero HTTP/provider failure. This supports non-necessity of LLM predicate injection for these successes in this common-runtime/Mazu setting. It does not explain the older Stock218 timeout or establish formal timing/population gain; CPU completion here is near 600s. The historical hard218 result remains Stock16 versus Augmented18 correct with the same11 official-wrong; it is not relabeled as a new +1 or stable +2 experiment. Problem14's distinct full/suppression and numeric-family evidence remains unchanged.

The two original Athena #245 attempts are preserved as HOST_REBOOT_INTERRUPTED; raw RUNNING receipt and partial artifacts remain unchanged. Total accounting is six attempts and four terminal results. Root rehashed records/logs/execution/all record-addressed dumps/source/task and original partial artifacts; worker check_results passed once and root-check.py PASS. Record manifest_sha256/spec_sha256 remain null, with actual manifest and spec command/file evidence separately pinned. Later non-LLM dump fields remain absent rather than invented zeros. Report: `reports/issue245-continuation-20260910/ROOT-REPORT.md`, `root-terminal-acceptance.json`, `root-closeout.json`. Both #245 sessions were archived and clean navigation worktrees removed.

Athena reboot cause remains unknown. Root recovered the runner after proving stale state and lock PID3286 belonged to an unrelated deepseek-gateway, preserving and removing only stale files before a supervisor restart. HAPI PR19 merged at `806a39190a83242dc670168f32bd11840a266947` after 12 focused tests, CLI typecheck, both test/integration CI runs and zero-finding review. The lock now reuses existing process identity: reclaim dead/foreign, preserve runner/unknown, bounded retries. The state same-version path already used this helper and its original deployed misclassification remains unexplained. No release/fleet deployment occurred. Session archived; clean standalone HAPI checkout retained because its .git directory no longer matches the original linked-worktree registry, so root did not force cleanup.

PR249 merged at `00b891c3aabc82cb5f84a5fbb00c8690088f50dc`; row-local identity caching avoids repeated formula stringification with identical output. Six focused tests/build/checkstyle/clean review passed; the 663MB format remains. PR251 merged at `f58b26a1df0d3b8cef1ea6560cb196646cc2f204`; its 190-byte rule affects only existing minimal profile, full default unchanged. Focused17/build/checkstyle/clean review passed; an unnecessarily broadened full suite had11 native MathSAT/Z3 test failures whose hs_err/JUnit evidence was preserved before worktree removal. No full-suite pass, general OOM cure or new prompt gain is claimed. PR250 merged exact head `6318f61db3272286e95f9f831017d734902aaff1` at `7a3df8843a1db50099c650d2adfb2c51c0069bf4`. The existing dumper gate arms only primary LLM successfully inserted predicates; compiler/fallback paths remain unarmed. First matching within-run symbolic key consumes one disposition; unknown paths remain unobserved. Build/focused4/checkstyle passed. Swear gate-off findings were source-triaged, not called a clean pass; Gemini review5168485251 on the final head explicitly had no comments. Root verified merge, archived session and removed clean worktree. No live mechanism qualification or new solver result is claimed. #197/#215 holds remain unchanged.

GitHub readback:40 open CPAchecker issues and zero open CPAchecker PRs; HAPI PR19 merged. Index/session links and exact receipts: `reports/next-parallel-batch-20260910/README.md` and manager-current-status.json. Older NOT_ADMITTED callbacks/intermediate hashes are historical; they do not restart or roll back admitted runs.

Durable HAPI lock implementation/deployment boundary was added to shared memory. Exact repository validation (174 tracked files/full Git history), QMD update and lexical acquireRunnerLock query passed; Git push and remote-main equality verified at `5b8a5f86cfdb86df125950d9c2e867e594c4b8f1`. Receipt: `reports/next-parallel-batch-20260910/memory-pr19-merged-sync.json`. The #245 research result is recorded in Wiki/issues, with no additional generic memory lesson.

Snapshot UTC: 2026-09-10T14:46:58.741093+00:00.

Next independent work remains issue-linked: #103 reference expression/import/precision-consumption qualification before a capacity claim; #139/#105 a fresh diagnostic mechanism design for Problem14 using merged PR250; #86/#89 matched evaluation design for the selectable minimal-prompt rule; #54/#56 unresolved official-wrong/witness semantics. These are next steps, not newly launched sessions. #197/#215 native holds and no-new-provider-draw boundary remain.

The frozen218 cohort remains unchanged. This single-draw, development-informed exploratory result
is an observed +2 correct tasks, not a causal prompt-gain or timing claim. Full report:
`reports/issue208-continuation-20260908/FINAL-REPORT.md`; machine-readable summary and source hashes
are in `root-paired218-summary.json` alongside it.
Supported foreground work stays inside active agent turns; HAPI Jobs remain unavailable.
It remains separate from the old #180/#198 66-cell supplement. The #92
original-symbol fix is merged, but three interpolation limitations remain and
all six tasks stay excluded; #197 stays on safety hold with no accepted repair.
The completed #183 wording A/B tied at 2 TRUE / 6 timeouts per arm; #194 was
closed without adopting the cue.

Current production facts are `first_spurious`, SAFE-only, Meta
`muse-spark-1.2-contributor`, minimal reasoning and dump schema 12. Scheduling
does not imply an unconditional one-request budget; same-round repair and
transport retries must be accounted for. The six #92 tasks remain excluded
until independently qualified for a new comparison.

## Historical foundation and campaign snapshots

The following dated campaign records describe separate branches and frozen
attempts. Their pending/running labels are historical snapshots, not the
current session or hard-218 status above.

- **Baseline:** frozen SV-COMP 2027 snapshot baseline v1, C ReachSafety Loops, 764 tasks, resolved on 2026-07-22.
- **Trust boundary:** models and agents propose candidates; CPAchecker and JavaSMT remain the only verification gate.
- **Implementation:** one post-native-refinement decorator, versioned context, strict response schema, loop-head validation, replacement of prior-round model predicates, fixed role portfolio, provider-neutral interface.
- **Status:** hard-case dataset v1 is frozen and published. The paper view contains 341 family-split hard tasks from SV-Benchmarks, ESBMC and SeaHorn: 293 CEGAR eligible, 39 no-event within the frozen probe, seven hook/no-loop and two explicit infrastructure failures. The original 764-task measurement remains fail-closed evidence rather than an accepted competition baseline. Dataset v1 is a hardware/configuration-conditional research corpus, not an official SV-COMP result.
- **Dataset v2 discovery:** Issue #16 preregisters a strict 320-task, SV-only cap-8 expansion. All three Valkyrie Phase-A packages are accepted: 106 → 91, 54 → 45 and 160 → 134 survivors, for 270 survivors total. Two reboot-interrupted Athena attempts remain excluded. Thermal-throttle and swap-I/O deltas remain provenance warnings. See [Results](Results#hard-case-dataset-v2-phase-a-discovery-complete).
- **Dataset v2 cap-8:** Repetition 1 is complete (267 reusable and three verifier failures); repetition 2 remains at 160 reusable and 110 pending. Attempt 8 completed all 16 rows, but its post-run validator rejected a legitimate millisecond-rounded contention boundary before writing a marker or ledger entry. Corrected v2 release `362329899` passed publication and preflight, then failed before any new benchmark task because complete XML with canonical normal teardown was routed through incomplete-recovery evidence. V2 remains immutable failed evidence; it created only an append-only versioned recovery namespace, with no marker, taint or ledger mutation. Outcome-independent code `977b509732` binds complete markerless XML only to the exact canonical normal teardown and incomplete XML only to versioned recovered teardown. Immutable v3 release `362580781` and its mandatory fresh numeric-ID verification now pass; counts remain 270/0 and 160/110. Only the seven reusable attempt-8 rows and nine affected/pending rows may be processed next.
- **Dataset v2 cap-16:** Relaxed Valkyrie pending-only progress is repetition-1 complete (`settled 63 / pending 0`) and repetition-2 underway (`settled 64 / pending 160`). Attempt `r2-r2-s007-3e1a04c146fd-a001` finished 8 TIMEOUT rows but summarize was blocked by a load-monitor `duration_seconds=10.0` / `contended=false` rounding boundary; operational correction `load-monitor-duration-rounding-v1` (evidence `7c2433fb…afa6`) unblocked authenticated complete summary without rerunning tasks. Shard `r2-s008…` is active. Phase C and Phase D remain disabled until their exact upstream aggregates exist.
- **Predicate attribution:** Issue #139 freezes a base-case-first, trajectory-aware path from candidate utility to hard-set generalization. On `hh2012-ex1b`, adding the cross-loop `i<=99@N24` to the matched delayed pair turns UNKNOWN into replicated TRUE, while blind LM final output misses it 3/3 despite recognizing it in reasoning. The active gate is answer-free cross-loop candidate selection, not consumer implementation or population tuning. See [Trajectory-Aware Predicate Attribution](Trajectory-Aware-Predicate-Attribution).

## Pages

- [Architecture](Architecture)
- [Soundness and Trust Boundary](Soundness-and-Trust-Boundary)
- [Baseline Protocol](Baseline-Protocol)
- [Hard-Case Dataset](Hard-Case-Dataset)
- [Context Schemas](Context-Schemas)
- [Predicate Lifecycle](Predicate-Lifecycle)
- [Trajectory-Aware Predicate Attribution](Trajectory-Aware-Predicate-Attribution)
- [Multi-Agent Design](Multi-Agent-Design)
- [Model Comparison](Model-Comparison)
- [Experiment Registry](Experiment-Registry)
- [Results](Results)
- [Decision Records](Decision-Records)
- [Reproduction](Reproduction)
- [Historical and Stopped Directions](Historical-and-Stopped-Directions)
