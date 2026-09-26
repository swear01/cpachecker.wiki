# #281 詳細研究計畫：先讓原題進入現成陣列抽象，再測必要關係的解題價值

更新：2026-09-26。追蹤：[issue #281](https://github.com/swear01/cpachecker/issues/281)；路線總覽：[#280](https://github.com/swear01/cpachecker/issues/280)。以下保留事前計畫；後續執行與負例修正見[實測結果](Breakthrough-Execution)。

## 選擇理由與核心問題

優先選 pair-symmetr2，因為必要關係短、原始程式只有三個依序執行的迴圈，而且已有現成陣列抽象與可重用的診斷。排序路線還需要「相鄰有序 ⇒ 任意兩點有序」的歸納接合；新後端與程式轉換則多一層信任與整合成本。因此本路線最有機會用小幅修改取得可判定的原題結果。這是研究優先序判斷，尚非成功保證。

要依序回答三個問題：

1. 原題是否只因全域邊界 `N` 未被辨識，無法使用已有的陣列轉換？
2. 進入轉換後，同索引與跨階段關係是否已足夠，還需要補哪些資訊？
3. 在仍有證明需求及合法注入位置的情況下，LLM 能否提出真正改變解題結果的關係？

**最短可行路徑是「支援經確認不變的 global bound → 沿用現成索引對齊 → 測 Stock」。不預設要新增 shared-index abstraction。** 若 Stock 已能解，記為表示改善；不能把它算成 LLM 貢獻，也不刻意削弱 Stock 來製造需求。

## 已核對的依據

原題 `array-cav19/array_init_pair_symmetr2.c`：global `int N=100000`，三個區域陣列。第一段產生有界的 `x>y` 並寫入 a/b；第二段寫入 `c[i]=a[i]-b[i]`；第三段從 **i=1** 開始檢查 `c[i]>0`。YAML 指定 ILP32、unreach-call 為 true；不混入 coverage property。

| 項目 | 已知結果 | 可支持的判斷 |
|---|---|---|
| 9/22 舊 runtime 的原題 probe | 3 eligible arrays、0 eligible loops、UNCHANGED | 當時沒進入迴圈轉換 |
| 同批字面常數診斷版本 | 3 arrays／3 loops 被轉換、PRECISE、0 remaining loops | 現成轉換在此診斷版本上可能已足夠 |
| 舊匯出程式 | 初始化與差值階段已有各 array index 等於 loop index 的條件 | 不能只因三個 index 變數分開，就斷言關聯丟失 |
| 目前 main 的 `TransformableLoop.forLoop` | 建立常數環境時明確略過 global declaration | global-bound 限制仍在原始碼；需同 runtime probe 確認實際 CFA 路徑 |

舊 probe 使用 `runtime-4a6d353068`，不是目前 main，也沒有原題安全 verdict。字面常數版本是診斷控制，不算修改前原題的成功。當前 source base 為 `e76bd0dcf7bb25e605a75fa989a0c365c5fd0f05`；程式、task YAML、property 與舊證據 hash 已存入 `SOURCE-AUDIT.json`。

程式依據：[global 排除條件](https://github.com/swear01/cpachecker/blob/e76bd0dcf7bb25e605a75fa989a0c365c5fd0f05/src/org/sosy_lab/cpachecker/util/arrayabstraction/TransformableLoop.java#L277)、[現成索引對齊](https://github.com/swear01/cpachecker/blob/e76bd0dcf7bb25e605a75fa989a0c365c5fd0f05/src/org/sosy_lab/cpachecker/util/arrayabstraction/ArrayAbstraction.java#L184)、[PRECISE／IMPRECISE 選擇](https://github.com/swear01/cpachecker/blob/e76bd0dcf7bb25e605a75fa989a0c365c5fd0f05/src/org/sosy_lab/cpachecker/core/algorithm/ArrayAbstractionAlgorithm.java#L130)。

## 階段 0：同版本重查第一個阻礙

在獨立 worktree 建立乾淨 runtime，重用已存在的 `ArrayRouteProbe.java`，輸出到本計畫的新子目錄，不改舊 probe／cache。檢查三個輸入：原題、保留 N=100000 的既有字面常數診斷版本、#278 doubled-access 正控制。

收集每個 loop 的條件與 reaching definitions、eligible arrays／loops、轉換 status、實際選用哪份 CFA、剩餘 loops、array index／value 名稱、匯出 C 與重解析後 scope／節點對應。PRECISE 是工具的分類，仍需核對此次改動的正確性；匯出成功也不等於 delegate 實際使用它。

判定：原題若已能轉換，跳過 global-bound 修補；若因 global N 被拒絕，進階段 1；若是別的 guard，先給出該 guard 的最小重現，不把所有失敗塞進「需要量詞」。

產物：`diagnosis/` 下保存 probe、argv、來源／runtime hash、原始 log、`array-route.json` 及匯出 C。probe 採 60 CPU 秒／120 wall 秒／2 GiB Java heap 上限。這是資格檢查，不作速度宣稱。

## 階段 1：只修已確認的 eligibility 缺口

若 global bound 是實際阻礙，先找既有 reaching-definition／def-use 能力。候選最小支援是：可解析的整數 initializer、正確型別轉換、非 volatile、沒有可達的後續寫入或 address escape，而且呼叫的副作用在目前 CPAchecker 語意下可被確認。

**不能只刪掉 `declaration.isGlobal()`。** 全域值可能在另一個函式、迴圈前或透過指標被改寫；無法證明不變就保留拒絕。`__VERIFIER_nondet_int`／abort 等呼叫須依現成模型處理，不自行假定所有外部函式都無副作用。

最小回歸集合需有：原題可辨識；global 在迴圈前／迴圈中被寫入時不誤用舊常數；別名寫入、volatile、未能證明安全的呼叫保持保守；有型別轉換的 initializer 按 C 語意解讀；#279 的 local-bound 正例繼續成立。實作沿用既有測試方式，完成後重新執行階段 0，不建立通用常數傳播框架。

此階段保持原始 benchmark 不變。手工把 `N` 改成 literal 只能定位問題，不能拿來替代原題驗收。

## 階段 2：確認關係與錯誤保留

數學 reference 用於診斷及檢查，不放進宣稱為模型自行發現的 prompt。

| 原程式位置 | 必須能保留的關係 |
|---|---|
| 初始化 loop 已處理前綴 | 對 0≤k<i，`-100000 < b[k] < a[k] < 100000` |
| 差值 loop | a/b 關係仍成立；對已處理前綴，`c[k]=a[k]-b[k]`，所以 `1≤c[k]≤199998` |
| assertion loop | 對原始檢查範圍 1≤k<N，c[k]>0；保留 i 的界線 |

若現成轉換已把三個迴圈消除，就檢查相應 phase boundary 的純量關係，不硬套前綴 loop invariant。尤其要確認 a/b/c 的 index 在需要比較時指向同一位置，abort／skip 路徑沒有把所有可能的 assertion 錯誤刪掉。

若確實缺少同索引關係，才考慮共享固定 k 的最小補強。需建立原始錯誤位置 j 可由 k=j 的抽象執行重現的對應；追蹤 cell 的 store／read、一致性、範圍與 C 整數語意均屬義務。相關方法已有[陣列純量化研究](https://arxiv.org/html/1506.04161v1)，但論文不直接替本次 C 實作背書。

輔助檢查至少包含已知安全原題，以及兩個保留有定義 C 行為的錯誤控制：令某個合法檢查位置的 c 為 0；將 `x>y` 放寬為允許相等，使 c=0 可達。另設可變 global N 控制，檢查不當 constant folding。它們只用於暴露不健全轉換，不算 benchmark 新題。局部 SMT 或有限測試補充上述對應，不能取代完整論證；找不到可信對應時停止安全性宣稱。

## 階段 3：先測表示是否已足夠，再決定 LLM 實驗

所有 verdict 都以原始來源與相同 property／ILP32 為根。使用同一份修補後 runtime 切換原有設定，避免把額外不相關修補混入對照。

| Arm | 設定與用途 |
|---|---|
| B0 | Stock PredicateCPA、array abstraction 關閉；目前原題 baseline |
| B1 | Stock 加已通過檢查的 array abstraction，沒有 LLM；測表示本身 |
| R | B1 同一表示與合法位置，加人工 reference；只診斷可用性 |
| L | 與 B1 相同，但使用完整、未經人工修改的 LLM 回答 |

先執行 B0／B1。若 B1 已 TRUE，做同資源重跑並驗證原題接合，記為表示改善；沒有必要為這一題啟動大批生成。若轉換後沒有 loop head，記 `NO_ELIGIBLE_INJECTION_SITE`，不把空候選算模型失敗，也不另造迴圈來迎合 schema。R 的非 loop-head 診斷成功仍不能冒充 production L 的成功；位置契約的改變需另記清楚。

若 B1 未解、仍有合法注入位置，測 R：R 可解則進入 L；R 不能表示或義務不成立就回到階段 2；R timeout 只表示在該資源下未知，檢查具體失敗後才改假說，不能宣稱已找到 solver 能力上限。原題若沒有 LLM 的增量空間，這條路線仍可交付表示成果，後續由 #282／#283 接續另一個有明確需求的實驗。

首輪每 arm 60 CPU／90 wall 秒、2 GiB Java heap，記錄並另設 4 GiB 程序／cgroup memory ceiling。用於 capability／mechanism 診斷；所有上限需由 launcher 實際強制並記錄。最終選定方案的 B0／B1／R／L（適用者）再以 600 CPU／900 wall 秒、相同記憶體上限各重跑 2 次。60 秒結果不與舊 600 秒結果混成 matched pair。

若是 boundary timeout 或負載不對稱，以同條件重新安排整個受影響的配對並保留原紀錄；native crash、來源不符或 checker 不健全則停止相應路線的新 starts，先處理原因。

## 階段 4：有可測增量時，做足夠的 LLM 嘗試

本 issue 先固定一種生成方式，回答「關係能否被模型提出並用來解題」。完整策略搜尋與 feedback 優劣的 2×2 由 #283 負責，避免同時改太多因素。

起始批次規劃 **20 份新回答**，同一公開原始來源、轉換後程式、合法 head／變數表與無答案提示。保留 production `loop-head-candidate-v1`＋`c:` 路徑，不提供人工 reference、已成功候選或 outcome label。轉換資訊是本方法明示提供的上下文；所得結果不宣稱與歷史未提供轉換資訊的 prompt 為單因素比較。

沿用 production Java transport、Meta／`muse-spark-1.2-contributor`；本研究擬採 high reasoning、每請求 8192 completion-token ceiling，取代舊比較的 minimal／1024 設定。新設定先做 request dry-run，確認 wire 內容、候選數上限與 parser 相符，再寫入本批次 manifest；不改全域 production defaults。這是本研究的新條件，不能回填舊 packet。若一次回答截斷，不補尾或手改；修正條件後另立批次。

20 份回答依序各驗證一次，包括 empty／malformed／rejected；不只跑看起來合理的答案。沒有自動 repair 或補抽取代失敗，所有額外 transport 嘗試都另列與核帳。20 是第一批研究單位，不是使用者用量上限；結果若支持不同的可檢驗假說，可另記下一批直接執行，不逐批要求費用許可，也不偷偷延長同一份凍結比較。

報告每份的生成完整性、語意關係、parse／scope／placement、actual precision membership、verdict 與完整成本。若有成功，事前約定選**最低編號成功回答**作必要性分析，不挑最快者：完整回答、empty、移除同索引／跨階段關係、移除數值 bounds 類 predicates，各以 600 CPU 秒重跑 2 次。移除的是注入的 predicates，原程式的 assume 與安全性前提保持不變；同義關係須一起歸類，不能只刪一個字串。

有關係移除後的 timeout 僅支持該組關係在指定設定與資源下的作用，不宣稱數學上唯一必要。20 次同題 draw 不等於 20 道新題，也不支持 population gain。

## 執行準備、紀錄與交付

本計畫的決策順序、arm、起始批次與資源已具體化；實際 jar hash、host、CFA heads 與新配置 hash 要由階段 0 產生，不能預填虛構值。每批啟動前在 #281 寫入 exact argv、完整 resolved config／spec hash、來源 hash、模型設定、輸出位置及停止條件。這是可重現性紀錄，不是新增人工批准關卡。

程式修改採獨立 worktree／PR。正式比較依既有 protocol 使用 idle-ready 三機 pool、load check 與 `taskset -c 0,2,4,6,8,10,12,14`；不得在 dirty main 上 build，或重用其他工作正在執行的 runtime。初期定位屬 capability／mechanism，時間僅描述；不宣稱精確加速。#269 已停止 slots、#197／#215 holds 與 Reserved44 不動。

沿用已有 `ArrayRouteProbe`、Java client、replay／precision readback 與實驗紀錄格式，僅補本題確實缺少的檢查。每筆至少能追到 source／runtime／config、模型原回答、candidate 接受與使用、verdict、CPU／wall／memory、load、全部 usage 和排除理由。新研究根目錄為 `reports/issue281-shared-index-plan-20260925/`；舊證據保持不變。

最終交付四件事：

1. 原題第一個阻礙的重現與最小修補，或說明現成能力已足夠。
2. 原程式到轉換／reference 的可檢查關係，以及錯誤控制結果。
3. B0／B1／R／L 適用部分的 matched results；清楚區分表示改善和 LLM 增量。
4. 有收益時的重複與關係移除證據；無收益時的完整負結果／unknown 及下一個具體假說。

本 issue 不以文件完成、候選接受率或局部 SMT 成功結案。只有上述研究交付完成，才判斷是否已有原題新解題，以及是否值得推進到其他題族。
