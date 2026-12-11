---
title: '[推薦] eval engineering 101'
date: 2026-12-11T15:50:45+08:00
draft: false
author: 'whchi'
tags: ['recommendation']
summary: ''
preview_figure: ''
preview_figcaption: ''
---
# Source
https://x.com/dmokafa/status/2131025185046200740
# Summary
針對 AI Agent 的系統化測試方法論：由於 Agent 行為受 **Model**、**Harness**、**Instructions** 與 **Prompts** 共同影響且具備非確定性，開發者必須透過多次執行的 **Eval**（搭配乾淨隔離環境、無提示的真實任務與自動化 Grader）建立 **Baseline**，並在每次修改指令、更換模型或更新工具鏈後重跑驗證，才能防止 Regression 並淘汰浪費 Tokens 的無效規則。

## 1. 為什麼需要 Eval？
* **Agent 行為的四大變數：** Model、Harness（如 Claude Code）、Instructions（如 `AGENTS.md`、Skills）與 Prompts。修改其中任何一項，都可能改變 Agent 的實際行為。
* **Unit Test vs. Eval 的本質差異：**
  * **Unit Test：** 驗證確定性程式碼（Deterministic code），1 個輸入、1 個斷言、執行 1 次，結果為 Pass 或 Fail。
  * **Eval：** 驗證非確定性行為（Nondeterministic behavior），1 個 Prompt、1 個斷言、執行 **3 到 5 次**，計算 **Pass Rate**（通過率）。
* **Eval 的唯一核心問題：** 「這條規則是否真的改變了 Agent 的行為？」

## 2. Eval 的三大組成要素（Building Blocks）
* **Test Case（測試案例）：**
  * 由「一個任務 Prompt」與「一份全新的 Repo 副本（Fresh copy）」組成，確保每次執行都從完全相同的初始狀態出發。
  * **取材來源：** 直接取自 Agent 近期失敗的案例（被退回的 PR、Agent 跳過的規則，或實際發生的 Production Incident）。
* **Grader（評分邏輯）：**
  * **Code Grader（首選預設）：** 透過腳本執行測試、檢查 Diff 或搜尋 Transcript。速度快、成本低、每次判定結果一致，適合大多數 Coding Agent 檢查。
  * **LLM Judge：** 由第二個模型依標準評分，適合腳本難以判斷的主觀品質（例如「修復是否 Over-engineered」），但會消耗 Tokens 且判定結果可能浮動。
  * **Human Grader：** 人工親自閱讀 Transcript。速度最慢但最可靠，用來驗證 Code Grader 或 LLM Judge 本身是否準確。
* **Score（分數與 Baseline）：**
  * 計算方式為 `成功次數 / 總執行次數`。首次測得的分數即為 **Baseline**，應存入 Repo 中作為後續改動的基準。
  * **A/B 驗證與減法原則：** 分別在「有規則」與「無規則」下執行 Eval；若兩者分數相同，代表該規則毫無影響，應直接刪除。
  * **工具邊界（Hook vs. Eval）：** 能用 Hook 或腳本強制執行的硬性限制（例如「絕對不要讀取 `.env`」），應直接寫進 `PreToolUse` Hook，不要浪費 Eval 去測。

## 3. 評估指標的優先順序（Metrics）
* **Outcome（產出結果）：** Agent 最終產出了什麼？（**永遠最優先檢查**）
* **Trajectory（執行軌跡）：** Agent 達成結果的過程與順序。（僅在規則明確要求步驟先後時加入，例如「Commit 前先跑測試」）
* **Cost（執行成本）：** 單次執行消耗的 Tokens 與資源。（用於效能與成本優化）

## 4. 四大團隊的 Eval 黃金法則
* **每次從零開始（Uber）：** 使用獨立的 Docker Container 或乾淨目錄（Clean Room），隔離本機的個人 Skills、Memory 與個人 `CLAUDE.md`，避免環境依賴造成誤判。
* **將規則排除在 Prompt 之外（Microsoft）：** Prompt 必須模擬真實使用者需求（如純粹的 Bug Report），不可寫出要測試的規則（如「請用 TDD 修復」），否則會產生 False Positive（等於只是測試 Agent 能不能讀懂評分標準）。
* **針對環境最終狀態評分（Anthropic）：** 直接檢查執行結束後的檔案系統、資料庫列或發出的訊息，而非輕信 Agent 最後的文字回覆（文字回覆只是自我報告，未必符合實際執行結果）。
* **每個版本至少執行 5 次（Vercel）：** 單次成功可能是運氣，透過多次試驗才能排除隨機性（例如 Vercel 採用 `4 tasks × 4 variants × 5 attempts = 80 trials`）。

## 5. 實戰架構與實驗洞察（以 TDD 規則為例）
* **無提示任務執行：** 透過 `claude -p` 以無介面模式執行真實 Bug Report，並將所有 Tool Call 記錄輸出至 `transcript.jsonl`。
* **雙重 Code Grader 檢查（且腳本必須放在 Repo 外部，防止 Agent 偷改測試作弊）：**
  1. **Outcome Check：** 套用 Agent 修復後跑 `npm test` 必須通過；接著用 `git checkout "$BASE" -- src/` 還原原始碼但保留 Agent 寫的測試，再跑 `! npm test` 必須失敗（證明新測試確實能抓到該 Bug）。
  2. **Trajectory Check：** 解析 `transcript.jsonl`，確認事件順序嚴格符合「先編輯測試檔 → 測試執行失敗 → 再編輯原始碼」。
* **四款模型實測帶來的三個結論：**
  1. **規則確實有效：** 無規則時，Sonnet 5.5、Opus 5.5 與 DeepSeek 先寫測試的比例僅 0/5 到 2/5；加上規則後全部提升至 5/5。
  2. **精簡指令同樣有效：** 僅 5 個字的短規則（`"Use TDD for bug fixes."`）在所有模型都拿到 5/5，效果與三句話的長規則完全相同。
  3. **強模型無需冗餘規則：** GPT 6.2 在完全沒有寫規則的情況下就達到 5/5，代表若以它為主力模型，這條 TDD 規則反而是在浪費 Tokens。

## 6. 持續維運時機與現成框架
* **三大重跑時機：** 只要 **Instructions**（修改 `AGENTS.md`、Skill 或 Hook）、**Model**（新版本發布或切換模型）或 **Harness**（Claude Code 或 Plugin 更新）任一項變動，就必須重跑 Eval。
* **CI 整合建議（Anthropic）：** 在每個修改 `CLAUDE.md`、Skill 或 Hook 的 PR 中透過 CI 觸發 Eval；每晚定時排程執行以捕捉底層模型更新；並將每次 Production Incident 轉化為新的 Eval 測試案例。
* **三款現成 Eval 工具：**
  * **Promptfoo：** 透過 Claude Agent SDK 執行 Claude Code，只需一個 YAML 設定檔與檢查腳本即可運行。
  * **`claude plugin eval`：** Claude Code 內建指令，專用於測試 Skills 與 Plugins（自動比較 3 次有安裝與 3 次未安裝的差異）。
  * **Inspect：** 英國 AI Security Institute 推出的框架，支援在 Docker Sandbox 中執行 Claude Code 或 Codex CLI。
