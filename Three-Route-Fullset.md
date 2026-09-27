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

## 原生接點、初始化修復與完整 family（2026-09-27 04:35 UTC）

**兩個 reducer 原題已透過現成 native-C consumer 證成。** avg60／sum60 的 LLM 原回答共 24 條，在實際 CFA head／SSA 下全部接受、注入；資格檢查的 24 個 precision membership 全數通過。相同回答重播進完整 overflow gate → INTEGER 原 reachability，兩題 TRUE，整個服務各 29.106／24.426 CPU 秒、正常退出，原 C／ILP32／property 保持一致。沒有重寫 resolver 或增加 SMT→C translator。這是離線生成後的能力驗證：原生成 2 calls、13,973 tokens 及前置資格檢查在 target 預算外，不能冒充線上全流程或完整集合增益。

新的 production Java live-call 全 25 題策略已凍結，計入生成等待。首題 live 回答 12 條，8 條接受、4 條因 head 不在 trace 正確拒收，尚未提出研究 source＋head prompt 得到的 ret／進度關係；原題仍跑。不同 prompt／context／回答的效果不能歸因語法本身，離線成功亦不能取代 live 路徑驗證。

**reducer 完整 25 題 LLM 比較已收完。** 下表是同一 initialized fixed-N 分母；另 3 題沿預定 Stock fallback，因此全官方 reachability family 保留 28 題，其他 22 個 property 留在 50 題 inventory。

| 固定 25 題策略 | TRUE | FALSE | UNKNOWN |
|---|---:|---:|---:|
| v4 人工 gate＋修正 fallback | 15 | 5 | 5 |
| v5 原始 LLM SMT-file 候選 | 12 | 5 | 8 |
| v6 回饋修復 LLM | 15 | 5 | 5 |

v6 的 19 筆相同策略重用 v5，6 筆另跑，重用不算獨立確認。sum10／40 自主修復，sum60 有人工概念提示；三題恢復 v4 能力。sum10 在 hard218 且 v1 已解，sum40／60 在 family 額外集合、v1 未解，不能把三題都說成舊無 LLM 已解。v5／v6 對人工 v4 只能衡量取代人工的程度；同政策無初始候選 F0 完整 25 題仍待正式執行，不能拿不同策略的 v1 冒充 F0。

全 family28 的 Stock 為 2 solved，v1 為 11 solved（新增 10／退步 1），v4／v6 為 21 solved（新增 19／退步 0）。v4 同時改 checked gate、預算分配與 UNKNOWN 後的 exact fallback；五個 rangesum 在舊 38 CPU 配額內就找到原題 FALSE，主要差別是舊 UNKNOWN 沒走到該分支。hard218 仍為 5 新增、2 未解、211 未套用，family 額外收益不能灌入共同分母。全部 56 筆新 v4／v5／v6 服務與 phase 收帳通過，生成仍在驗證預算外。

**排序初始化缺口已有原题正例，完整集合結論仍待完成。** 舊 F1 六題 2 TRUE／4 UNKNOWN 使用的 `-wp-rte` 沒涵蓋完整局部初始化；原成功 plan 加上初始化義務後，bubble 101/105、selection 168/178，都是 UNKNOWN。這不是反例，但舊 2 TRUE 不能算成完整原 C 增益。

LLM 已提出 initialized-prefix 關係；pinned WP31 原始碼與實測顯示 scalar nondet 回傳未提供所需初始化效果。既有開關與 scalar contract 未修復；Eva 有界延伸後兩題仍未證完前提，停止同策略加時。最小替代是獨立 SV nondet 模型檔＋既有 inline：允許每次回傳任意該型別值、初始化 local output，不改原 benchmark，不讓普通未初始化讀取變有效。這是明示的 trusted SV 語義模型，不是純註解版。

