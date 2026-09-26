# 三條表示／證明路線的實測結果

這是第一輪實測紀錄，**不是三條路線的完成結論**。使用者已要求[持續研究與完整集合驗收](Three-Route-Fullset)，目前三路 goal 均 active。

2026-09-26。使用者授權執行 #281，並由 GPT-6 Astra 平行研究 #282／#287。HAPI fresh Codex spawn 因缺 thread binding 失敗，實際以內建 Astra collaboration agents 完成平行研究；沒有宣稱成功建立 HAPI 子 sessions。

| 路線 | 原題結果 | 歸因與界限 |
|---|---|---|
| [#281 pair-symmetr2](https://github.com/swear01/cpachecker/issues/281) | N=100000、ILP32，600CPU配對兩次stock未證明／修補後array abstraction TRUE | 全域邊界辨識＋現成索引對齊；沒有新 LLM predicate 增益 |
| [#282 bubble-sort](https://github.com/swear01/cpachecker/issues/282) | 原 C 只加 ACSL 註解，Frama-C WP 人工 reference 84/84×2；模型局部補題亦84/84×2 | auxiliary 原題 partial-correctness proof；CPAchecker仍UNKNOWN，模型沒有自主發現完整方案 |
| [#287 avg10-2](https://github.com/swear01/cpachecker/issues/287) | 原 `.i` INTEGER BMC保留cast UF，TRUE並重現；原C overflow／range接合通過 | 現成算術表示可用；精確BV/CBMC仍timeout，沒有LLM新增解題 |

三者的有效範圍不同，不能相加成「LLM多解三題」，也不是正式population/timing比較。[#280](https://github.com/swear01/cpachecker/issues/280)繼續分路線追蹤，跨題可重複收益仍屬[#182](https://github.com/swear01/cpachecker/issues/182)。

## #281：先通過入口，再測是否需要量詞

同一 e76bd0dc runtime重查：原題3 arrays／0 eligible loops／UNCHANGED，literal N=100000診斷3 loops／PRECISE。最小修補在整份CFA證明global無其他寫入，並拒絕addressed、volatile及未知返回呼叫，才利用initializer及型別轉換解析loop bound。原有a/b/c index guards已能把同位置的值接過三個phase。

獨立審查在v1找到真正的false TRUE：`N=INT_MIN`，本應零次的`i<N` loop因`N-1`在int中wrap而被執行。已停止v1，保留錯誤及研究者中止的重複；v2把修正放在共用ConstantComparison，以BigInteger做±1並檢查comparison/index值域，避免超界C literal。INT_MIN與INT_MAX的B0/B1反例現在全FALSE。mutable-global控制保持UNCHANGED/FALSE，zero/equality控制亦FALSE。

原題assert從i=1開始，N與assumes不變；任一合法error位置j可選三個witness indices都等於j重現，並非把不一致路徑全刪掉後空洞證TRUE。原bounds保證差值在[1,199998]，没有signed subtraction overflow。v2原題消除三個loop，現有loop-head schema無合法注入點；R/L不適用，沒有為了使用LLM再造loop。

[PR #288](https://github.com/swear01/cpachecker/pull/288) 修改兩處production Java邏輯、回歸測試及notes。11 tests、format、Checkstyle通過；`ant all-checks`仍為與未改base逐檔逐行相同的14個strictECJ錯誤。研究runtime保留warnings建置，不宣稱canonical全綠。600CPU配對兩次均通過證據查核；PR已開啟；審查與合併狀態以PR即時紀錄為準。

## #282：原 assertion 的 y loop 就能完成距離歸納

guarded last-pass前綴是 `swapped==0 ==> forall k:1<=k<i ==> a[k-1]<=a[k]`。排序出口得到相鄰有序後，在原y loop用 `a[x]<=a[y-1]` 接到每個原assert；不需另寫ghost induction loop或假設all-pairs lemma。

Frama-C31／Alt-Ergo2.5.4使用原C frontend生成VC；移除ACSL註解後C tokens與原題相同，N=100000、ILP32。人工reference及模型局部repair各84/84兩次；main呼叫assert的precondition和wrapper呼叫error的precondition都檢查，沒有用requires直接吞掉原性質。no-prefix／no-distance分別卡在預期接合義務；把<=改成<的錯誤控制留下未證義務，這個控制沒有solver FALSE certificate。

模型只補缺少的y關係：`\forall integer k; x <= k < y ==> a[x] <= a[k]`；其餘prefix、bounds、frame、external contracts由人工scaffold提供。兩次完整方案輸出都截斷，不算成功方案。CPA stock／array在120CPU下UNKNOWN，array為UNCHANGED；關閉既有ARG export選項可避開timeout後輸出NPE，不改分析語意。

## #287：固定十項總和可以先用現成整數表示

原題其實是`reducercommutativity/avg10-2.i`，N=10。array abstraction為UNCHANGED／0 arrays／0 loops，第一個限制是把x傳給avg的call/alias eligibility，不能直接說轉換後丟失總和。

最小rotate摘要是 `Sum(x)+temp-x[i]=S`，不是中途`Sum(x)=S`；錯誤摘要的C義務已FALSE。INTEGER BMC保留cast為UF後原題TRUE並重現，ghost整合亦TRUE，去掉ghost原題仍TRUE。原題BV no-overflow、avg原body contract與return range、局部init/exit／算術義務分別檢查；int32十項總和位於int64範圍，除10朝零且結果可放回int32。這是此題的C語意接合，不是所有INTEGER encoding都精確的宣稱。

三次avg呼叫共用loop counter，實測全程最大33；k20不足，k64保留bounding assertions後才完整。精確BV MathSAT/Z3與CBMC仍timeout，VGuide一次注入12個local predicates後仍UNKNOWN。沒有新aggregate engine或production patch。

## 全部成本與證據

本批研究transport共7次Meta Java live calls：#282為3次（1次完整usage1413 tokens，2次unknown），#287為4次（已知15495 tokens，1次unknown）。已知合計16908 tokens，另3次usage未知，不能寫成總用量或零成本；Astra協作session用量不包含於這個研究API帳本。#281沒有研究LLM call。

證據根目錄：`cpachecker-experiments/reports/issue281-execution-20260926/`、`issue282-execution-20260926/`、`issue287-execution-20260926/`。各有REPORT／RESULT、exact argv/hash、全部failure/unknown及成本；#281 `check_evidence.py`、#282 `check_evidence.py`、#287 `check-artifacts.py`可查核既有證據。原始題目與舊#269 slots、#197/#215 holds、Reserved44未更動。
