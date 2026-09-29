

# 三條路線研究最終概覽（2026-09-28）

三條路線的實驗與確認批次已完成；本頁保存最終結果、驗收紀錄與限制。主分母是 hard218。052 的 native-invalid 保留在分母，只從 Stock 比較排除；所有仍為 null 的成本與 model usage 仍是 unknown。Sol（low）負責例行監測、Luna（low）負責文件，root 保留關鍵接受判斷。

| 路線 | Stock／F0 對照 | 最終可支持的結果 |
|---|---|---|
| #281 陣列表示 | 原 hard218 Stock：17 correct、200 UNKNOWN、1 INVALID；pre_global 29、patched 29 | patched 對 Stock 原始 NEW15／LOST3；編號224的原始退步保留，重跑三臂均 UNKNOWN，這1個退步未重現。parent226 的 patched NEW17 全重現，3個退步中的2個重現。family13：Stock 0、pre 1、patched 3、native 5；native +2 是 capability evidence，原 offline generation CPU 不完整。|
| #282 排序證明 | full23：Stock1、F0-WP0、E3-WP5 | E3 對 Stock 4 gains、對同 backend F0 5 個 fixed-plan positives；hard218 auxiliary gain 3。使用 trusted nondet model／WP consumer，不能算 CPA injection。|
| #287 reducer | full25：Stock1、F0 12、FIRST1 17、EVERY 19 | matched F0：FIRST NEW5／LOST0，EVERY NEW8／LOST1；hard218 native CPA LLM gain 3。11 個 F0-vs-Stock configuration gains 已由 0-call confirmation 重現。rangesum20 loss 有 fresh confirmation；WR 18 對歷史 19，並非淨改善。|

#287 的「hard218 多解 3 題」採用 218 題完整分母：其中 7 題屬於 reducer 方法的適用集合，已做同策略 F0 與 FIRST1／EVERY1_HISTORY 對照；另外 211 題保留在分母，標為該方法未套用。這 7 題中，F0 解出 2 題，兩個 LLM 策略各解出 5 題，新增 `avg10-2`、`sum10-1`、`sum20-2`，均無退步。這個計數只對 #287 的 overflow-gate／INTEGER pipeline 及其 F0 成立；[#296 的直接 CEGAR Step Context](Proof-Step-Predicate-Generation)使用另一套配置與對照，結果另列。