相同模型下，bubble 的舊 plan 117/121 UNKNOWN；首份原始 LLM repair plan 不改一字即 131/131，含 28 個初始化義務。獨立審查核對原 C／raw response／plan、完整 helper 與 caller census、normalized evidence，重算最終 guard 採 TRUE。五個 int／uint、兩次 nondet 呼叫不得假定相等、普通未初始化控制均符合預期。這是 seeded capability，不能冒充新的正式含生成 600/900 成績。selection 舊 plan 184/194 UNKNOWN，首份 repair 原型別錯誤保持 UNKNOWN，接著讓 LLM 用實際 checker 錯誤修復。

auxiliary consumer 完整 hard218 的有界資格檢查仍為 16 admitted、124 rejected、58 resource UNKNOWN、20 LP64 本版範圍外，無省略列。完整 16 題 F0＋LLM 的 32 筆將用完整初始化設定和新的語義模型；靜態 admitted 不是 proved，16/218 不是永久能力上限。admission 已知 187.43 CPU 及一次中止未知成本均保留，不能當免費線上路由。

**陣列完整 13 題 native 政策 v3 已完成：5 TRUE／8 UNKNOWN。** 三題由轉換直接解出，double／triple 用原 LLM 回答後解出。固定順序實用五份回答、45/45 關係進入 precision，未用 double 第三份或人工補關係；全 13 題共 2443.04 CPU，每題整個服務均在 600 CPU／900 wall 內。原生成 6 calls、12,226 tokens 與未知生成 CPU 在驗證預算外，屬已曝光的 capability／開發政策。v2 strict-cache 路徑失敗保留；v3 是明示 path-only 等價 localhost fixture，production cache 規則不變。

完整 hard218 匯出短探測加全部 56 個適用未決題的 soft30 延伸，共 274 次、3205.97 CPU；合併 218 列為 16 PRECISE／157 UNCHANGED／1 IMPRECISE／44 unresolved。16 已轉換中 15 已解，唯一未解 double 的 native head／context 已實測；44 未決不能當不適用。原 13 題的 8 UNKNOWN 分成 5 早期 MathSAT interpolation error、3 預算耗盡。完整五題 k-induction 替代控制全 UNKNOWN，未再觀察原插值錯誤但沒有新增證明；2998.382 CPU 全保留，首題超預算 0.414 CPU 的原失敗未刪除或重跑。不能把消除插值錯誤等同方法有效。

[PR #288](https://github.com/swear01/cpachecker/pull/288)、[PR #289](https://github.com/swear01/cpachecker/pull/289)、[PR #291](https://github.com/swear01/cpachecker/pull/291) 均已合併。前者修全域界限與端點整數安全，後兩者遇未支援 nested array 或 unresolved identifier 時保留原 CFA，避免 assertion／NPE；不宣稱支援新語義或修好後端。Princess 在避開不相關浮點初始化後仍無原目標的可用結果；MathSAT 反向插值也實際崩潰，尚無 verified workaround。原正式 runtime 未換版。

主比較未完成的 664 筆已於 03:58 UTC 在 Cthulhu 啟動，四 workers，原 row 順序／來源／property／model 未變。全 678 parent rows 的 226 原題、453 個來源／YAML／property 雜湊與實際已收設定獨立稽核通過。Athena 原因未明 reboot 後不排新正式工作；Valkyrie 研究服務已釋放，但外部 P-core load 仍拒絕正式啟動。另評估同級硬體 mazu 的明確 prospective placement，仍須完整前後 gate 與互斥鎖，F0 優先，排序 32 筆次之，不改 running freeze。

新獨立證據位於共同 report：`issue287-native-targets-independent-audit.json`、`issue287-llm-complete-independent-audit.json`、`issue282-nondet-model-review.json`、`issue281-kinduction-five-independent-audit.json`、`issue281-v7-launch-independent-audit.json`；各路線完整原始資料與成本另見其 report。全 hard218 配對、新解／退步確認、live 原生全 25 題與完整初始化全 16 題仍未完成。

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
