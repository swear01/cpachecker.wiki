# 突破表示與生成瓶頸：讓 LLM 搜尋可檢查的證明策略

## 目前目標：三條路線追查原因並完成全集比較

使用者已要求三路各設持續 goal，不能在第一輪或單題結案；詳見[完整集合研究驗收](Three-Route-Fullset)。#281、#282、#287 均已恢復執行，以 hard218 與完整相關題族量化 new/lost/wrong/unknown，分開 LLM 與表示／配置貢獻。

## 優先路線 #281：pair-symmetr2 詳細計畫 — 2026-09-26

[詳細研究計畫](Shared-Index-Plan) 先查 global-bound eligibility，再沿用現成索引對齊並測 Stock；只有仍有未解證明與合法注入位置，才進入 20 份 LLM 回答及必要關係對照。舊字面常數診斷已能消除三個迴圈，不能預設需要新增 shared-index 抽象；Stock 自解與 LLM 增量分開記錄。後續已執行三條路線；[實測結果與歸因](Breakthrough-Execution)統一記錄新增verdict、輔助證明、錯誤控制與限制。七條路線分別追蹤於 [#280 總覽](https://github.com/swear01/cpachecker/issues/280)。

2026-09-23。這是研究調查與局部可行性檢查；沒有新的原始 benchmark 解題結果。使用者要求開放、跨越目前 predicate 格式的思考，並已持續授權研究所需 LLM 呼叫。

## 判斷

最值得推進的組合是：**LLM 先提出原程式的證明分解與要保留的關係，再選擇合適的抽象或小型程式轉換，最後才產生 predicates／待證明的 lemmas。** 不先要求所有想法都變成目前 loop-head 的一串 C 表達式。

這是待實驗的方向，不是已證明能增加跨題解題率。現有 JSON＋`c:` 可繼續作其中一種落地方式；只有具體路線需要新資訊時才改輸出契約。暫不建立通用 proof IR 或完整編譯器。

調查基礎：原始 doubled-access、pair-symmetr2、bubble-sort、avg10-2 四份 C 程式；#269/#271/#273/#278 現有證據；9 項主要文獻／專案資料；20 次 production Java transport 的研究呼叫；5 個獨立 SMT 局部檢查及有限反例檢查。LLM 觀點經人工源碼／邏輯核對，不能當成獨立驗證者投票。

## 路線一：由欲證性質決定「要追蹤什麼」

從 `forall k` 直接匯入失敗，不代表只能等待量詞支援。陣列到 scalar 的抽象可以透過任意、固定的索引表達範圍性質；兩個索引還能描述位置間的關係。[Monniaux–Alberti 2015](https://arxiv.org/html/1506.04161v1)

對 `array_init_pair_symmetr2`，值得檢查的表示是固定任意 `k`，同時保留 `a[k]、b[k]、c[k]`，以及 `k<i`、`k==i` 等階段關係。初始化後要保留數值上下界和 `a[k]>b[k]`；差值階段建立 `c[k]=a[k]-b[k]`，才能接到正數性質。不能只保留 `c[i]>0` 並希望它自行概括所有已處理位置。

具體轉換義務：寫入 `a[i]=v` 時，`i==k` 更新所追蹤值；否則保持。讀取未追蹤的位置可以保守地取不確定值；`i==k` 的讀取必須回到相同 tracked value。多次讀寫、別名、原始 C 型別及索引合法性均需保留。若原程式在合法的 `j` 觸發 assertion，選 `k=j` 必須能在抽象程式重現錯誤；由此才有「抽象安全 ⇒ 原程式安全」。抽象 FALSE 不自動代表原程式錯誤。

**尚未證實的部分：** 原始 pair-symmetr2 在現成抽象下是否真的因跨陣列關聯丟失而失敗。原始 `N` 是 global，最近修補只支援特定 local constant bounds；eligibility 可能先擋住轉換。現成轉換也可能透過 loop/index constraints 保留相關性，不能看到 per-array index 變數就宣稱根因已找到。

最小實驗：先查原始來源在最新 runtime 的 eligibility／匯出關係，再比較相同表示下的 no-LLM、人工 reference、LLM 方案。只有已證明需要時才補共同索引或多索引表示。新控制不得改小原始 N 後冒充新解題。

## 路線二：從終點反推小命題，降低整題證明難度

對這份 bubble-sort，目標只有「若走到 assertion，任意 x<y 皆有 a[x]<=a[y]」。不需要額外證明排序會終止，或元素 multiset 不变。可以嘗試：

1. 最後一輪完整掃描沒有交換 ⇒ 每一對相鄰元素有序。
2. 所有相鄰元素有序 ⇒ 任意 x<y 有序。

內層 loop head 的具體候選是：

```text
1 <= i <= N
swapped == 0  =>  forall k: 1 <= k < i => a[k-1] <= a[k]
```

初始化 `i=1` 時前綴為空。未交換且旗標仍為 0 時，陣列不變、舊前綴保持，當前比較補上一對；有交換時設成 1，條件式的前件不成立。到 `i=N` 且 `swapped=0`，便得到全陣列相鄰有序。第二個命題還需要對距離的歸納／已驗證的全域 order lemma；單次三值 transitivity 的 UNSAT 不是完整量化陣列證明。

這比「完整描述 bubble-sort 每輪進度」更貼近目標，也提供明確的局部反饋：初始化失敗、保持失敗、跨階段連接不足，或者 lemma 本身正確但仍不足以證明目標。Lemur 的子目標架構、Quokka 的 lemma-validity／conditional-target 雙檢查、LORIS 的局部推理錯誤回饋與此相關；InvWeaver 進一步研究多迴圈依賴，但本輪只核對其摘要。[Lemur](https://arxiv.org/html/2310.04870v2)、[Quokka v4](https://arxiv.org/html/2509.21629v4)、[LORIS](https://arxiv.org/html/2605.17914v1)、[InvWeaver](https://arxiv.org/abs/2607.05478)

兩條使用路徑必須分清：任意 precision predicate 不需先證明為真，因為它只是狀態區分；若將 lemma 當 assumption，則必須先證明它在原程式成立，再證明它足以幫助目標。不得把 Houdini 的 invariant 過濾直接套到所有 precision splits；`i==k` 即使非 invariant 仍可能重要。

## 路線三：讓 LLM 搜尋完整方案與修復具體失敗

每次探索的單位是「語意關係＋依賴位置＋表示／轉換選擇＋落地方式」，不只是很多互不相干的 atoms。先允許數學關係、前綴／後綴、階段 contracts、守恆量與 case split；之後再以可檢查的方式落地。

同題可探索數十個不同方案，例如 fixed witness、對齊陣列 tuple、最後一輪掃描、loop fusion、aggregate summary；先去除語意上重複的策略，再把 LLM 用在具體失敗義務上。反例可以是初始化不成立、某個更新破壞關係、缺少 signed bounds、寫入不保持追蹤值，或最後推不出 assertion。timeout 保持 unknown，不當成關係為假的標籤。

不要把所有方案的 predicates 直接 union：不同方案可能互相依賴，也可能增加驗證負擔。以完整方案實際驗證，成功後才做群組移除與精簡。記錄首次證明所需的全部模型／checker／solver 成本，包括沒被選中的方案。Quokka 的 best-of-N 在其資料上有效，但不能拿其最適 N 或速度數字套用本專案。[Quokka v4](https://arxiv.org/html/2509.21629v4)

## 更大跨度的替代路線

| 路線 | 可能突破什麼 | 先做的鑑別實驗／主要負擔 |
|---|---|---|
| 經驗證的 loop fusion／slicing／tiling | 把跨三段的關係變成單次局部運算，減少需合成的摘要 | pair-symmetr2 保留原 bounds、非確定輸入與 assertion 下界，證明依賴／不干涉／覆蓋；原始錯誤必须映射到轉換錯誤。不能只因新程式 TRUE 就宣稱原題解出 |
| Auxiliary deductive／CHC backend | 直接處理 loop contracts 或歸納關係，绕開 MathSAT precision importer | 選一個卡住的 lemma，使用可信 C frontend／現有 VC 產生路徑測試；LLM 自寫 SMT 得到 UNSAT，不證明它忠實編碼原始 C |
| Full-program induction／difference program | 改以 N→N+1 的整體差異證明，避開逐 loop 找 quantified invariant | 規則性 array family 才先試；必須驗證 difference program 與歸納接合，small-N 成功不提供 cutoff |
| Aggregate／relational proof | 對 reducer 追蹤整體守恆量，避免逐格記憶所有內容 | avg10-2 的 N=10，10 個 int32 的總和不會超過 int64；swap／rotate 保總和，再導出相同平均。仍須核對原始 load/store、promotion、除法與返回 int 的範圍 |

Tiling 文獻說明如何以覆蓋與局部義務處理陣列；full-program induction 有適用限制，例如 difference program 不易處理某些副作用或依賴 N 的分支。ConVer 的 contract 分解很相關，但其文中明確指出 ESBMC contract 機制不能表達某些 quantified array properties；不能把它當成可直接解決本題的現成開關。CPAchecker 也有 loop-abstraction 研究實作，公開頁指定研究 branch，不能假定已在目前 main 可用。[Tiling](https://arxiv.org/abs/1707.03555)、[Full-program induction](https://arxiv.org/html/2209.12456v1)、[ConVer](https://arxiv.org/html/2605.27051v1)、[CPAchecker loop abstraction](https://www.sosy-lab.org/research/loop-abstraction/)

## 本輪實際檢查與被否決的想法

`python3 check_ideas.py` 可重跑：Z3 4.15.4 的五個 QF_BV/array 局部義務，以及 stdlib 有限枚舉。

- 原始 -100000<a,b<100000 且 a>b ⇒ BV32 的 1<=a-b<=199998：否定式 UNSAT。移除上下界，a>b 但 wrapped subtraction 非正數：SAT。因此不可遺漏 overflow 前提。
- signed <= 的三值傳遞性：否定式 UNSAT。固定 cell 的 store-transfer、使用舊值的 sequential swap transfer：否定式各 UNSAT。這些只證明所寫的局部公式，尚未建立原始 C→完整轉換證書。
- 長度 1..6、值域 {-1,0,1} 共 1092 個陣列、4923 個 inner steps，檢查 guarded last-pass prefix。全部通過；有限檢查不冒充任意 N 的機器證明。
- `[1,2,0]` 交換最後一對後為 `[1,0,2]`：未帶 swapped 條件的有序前綴不成立。
- `a=[2,4], b=[1,3]` 每個同索引皆 a[k]>b[k]，但 a[0]<=b[1]：不同 index 的值不可直接混成同格關係。
- `assert(i!=4)` 在 N<=4 通過、N=5 失敗：縮小 N 只能用來找反例，不能代替原題證明。

LLM 提案中還出現「62 個 predicates 的單次解法」、「solver visited 後 timeout 證明 backend 是主因」、「兩個 timeout 表示該關係無用」、「加一個 sorted ghost 就免除證明」等錯誤，本報告皆不採用。62 是七次執行的 membership 總數；第一份成功回答只有 10 個候選。Lemmas 的依賴不得循环自證；來自抽象狀態的反例也不能冒充原程式可達反例。

## 下一輪最有判別力的設計

先做兩個深度案例：pair-symmetr2 的同索引／跨階段關係，sorting 的 guarded last-pass＋order lemma；doubled-access 作已知正對照，avg10-2 作非同類表示的探索對照。

第一步建立 exact-source 的轉換／lemma 檢查義務，確定 reference 是否可行。若 reference 根本不能落地，就繼續研究表示；若 reference 可解而多份 LLM 方案不行，再集中生成。reference 是診斷，不計為新模型能力，也不要求全體題目先有 oracle。

接著用 2×2 分離因素：

| | 直接產生候選 | 先提出證明方案＋局部失敗修復 |
|---|---|---|
| 原有表示 | 現況控制 | 檢驗改變生成方式是否足夠 |
| 事前固定且通過資格的新表示／分解 | 檢驗單獨改表示的效果 | 檢驗兩者是否互補 |

給每格同樣的整體驗證資源，統計 transformation validation、lemma validity、target checks 的全部耗用；generation 比較可採相同 calls/token ceilings 或明示另一條資源軸，不能悄悄讓某格多跑 solver。具體 draws 與時間在可執行 protocol 裡依問題決定，數十次策略探索是合理起點，沒有沿用 3 次限制。先區分探索／正式對照，不能看完結果再把同一批探索假裝成盲測。輸出所有失敗／unknown、首次正確 proof 的累積成本與關係移除對照。

這輪已交付研究路線、數學義務與局部檢查；上述新端到端矩陣尚未執行。沒有新原題 TRUE、沒有 solver swap、沒有更改 production defaults，#269 原 slots 與既有 correctness holds 保留。

## 研究呼叫與限制

20 次請求全部經 production Java client，模型 muse-spark-1.2-contributor。前 8 次自由文字要求與 client 固定 response_format 衝突，只得到候選／空列表，因此不適合作研究回答；這是本輪介面選擇失誤，未算模型能力失敗。後 12 次使用同一 schema 的任意文字欄位承載 memo、開啟 high reasoning，且永不注入 verifier。

後 12 次中 4 份為完整 JSON memo、8 份不完整，原內容與缺失照留，只把可讀片段當未驗證構想，沒有補尾或冒充完整回答。原 receipt 的 COMPLETE 只表示 client call 返回與 HTTP accounting 通過；`ACCOUNTING.json` 另外分類內容完整性。20 次中 12 份有 usage，observed-only 共 **53,437 tokens**，另 8 份 usage unknown；不能聲稱這就是總用量，也沒有美元價格估算。沒有資料足以斷言截斷一定由 output cap 或 provider timeout 造成。

所有 request／response、prompt、client logs、來源 hash、研究 harness、獨立 checker 在此目錄保存。這不是 20 次 benchmark draws，也不是多個獨立模型的一致性證據。