PR295 的 exact075／178 受控 pair 與 independent candidate repeat 都支持 delegate-loop 設定／程式修補的因果作用，不是 LLM gain；exact178 的執行環境是 Linux64/LP64，先前 Linux32/ILP32 僅是 frozen display metadata error（[sidecar correction](https://github.com/swear01/cpachecker/issues/281#issuecomment-5859149724)）。#281 的 682 identities、60-row confirmation 與資源／來源審計已完成。核心限制是：#281 仍受 unsupported loop/array abstraction 阻塞；#282 受 VLA、initialization/frame obligations 及 insertion 的 MathSAT interpolation failure 影響；#287 的 gate success 不等於 downstream INTEGER/BMC proof，budget/service failures 與 wall-reserve 混雜，不能把 WR 寫成淨改善。

重要證據與公開接點：[#281 final acceptance comment](https://github.com/swear01/cpachecker/issues/281#issuecomment-5859107080)、[#282 final join comment](https://github.com/swear01/cpachecker/issues/282#issuecomment-5859107276)、[#287 final join comment](https://github.com/swear01/cpachecker/issues/287#issuecomment-5859107659)、[#280 cross-route summary](https://github.com/swear01/cpachecker/issues/280#issuecomment-5859108010)。Hard218 acceptance SHA `50835dee70de94b1a3772b3428b514124d68edb20f5d5634896e6b74e66dc058`；root v2 acceptance 與 root60 audit 均 PASS。六個 cross-backend matched identities 是 coverage，不是六個 native CPA gains 或 deployed portfolio。

<details>
<summary>歷史詳細記錄（保留原始時間線與中途狀態）</summary>

# 三條路線的持續研究目標

2026-09-26 使用者修正驗收範圍：第一輪或單題展示不等於路線完成。三條路線均設獨立 goal，主代理持有整體 goal，直到原因、必要修正與完整集合效果量都可查核。

| 路線 | 完整相關集合 | 主要問題 |
|---|---|---|
| [#281 陣列表示](https://github.com/swear01/cpachecker/issues/281) | array-cav19 全 13 YAML | 全域邊界修補多解多少？未轉換或未證明卡在哪裡？ |
| [#282 排序證明](https://github.com/swear01/cpachecker/issues/282) | 6 題主要 sorting family；38 題 sorting 命名 inventory（22 reachability） | LLM 能否產出完整可消費的證明？CPA 路徑為何未改善？ |
| [#287 reducer](https://github.com/swear01/cpachecker/issues/287) | 50 YAML，其中官方 unreach-call 28 題 | INTEGER 路線何時可接合原 C？線上 LLM 增益與退步有多少？ |

三位 GPT-6 Astra 負責人各有獨立 goal，主代理負責 hard218 分母、共同設定與整合；不把首輪報告當完成證據。完整 goal/receipts/cohort hashes 保存於 `cpachecker-experiments/reports/three-route-fullset-20260926/`。2026-09-27 使用者要求繼續，三條路線已恢復執行；#281 原負責代理遭平台 content-review 中斷，現由既有 formal_runner 直接接續監督，驗證工作沒有重啟。平台 goal 的 usageLimited／blocked 不代表研究完成。

## 最終補充更正（2026-09-28）

- #287 F0-vs-Stock 的 11 個 configuration gains 已由零模型呼叫的獨立確認重現（RESULT SHA `a979ed019d186f9fa930f39434bb3c20988a20ad9ae8bf8998011a1562e0fa00`；RELEASE SHA `f2f78218b0857603c885a01ac3f5fe638fcda15535a2a8ef4449a01fb3bebfda`）。最新 FULL25 join SHA 為 `adb0cf39c4aaa15c400ec3025f1862b367542295db1afbccad06149e1061703f`；這仍是 configuration comparison，不能改寫 native LLM attribution。
- #282 FULL23 join 最新 SHA 為 `4ee55ae6eb2af6da44dfd63504acd7feab71884e2d2685f3dfdea1727642b0ff`。insertion1/2 的 clean UNKNOWN 原因是 VLA assignment ignored 後遇 MathSAT interpolation failure，並非 budget 或 infrastructure failure；其 auxiliary trusted nondet/WP scope 保持不變。
- exact178 的執行模型是 Linux64/LP64；先前 FREEZE-v2 的 Linux32/ILP32 欄位只是 display metadata error。凍結 hash 不變，sidecar correction SHA `bc40dde20d46bbfbf194f9597df7581c3fe2f7bd66c5049554598de40219aecc`；此更正不改 causal pair/repeat 結果或 LLM caveat。

## 最終 hard218 接點（2026-09-28）

- **共同分母已完成接點，但保留已知限制。** hard218 原始 218 identities 保留；052 native-invalid 仍在分母，只從 Stock 比較排除。六個 cross-backend matched identities 是研究覆蓋，不是六個 native CPA gains，也不是可部署的 free portfolio。
- **#281 陣列線。** exact20-task／60-row confirmation 完成；patched-vs-Stock NEW17 全部重現，LOST2/3 如報告重現，原始 224 population 保留且重跑仍 UNKNOWN；underlying patched hard218 gain 為 15。exact178 的 PR295 同編譯器 pair 與 independent repeat 都是 candidate FALSE 對 rebuilt baseline UNKNOWN，屬設定／程式修補因果證據，不是 LLM gain。Acceptance SHA `50835dee70de94b1a3772b3428b514124d68edb20f5d5634896e6b74e66dc058`；confirmation SHA `a9882f5bab7f7ed14322f185a86169b44e08a4cf119856ca7355d9a91ad26324`。
- **#282 排序線。** full applicable23 auxiliary initialized-WP rows 為 E3 對 qualified Stock 4 gains；fixed-plan 五題均確認，含 heapsort 的兩臂皆正確。這是 trusted SV nondet model＋inline proof consumer，不能算 CPA predicate injection；hard218 內 gain 為 3，heapsort 在分母外。Join SHA `3a17b4ba0cb693b8d5cbe3254a50549b3a288734a89261d16f4e2cabefccffc6`。
- **#287 reducer 線。** full25 對 Stock：F0 NEW11、FIRST1 NEW16、EVERY1_HISTORY NEW18；相對 F0 的 incremental 分別為 5／8，均有 strict replay。rangesum20 的 EVERY loss 有 fresh confirmation；native CPA LLM 的 hard218 headline 只有 matched gain 3，Stock-only rows 不算 LLM gains。wall-reserve 不是淨改善（18 correct 對歷史 EVERY19，NEW1／LOST2）。Join SHA `4cfce3bfefbe49783312dbb6dd2e9bf35a2234b796745f26a9eab01f95a1aa29`；WR replay/fresh SHA `7c516482fd7925fe93db3dd82e4f8725ae7636a1338e3576765f4702d87afaea`／`7511a87eb94422776855e9b2088c664abc51cb7cbcaf85654645ad3fbfc00346`。
- 所有仍為 null 的成本／usage 保持 unknown；本頁不宣稱 optimistic total-net conclusion。完整 hard218 acceptance SHA `50835dee70de94b1a3772b3428b514124d68edb20f5d5634896e6b74e66dc058`。

## 最新檢查點（2026-09-27）

- **#281 delegate-stop 修補的獨立正例重跑已通過。** PR295 已合併（`47cc91c933f3eb8fe06edab120e97decaac320e8`）。同編譯器、僅 wrapper class 差異的 075 配對中，先前 baseline 為 UNKNOWN（599.577 CPU／573.997 wall）、candidate 為 FALSE（66.115 CPU／44.025 wall）；本次獨立 candidate repeat 仍為正確 FALSE（62.991 CPU／40.211 wall），已完成且釋放。這是能力／正確性證據，沒有 LLM 或速度結論；原 075 LOST 保留。
- **#281 Newton＋native LLM 五題完整對照已收齊。** F0／EVERY10 十列全部 UNKNOWN，整服務 4824.549 CPU 秒、37 次完成模型呼叫、280152 tokens；四列耗盡 CPU，一列遇 ie-local solver error。候選確實注入並在下一輪 precision 讀回，但未證明必要語意關係被保留。五題既有 array abstraction 均 UNCHANGED（0 arrays／0 loops），不再盲目放大這個零增益變體。
- **#287 wall-reserve 的 9 個身份確認已完成，但不構成淨增益。** 嚴格 replay 五筆全部 TRUE，23 個有序回答、0 新 HTTP，整體 94.205 CPU 秒。Fresh 四筆為 rangesum20 FALSE→FALSE、sum20 UNKNOWN→UNKNOWN、sum40 UNKNOWN→TRUE、sum60 TRUE→TRUE；30 starts／29 完成、已知 242202 tokens、總量 unknown、611.172 CPU 秒，已釋放。full25 仍是 13 TRUE／5 FALSE／7 UNKNOWN，即 18 correct 對歷史 EVERY 19；NEW 1／LOST 2 的歷史差異保留，不宣稱 net gain。sum20 兩次新執行都先用完約 58 秒 gate CPU 預算，未觸發新增的約 597 秒 wall 上限；fresh 這次沒有 503 仍未解出，因此不能把失敗只歸因於 503，也不能歸因於新 wall 上限。不同生成內容與服務耗時仍混雜。full25 含 503 的回答鏈無法完整 replay。
- **#281 V11 續批已實際啟動，完整 hard218 仍未結案。** 保持同一 source/options/runtime/budget 與 task triples；v9 117 + v10 249 + v11 267，加 49 筆合格重用，共 682 identities。V11 是 FROZEN_NOT_LAUNCHED 的設計 epoch，實際啟動紀錄另核對；結果尚待收集。三條 route goal 均未結案。

截至 2026-09-27，最新 native 線上 25 題三臂已收齊：首次呼叫相對 F0 新增 5／退步 0，每輪回饋新增 8／退步 1；FIRST1 五筆與 EVERY 八筆新增結果（去重八題），以及九個 F0 對照，已完成原答重播；退步題的 fresh 復驗另列，原退步仍保留。輔助 WP 的完整 23 題與五個正例確認已完成；共同 hard218 配對與陣列全集仍在執行。**三條研究 goal 都尚未結案。**

## 全集合比較

共同主分母是既有 canonical hard218，不是從新結果挑選的成功題。這是已曝光的研究集合，不宣稱未見題泛化。`cohort.json` 保留 224 父集合與既有 6 題 infrastructure censor，逐題驗證 YAML/source/property hashes、官方 expected verdict、198 ILP32／20 LP64。完整 family 與 hard218 分開報告，去重後才能合計，不能把某個 family 的成功率叫成全 218 的成功率。

所有路線在全部 218 列都有 eligibility、是否執行、原因與結果。路線不適用不是 solved，也不能刪分母。若採預先定義的 baseline fallback，須事前固定選擇規則，將所有前置工作計入同一 task 預算；事後取各 arm 最好結果僅能作研究結果的 union，不能冒充等成本 portfolio。

共同 Stock baseline 為 runtime-v2／source 9442e6f97d，PredicateCPA、VGuide=false、ARG export=false，官方逐題 machine model，600 CPU 秒／900 wall 秒、2GiB heap、4GiB cgroup memory、swap 0。各 candidate 同一整體 task 預算；#287 的 overflow gate、INTEGER BMC、必要的精確 FALSE 驗證總額亦不得超過 600 CPU。生成、轉換、lemma checks 與 target checks 分項計費，LLM 用量 unknown 不記零。

正式 population 比較遵循現有 protocol 的原子 host claim、5×1 秒負載門檻與 P-core affinity；不以有外部競爭的 capability run 宣稱正式解題率／PAR-2 改善。root 不額外重複啟動 baseline。共用 baseline 只有 source/runtime/config/model/limits 一致時才重用，不能把不同版本的歷史數據混配。

## 整體服務成本更正（2026-09-27 06:12 UTC）

[成本更正明細](https://github.com/swear01/cpachecker/issues/287#issuecomment-5853264545)：舊 formal runner 的 `cpu_s` 是 worker 的 `RUSAGE_CHILDREN`，先前部分報告誤稱 whole-service。現從原始 systemd service logs 重新收帳，保留舊 raw／audit，不重跑或覆寫失敗。reducer 的 134 個 unique 服務（81 個近期候選／F0、v1 的 25 個候選、Stock28）成本皆可回收；所有 v1／v4／v5／v6／F0 候選仍在 600 CPU／900 wall 內，沒有 TRUE／FALSE 降級。正確服務 CPU 總額：v1 3052.661、v4 3687.179、v5 5460.249、v6 邏輯全 25 題 3579.342（其中新跑 6 題 116.094）、F0 8210.094。重用成本不能再當新執行成本相加。

Stock28 有 19 筆 UNKNOWN 超出 whole 600 CPU，原 worker 計數也已超額；這些列保留為 `budget_invalid`，不能作合格的等預算 baseline。因此下文對 Stock 的 NEW／LOST 是歷史觀測差異，尚非完整、有效的等預算成績。候選在合格預算內證成的事實仍保留；F0 對 v5／v6 的候選比較沒有此超額問題；全部八個新增題的同機確認已完成，見下節。Z326 與新 native collector 本來就採整服務成本，不受這次誤標影響。

#281 全集也查到相同收帳／外層預算問題。舊排程已用原有 shared-stop 協定自然收尾，沒有 signal solver 或改動執行中的程式：664 筆分成 101 已執行終局、563 從未啟動，06:20 UTC 同 boot、沒有自有 active unit、兩個 claims 均釋放。連同前批的 119 個終局中，71 個 UNKNOWN 整服務成本不合格，完整 recovery selection 已另外固定；27 個已解 TRUE／FALSE 全部合格。新 563 筆 v8 保留原 row／順序／runtime／model／property，改用現成 cgroup CPU／wall 監控與最終 whole-service 收帳；兩組真實跨 process-group 子孫程序控制與缺成本／OOM／來源變動控制已通過，沒有新增 verifier 或 LLM 呼叫。舊不合格列保留，之後完整補跑，不能混成合格配對。

v8 於 06:41 UTC 實際啟動，前後 5 樣本最大單核 median busy 均 2.97%，雙 claims／原 boot 均核對。但首批 Stock 的 ifcomp 官方 TRUE、實測 FALSE，觸發 Stock 自停；反例 N=2、三個 malloc 全回傳 NULL，使 a/b/c 都指向零位址。這不符合 [SV-COMP 的 allocation 規則](https://sv-comp.sosy-lab.org/2026/rules.php)：malloc／alloca 假定回傳有效指標。generic predicateAnalysis 沒有帶入 SV-COMP 設定中的 `cpa.predicate.memoryAllocationsAlwaysSucceed=true`；三臂皆漏設，不能以此反例判定官方標籤錯。06:44 UTC 另兩臂也透過既有 markers 自然收尾，原始錯誤／成本全部保留。一選項對照已完成：原 FALSE 改成 UNKNOWN，6.327 CPU／4.729 wall；實際設定為 true，現在卡在 MathSAT 的 ie-local interpolation error，沒有解出此題。全 226 題來源中 38 題可能含 allocator，188 題無 allocator／include／line-splice／token-paste；再核實既有 frontend 不會生成這些呼叫及配置無覆寫後，僅允許完整成本和來源也合格的舊結果重用。新 v9 覆蓋全部 682 列：633 筆重跑或接續，49 筆明示語義等價重用，包含全部 4 筆額外 sorting baseline，沒有丟掉舊超額／錯誤／未啟動列。原 137 個執行成本 45794.912 CPU 另留研究成本，單題 control 另計。v9 於 07:04 UTC 在 Cthulhu 實際啟動，四 workers、同 boot、雙 claims、前後兩組 5 樣本最大 median busy 均 2.0%；完整 2460 個依賴與 49 筆原服務成本皆經 root 獨立重算，尚無新全集成績。

## 完整 F0 對照、增益確認與實際接點（2026-09-27 持續更新）

**兩個 reducer 原題已透過現成 native-C consumer 證成。** avg60／sum60 的 LLM 原回答共 24 條，在實際 CFA head／SSA 下全部接受、注入；資格檢查的 24 個 precision membership 全數通過。相同回答重播進完整 overflow gate → INTEGER 原 reachability，兩題 TRUE，整個服務各 29.106／24.426 CPU 秒、正常退出，原 C／ILP32／property 保持一致。沒有重寫 resolver 或增加 SMT→C translator。這是離線生成後的能力驗證：原生成 2 calls、13,973 tokens 及前置資格檢查在 target 預算外，不能冒充線上全流程或完整集合增益。

**production Java live-call 全 25 題已完整終局：7 TRUE／5 FALSE／13 UNKNOWN，對相同政策 F0 新增 0、退步 0。** 首次 spurious refinement 呼叫一次的原 prompt／runtime／模型政策未改；首題 avg60 在 Mazu，其餘 24 題於 Valkyrie 接續，有外部競爭，因此不作速度比較。全部 25 題整服務成本合格，合計 8442.521 CPU 秒；20 次實際模型呼叫、128451 tokens，20 份 prepared prompt／round event／cache 逐一對齊，沒有已準備但缺完成事件的請求。原始回答、實際注入與所有失敗均保留，離線成功不能取代這個線上負結果。

13 個 UNKNOWN 中，8 題 avg／sum 的 overflow gate 未證；另外 5 題 max／sep 是 gate 已過、INTEGER 及 exact fallback 仍未證。後五題不能期待僅增加 gate 階段呼叫次數就解出。avg60 的實際回答 12 條、8 條接受，4 條因 head 不在 trace 拒收；內容未提出離線成功回答中的 ret／進度關係，但尚未做同一回答的最小移除／追加對照，不能稱其數學必要。原 24 筆於 08:17 UTC 確認全部自有 units inactive、兩個 claims 實際釋放。

**reducer 完整 25 題 LLM 比較已收完。** 下表是同一 initialized fixed-N 分母；另 3 題沿預定 Stock fallback，因此全官方 reachability family 保留 28 題，其他 22 個 property 留在 50 題 inventory。

| 固定 25 題策略 | TRUE | FALSE | UNKNOWN |
|---|---:|---:|---:|
| F0 同政策、無初始 predicates | 7 | 5 | 13 |
| v4 人工 gate＋修正 fallback | 15 | 5 | 5 |
| v5 原始 LLM SMT-file 候選 | 12 | 5 | 8 |
| v6 回饋修復 LLM | 15 | 5 | 5 |

v6 的 19 筆相同策略重用 v5，6 筆另跑，重用不算獨立確認。sum10／40 自主修復，sum60 有人工概念提示；三題恢復 v4 能力。sum10 在 hard218 且 v1 已解，sum40／60 在 family 額外集合、v1 未解，不能把三題都說成舊無 LLM 已解。F0 完整 25 題已在 mazu 正式跑完，正常退出、完整 600 CPU／900 wall 收帳與來源雜湊核對通過，總服務 8210.094 CPU（先前 8203.512 是 worker CPU，已更正），0 模型呼叫。相對 F0，v5 **新增 5／退步 0**：avg10／20／40／60、sum20；v6 **新增 8／退步 0**，再加 sum10／40／60。這首次把既有流程能力與模型候選的觀測增量分開；v4 是人工參考，不能冒充無模型對照。原 v5／v6 在 Cthulhu、F0 在 mazu；後續全部 NEW/LOST union 共八題已在 mazu 同機確認，F0 八 UNKNOWN，v5 五 TRUE／三 UNKNOWN，v6 八 TRUE，原本新增 5／8、退步 0 的身份全部重現。24 logical／19 actual（五份逐 byte 相同 v6/v5 明示重用），所有整服務成本合格、1181 個凍結依賴未變，實跑合計 6697.795 CPU 秒。這支持固定候選的效果重現；未重新生成模型答案、sum60 的修補仍有人工概念提示，生成成本在 verifier 預算外，不宣稱線上全流程或加速。

[Z3 的完整 25 題對照](https://github.com/swear01/cpachecker/issues/287#issuecomment-5853150170)也已完成：維持原 gate、來源、property 與整體預算，僅把 INTEGER phase 改用現成 Z3，得到 **16 TRUE／5 FALSE／4 UNKNOWN**。相對 v6 新增 max20、無退步；完整 25 題服務共 2990.946 CPU。max20 再做相同 Z3、移除 gate 初始 predicates 的對照，仍 TRUE，15.760 CPU／13.064 wall。因此該題不需要這批 LLM candidates，新增能力歸於 solver／設定，不能列為模型貢獻。max20 不在 hard218，沒有增加共同集合解題數；原 Valkyrie 與 v6 Cthulhu 不同機且有外部競爭；後續同機設定確認已完成：MathSAT5 無候選 UNKNOWN（599.556 CPU／586.561 wall），Z3 無候選 TRUE（14.908 CPU／12.014 wall），兩邊 overflow gate 均 TRUE，僅 INTEGER solver 不同。全部 1138 依賴與原始服務帳通過獨立核對；支持這一題的 solver 效果，不宣稱普遍優劣或加速。全部 26 筆的原題、policy 差異、phase、正常退出與整體預算已獨立核對。

共同 hard218 中，本路線適用的七題為 avg10、max10／40、sep10／60、sum10／20。F0 解出 2，v5 解出 4，v6 解出 5；所以對 F0 的觀測增量分別是 **2／3 題**，不是把 family 的 5／8 題全部算進 hard218。其餘 211 題本路線未套用，完整共同 baseline 仍在收集。

全 family28 的 Stock 為 2 solved，同政策 F0 為 13 solved、v5 為 18 solved，v1 為 11 solved（新增 10／退步 1），v4／v6 為 21 solved（新增 19／退步 0）。v4 同時改 checked gate、預算分配與 UNKNOWN 後的 exact fallback；五個 rangesum 在舊 38 CPU 配額內就找到原題 FALSE，主要差別是舊 UNKNOWN 沒走到該分支。hard218 候選本身為 5 已解、2 未解、211 未套用；對 Stock 嚴格配對目前僅 2 個合格新增，另 5 題因 baseline 超額而無法評估效果。family 額外收益不能灌入共同分母。全部 56 筆新 v4／v5／v6 服務與 phase 收帳通過，生成仍在驗證預算外。

**排序初始化缺口已有原题正例，完整集合結論仍待完成。** 舊 F1 六題 2 TRUE／4 UNKNOWN 使用的 `-wp-rte` 沒涵蓋完整局部初始化；原成功 plan 加上初始化義務後，bubble 101/105、selection 168/178，都是 UNKNOWN。這不是反例，但舊 2 TRUE 不能算成完整原 C 增益。

LLM 已提出 initialized-prefix 關係；pinned WP31 原始碼與實測顯示 scalar nondet 回傳未提供所需初始化效果。既有開關與 scalar contract 未修復；Eva 有界延伸後兩題仍未證完前提，停止同策略加時。最小替代是獨立 SV nondet 模型檔＋既有 inline：允許每次回傳任意該型別值、初始化 local output，不改原 benchmark，不讓普通未初始化讀取變有效。這是明示的 trusted SV 語義模型，不是純註解版。

相同模型下，bubble 的舊 plan 117/121 UNKNOWN；首份原始 LLM repair plan 不改一字即 131/131，含 28 個初始化義務。獨立審查核對原 C／raw response／plan、完整 helper 與 caller census、normalized evidence，重算最終 guard 採 TRUE。五個 int／uint、兩次 nondet 呼叫不得假定相等、普通未初始化控制均符合預期。這是 seeded capability，不能冒充新的正式含生成 600/900 成績。selection 舊 plan 184/194 UNKNOWN，首份 repair 原型別錯誤保持 UNKNOWN，接著讓 LLM 用實際 checker 錯誤修復。

auxiliary consumer 完整 hard218 的有界資格檢查仍為 16 admitted、124 rejected、58 resource UNKNOWN、20 LP64 本版範圍外，無省略列。完整 16 題 F0＋LLM 的 32 筆已用完整初始化設定和新的語義模型啟動；靜態 admitted 不是 proved，16/218 不是永久能力上限。admission 已知 187.43 CPU 及一次中止未知成本均保留，不能當免費線上路由。

fresh E3 全 16 題首轮與 F0 共 32 筆已全部終局並於 06:55 UTC 釋放主機。E3 為 **3 TRUE／13 UNKNOWN**，F0 為 **16 UNKNOWN**；全部三個正例及其 F0 的保守 CPU 上界均在 600 內，wall 亦在 900 內，原 C、39 個凍結依賴、完整初始化／helper／caller guard 獨立重算通過。

| fresh E3 正例 | 全部義務 | LLM 呼叫 | CPU 下界–上界（秒） | wall（秒） |
|---|---:|---:|---:|---:|
| standard_init1_ground-2 | 60/60 | 2 | 23.384–31.188 | 39.180 |
| standard_find_ground-1 | 93/93 | 2 | 44.252–55.783 | 72.050 |
| sorting_bubblesort_ground-1 | 151/151 | 5 | 345.769–394.860 | 464.935 |

bubble 依真實 VC 回饋連續修正五次：120/125 → 126/131 → 130/135 → 148/149 → 151/151，沒有人工補公式。16 題最大 completion 用量 32827，沒有碰到 65536 reservation ceiling；不能把未解歸因 token 截斷。這批有 11 個官方 safe、5 個 unsafe；現 WP consumer 只採 TRUE，unsafe 的 UNKNOWN 不能當成 LLM 生成能力失敗。全 218 保留 admission／未適用分母，原三題加上後續 selection 共四題，全部正例確認如下。

[成本更正](https://github.com/swear01/cpachecker/issues/282#issuecomment-5853607473)：nr4 checker timeout 240.315 wall，但 `/usr/bin/time` 僅收到 2.55 CPU，漏計尚未回收的子程序；原紀錄保留。全 32 筆改以單核 checker elapsed 加 helper CPU 的保守界限核對，24 筆可證預算合格、8 筆成本仍 UNKNOWN，精確 CPU 不再假稱已知。上表使用區間，沒有速度結論。新成本收集改讀容器 cgroup，納入退出尾端上界，外層 timeout 必須确认容器終止；未確認就停止派工，成本不可填零。成本收集修正已獨立審查通過；啟動前再發現 pipeline 自身啟動／收尾 CPU 邊界，以原生 `wait4` 收取精確 PID 的終局 CPU，另加容器上界，最終採納器重算整體 600／900。兩個真 Python 程序控制確認能收回舊起點漏掉的 CPU 且不混 PID；缺成本、超額與非正常退出均不採 TRUE。新 16 筆改用[已審查及預登記的 r2](https://github.com/swear01/cpachecker/issues/282#issuecomment-5853835875)，50 個凍結依賴，原 r1 未啟動保留；已於前任 max20 07:41 UTC 實際釋放、短記憶索引維護結束後，在 07:42:58 UTC 啟動。root 核對 50 份依賴、actual unit／PID、同 boot、兩次五樣本最大 median busy 均 2.02% 與雙鎖皆通過。完整 8 筆成本未決補測，加上原 sorting6 尚缺的 4 題×2 arms，形成下一批 **16 次實跑**；舊 sorting 12 個邏輯結果只有 3 筆合格重用，另一筆會由上述補測替換，不重複執行。主機順序為 reducer 配對 19 → max20 同機 solver 對照 2 → 此 16 筆，再確認所有新增解題。

**成本補測 16 筆已於 08:28 UTC 全部終局，08:30 UTC 確認服務／容器結束及雙 claims 釋放。** 全 16 筆 CPU 保守上界有效，沒有缺成本；新執行 CPU 上界總和 7883.670 秒，仍不宣稱精確 CPU 或加速。合併已驗舊結果後，完整 20 題／40 臂（原 admitted16＋sorting6，重疊兩題）為 F0 全 20 UNKNOWN、E3 **4 TRUE／16 UNKNOWN**；原 admitted16 為 3/16 對 0，原 sorting6 為 2/6 對 0。整體有 12 safe、8 unsafe；現有 WP 只產 TRUE，unsafe UNKNOWN 不是生成失敗。全部原始成本與被替換的舊失敗仍保留。

新增 selection sort 的 fresh 回答以實際回饋從 190/200 改成 214/214（213 個明示有效義務＋1 個 unreachable，含 54 個初始化義務），兩次呼叫 3655 completion／14064 prompt tokens；整體 CPU 上界 211.475 秒、wall 273.514 秒，配對 F0 UNKNOWN 且成本合格。原 C、raw response→plan→compiled annotation、完整函式／caller／初始化 guard 均獨立核對。這一題不在 hard218；另外 init／find／bubble 三題在 hard218，仍須共同 Stock 配對，不能把四題直接當成全218新增。全部四個新增題的[原答重驗](https://github.com/swear01/cpachecker/issues/282#issuecomment-5854300310)於 08:35 UTC 全部再次 TRUE：151/151、93/93、60/60、214/214，初始化義務各 28／19／10／54。原回答、plan、annotated／normalized source 均逐 byte 相同，107 份凍結檔與 5682 份 runtime hash 均經獨立核對。追加 proof CPU 上界共 12.759137 秒，0 次新模型呼叫；原生成與失敗成本另留，不宣稱重新生成或加速。08:35:36 UTC 實際釋放服務／容器及雙 claims。

更廣的 sorting 命名 inventory 38 題中，22 題有 reachability property。以現行 E3 逐來源核對，九題可接合、兩題 LP64 範圍外、11 題拒收。資格檢查共 0.859448 CPU／1.45038 wall、無 solver／API，另計而不充當解題。新增的 loop-invgen/heapsort、loops/insertion_sort-1-2、loops/insertion_sort-2-2 全部 F0／E3 六筆於 09:10 UTC 前終局，09:13:11 UTC 確認實際釋放。全部六筆整體成本合格、68 份凍結依賴與 5682 份 runtime 檔案經獨立核對；F0 三 UNKNOWN、E3 一 TRUE／兩 UNKNOWN，沒有退步。sorting 九題合計 E3 三 TRUE／六 UNKNOWN，F0 全 UNKNOWN；與原 admitted16 去重後為[完整 23 題／46 臂](https://github.com/swear01/cpachecker/issues/282#issuecomment-5854588102)，F0 全 UNKNOWN，E3 五 TRUE／18 UNKNOWN，14 safe／9 unsafe。擴充三題均不在 hard218；原 hard218 的三個正例不變。

heapsort 的兩輪原始回答依實際 VC 回饋由 167/168 進到 170/170，含 47 個初始化義務；原回答／plan／compiled annotation、完整 helper／caller 與信任模型均獨立核實。兩次生成 5542 tokens，整 pipeline CPU 上界 27.956981 秒、wall 74.434904 秒，F0 UNKNOWN 的 CPU 上界 203.023097 秒。**這題是純量索引安全，原程式沒有陣列資料，不是排序順序或 permutation 的證明。** 唯一新增題納入全部三個配對推導的確認 manifest，沿用先前四題的完整初始化確認器；[預登記](https://github.com/swear01/cpachecker/issues/282#issuecomment-5854552680)後已實際重驗為 170/170 TRUE、47 個初始化義務，原 plan／annotation／normalized source 逐 byte 相同。追加確認 CPU 上界 4.895274 秒、wall 14.593360 秒、0 次新模型呼叫；89 份依賴及 5682 份 runtime 檔案再次核對。09:16:52 UTC 實際釋放。至此完整 23 題的全部五個正例均已原答確認，原發現／失敗成本仍另計。

完整 23 題中，九個 safe UNKNOWN 全涉及 VLA；pr3 另含普通未初始化的 MINVAL，不能套用 SV nondet primitive 的特例。新增 insertion_sort-2-2 原始 SIZE=0 能到達 VLA 宣告，WP 前端產生的 alloca_bounds 卻要求正長度。依 [C99 §6.7.5.2](https://www.open-std.org/jtc1/sc22/wg14/www/docs/n1256.pdf) 與 [WP31 證明前提](https://www.frama-c.com/download/wp-manual-31.0-Gallium.pdf)，這是當前 WP 協定要求的 defined-execution 義務；原 unreach-call 沒有直接要求證成所有 UB 都不存在，現有證據也不允許自行豁免零長度 VLA。實際三輪 timeout 日誌另含配置、初始化、存取與候選義務，但沒有完整終局 VC census，不能把剩餘問題全歸為單一公式。保留原 source／property／SIZE=0 與 UNKNOWN；不刪 guard、不加 SIZE>0，也不以 timeout 宣稱原題不可證。

失敗診斷另找到 VLA allocation-return 也缺初始化效果，並有獨立的 pointer/frame 義務，不能全歸因 LLM 缺量化關係。對 reducer max／sep 的 helper，既有 kernel inline 可將 return 化為賦值，值得用最小原型檢查；但已有 function contract 會被複製成 WP31 略過的 statement contract。後續必須保留 original→normalized→annotated 證據鏈、三個 clone 加 retained body 的六個 loop、所有 caller／body／初始化義務。這仍是待實測設計，沒有新證明；既有 E3 nondet wrapper 已另驗 body/caller，不依賴略過的 copied contract。另讀官方 Frama-C 33 原始碼後，ReturnEffects、cc_result 與初始化單向傳遞的相關程式仍與 31 相同，statement contract 也仍略過；沒有證據支持單純升版能修此處。這是唯讀來源比對，沒有安裝或宣稱已完成 33 的行為測試。更進一步查明 WP31 的 `__fc_vla_alloc` 只有宣告、沒有可 inline 的 body；單純 initialized-output wrapper 也不能證明 allocation 的 freshness／validity／size／lifetime。Eva 雖有現成 VLA 模型，尚未證成可移交 WP 的完整前提，因此目前沒有已驗證的最小修復，不能自行假定一個任意指標有效。

**陣列完整 13 題 native 政策 v3 已完成：5 TRUE／8 UNKNOWN。** 三題由轉換直接解出，double／triple 用原 LLM 回答後解出。固定順序實用五份回答、45/45 關係進入 precision，未用 double 第三份或人工補關係；全 13 題共 2443.04 CPU，每題整個服務均在 600 CPU／900 wall 內。原生成 6 calls、12,226 tokens 與未知生成 CPU 在驗證預算外，屬已曝光的 capability／開發政策。v2 strict-cache 路徑失敗保留；v3 是明示 path-only 等價 localhost fixture，production cache 規則不變。

完整 13 題的 Stock／pre-global／patched 三臂共 39 筆均已終局，正確解題數為 **0 → 1 → 3**；加 native 政策為 **5/13**。既有陣列抽象解出 pair_sum_const，邊界修補再解 pair_symmetr2／pair_symmetr，原 LLM 關係再解 double／triple。相對 Stock 的全部 NEW5、相對 patched 的 NEW2，兩者均無 LOST。

[完整增益確認](https://github.com/swear01/cpachecker/issues/281#issuecomment-5852934262)涵蓋以上五題，5/5 TRUE 重現；每題整服務正常退出並在 600 CPU／900 wall 內，總確認 617.274 CPU。double 使用第 1、2 份回答，triple 使用第 1、2、3 份；實際輸入與原回答位元組相同，45/45 關係確認位於 precision。0 次新模型呼叫；原生成與事後 precision 回讀成本分列。Valkyrie 有外部競爭，故確認只支持能力重現，不比較速度，也不能當成含生成的線上政策。

完整 hard218 匯出短探測加全部 56 個適用未決題的 soft30 延伸，共 274 次、3205.97 CPU；合併 218 列為 16 PRECISE／157 UNCHANGED／1 IMPRECISE／44 unresolved。16 已轉換中 15 已解，唯一未解 double 的 native head／context 已實測；44 未決不能當不適用。原 13 題的 8 UNKNOWN 分成 5 早期 MathSAT interpolation error、3 預算耗盡。完整五題 k-induction 替代控制全 UNKNOWN，未再觀察原插值錯誤但沒有新增證明；2998.382 CPU 全保留，首題超預算 0.414 CPU 的原失敗未刪除或重跑。不能把消除插值錯誤等同方法有效。

[PR #288](https://github.com/swear01/cpachecker/pull/288)、[PR #289](https://github.com/swear01/cpachecker/pull/289)、[PR #291](https://github.com/swear01/cpachecker/pull/291) 均已合併。前者修全域界限與端點整數安全，後兩者遇未支援 nested array 或 unresolved identifier 時保留原 CFA，避免 assertion／NPE；不宣稱支援新語義或修好後端。Princess 在避開不相關浮點初始化後仍無原目標的可用結果；MathSAT 反向插值也實際崩潰，尚無 verified workaround。原正式 runtime 未換版。

另一個實際轉換接點問題已定位到 production prompt：列出所有 CFA heads，但 native validator 只接受當次 trace／scope 具備編碼 context 的 heads；同時 prompt 未帶入當次 property 與 machine model。[PR #293](https://github.com/swear01/cpachecker/pull/293)共用既有 context 選擇邏輯、只廣告可用位置，並傳入真實 Specification／machine model。初版 63 個 focused tests 通過，但外部審查抓到：部分 head 雖缺 native context，原 SMT 路徑仍可使用。修正後保留 trace 上的 SMT 位置，另列 native-C 子集；最新 head e187a7c2 再共用同一 formatter 計算統計長度、刪除重複 helper，64 測試與必要 build／format 檢查通過；該 head 的 Codex 審查與必要 CI 通過後，06:19 UTC 已合併，merge e8ffb7a 的 tree 與已測 head 相同。嚴格 build 的既有 Werror 與兩個 Checkstyle 警告均在 exact base 重現，沒有宣稱零警告。此修補尚無新 benchmark 增益，不能把早先離線正例算到它上面。進一步比較發現，avg60 離線成功與 live 首次呼叫的 abstraction states、block formulas、variable contract、precision context 相同；同一 N15 已能接受所需的累加界限。原 live avg 五題均未提出 ret 與 i 的進度關係，head N42 拒收是另外的問題。因此目前支持生成／呼叫政策的缺口，沒有證據要求重寫 resolver。最新 runtime 的 F0／FIRST1／EVERY1_HISTORY 三臂共 75 筆已審查並[預登記](https://github.com/swear01/cpachecker/issues/287#issuecomment-5853914471)，以現成每輪呼叫、history／outcome 回饋取代一次呼叫政策；沒有任意小 round cap。1261 個依賴包含實際官方 property，與原始 25 題分開保留；這比較最新整體策略，不能把所有差異歸因 PR293。

75 筆於 08:17 UTC 首次檢查 Valkyrie 正式資格時，CPU8／10 的五樣本 median busy 為 57%／100%，因外部競爭拒絕。**0 題啟動、0 模型呼叫，75 筆仍是未啟動，不能記成 UNKNOWN。** 08:19 UTC 已確認 supervisor 終止、雙 claims 釋放；不降低門檻或重複探測。相同 75 筆政策將另做 Mazu placement，排在排序補測及全部新增題確認之後。這三臂的 LLM 都只作用 overflow phase；INTEGER／exact 後段缺口另外研究，不修改已凍結比較。

Mazu r3 於 08:38 UTC 通過 fresh gates 後啟動，但 75 筆皆在求解前失敗：全部 150 個 overflow／exact phases 均出現 `NoClassDefFoundError: AutomatonBoolExpr$BoolBinaryTest`。原始 75 UNKNOWN、總服務 224.028 CPU 與 0 模型呼叫完整保留，分類為 runtime infrastructure failure，不能據此判定策略沒有改善。類別在原 class snapshot 與 copied classes 都存在；研究 wrapper 漏了 canonical build.xml 的 `jar.excludes=""` 覆寫，誤用模板 `**/*Test.class`，共刪掉七個 production classes。官方 target 已有正確設定，不是 production 程式缺陷；原自檢沿用同一過濾條件而錯誤自洽通過。原失敗 runtime 不修改。修正研究 wrapper 後，r4 封裝完整 5549 個 archived classes，逐 byte 比對無遺漏；jar `dc50487e57cb533bc145137e20169cc15d2d2428150c2b5626de59e4b68c5ee6`。這是原 class archive 的正確打包與實際資格驗證，沒有宣稱從乾淨 source 重建。五項真正執行的 safe TRUE／unsafe FALSE／overflow TRUE／INTEGER TRUE／native overflow TRUE 都正常退出；最後一項有一次 fresh 模型呼叫 4711 tokens，八個 native 候選全接受並注入。全部 smoke 合計 59.336 CPU／77.384 wall，於 09:00:15 UTC 實際釋放 Valkyrie。native smoke 只證明 gate 接點可用，不是新增原 reachability 題。新 collector 遇 JVM linkage failure 會拒收整版本並停止所有 arms，普通 timeout 仍為 UNKNOWN。相同 75 筆的 r5 保留所有策略／來源／預算，於上述新增 heapsort 確認實際釋放後，[預登記](https://github.com/swear01/cpachecker/issues/287#issuecomment-5854566842)並於 09:17 UTC 在 Mazu 真正啟動。全 1289 份依賴、active systemd service／PID／同 boot、兩個實際 FLOCK 與前後五樣本負載獨立核對；最大每核 median busy 為 4.00%／2.02%、無 foreign owner。後續全 75 筆已於 11:02 UTC 完整終局；效果與待完成的新增／退步確認見下表。

另一項最小接點測試使用現成 `predicateAnalysis-linear.properties`：在 max40 的完整 checked pipeline 中，把兩邊 INTEGER 都從 BMC 換成現有 CEGAR，僅 F0／FIRST1 的 VocabularyGuide 開關不同。原 BMC 不會觸發該 native LLM callback；新測試要看實際 INTEGER 公式、候選接受、precision 注入／回讀及原題結果，不能把換引擎本身歸因於 LLM。Valkyrie E16 單 worker、整體 600 CPU／900 wall、前置 BV gate 與 exact fallback 保持相同，明列 capability／timing excluded。首次服務啟動因 adapter 多加 host 不支援的 `MemoryOOMGroup=no` 被 systemd 拒絕，尚未啟動 checker／model；保留失敗與缺成本狀態，最小修正回到既有 runner 的選項，worker 仍實核 `memory.oom.group=0`，使用新輸出與[預登記](https://github.com/swear01/cpachecker/issues/287#issuecomment-5854574190)後，09:18 UTC r4a 已實際啟動 Valkyrie E16 專屬服務與雙 claims；兩列現已完整終局並於 09:40 UTC 實際釋放。F0／FIRST1 都是 UNKNOWN，整服務 CPU 各 599.948／599.960 秒，wall 各 605.710／627.828 秒；兩個 overflow gate 均 TRUE，INTEGER 階段未證完，exact fallback 最後也耗盡整題預算。FIRST1 一次實際呼叫 7356 tokens，原始十條 C 候選展開為十二個 head bindings，全部以 PRECISION_ONLY 接受、注入 N15／N34／N46；第一輪輸出 precision 與第二輪輸入完全相同，後續 N15 抽象實際含 ret／array／index 關係。1127 份凍結依賴、十五份結果證據、UsedConfiguration 與原始模型紀錄均經獨立核對。這證明現成 INTEGER native 接點可用，沒有改 resolver，也沒有證明多解一題；precision 候選不是已證不變量。

這次實測也確認 direct `.spc` 的 prompt 仍顯示 property unknown：既有 Specification 只從 `.prp` 建立 property metadata，驗證器本身仍持有並使用實際 automaton。這是 prompt context 的有限缺漏，不是沒有驗證規格；尚未證明它導致 UNKNOWN。實際 prompt 亦已包含 main ret／ret2／ret5 等式，不能把單條關係缺失當已查明原因。

**最新 native 線上 75 筆已完整終局並通過獨立核對。** [完整結果](https://github.com/swear01/cpachecker/issues/287#issuecomment-5855273309)使用同一新版 runtime，25 個原題各有三臂，本地生成與 API 等待計入整題 600 CPU／900 wall。

| 線上策略 | TRUE | FALSE | UNKNOWN | 對 F0 新增／退步 | 整服務 CPU 秒 |
|---|---:|---:|---:|---|---:|
| F0，不呼叫模型 | 7 | 5 | 13 | 基準 | 8261.564 |
| FIRST1，第一次反例呼叫 | 12 | 5 | 8 | 5／0 | 5554.541 |
| EVERY1_HISTORY，每輪加回饋 | 15 | 4 | 6 | 8／1 | 3764.762 |

FIRST1 新增 avg10／20／60、sum10／20；EVERY 再多 avg40、sum40／60，但 rangesum20 由 FALSE 退為 UNKNOWN。因此兩臂淨增分別 5／7，不能只列八個成功題。兩策略在 hard218 中新增的都只有 avg10、sum10、sum20 三題；完整共同 Stock 仍在收集。這是新整體策略的效果，不是 PR293 單獨因果；兩模型臂獨立抽樣，亦不能說每個成功都需要後續 history。

FIRST1 有 20 個完成呼叫、117027 tokens。EVERY 有 132 個 HTTP starts、131 個完成呼叫、已知 1073110 tokens，另一次中斷用量未知；兩組總用量必須寫 unknown，已知小計 1190137。75 列整服務合計 17580.867 CPU 秒；原始 phase、正常退出、模型有序紀錄、1289 個 final closure、負載紀錄與 11:02 UTC 的 76 個自有服務釋放均已核對。原始 `terminal.json` 保存 worker checkpoint；重收帳的 RESULT 中 worker 欄位是 overlay，不能再當原 checkpoint 使用。沒有把 provider CPU 假稱已知，也尚未宣稱端到端加速。

rangesum20 的退步已有具體原因：58 CPU 的前段限額沒有限制模型等待，它用到 895.331 wall／33.950 CPU，只跑 overflow，後段原題驗證尚未開始。16 次完整呼叫共 140781 tokens，最後第17次只有 HTTP start，沒有 prompt 側檔、response、terminal 或 usage。正在研究沿既有 timeout／清理機制保留後段 wall；當前結果不修改。全部新增／退步聯集是九題；22 筆完整原答 replay（九個 F0、五個 FIRST1、八個 EVERY）已全部重現原 verdict。48 個原回答按完整順序重播，沒有新 provider call；追加整服務成本 5149.760 CPU 秒，11:55 UTC 全部 23 個自有 units 結束並實際釋放 claims。rangesum20 的 EVERY 一筆 fresh 同策略復驗另行執行，不能用它抹除原退步。replay 以 exact request-hash／每 hash ordinal 核對完整有序序列並保留原 latency；miss、額外／未消耗呼叫均列確認未完成，不能用較快 fallback 冒充重現。缺失的第17份回答不造 cache，也不把 fresh 復驗當原答重播。

時間保留的新候選只改現成 gate 的 parent wait：從全題剩餘 wall 扣除既有 INTEGER 的 298 秒額度，初始 cap 約 597 秒。這是讀過原 75 筆 trace 後選定的研究策略，並非先驗最佳值或保證後段可用完整剩餘 CPU。原成功 gate 最長 536.733 wall，已成功 exact 最長 45.148 wall；較激進的 295 秒 cap 會截斷四個原成功題，因此未採為預設候選。十二個真子程序與六個 reserve 檢查通過，逾時前印出的 TRUE 仍拒收。完整 25 題 live 候選已準備，尚未啟動；F0 舊 25 題只作經核對的 observed-trace reuse，不稱新執行或零開銷。原 75 筆與現在的確認 profile 都沒有改動。

研究記憶已在實際釋放後取得兩個 claims 的維護窗口同步，Git commit `1ae51fc6972b14c1f947e0d2b205c7b0dbdce19e`；579 個 tracked files／完整 history 驗證、QMD update／embed／query 均通過，11:10 UTC 釋放維護 claims。

**Newton 的完整五題對照已完成，但沒有新增解題。** 現成 UCB 在目前 pointer-aware 設定下缺 WP converter，不能藉關閉 aliasing 改變原語義；Newton BLOCK 可保留原 heap 與共同 native 接點。五個原插值失敗題各跑 original predicate／Newton，共十列，全部 UNKNOWN，整服務合計 2426.368 CPU 秒、wall 合計 2468.950 秒，零模型呼叫。原 source／property／Linux32、runtime-v2、整題 600 CPU／900 wall 不變；Valkyrie E16 能力測試不作速度比較。五個 Newton 題都成功跨過初始反例檢查並進入後續迭代；其中四題耗盡預算，array_tiling_tcpy 在三次 Newton 呼叫後因重複反例回到插值，仍發生 ie-local error。`fallback=false` 不能阻止這個既有分支。最後一筆「refinement #」INFO 位於實際 refinement 前，不能直接算最後一輪已完成；後續下一輪才證明前輪返回。完整 1168 個依賴、50 份原始結果、服務成本與設定已獨立重算；10:42 UTC 確認全部十個服務結束、兩個 claims 實際釋放。首次因缺輸出父目錄而在任何 checker 啟動前失敗的紀錄仍保留。這證明接點前的初始障礙可以跨過，並未證明原題、實際 native 頭資格或 LLM 收益。

接續 max40 的 INTEGER 每輪回饋測試[預登記](https://github.com/swear01/cpachecker/issues/287#issuecomment-5855162971)後，10:47 UTC 真正啟動，11:03 UTC 實際釋放。同一 CEGAR runtime、cast 設定、原 source／property 與整題限制，只改既有 schedule／history 六個選項。26 個 HTTP starts、25 完整回應共 275183 已知 tokens，最後一份 response／usage 缺失，總額 unknown。354 個 raw candidates 形成 364 個接受／注入 bindings、零拒收，24 個相鄰 refinement 的 precision 讀回一致；仍未證成原題。更重要的是，worker checkpoint 約 896.884 wall，但後續依賴核對與收尾使整服務到 903.162 wall／273.065 CPU，超出 900 上限，最終 guard 正確列 budget-invalid；不能作合規 UNKNOWN 對照。watcher 只停止分析 children，沒有約束自身收尾。新測試 profile 沿用原採納邏輯，把內層 wall 設為 880 秒、systemd 上限設為 899 秒並整組 SIGKILL；五個真實短服務控制及獨立複驗通過，最終 600 CPU／900 wall 拒收界限不變。這不是硬即時保證，也不會讓原超額結果變合格；H 沒有重跑。

另已準備 Newton＋native LLM 的完整五題新對照：兩臂使用相同最新版 runtime，一臂關閉模型、一臂每輪回饋；原十列診斷不混作新版 F0。此十列已完成上述生命週期修正、完整 call ledger 與 1170 個依賴核對，於 11:35 UTC 在 Valkyrie E16 [實際啟動](https://github.com/swear01/cpachecker/issues/281#issuecomment-5855463117)，兩臂皆採新 profile，沒有新增量詞引擎。前兩題雙臂共四列已完成且全為 UNKNOWN：03 兩臂耗盡 CPU，04 兩臂仍遇 ie-local interpolation error。兩個 LLM 臂共 12 次完整呼叫、84779 tokens，predicates 的接受／注入、後續 precision 回讀及 abstraction 使用均可見；剩餘六列仍在執行，尚無新增解題。有限長度的 prefix 關係也另作來源可行性檢查：現行 native parser 明確拒絕 `&&`／`||`／`?:`，不能把「pure C」當任意布林式。比較式 0/1 加總是尚未實測的既有語法替代；目前未證明 native 接受、跨 call 資訊保留或完整原題可證。

**共同全集已由保留全部舊結果的新續批承接。** v9 的 init-3-u Stock 於 10:00 UTC 遇到此前同案例的 MathSAT 原生 SIGSEGV：來源、runtime 與 `libmathsat5j.so+0x64b11a / EufItpEdge` 原生堆疊一致；原 UNKNOWN、3.139 CPU／9.955 wall 與 crash 檔保留，沒有重跑該題或豁免未來 crash。三臂用既有 stop 機制自然收尾，10:13 UTC 實際釋放，共 117 筆已執行、516 筆從未開始。117 筆為 5 TRUE／112 UNKNOWN、45910.851 CPU 秒，含七筆原服務 OOM；缺失的 child exit 不捏造。v9 出現背景負載窗口，因此排除全部速度比較，保留語意結果及完整成本。v10 僅接續全部 516 筆未開始列，與 117 筆保留結果、49 筆合格重用合計原 682 列。它於 10:19 UTC 在 Cthulhu 通過 fresh gates／雙 claims 後啟動，原 runtime、選項與整題限制不變；3472 個依賴與實際啟動均已獨立核對。全域 hash map 補齊原來只在逐列檢查的 412 個輸入，不回稱舊 global map 已包含它們。11:49 UTC 有 260／682 筆終局、85／226 題三臂齊全，其中 84 題可作語義比較、一題 native crash 保留為比較 invalid。此 226 題合併母體已配對部分：pre_global 對 Stock 新增 15／退步 1，patched 對 Stock 新增 17／退步 1，patched 對 pre_global 新增 2／退步 0。完整 226 題分類、成本資格與同一快照 hash 連結已獨立重算；18 題 provisional NEW/LOST 聯集尚未凍結確認，不能當全集合成績，整個續批的 final global adoption 仍待完成。

075 的 `Problem05_label41+token_ring.12.cil-2` 是目前共同退步：Stock FALSE，兩個 array arms 都用完 600 CPU 而 UNKNOWN。三臂匯出的原 CFA 逐 byte 相同，相關 solver／refinement／precision 選項未見差異；wrapper 卻在 delegate 返回後無條件繼續處理 waitlist，與外層預設 `analysis.stopAfterError=true` 的一次執行不同。[issue294](https://github.com/swear01/cpachecker/issues/294) 與 [PR295](https://github.com/swear01/cpachecker/pull/295) 追蹤最小停止條件及 status 累積修補：三個行為測試通過，換回原迴圈後三個都失敗，既有七個 option 名稱與 true／false 解析亦核對。修補前後 runtime 使用同一編譯器成對建置；原凍結版本不修改，075 的受控效能／verdict 比較仍待執行。

三路 hard218 的 source／YAML／property／machine-model 身份已逐列接齊。WP 的三個 hard218 正例也各自有合預算的 Stock UNKNOWN 對照；兩模型路線相對各自 F0 新增的 hard218 身份去重後為六題。這不是完整 6/218 Stock 淨增量，也不是免費取每題最佳 arm 的 portfolio；全 Stock 與完整 final gate 仍須收齊。

主比較未完成的 664 筆已於 03:58 UTC 在 Cthulhu 啟動，四 workers，原 row 順序／來源／property／model 未變。全 678 parent rows 的 226 原題、453 個來源／YAML／property 雜湊與實際已收設定獨立稽核通過。Athena 原因未明 reboot 後不排新正式工作；唯讀診斷發現 reboot 前有高溫，但缺 kernel cause，不能斷言熱當機或 guard 重啟。Valkyrie 已完成五題陣列確認、Z3 全 25 題與所有新增題的空 predicates 對照，接續原 native24；外部競爭仍使 timing 不適用。Cthulhu main664 因已證明的整服務預算問題，已按上方說明自然收尾；563 從未啟動列的新 v8 已取得 fresh gates／雙鎖後啟動，隨即發現上述共同 allocation 語義設定缺漏，已自然收尾為 18 終局＋545 未啟動；一選項控制和完整影響核對後，上述 v9 已正式續跑。

mazu 同等硬體經明確新放置、前後 5×1 秒負載 gate 與雙鎖後，完整 F0 已終局；接續 #282 原 16 題 F0＋LLM 共 32 筆已於 05:26 UTC 實際啟動，使用完整初始化模型 E3；root 核對 active service、同 boot、兩次五樣本負載與雙鎖均通過。未啟動的 r1 在 review 發現 boot-id guard 缺漏，已保留並以 prospective r2 修正；r2 實際檢查前任完整終局／釋放、boot、整 pipeline 成本與所有初始化／helper 義務。啟動前後最大每核 median busy 為 17.35%／20.00%，均無 owner conflict。各批次另取 fresh gates，不修改正在跑的 runtime／freeze。

同機 reducer 全 19 筆於 07:25 UTC 終局，07:30 UTC 確認 20 個自有 units inactive、雙 claims 釋放，完整結果如上。max20 的 MathSAT5／Z3 兩筆同機確認於 07:30 UTC 接續啟動、07:40 UTC 全部終局，結果如上，07:41 UTC 實際釋放。兩邊皆無 LLM／初始 predicates，只改 INTEGER solver；獨立核對 same boot、actual unit/PID、前後五樣本最大 median busy 5.05%／2.0% 與雙鎖通過。

新獨立證據位於共同 report：`issue287-z3-complete-independent-audit.json`、`issue287-native24-launch-independent-audit.json`、`issue282-e3-first-positive-independent-audit.json`、`issue282-e3-second-positive-independent-audit.json`、`issue287-f0-complete-independent-audit.json`、`issue281-native-confirmation-complete-independent-audit.json`、`issue287-native-targets-independent-audit.json`、`issue287-llm-complete-independent-audit.json`、`issue282-nondet-model-review.json`、`issue281-kinduction-five-independent-audit.json`、`issue281-v7-launch-independent-audit.json`；各路線完整原始資料與成本另見其 report。另新增 `issue282-e3-three-positive-independent-audit.json`、`issue281-main664-natural-drain-independent-audit.json`、`issue281-main563-whole-freeze-independent-audit.json` 與 `issue287-native-context-mechanism.json`。新增 `issue287-paired19-complete-independent-audit.json`、`issue287-max20-pair-launch-independent-audit.json`、`issue287-max20-pair-complete-independent-audit.json`、`issue282-pipeline-lifetime-r2-review.json`、`issue282-costfixed16-r2-launch-independent-audit.json`、`issue287-latest75-final-review.json`。全 hard218 配對仍未完成；有效的最新三臂 75 筆比較已完成，新增題的 22 筆固定回答／F0 確認已完成，退步題 fresh 同策略復驗另列；原 production live 全 25 題、排序去重後完整 23 題比較、全部五個 WP 新增題確認與八個 reducer 固定候選新增題的同機確認已完成。reducer Stock 的 14 個 family-only 超額列仍須補齊；共享 hard218 的五列由 Cthulhu 的完整續批處理，不重跑重複 baseline。另有 `issue287-native-live25-complete-independent-audit.json` 與 `issue287-latest75-valk-rejection-independent-audit.json` 可查核。

## 前次查核（2026-09-26 09:18 UTC，歷史快照）

以下保留當時觀測；平台狀態已由上文更新。排序當時的「全部義務」只涵蓋原設定，未包含後來新增的初始化檢查，因此舊TRUE不得作為完整原C增益。完整hard218尚未收完。

| 路線 | 已得到的證據 | 尚待回答 |
|---|---|---|
| #281 | 完整 13 題 export 有 5 PRECISE、8 UNCHANGED。保留 loop heads 的 double/triple 各生成 3 份原始 LLM 回答，53 個 predicates 全部通過 native consumer 並進入對應 precision；6 次 replay 是 3 TRUE、3 次 600 CPU UNKNOWN。兩題人工必要關係移除後也從 TRUE 變成 UNKNOWN。 | 這是離線生成／轉換／重播的機制證據，不能算成每题一次 600 CPU 的完整策略。正在凍結完整 family 的共同預算政策，並完成 Stock／修補前／修補後全集合比較。 |
| #282 | 原始 LLM 完整計劃證成兩題 safe sorting；bubble 經一次 VC 回饋後 80/80、selection 首份 127/127。六題同後端、無語意候選的 F0 都 UNKNOWN；兩個正例再次驗證成功。原 C、全部義務與實際 consumer 已獨立核對。 | 仍需四題 unsafe F1 與六題共同 Stock。ACSL 計劃由輔助 Frama-C 消費；production native C parser 對這六份計劃 0 accepted，不能稱作 CPAchecker 新解。 |
| #287 | v1 完整 25 fixed initialized targets 為 10 TRUE、15 UNKNOWN、0 wrong；另外 20 個 Stock 為 18 UNKNOWN、2 FALSE。失敗分為 overflow gate、INTEGER 證明與 infeasible abstract counterexample。既有 castUF 在已審 signed fragment 的表現支持只改善前段 checked gate。 | 共用 Stock 尚未齊，不能報最終淨增益。新的人工／原始 LLM gate 兩臂各跑完整 25 題；LLM 修好 overflow 子目標仍不算原題 solved。 |

獨立審查另發現 reducer wrapper 只依 log 採納 verdict，可能接受「已印 TRUE、結束前逾時」的子程序。新兩臂尚未啟動，已補正常退出與未逾時檢查，以 r1 registry 重新凍結，保留原版本；12 個真子程序故障／正常退出自檢與獨立複驗均通過。這是結果完整性缺口，不是已發現 signed fragment 的錯誤語意 verdict。

Athena 兩次原因未明的 reboot 中斷四個 unsafe F1，原槽與成本保留為 infrastructure interruption；六個 F0 及兩個 confirmation 已在第二次 reboot 前完成。停止向 Athena 排新工作。Cthulhu 的 Stock14（sorting6＋reducer8）已通過負載 gate 並實際啟動，其後依序交接 sorting unsafe4、reducer 新兩臂、array 剩餘 664 rows。遷移只更動未啟動列，原 4 完成列保留；4＋14＋664＝682 identities，完整原 678 加 4 個 sorting 額外 baseline，沒有縮小分母。單一跨主機 task 不作 paired timing 比較。

獨立查核 receipts：`issue281-native-six-independent-audit.json`、`issue282-f0-confirmation-independent-audit.json`、`issue287-v4v5-local-review.json`、`issue287-v4v5-r1-local-review.json`、`issue281-split-v5-independent-audit.json`，皆位於共同 report 目錄。

## 改善與未改善都需要原因

1. 改善：確認原題語意與官方標籤、重跑 new/lost 個案、用 reference／移除或替換關係的對照驗證必要性；分開程式修補、現成配置、輔助後端、人工 scaffold 和 LLM 發現的貢獻。
2. 未改善：逐項定位 eligibility、表示／scope／consumer、生成完整性、關係充分性、求解器、資源或 infrastructure。不能把 parser rejection、截斷、缺少接法或 crash 寫成「這個方向沒用」。
3. 對有證據且合理的小缺口實作修正並驗證；新的候選用新 freeze，舊失敗不改寫。若方向只對有限結構有效，需完整集合的覆蓋率與阻礙證據，而非普遍否定所有未探索方案。
4. 任何錯誤 verdict 都保留並停止受影響的候選版本，先 triage／修復；不能豁免官方 wrong。確認共用根因前，不因單 lane 失敗停止其他研究。

## 完成條件

- 三份獨立路線報告均有全分母 records、new/lost/wrong/unknown、coverage、成本、原因分類與可重跑命令。
- 正結果有重現及原題接合；負結果有對主要 blocker 的實測診斷、合理修正或有界限制。單一 timeout、一次截斷或一批跑完不構成結案。
- 必要變更有相應檢查與發布紀錄；所有資料、失敗與目前無法解決的限制誠實保留。
- 相應 issue、Wiki、共同記憶同步。PR 審查或合併服務問題不停止不依賴它的研究。

LLM 與 Astra 平行研究已獲持續授權，不沿用歷史 3 次、192 次或 1024 輸出長度作新研究的任意限額。各新比較仍要事前固定 sampling 與停止規則，不因看到結果才補抽。Reserved44 不碰；#269 舊 slots 及 #197/#215 原診斷／replay 包不重開、不宣稱已修好。本次完整集是新授權的 fresh matched research，歷史失敗作顯式標籤而非額外刪題。

</details>
