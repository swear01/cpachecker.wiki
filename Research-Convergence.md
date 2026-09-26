# 研究收斂目標 — 2026-09-21

## 目前目標：三條路線追查原因並完成全集比較

使用者已要求三路各設持續 goal，不能在第一輪或單題結案；詳見[完整集合研究驗收](Three-Route-Fullset)。#281、#282、#287 均已恢復執行，以 hard218 與完整相關題族量化 new/lost/wrong/unknown，分開 LLM 與表示／配置貢獻。

## 優先路線 #281：pair-symmetr2 詳細計畫 — 2026-09-26

[詳細研究計畫](Shared-Index-Plan) 先查 global-bound eligibility，再沿用現成索引對齊並測 Stock；只有仍有未解證明與合法注入位置，才進入 20 份 LLM 回答及必要關係對照。舊字面常數診斷已能消除三個迴圈，不能預設需要新增 shared-index 抽象；Stock 自解與 LLM 增量分開記錄。後續已執行三條路線；[實測結果與歸因](Breakthrough-Execution)統一記錄新增verdict、輔助證明、錯誤控制與限制。七條路線分別追蹤於 [#280 總覽](https://github.com/swear01/cpachecker/issues/280)。

## 表示／生成突破研究 — 2026-09-23

[研究路線與局部檢查](Representation-Breakthrough)：優先探索「原程式證明分解＋性質導向的陣列關係表示＋完整方案搜尋」，並比較可驗證的程式簡化與 auxiliary backend。20 次 LLM 研究呼叫、5 個局部 SMT 檢查與有限反例檢查已保存；這是下一輪研究設計，沒有新 benchmark 解題。pair-symmetr2 的同索引關係與 sorting 的 guarded last-pass 是兩個具體切入點；跨題收益尚待驗證。

## 持續 LLM 使用授權 — 2026-09-23

使用者明確表示研究中可以直接使用 LLM，數十萬甚至百萬 tokens 的用量可接受。**CPAchecker 研究範圍內，依解題與驗證需要主動呼叫 LLM，不再因呼叫次數、token 數或一般模型費用逐批請示。** 這是使用者的成本容忍與持續授權，不是所有 provider 免費的價格聲明；百萬 tokens 也不是新設的硬上限。

- 呼叫規模依研究問題決定；可做足夠的候選生成、失敗分析與重複對照，不為省 token 只做幾次就停止，也不沿用 #278 的 3 次作為後續全域額度。
- 新實驗先記錄假說、題組、比較方式與停止條件，再直接執行。這是可重現性紀錄，不是新的人工批准關卡。探索和正式比較分開標示；已凍結的比較不事後補抽或換題，下一輪用新紀錄承接。
- 保留完整請求／回答、模型設定、actual usage、失敗與驗證結果；未知 usage 不當成零。判定仍看驗證器實際使用及正確解題效果，不能以候選數或 token 用量代替研究成果。
- 舊文件的「未授權新付費呼叫」、#269 的 192 次與 #278 的 3 次限制僅屬各自歷史 packet，不能再當成未來研究的授權障礙。#269 已停止 slots、#197/#215 correctness/native holds、Reserved44 及凍結原始證據仍保留。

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


使用者已明確接受收斂。這份目標由 #182 管理，Wiki 為研究決策 source of truth。
最初平台 goal 的 usageLimited 狀態保留為歷史；後續獨立接手 thread 已成功建立 Goal。
固定 pilot／後續資格工作的完成不等於整體 repeatable-gain 研究目標完成。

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

## 已交付決策：#269 STOP；量化 reference route STOP（2026-09-21）

原 12-task × 3-arm × 2-repeat packet 已全數核帳：**62 terminal-qualified、10 preserved
interrupted、0 unlaunched**。observed HTTP starts 為 **167/192**；147 observed terminal
usage responses 加 1 unknown 是原 collector 的 terminal-slot subtotal。
接手後逐筆恢復中斷 slots 的 19 個已完成回答（18 有 usage、1 unknown）：全 packet
**167 HTTP starts 皆有 terminal events，165 observed usage 加 2 unknown**，observed-only
tokens 為 **2,224,506 prompt／90,313 completion／2,314,819 total**。
unknown 是 t06-r2-one_shot call 4 與 t10-r2-feedback call 2；不能當成零。
原先 2,123,623 tokens 只涵蓋 terminal slots。成本恢復不補造 solver 終局；10 個
中斷 slots 沒有重跑，費用／calls 上限也未增加。

完整 task groups 為 8（2 個 controls、6 個 development failures），不完整為 4
（t03/t06/t09/t12）。沒有相對 Stock 與 matched one-shot 的重複跨題族 Feedback gain，
沒有新 unexplained official wrong；這是 incomplete/limited STOP，不能冒充完整負結果。
[原固定 pilot 最終證據](https://github.com/swear01/cpachecker/issues/269#issuecomment-5755692030)。

按 #259/#103 的支援範圍，接手後只重查兩個代表性失敗。Sorting Feedback 兩次均從
refinement 2 取得 N32/i 並注入 native array predicate，仍 timeout；t05 首輪被 state
guard 拒絕的 array predicates 在兩次 Feedback 後輪均成功注入，仍 timeout。
舊「完全沒取得後輪 context／array injection」解釋不足；沒有藉此新增 draws。

t05 `array_init_pair_symmetr2` 的三段 source-level prefix reference 已寫出：初始化
`-100000 < b[k] < a[k] < 100000`，差值 prefix 與正值界限，再把全陣列正值傳到 assertion
loop。一般來源歸納與 120 個有限範例分開記錄，不把例子當完整 solver 證明。

既有 initial-predicate importer 的有限資格檢查已完成：scalar control 在真實 CFA
N29/N53/N59 各匯入 3 predicates 並 SAT；量化 reference 在 `makePredicate` 所需的
`uninstantiate` 階段失敗。獨立 stage 檢查確認 raw SMT parse 成功，但固定 JavaSMT
Mathsat5 visitor 將 bound k 呈現為 free name `'k`，重建該名字時拋出
`Symbols can't start with the "'" character`；quantifier manager 同時明確不支援。
兩個 bounded standalone JVM、1 次 scalar SAT query，0 CEGAR／provider／付費請求。
不是 #197/#215 的 held reproduction，也沒有修改 runtime／source／原始輸出。

**決策：停止此量化匯入 route，不啟動長 reference/control pair，不刪 state guard、
不改 bound-variable 語意、不自動換 solver／建立 quantifier framework。**
下一個研究執行必須先提出具體、不同且可表示的 reference/consumer 假說與有限 protocol。
目前無新 benchmark 或 paid run 准入；#182 的可重複新增正確解題問題仍未解。

可重跑 evidence checks 與保存的 maps／stack／runtime hashes：
`cpachecker-experiments/reports/issue269-feedback-diagnosis-20260921/`，
其中 `reconcile_cost.py`／`cost-reconciliation.json` 保存全 72-slot 成本對帳；
`reference-import/RESULT.md`、`reference-import/check_results.py` 是 consumer
資格結果。這個特定表示限制不證明所有 finite predicate basis、其他方法或模型都失敗。

## 原本固定 pilot 的問題與預先規則（保留）

在固定題組、同一 runtime、相同總模型呼叫/completion 上限與驗證資源下，分輪 refinement 回饋是否比一次生成候選帶來可重複的淨新增正確解題？交付可重跑的正/負/無法判定結果，並據此決定擴大、轉向或停止。工具、候選接受率和單題診斷不是成功終點。

## 唯一主線

- #182 管理範圍、issue 優先序和決策；#269 是唯一新端到端實驗。
- 先凍結約12題 development 面板：2個已知正例和10個既有 hard218 失敗題，涵蓋不同題族；精確ID/來源/eligible-excluded清單在launch前固定。不是未見測試集，Reserved44不動；不得看到本輪結果後換題。
- 比較當前 Stock、一次生成政策、分輪回饋政策。同一 runtime/provider/model、總呼叫與completion上限、candidate政策及CPU/wall/memory；repair計入預算，transport上限與actual usage另列，不用歷史Stock冒充matched baseline。
- 題目是分析單位；replay次數不當獨立模型draw或新題。報告正確new/lost、wrong、timeout/OOM/parse/provider結果及成本；普通timeout/nonzero不使整批停止。
- 每個arm的固定腳本、上下文/觸發規則和有限費用/呼叫上限先寫入原issue。這次目標/issue整理不授權新付費呼叫或實驗；先完成有限protocol，不能把先前6次生成額度視作持續不限額。

## 成功、停止與轉向

- 在至少兩個不同題族的開發失敗題，預先規定的對照重複確認淨新增正確且沒有未解釋新wrong，再考慮另外凍結未見題評估與hard218。正例控制不計新收益，少量結果不冒充population效益。
- 若固定pilot沒有收益，當輪以明確負結果/限制收尾；不加draw、不換題、不自動追加instrumentation。只有改變具體假設才能規劃下一輪。
- #259只診斷代表性失敗的生成/資訊/表示；#103只做少量有判別目的的reference對照。沒有充分reference就標unknown，不把每題oracle完備性設為全輪前置。
- 人工reference有效、模型無效：優先生成/資訊/回饋；人工reference也無效或不可表達：記錄表示/consumer限制，別反覆改prompt。
- 凍結新框架、compiler IR、model sweep、全維度prompt/消融和深層Problem14追查。只修會妨礙該固定實驗的具體缺陷。

## 獨立維護與限制

#54/#56的11個wrong與#197/#215 native/interpolation問題仍未修復；原holds不變，不以改標籤消除錯誤，也不必全數修好才能做無關的bounded pilot。#201 ACP是獨立工具維護。#139/#151/#173/#101暫緩，不配置待命worker，只有明確主線需要才重新指派。

本輪目標整理的完成條件：42個open issues逐項有處置和證據、舊計畫狀態正確、主線/支援/暫緩/維護各有owner與next action、Wiki/索引/已驗證記憶同步。不把這次整理算作整體研究goal完成。

## Issue map

| 類別 | Issues | 本輪安排 |
|---|---|---|
| 主線 | #182、#269 | 管理單一固定題組端到端比較 |
| 按需支援 | #259、#103 | 只處理會改變主線下一步的生成/資訊/表示/reference問題 |
| 暫緩研究 | #101、#139、#151、#173 | 保存成果；無明確主線需求不派worker、不開新實驗 |
| 獨立維護 | #54、#56、#197、#215、#201 | unresolved correctness/native/tool問題；原hold與labels不改 |

29個舊計畫以 CLOSED / NOT_PLANNED 取消或整併，不是修復29個問題：

- 舊全量/重跑總計畫：#2、#11、#46、#78、#100、#180。
- 舊全量ablation與重疊診斷母題：#40–#45、#86、#88、#89、#104、#105、#131、#138。
- 模型/架構擴張：#9、#10、#79、#82、#115、#121、#170。
- 已到固定stop條件的單題/小組研究：#152、#158、#162。

完整逐項理由、原body/comments快照與執行receipt保存在
`reports/research-convergence-20260921/`。關閉不改寫原實驗、不補齊缺失slot、
不把受污染舊結果改成PASS。未來如需重啟，必須提出可區分的新假設與有限protocol。

[#182 coordinator](https://github.com/swear01/cpachecker/issues/182) ·
[#269 main experiment](https://github.com/swear01/cpachecker/issues/269)
