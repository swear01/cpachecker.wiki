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

## 完整 family 首輪結果與後續執行（2026-09-27）

**reducer 的 28 題完整首輪配對已收齊：Stock 解出 2 題，v1 路線解出 11 題，新增 10、退步 1、淨增 9、wrong 0。** 這是配置與表示法的收益，v1 沒有使用 LLM。25 題在已審查的 signed fragment 中使用候選，另外 3 題保留 Stock；50 YAML 中其餘 22 題屬其他 property，仍列在 inventory。

| 比較範圍／策略 | TRUE | FALSE | UNKNOWN | 解出總數 |
|---|---:|---:|---:|---:|
| reducer 全 28 題 Stock | 0 | 2 | 26 | 2 |
| reducer 全 28 題 v1 路線 | 10 | 1 | 17 | 11 |

新增 10 題的 Stock 原因分別是 5 次 CPU 耗盡、2 次 MathSAT interpolation error、3 次 cgroup OOM；不能全稱為 solver timeout。退步題 `rangesum05.yml` 原本 Stock 找到 FALSE，v1 的抽象反例無法通過原 C 驗證而回報 UNKNOWN。新的 v4 人工 gate、v5 原始 LLM gate、v6 回饋修正，將分開比較 LLM 的增量。v6 保留完整 25 題策略，其中 19 題與 v5 的程式、候選和呼叫逐 byte 相同，重用結果，另外 6 題重新執行；重用不算獨立重複。新解與退步的重現仍待完成。

原 collector 把 OOM 殺死 wrapper 後缺少 terminal JSON 誤列為 infrastructure failure。新 collector 依明確的 systemd `oom-kill` 證據記為資源耗盡／UNKNOWN，保留原紀錄與未知 exit code，不虛構 -9。歷史 Stock `sum05`、`sep10` 的服務證據已核對；最後一筆 `sum20` 在新 collector 下正常記為 OOM。這項修補補齊結果分類，沒有把失敗改成成功。

排序六題的共同 Stock 與同後端無語意候選的 F0 都是 UNKNOWN。兩個安全題的完整 LLM 計劃得到 TRUE，並已再次確認；其餘四個 unsafe F1 於 9/27 02:48 UTC 在 Cthulhu 啟動，通過凍結檔雜湊與兩輪負載門檻。這一路徑提供 safety proof，尚無採納 FALSE 的反例機制；不能把 unsafe 上的 UNKNOWN 歸因為模型一定不會找 invariant。先前 2/218 是排序預登記範圍的覆蓋率，不是 consumer 能力上限，完整 hard218 的靜態承接檢查另行保留所有列與 resource unknown。

native 陣列路線的失敗也得到更具體的解釋：只在原 triple 第一份回答加上人工診斷關係 `c:__array_index_a <= 300000`，其餘候選不變，就從 600 CPU UNKNOWN 變成約 2.5 CPU TRUE，8/8 關係確實進入 precision。這是關係充分性的控制實驗，不是新 LLM 解題。完整 13 題共同預算政策 v2 又暴露可重現的介接問題：重新匯出的 C 內容相同，但 source path 改變了嚴格 request cache key，因此原回答沒有被消費。v2 的 5 個已啟動、8 個未啟動與成本全保留，下一版只做報告內明確的 path-equivalence response remap，不削弱 production cache 檢查。

獨立審查另外重現排序採納器的收據缺口：刪除一部分模型 receipts，或把 receipt 的正常退出改成 timeout，採納器仍可能保留 TRUE。兩個已成功個案目前的實際 receipts 完整且 exit 0，尚無污染證據；正在補上事後完整性採納檢查，保留執行中的凍結檔與 raw results，不以 mock 失敗宣稱 Frama 證錯。

正式主機依序完成排序四題、reducer 56 筆新執行，再進入陣列剩餘 664 rows。Athena 因兩次原因未明的 reboot 停派；Valkyrie 尚有外部工作，不以受競爭的 capability runs 計算正式速度。hard218 全體效果量尚未完成，不把上述 family 結果相加成全 218 的增益。native hard218 export census 已於 9/27 02:58 UTC 在 Mazu 以單 worker 啟動，只作完整適用性／capability 盤點，不代替正式 600 CPU 對照。

獨立查核：共同 report 中的 `issue287-v1-family-independent-audit.json`、`issue287-r3-v6-independent-audit.json`、`issue282-stock6-pairing-independent-audit.json`、`issue282-cthulhu-launch-independent-audit.json`、`issue281-single-bound-independent-audit.json`、`issue281-resource-runner-independent-audit.json`。各路線 report 保留 raw logs、cost、凍結版本與原始／修正分類。

## 前次查核（2026-09-26 09:18 UTC，歷史快照）

三條 goal 都仍 active，完整 hard218 尚未收完，下表不是完整集合的最終增益。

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
