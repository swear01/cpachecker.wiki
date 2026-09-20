# 研究收斂目標 — 2026-09-21

使用者已明確接受收斂。這份目標由 #182 管理，Wiki 為研究決策 source of truth。
平台原 goal 仍為 usageLimited；create_goal 拒絕覆寫未完成 goal。原研究目標沒有被假標完成，這份是其當前執行範圍，不宣稱平台自動續跑已恢復。

## 本輪要交付的決策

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
