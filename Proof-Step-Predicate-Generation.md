# 實際驗證步驟驅動的 predicate 生成

追蹤：[issue #296](https://github.com/swear01/cpachecker/issues/296)。2026-09-28：主 Goal active。proof-step 已實作並確認送進 LLM；pilot-b 因基線語意缺漏停止；轉換缺口已修復，pilot-c 因主機重開機中斷，已在 Cthulhu 以合併版重新凍結 pilot-d，尚無有效的新增解題證據。

目標是讓 LLM 依據當次 ARG/CFA 的真實步驟，提出現有 native-C consumer 能使用的 predicates。完成最小修補與跨題型比較；無改善則診斷原因，有改善則凍結方法測完整 hard218，核實新增、退步與完整成本。

## 為何做這次實驗

既有 native25 × 3 arms 的151份完成呼叫，structured context均將branch conditions、SSA values、assignments標為unavailable；source仍可能包含相關資訊。relation summary逐式截為280字元，可能切掉SMT let的主體。這證明資訊完整性有缺口，尚未證明它造成哪一題失敗。

EVERY的1683次head bindings中，795次重複先前同題同arm的head加候選文字（僅規範化空白）。47.2%不是語意冗餘率，也不是可省token比例。回饋中的native_delta在LLM注入前計算，不能據此歸因LLM收益。

已有多輪、最近4輪history/outcome、source slicing、precision累積与native-C consumer。首版只補實際proof-step context，保持JSON、consumer與scheduler相同；不新增量詞引擎或lemma框架。候選只供PRECISION_ONLY，不變成未證assume，也不因非inductive就刪除。

#247／PR #251做的是minimal profile的一條scope提示與預備panel，未測live效果。本題沿用成果，新增實際ARGPath邊及完整項目，不重做同一提示。#152 retired，舊停止格與holds維持原狀。

## 對照邊界

舊25題的LLM只介入no-overflow gate，後段接integer與exact BMC。這個reducer配置不能直接當其餘211題的通用基線。

跨題型主實驗採原題直接predicate CEGAR，使用同一runtime、solver、source/property/machine model和非LLM配置：F0停用LLM；Existing使用現行EVERY；StepContext只增加新的context。舊25的overflow pipeline只另列少量mechanism controls。第一輪已凍結14題跨題型主實驗及4題原生控制，各3 arms。修正基線與 runner 後已以 pilot-d 重新凍結，保留原抽樣與失敗紀錄。

研究模型設定沿既有EVERY：Meta／muse-spark-1.2-contributor、Java transport、thinking high、16384 completion tokens、單樣本、16 predicates。這明示覆寫舊通用minimal／1024預設，兩個LLM arms必須一致。每題共用600 CPU／900 wall，生成、轉換、驗證與fallback均計入；provider CPU不可知，缺失usage不記零。

## 資料與驗收

hard218與舊native25交集7題，剩餘211題尚未測此方法，不能稱為不適用。主session已獨立核對全部218題的task/source hashes、原始YAML輸入、property、expected verdict與machine model；全數一致。抽樣須涵蓋主要題型、true／false與程式大小；原25及新pilot均屬development，其餘僅稱未用於本次調整。

原題correct、NEW、LOST、WRONG、UNKNOWN、INVALID、coverage與完整成本是主指標。接受／注入數或no-overflow TRUE不等於原題多解。新增／退步各做預先指定2次fresh matched確認，並以固定回答replay核對consumer；不追抽到成功。有限消融移除相關transition或使用等容量真實無關區段，不捏造edge。

沒有新增時，檢查完整context是否抵達模型、生成關係是否可消費、refinement是否改變、後端證明能力與等待成本；以具體證據做最小followup。任何負面結論都限於已測配置、題群與budget。有改善後凍結方法跑完整hard218，保留全部分母、holds與失敗，確認所有NEW／LOST。

## 第一輪結果與修補（2026-09-28）

[PR #297](https://github.com/swear01/cpachecker/pull/297) 補入實際 ARG 路徑上的分支條件、taken 值及完整賦值，保留原順序，最多16,000字元的完整 JSON 項目；省略數與仍不可得的 SSA 明列。pilot-b 第一對相同 prefix 的實際 prompt 中，Existing 有0筆 proof steps，Step 有56筆，141筆被省略，陣列恰為16,000字元。這只證明資訊送達，不能當作解題收益。

pilot-a 在 Valkyrie 因正式負載檢查未通過而未啟動任何題目；既有他人程序未被修改。pilot-b 移至 Athena 通過 admission，但三個 arms 都將 `forester-heap/sll-token-2` 判成 FALSE（官方預期 TRUE），依停止規則結束。原始收集為3 WRONG、1 CORRECT、4 UNKNOWN、46 UNSTARTED；其中1個 UNKNOWN 實為未處理的候選型別例外，修正彙整分類時需獨立記為 INVALID，不能算成正常解題失敗。兩個執行 claim 均已釋放，無殘留 scoped service。

根因之一是直接 CEGAR 基線漏掉 `cpa.predicate.memoryAllocationsAlwaysSucceed=true`。凍結的2026-07-11語料遵循 [SV-COMP 2026 配置記憶體成功契約](https://sv-comp.sosy-lab.org/2026/rules.php)，本 repo 的 SV-COMP 配置也明設此項。保持原題、ILP32及runtime，以無 LLM 的對照只切換此值：false 重現空指標配置反例；true 消除該反例，但因 MathSAT5 插值失敗仍為 UNKNOWN。這項配置修正不是新增解題。後續三組須共用正確語意，並保留各題 ILP32／LP64。

另一個實際轉換缺口追蹤於 [#298](https://github.com/swear01/cpachecker/issues/298)：有效的 `~state_145` 候選在純運算式解析後，識別字已綁回程式型別，單元運算的結果型別卻仍是 `CProblemType`，使 verifier 直接拋例外。先修正有效運算的型別，再個別拒絕仍無法解析的候選；不以全面捕捉 runtime exception 隱藏失敗。[PR #299](https://github.com/swear01/cpachecker/pull/299) 已合併，依 operand 型別套用 C 整數提升，保留對未解析型別的個別拒收。原題以同樣兩份快取回答重播、沒有新模型呼叫：原本崩潰的候選成功編碼並注入 N582，第二輪 15 個候選全部接受／注入。原題仍跑到診斷 CPU 預算上限，只證明 consumer 修復，沒有新增解題。

## 修正後對照與入口限制

pilot-c 在 Athena 於 2026-09-28 10:39 UTC 通過正式 admission，沿用14題主實驗 × 3組及4題控制 × 3組，共54格，原始 corpus allocation-success 契約已補齊。凍結 runtime-r3 為實驗 revision `479804e7f892d8a79d31fba6df2c8c17318241fe`，jar SHA256 `3f8bdf9a22d8341533fe3fc2037bb870f54956cb8eb9faaf09ba4ed92df6f9e7`；組合版本正常完整 build 及34項focused tests通過。PR #297 後續 review 修改不回寫此 runtime；最後須明列版本差異。

pilot-c 因 Athena 重開機中斷，boot ID 已核對改變。54格完整保留為28格已記錄終態、4格被重啟中斷、22格未啟動；依原驗收規則為25 UNKNOWN、7 INVALID、22 UNSTARTED，不能作完整方法比較。保存的54份已完成模型回答均通過 request／response hash配對，已知 token 下界為1,047,755；中斷中的未保存呼叫與4格完整CPU／wall成本不可知。詳見 [中斷結算](https://github.com/swear01/cpachecker/issues/296#issuecomment-5868980749)。

另有一格 worker 在899.618秒停止，但包含service收尾共900.359秒，已依嚴格900秒上限判INVALID。[#301](https://github.com/swear01/cpachecker/issues/301) 將後續runner改為895秒停止child，預留5秒收尾；最終600 CPU／900 wall檢查不放寬，舊紀錄不重分類。self-check通過，仍待正式wall-bound題目驗證。

pilot-d 已於11:36 UTC在 Cthulhu 通過claim前後各5次負載檢查，開始同樣54格對照。[預先登錄](https://github.com/swear01/cpachecker/issues/296#issuecomment-5869050342) 使用已合併 PR #297／#299 的 `908211d049aff7d56b4ce93a73b4c3aef63effce`，runtime-r4 jar SHA256 `b7741e76a5356fbc86eb332960dd82db2f1b9dfedc32e579b8217a5bb9d2a842`。乾淨完整build、35項focused tests及目標主機的選項載入檢查通過。這版也涵蓋函式呼叫賦值；不把不同版本的c／d執行配成效果對照。批次尚在執行，沒有有效新增解題結論。

[Issue #300](https://github.com/swear01/cpachecker/issues/300) 另追蹤 LLM 入口限制：`shared_mem2`、`hardness_wrappers_wrapper_ap_file-174`、`lunarlander_70_unsafe.c-amalgamation`、`rlim_exit` 的 F0 在任何成功 refinement 之前就插值失敗；目前 LLM hook 排在後面。`sll-token-2`／`sqm` 則先有3／4次成功 refinement，不能歸為同類。現成 source-prior 路徑會拒絕全部 `c:` 候選，因此只開選項不能接上 native-C；後續先核對插值之前的真實 scope／SSA／pointer context 與可重用 consumer，不猜造 context、不注入未證 assume。已完成source／log稽核；目前另由Terra／medium檢查可重用入口及小型無API診斷，不改動pilot-d。#197／#215 holds不變。

## 證據位置與分工

獨立cpachecker-experiments工作區：`reports/predicate-generation-methods-20260928/`保存研究、稽核、主Goal、委派、比較決策與root review；`reports/issue296-proof-step-20260928/`保存實作交付；`reports/issue296-census-20260928/`保存清單與抽樣。

Terra／medium負責最小實作、轉換缺口、入口稽核及focused checks；Sol／low完成offline census，Sol／medium負責重測設定及用量核算。長時間監看改用可核對boot ID的stdlib程式，不使用模型反覆等待。主session核對資料、凍結實驗、admission與結果驗收。最小實作或第一輪測試完成不代表研究Goal完成。
