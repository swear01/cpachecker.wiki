# 實際驗證步驟驅動的 predicate 生成

追蹤：[issue #296](https://github.com/swear01/cpachecker/issues/296)。2026-09-30：hard218 的 216 題已排程三組對照已取得 648 筆完整終止紀錄，另有兩題 hold。195 題 evaluation 中，F0／Existing／Step 分別解出 16／14／15 題；兩題 evaluation 差異各做了兩次 fresh，F0 均再度解出，兩個 LLM 組均未解。已知模型用量為 30,051,392 tokens 下限；主機負載診斷使精確計時結論暫緩。[#303](https://github.com/swear01/cpachecker/issues/303) 追蹤 MathSAT 原生崩潰。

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

hard218與舊native25交集7題；當時剩餘211題不能視為不適用。本次再從中選14題跨題型pilot，197題未用於本次調整（包括既有holds）。主session已獨立核對全部218題的task/source hashes、原始YAML輸入、property、expected verdict與machine model；全數一致。抽樣須涵蓋主要題型、true／false與程式大小；原25及新pilot均屬development，其餘僅稱未用於本次調整。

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

另有一格 worker 在899.618秒停止，但包含service收尾共900.359秒，已依嚴格900秒上限判INVALID。[#301](https://github.com/swear01/cpachecker/issues/301) 將後續runner改為895秒停止child，預留5秒收尾；最終600 CPU／900 wall檢查不放寬，舊紀錄不重分類。self-check與真實wall-bound題目已通過：worker895.049秒、whole-service897.331秒，最終成本與預算驗收通過；[#301已結案](https://github.com/swear01/cpachecker/issues/301#issuecomment-5869595293)。這不是所有收尾必定小於5秒的保證，最終上限仍嚴格檢查。

pilot-d 已於11:36 UTC在 Cthulhu 通過claim前後各5次負載檢查，開始同樣54格對照。[預先登錄](https://github.com/swear01/cpachecker/issues/296#issuecomment-5869050342) 使用已合併 PR #297／#299 的 `908211d049aff7d56b4ce93a73b4c3aef63effce`，runtime-r4 jar SHA256 `b7741e76a5356fbc86eb332960dd82db2f1b9dfedc32e579b8217a5bb9d2a842`。乾淨完整build、35項focused tests及目標主機的選項載入檢查通過。這版也涵蓋函式呼叫賦值；不把不同版本的c／d執行配成效果對照。批次已完成；三題解出差異的獨立確認結果見下。

## Pilot-d 完整結果與後續確認

54 筆全部完成：5 CORRECT、46 UNKNOWN、3 INVALID、0 WRONG。600 CPU／900 wall、source／成本及同 boot 驗收通過；兩個 claims 已釋放。三筆 INVALID 是同題 `Problem103_label42` 在三組皆 Java heap exhaustion，保留分母和成本。

| 題群 | 組別 | 解出 | UNKNOWN | INVALID | 已知完成回答 tokens | CPU 合計秒 | wall 合計秒 |
|---|---|---:|---:|---:|---:|---:|---:|
| 跨題型14題 | F0 | 0 | 13 | 1 | 0 | 3848.470 | 3604.038 |
| 跨題型14題 | EXISTING_EVERY | 1 | 12 | 1 | 868,641 | 2867.435 | 5219.318 |
| 跨題型14題 | STEP_CONTEXT_EVERY | 0 | 13 | 1 | 1,104,657 | 3302.364 | 5853.035 |
| 舊控制4題 | F0 | 0 | 4 | 0 | 0 | 2399.282 | 2340.117 |
| 舊控制4題 | EXISTING_EVERY | 2 | 2 | 0 | 134,647 | 1236.474 | 2080.667 |
| 舊控制4題 | STEP_CONTEXT_EVERY | 2 | 2 | 0 | 125,505 | 1222.689 | 1755.754 |

這是本次凍結 pilot，不是完整 hard218，也不是歷史25題重測。三組共用 runtime-r4／revision `908211d049aff7d56b4ce93a73b4c3aef63effce`、配置與模型；Step 只增加實際步驟資訊。單次生成不能確立收益或退步的因果。

跨題型只有 `token_ring.06.cil-2` 出現差異：F0 UNKNOWN、Existing TRUE、Step UNKNOWN。控制題 `avg10-2`、`sum20-2` 是兩個LLM組皆TRUE、F0 UNKNOWN；其餘控制題皆UNKNOWN。因此 Step 尚無相對 Existing 的新增，且 token_ring 出現一次退步。

完整 NEW/LOST union 為這三題，已[預註冊兩次 fresh 三組對照與五筆成功回答重播](https://github.com/swear01/cpachecker/issues/296#issuecomment-5870807207)，共23筆，2026-09-28 13:27 UTC 在 Cthulhu 通過 claim 前後負載檢查後執行。原始成功回答25份精確固定；不追抽到成功，replay不抹去原始生成成本。

已知成本為138份完成回答、2,233,450 tokens。HTTP紀錄142次開始／138次成功，四次未完成呼叫的完整用量未知，因此token仍為下界。已逐份配對HTTP、payload與round；沒有觀測到provider HTTP／transport／解析錯誤。完整pipeline等待、貨幣成本及provider CPU未知。所有54筆whole-service CPU／wall已保留，包括INVALID。修正統計helper以讀取控制階段的console.log，舊統計檔保留；修正只影響核帳，不影響執行。

四題 `shared_mem2`、`lunarlander_70_unsafe`、hardness wrapper174、`rlim_exit` 在兩個LLM組均零呼叫，先因native interpolation失敗退出。改prompt無法影響這些執行。[#300](https://github.com/swear01/cpachecker/issues/300) 的[PR #302](https://github.com/swear01/cpachecker/pull/302)已合併：僅在真實路徑再次確認UNSAT後重用native-C候選流程，以新precision重新展開；不注入assume。28項focused tests與本機固定回答檢查通過。新版本另行凍結四題正式對照，沒有新增解題，不混入舊版確認。#197／#215 holds維持。

機制紀錄顯示token_ring的Step在43變數allSat呼叫未返回便耗盡CPU；Existing曾完成62變數呼叫。變數數量本身不能解釋差異，待fresh/replay核對。


## 入口修補的正式結果

[#300四題對照已完成](https://github.com/swear01/cpachecker/issues/300#issuecomment-5871238496)：新source `5b44575d8e12a678c1ac878077104b63c1b7e16d`，Athena通過claim前後負載檢查，12筆為11 UNKNOWN、1 INVALID、0 CORRECT、0 WRONG。四題的两個LLM组均实际呼叫；12份完成回答共273,120 tokens，HTTP／payload／round完全配對，無未完成請求或觀測到的provider錯誤。1368個輸入hash、完整成本、預算與同boot驗收通過，兩個claims已釋放。

shared_mem2 的 Existing／Step 增加15／12個新 head bindings，N32／N49 後續 abstraction 也消費了 precision，仍再度插值失敗。一次使用原回答、無新 API 的診斷重播已確認 Existing 的停止原因：第一次完整 CFA 路徑重查為 spurious，bridge 採用15個新 bindings 並重新探索；第二次同一 CFA-node 序列的 hash 完全相同，第一個失敗 guard 是 `repeated_counterexample`，在 feasibility recheck／LLM bridge 之前退出。此例不再只是推測，仍然 UNKNOWN；允許第二輪是否能解出，尚待對照。診斷前兩次因搬移 jar 後 config 相對路徑錯誤而未進入分析，均保留 INVALID。證據：`reports/issue300-guard-diagnostic-20260928/replay-c/RESULT.json`。

lunarlander的Step在MathSAT `msat_all_sat`／4個predicate variables處SIGSEGV，列INVALID，另開[#303](https://github.com/swear01/cpachecker/issues/303)。JVM錯誤檔與兩份原回答已保存；只觀測一次，未確立原因或穩定重現。停止新的live入口實驗，診斷與原版r4確認分開。證據在`reports/issue300-pilot-20260928/closure-athena/`。

## 兩次 fresh 確認與固定回答重播

原版 r4 的原始18筆 fresh 結果全部保留：

| 題目 | 第一次 F0 / Existing / Step | 第二次 F0 / Existing / Step |
|---|---|---|
| token_ring.06.cil-2 | UNKNOWN / TRUE / TRUE | UNKNOWN / UNKNOWN / UNKNOWN |
| avg10-2 | UNKNOWN / TRUE / TRUE | UNKNOWN / TRUE / TRUE |
| sum20-2 | UNKNOWN / TRUE / TRUE | INVALID / TRUE / TRUE |

token_ring 的原成功能在新生成中重現，但兩個 LLM 組都只在其中一次 fresh 確認解出；原 pilot 的 Step 退步也未穩定重現。這些結果不能支持 Step 比 Existing 穩定更好。18筆共56個完成模型回答，已知646,492 tokens；HTTP 開始與成功各56次、無觀測到的provider／transport／解析錯誤。原始F0配置與多階段成本另外保留，缺失用量不任意補零。

第二次 sum20-2 F0 的 raw verdict 是 UNKNOWN，但最後整個 service 使用600.095 CPU秒，超過600秒，正式分類 INVALID。`timing_invalid=false` 不代表 `budget_compliant=true`。新 [#304](https://github.com/swear01/cpachecker/issues/304) 將 prospective runner 的 CPU watchdog 從599.5改598.0秒，最終600CPU／900wall的門檻不變。真正的 worker 包含8個CPU子程序、provenance收尾與receipt，在 Athena／Cthulhu分別得到598.327／598.438 CPU秒，均完成清理。這不回寫或重新分類原超限結果。

sum20 完整三組 correction 已[預先登記](https://github.com/swear01/cpachecker/issues/296#issuecomment-5872377871)。Athena 再度重啟後，原中斷證據保留；另一次三組補測在 Cthulhu 完成並驗收。有效對照僅以這三筆取代失效的第二輪 sum20 配對；原18筆與補測歷史全部保留，不按生成成果選擇。驗收紀錄在 `reports/issue296-sum20-reboot-recovery-20260929/closure/CONFIRMATION-ACCEPTANCE.json`。

五筆原成功回答的固定重播全部再次 TRUE：token_ring Existing、avg10與sum20的Existing／Step。25個cache回答的request／response／raw bytes逐筆匹配，native validation／precision injection均有實際紀錄；新provider呼叫與tokens為0，原生成成本另列。這驗證原回答可消費且能重現證明，不能取代fresh生成的穩定性。首次重播因負載門檻拒絕而零啟動，保留紀錄後以相同registry重新admit；五筆最終CPU／wall均合規。

完整 hard218 清單保留 14 題 42 筆原 pilot 直接 CEGAR 結果、新測 202 題 606 筆，以及兩題六格 hold；完整分母仍為 218 題／654 格。Valkyrie 曾因 CPU8 負載未通過 admission，零題啟動。原 Cthulhu 分區的 303 筆與凍結清單完全一致，沒有多出、缺少或重複。Athena 分區因超過 wall budget 停臂及主機重啟，僅 63 筆終止，整批不納入正式結果；r6、r7 的失效部分執行也各自封存。r8 在 Cthulhu 以同一清單完整重跑 Athena 的 303 筆，303 筆皆啟動並終止，來源、逐列 CPU／wall 成本、預算與同 boot 驗收通過。[驗收與原始證據見 #296](https://github.com/swear01/cpachecker/issues/296#issuecomment-5894329843)。

證據：`reports/issue296-confirmation-20260928/closure-fresh/`、`replay-resume-b/closure/`、`RELEASE-23.json`；後者核對 23 筆同 boot 終態、1,236 項輸入 hash 與兩個 claim 釋放，並明列原超限 INVALID。correction 的原中斷與有效補測分存 `reports/issue296-sum20-infra-correction-20260928/`、`reports/issue296-sum20-reboot-recovery-20260929/`。

## hard218 完整題組結果（2026-09-29）

正式選列為 42 筆原 pilot、303 筆原 Cthulhu、303 筆 r8，共 648 筆，涵蓋 216 題三組；兩題 hold 不啟動。整體有 46 CORRECT、540 UNKNOWN、62 INVALID、0 WRONG。61 筆 INVALID 是 Java heap OOM，另一筆為 F0 `init-3-u` 的 MathSAT 原生崩潰；INVALID 留在分母及已觀測成本中。[完整 harvest 與雜湊見 #296](https://github.com/swear01/cpachecker/issues/296#issuecomment-5894393987)。

| 195 題 evaluation | CORRECT | UNKNOWN | INVALID |
|---|---:|---:|---:|
| F0 | 16 | 158 | 21 |
| Existing | 14 | 162 | 19 |
| Step | 15 | 161 | 19 |

evaluation 的兩題差異都在 `btor2c-lazyMod`：原全題組的 `iprotocol.1` 為 F0／Step 正確、Existing 未解；`iprotocol.6` 為 F0 正確、兩個 LLM 組未解。全數已排程題目還包含 development 的 token_ring 差異，先前兩次 fresh 顯示新生成結果不穩定。

此處的 Step 是直接 CEGAR 方法：在 195 題 evaluation 中，相對 Existing 單次多解 `iprotocol.1` 一題；相對同批 F0 沒有新增解題。[#287 reducer 路線的 hard218 多解三題](Three-Route-Fullset)則來自另一套 overflow-gate／INTEGER pipeline；該路線在 hard218 的 218 題分母中對照 7 題，另 211 題標為該方法未套用。兩組結果各按自己的 F0 與適用範圍解讀。

兩題 evaluation 的[預先登記確認](https://github.com/swear01/cpachecker/issues/296#issuecomment-5894509196)已完成：每題兩次 fresh 都是 F0 正確判 FALSE、Existing 與 Step 均 UNKNOWN。原全題組的 `iprotocol.1` Step 成功沒有重現。四筆固定回答 replay 都按 request key 消費了原始六份回答；三筆在 CPU watchdog 下仍為 UNKNOWN。`iprotocol.1` 的 Step replay 首輪 refinement 與來源逐欄相同，但後續要求來源未記錄的第二份回答，無 live fallback 而中止。因此原回答的第一輪消費已核對，來源最終 FALSE 沒有由 replay 重現。確認新增 11 次完整 HTTP 呼叫、938,770 tokens（prompt 898,115；completion 40,655），replay 沒有新 provider 呼叫。[逐筆結果與限制見 #296](https://github.com/swear01/cpachecker/issues/296#issuecomment-5895145108)。在本次配置、題群與預算內，沒有觀測到可穩定重現的 LLM 新增解題。

正式選列已知模型用量下限為 30,051,392 tokens（prompt 20,850,860；completion 9,200,532）。122 筆 LLM 列用量未完整；1,934 次 HTTP 開始中，1,868 次有終止紀錄、1,861 次成功、66 次未記到終止，另觀測七次解析錯誤。沒有觀測到 provider HTTP 或 transport 錯誤；缺失用量及貨幣成本不填零。Athena、r6、r7 三次失效部分執行另有 9,629,082 已知 tokens 下限，與正式選列分帳。[成本結算見 #296](https://github.com/swear01/cpachecker/issues/296#issuecomment-5886556401)。

兩個 Cthulhu 批次的診斷檔各有 31 個視窗記到其他程序的 CPU 活動且 affinity 允許進入 P-core；保守時間重疊清單分別涵蓋原批次 64 筆、r8 45 筆。這些資料沒有實際執行核心的證明，無法確認每筆遭干擾；也無法證明全程無干擾。依實驗 protocol 的計時要求，CPU／wall 與 PAR-2 先只作描述，不接受精確速度結論；verdict 與已觀測成本仍保留。可重算紀錄為 `reports/issue296-hard218-cthulhu-recovery-r8-20260929/TIMING-VALIDITY.json`。[診斷說明見 #296](https://github.com/swear01/cpachecker/issues/296#issuecomment-5894329843)。

## 證據位置與分工

獨立cpachecker-experiments工作區：`reports/predicate-generation-methods-20260928/`保存研究、稽核、主Goal、委派、比較決策與root review；`reports/issue296-proof-step-20260928/`保存實作交付；`reports/issue296-census-20260928/`保存清單與抽樣。

Terra／medium負責proof-step與轉換修補，Terra／high負責涉及ARG與precision的新入口修補；Sol／low負責清單與HTTP核帳，Sol／medium負責確認準備與runtime qualification。長時間監看改用可核對boot ID的stdlib程式，不使用模型反覆等待。主session核對資料、凍結實驗、admission與結果驗收。最小實作或第一輪測試完成不代表研究Goal完成。
