# 實際驗證步驟驅動的 predicate 生成

追蹤：[issue #296](https://github.com/swear01/cpachecker/issues/296)。2026-09-28：主 Goal active，正在實作與準備對照；尚無新效果實測，也沒有新增解題主張。

目標是讓 LLM 依據當次 ARG/CFA 的真實步驟，提出現有 native-C consumer 能使用的 predicates。完成最小修補與跨題型比較；無改善則診斷原因，有改善則凍結方法測完整 hard218，核實新增、退步與完整成本。

## 為何做這次實驗

既有 native25 × 3 arms 的151份完成呼叫，structured context均將branch conditions、SSA values、assignments標為unavailable；source仍可能包含相關資訊。relation summary逐式截為280字元，可能切掉SMT let的主體。這證明資訊完整性有缺口，尚未證明它造成哪一題失敗。

EVERY的1683次head bindings中，795次重複先前同題同arm的head加候選文字（僅規範化空白）。47.2%不是語意冗餘率，也不是可省token比例。回饋中的native_delta在LLM注入前計算，不能據此歸因LLM收益。

已有多輪、最近4輪history/outcome、source slicing、precision累積与native-C consumer。首版只補實際proof-step context，保持JSON、consumer與scheduler相同；不新增量詞引擎或lemma框架。候選只供PRECISION_ONLY，不變成未證assume，也不因非inductive就刪除。

#247／PR #251做的是minimal profile的一條scope提示與預備panel，未測live效果。本題沿用成果，新增實際ARGPath邊及完整項目，不重做同一提示。#152 retired，舊停止格與holds維持原狀。

## 對照邊界

舊25題的LLM只介入no-overflow gate，後段接integer與exact BMC。這個reducer配置不能直接當其餘211題的通用基線。

跨題型主實驗採原題直接predicate CEGAR，使用同一runtime、solver、source/property/machine model和非LLM配置：F0停用LLM；Existing使用現行EVERY；StepContext只增加新的context。舊25的overflow pipeline只另列少量mechanism controls。完整runtime、配置、指令及panel仍待凍結。

研究模型設定沿既有EVERY：Meta／muse-spark-1.2-contributor、Java transport、thinking high、16384 completion tokens、單樣本、16 predicates。這明示覆寫舊通用minimal／1024預設，兩個LLM arms必須一致。每題共用600 CPU／900 wall，生成、轉換、驗證與fallback均計入；provider CPU不可知，缺失usage不記零。

## 資料與驗收

hard218與舊native25交集7題，剩餘211題尚未測此方法，不能稱為不適用。主session已獨立核對全部218題的task/source hashes、原始YAML輸入、property、expected verdict與machine model；全數一致。抽樣須涵蓋主要題型、true／false與程式大小；原25及新pilot均屬development，其餘僅稱未用於本次調整。

原題correct、NEW、LOST、WRONG、UNKNOWN、INVALID、coverage與完整成本是主指標。接受／注入數或no-overflow TRUE不等於原題多解。新增／退步各做預先指定2次fresh matched確認，並以固定回答replay核對consumer；不追抽到成功。有限消融移除相關transition或使用等容量真實無關區段，不捏造edge。

沒有新增時，檢查完整context是否抵達模型、生成關係是否可消費、refinement是否改變、後端證明能力與等待成本；以具體證據做最小followup。任何負面結論都限於已測配置、題群與budget。有改善後凍結方法跑完整hard218，保留全部分母、holds與失敗，確認所有NEW／LOST。

## 證據位置與分工

獨立cpachecker-experiments工作區：`reports/predicate-generation-methods-20260928/`保存研究、稽核、主Goal、委派、比較決策與root review；`reports/issue296-proof-step-20260928/`保存實作交付；`reports/issue296-census-20260928/`保存清單與抽樣。

Terra／medium負責最小實作及focused checks，Sol／low負責offline census。主session核對資料、凍結實驗、admission與結果驗收。最小實作或第一輪測試完成不代表研究Goal完成。
