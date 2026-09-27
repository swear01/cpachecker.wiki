# 三條路線的持續研究目標

2026-09-26 使用者修正驗收範圍：第一輪或單題展示不等於路線完成。三條路線均設獨立 goal，主代理持有整體 goal，直到原因、必要修正與完整集合效果量都可查核。

| 路線 | 完整相關集合 | 主要問題 |
|---|---|---|
| [#281 陣列表示](https://github.com/swear01/cpachecker/issues/281) | array-cav19 全 13 YAML | 全域邊界修補多解多少？未轉換或未證明卡在哪裡？ |
| [#282 排序證明](https://github.com/swear01/cpachecker/issues/282) | 6 題主要 sorting family；38 題 sorting 命名 inventory（22 reachability） | LLM 能否產出完整可消費的證明？CPA 路徑為何未改善？ |
| [#287 reducer](https://github.com/swear01/cpachecker/issues/287) | 50 YAML，其中官方 unreach-call 28 題 | INTEGER 路線何時可接合原 C？LLM 為何未增益？ |

三位 GPT-6 Astra 負責人各有獨立 goal，主代理負責 hard218 分母、共同設定與整合；不把首輪報告當完成證據。完整 goal/receipts/cohort hashes 保存於 `cpachecker-experiments/reports/three-route-fullset-20260926/`。2026-09-27 使用者要求繼續，三位負責人已恢復執行；平台 goal 仍顯示 usageLimited／blocked，工具不能改回 active，這些狀態不代表研究完成。

## 全集合比較

共同主分母是既有 canonical hard218，不是從新結果挑選的成功題。這是已曝光的研究集合，不宣稱未見題泛化。`cohort.json` 保留 224 父集合與既有 6 題 infrastructure censor，逐題驗證 YAML/source/property hashes、官方 expected verdict、198 ILP32／20 LP64。完整 family 與 hard218 分開報告，去重後才能合計，不能把某個 family 的成功率叫成全 218 的成功率。

所有路線在全部 218 列都有 eligibility、是否執行、原因與結果。路線不適用不是 solved，也不能刪分母。若採預先定義的 baseline fallback，須事前固定選擇規則，將所有前置工作計入同一 task 預算；事後取各 arm 最好結果僅能作研究結果的 union，不能冒充等成本 portfolio。

共同 Stock baseline 為 runtime-v2／source 9442e6f97d，PredicateCPA、VGuide=false、ARG export=false，官方逐題 machine model，600 CPU 秒／900 wall 秒、2GiB heap、4GiB cgroup memory、swap 0。各 candidate 同一整體 task 預算；#287 的 overflow gate、INTEGER BMC、必要的精確 FALSE 驗證總額亦不得超過 600 CPU。生成、轉換、lemma checks 與 target checks 分項計費，LLM 用量 unknown 不記零。

正式 population 比較遵循現有 protocol 的原子 host claim、5×1 秒負載門檻與 P-core affinity；不以有外部競爭的 capability run 宣稱正式解題率／PAR-2 改善。root 不額外重複啟動 baseline。共用 baseline 只有 source/runtime/config/model/limits 一致時才重用，不能把不同版本的歷史數據混配。

## 完整 family 與新發現的證明缺口（2026-09-27）

**排序原本的 2 TRUE 僅屬舊凍結設定，完整原 C 證明增益目前待定。** 舊設定的六題 F1 已全部完成：2 TRUE／4 UNKNOWN，同後端無候選 F0 和 CPA Stock 各6 UNKNOWN。新控制發現 Frama-C31 的一般 `-wp-rte` 未包含所有局部變數初始化檢查。原 bubble 成功 plan 逐 byte 不改，加上明確初始化義務後是101/105、UNKNOWN；4個未證義務都屬初始化。這不是原 C 反例，也不能把 timeout 當 invariant 錯誤，但在補齊義務前不能維持「完整原題新增2題」的結論。selection 原plan同設定重查為168/178、UNKNOWN，10個未證亦全為初始化義務。兩題缺口位於原陣列讀取，正在讓模型提出初始化prefix關係並接收實際VC回饋；原結果、確認與全部成本保留。

新 auxiliary consumer 已對 hard218 全218列完成有界靜態資格檢查：16 admitted、124 rejected、58 resource UNKNOWN、20 LP64在本版範圍外，沒有省略未決列。全部16題已凍結，同後端 F0＋LLM 共32筆將使用完整初始化設定；兩個 global write 的 assigns 最小修正必須經 WP 證明。靜態 admitted 不是 proved，16/218亦不是方法的永久能力上限。admission 本身已有187.43CPU已知成本及一次中止的未知成本，不能把它當免費線上路由。

**reducer 的人工參考 v4 完整25題為15 TRUE／5 FALSE／5 UNKNOWN、wrong0。** 加上預定沿用Stock的3題，完整官方reachability family28為21 solved／7 UNKNOWN，比Stock新增19、退步0。全50YAML中另22個其他property仍保留。這是整個策略版本的效果，尚非LLM增益。

| 比較範圍／策略 | TRUE | FALSE | UNKNOWN | 解出總數 |
|---|---:|---:|---:|---:|
| reducer 全28題 Stock | 0 | 2 | 26 | 2 |
| reducer 全28題 v1，無LLM | 10 | 1 | 17 | 11 |
| reducer 全28題 v4，人工gate＋修正fallback | 15 | 6 | 7 | 21 |

v1新增10／退步1，v4修復rangesum05的退步並改善其他family題。v4同時修改checked gate、預算分配和UNKNOWN後的原題exact fallback；五個rangesum都在舊38CPU配額以內找到精確FALSE，主要可觀察差別是舊UNKNOWN未進該分支。因此不能把全部效果歸因gate bounds。hard218仍為5新增、2未解、211未套用，v4相對v1的新增收益沒有擴大hard218 gain。

原始LLM v5完整25題與回饋修復v6正在正式執行；v6的19題只有byte-identical策略才重用v5，6题另跑，重用不算獨立確認。v5/v6對人工v4只能衡量取代人工的程度；已另凍結同預算、同fallback但移除初始候選的完整25題F0，才可計算模型相對無候選的增量。不能把v1當同政策F0。研究SMT predicate file已由現成initialPredicates消費，但qualified symbols／function scope不等同原production native-C schema與真實CFA head，原輸出格式接合仍待完成。

**native陣列完整13題政策v3完成：5 TRUE／8 UNKNOWN，wrong0。** 三題轉換直接解出，double與triple兩題使用原LLM回答後解出；固定draw順序只消費double1/2及triple1/2/3，45/45關係實際進入precision，沒有用double3或人工補關係。每題整個服務（前處理、匯出、fixture、所有JVM）均在600CPU／900wall內；全13題2443.04CPU。這是已曝光的capability／開發政策，原6次生成12226tokens和未知生成CPU在驗證預算外，不能稱含生成的等成本正式收益。v2因匯出source path改變strict request key失敗的5已啟動／8未啟動全部保留；v3明確使用path-only等價localhost fixture，production cache規則不變。

完整hard218匯出資格短探測＋全部56個適用未決題的soft30延伸已完成，共274次、3205.97CPU。合併218列為16 PRECISE／157 UNCHANGED／1 IMPRECISE／44 unresolved。16已轉換中15已解，唯一未解double也已實測native head/context；44未決不能當不適用，更長正式600CPU比較仍可擴大實際候選池。13題的8個UNKNOWN分為5個早期MathSAT interpolation error和3個預算耗盡，正在以現成不需插值的策略測完整5題子群，不歸因LLM。

[nested-array保守修補PR #289](https://github.com/swear01/cpachecker/pull/289)已合併：遇未支援nested base就保留整個原CFA，不用assertion終止。7個identity probes和24個前後控制保留。它讓一個原題到達MathSAT native interpolation crash；未修改Stock也重現相同frame，故不能宣稱修好backend。Princess新控制在浮點理論初始化就失敗，未進入插值，不能算避開crash。原正式runtime與v7沒有換版。

Cthulhu先完成sorting4筆，已交reducer56，其後單一owner啟動原主比較664列的v7；只有未啟動placement改到Cthulhu，所有row內容、順序、來源與model/property保持不變。Athena兩次原因未明reboot後不排新正式工作。Valkyrie在capability子群完成後重新量測資格，若通過將接無候選F0和完整初始化版32列；不能用受競爭的run聲稱正式速度。全hard218配對、新解／退步確認及原輸出格式接合仍未完成。

獨立證據均在共同report：`issue281-native-family-v3-independent-audit.json`、`issue281-hard218-census-independent-audit.json`、`issue281-split-v7-independent-audit.json`、`issue282-f1-boundary-followup.json`、`issue282-admitted16-review.json`、`issue287-v1-family-independent-audit.json`。模型receipt完整性overlay已以2正例＋7負控制複驗，修正不會消除上述初始化語義缺口；結果完整性與完整語義義務須分開核對。reducer機制歸因詳見其`V1-V4-MECHANISM.md`與`FORMAL-F0-25.json`。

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
