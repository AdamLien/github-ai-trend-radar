# GitHub AI 趨勢雷達｜2026-12-24

台北時間 2026-12-25 觀測，歸入上一個台北日曆日 2026-12-24。本次收錄 487 個專案，涵蓋搜尋、歷史追蹤、固定觀察與即時日榜，其中 17 個為主題範圍內的 Trending 專案。 [GitHub Trending 日榜](https://github.com/trending?since=daily)

GitHub API 收集以 --limit 10 完成，未偵測到限流。8 次歷史追蹤專案的資料請求回傳 404，收集器沿用最後一次可用資料。

Orca、NOCA 與 T3 Code 分別提供多代理管理、電腦操作及跨裝置接續的教學案例。Gemini Demolab 適合拆解展示流程，Anarlog 可用於會議與待辦示範。Graphify 和 SAG Wiki 可用同一組問題比較知識圖譜與文件檢索對 know metabiz wiki 的引用品質。

## 優先觀察

入選綜合日榜新增、快照星數增量、相對成長、推送與發布時間、README、issue 活動及 Adam 的應用場景。相對成長以增量除以前次星數。GitHub 的日榜新增採當次頁面口徑，快照增量採本次與前次雷達擷取值。推送與 release 使用 UTC，issue 採台北時間。Issue 數為 GitHub 統計，可能包含開啟的 PR。日榜篩選另外核對專案主題，補登 prompts.chat 與 Deep-Live-Cam 的日榜數字。

### 1. stablyai/orca｜Deep research

- **用途**　統一管理 Claude Code、Codex 等代理工作階段，可從桌面、手機與遠端執行環境查看工作進度。 [專案與 README](https://github.com/stablyai/orca)
- **動能**　總星 210,240，日榜新增 3,015，快照增量 +2,937（+1.42%，對比 2026-12-23）。最近推送 2026-12-24，README 摘要已取得，最近 release 2026-12-24。 [Releases](https://github.com/stablyai/orca/releases)
- **Issue 活動與風險**　GitHub 開啟數 14,471。#80480 於 12/25（台北時間）關閉，回報同一工作區內多代理的手機狀態列難以辨識。遠端工作階段涉及憑證、工作區存取與操作稽核。 [Issue #80480](https://github.com/stablyai/orca/issues/80480)
- **Adam 應用**　用假資料做 Adam 課程的兩代理協作實驗，驗證每項操作能否追溯至工作階段與操作者。

### 2. NVIDIA/NOCA｜Deep research

- **用途**　在隔離主機上透過 CLI 控制桌面、瀏覽器與終端，適合測試跨介面的電腦操作代理。 [專案與 README](https://github.com/NVIDIA/NOCA)
- **動能**　總星 11,945，日榜新增 1,654，快照增量 +1,382（+13.08%，對比 2026-12-23）。最近推送 2026-12-23，README 摘要已取得，最近 release 2026-12-23。 [Releases](https://github.com/NVIDIA/NOCA/releases)
- **Issue 活動與風險**　GitHub 開啟數 102。#120 在 12/25（台北時間）仍有更新，選錯介面元素可能讓任務中斷。畫面辨識失誤可能造成誤點、誤送或重複執行。 [Issue #120](https://github.com/NVIDIA/NOCA/issues/120)
- **Adam 應用**　在 AI 辦公自動化課以測試工作區展示跨系統查詢及寫入前的人工確認，記錄中斷後的恢復率。

### 3. pingdotgg/t3code｜Watch

- **用途**　從不同電腦或手機查看及控制 Claude Code、Codex 等 coding agent。 [專案與 README](https://github.com/pingdotgg/t3code)
- **動能**　總星 110,592，日榜新增 1,050，快照增量 +1,031（+0.94%，對比 2026-12-23）。最近推送 2026-12-24，README 摘要已取得，最近 release 2026-12-19。 [Releases](https://github.com/pingdotgg/t3code/releases)
- **Issue 活動與風險**　GitHub 開啟數 2,540。#64941 在 12/24 開啟，回報工作階段改名後舊引用仍顯示原標題。跨裝置操作需驗證工作階段識別、連線及遠端權限。 [Issue #64941](https://github.com/pingdotgg/t3code/issues/64941)
- **Adam 應用**　在 Adam 的跨裝置課程案例與 Orca 比較同一項暫停、接續與回溯任務。

### 4. nextlevelbuilder/ui-ux-pro-max-skill｜Skill candidate

- **用途**　提供 coding agent 可載入的 UI 設計技能，涵蓋排版、配色與設計建議。 [專案與 README](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill)
- **動能**　總星 169,510，日榜新增 1,267，快照增量 +1,332（+0.79%，對比 2026-12-23）。最近推送 2026-12-24，README 摘要已取得，最近 release 2026-08-13。 [Releases](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill/releases)
- **Issue 活動與風險**　GitHub 開啟數 135。#514 在 12/24 已關閉，曾回報部分設定會預先允許專案的 MCP 伺服器。導入前需檢查設定與權限，生成的介面也需驗證無障礙。 [Issue #514](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill/issues/514)
- **Adam 應用**　讓 Adam 課程學員用相同儀表板簡報比較載入技能前後的成果，並依任務完成率與易讀性評分。

### 5. google-gemini/demolab｜Demo content

- **用途**　集中收錄 Gemini 展示使用的技能、提示與腳本，可用於拆解展示流程。 [專案與 README](https://github.com/google-gemini/demolab)
- **動能**　總星 9,150，日榜新增 550，快照增量 缺前次基準。最近推送 2026-12-24，README 摘要已取得，最近 release 未取得。 [Releases](https://github.com/google-gemini/demolab/releases)
- **Issue 活動與風險**　GitHub 開啟數 7。#8 在 12/24 已關閉，涉及深度研究輸出的語言設定。示範腳本受到模型版本、語言與執行環境影響。 [Issue #8](https://github.com/google-gemini/demolab/issues/8)
- **Adam 應用**　挑一段可重跑的展示做成 Adam 雙語教學短片，附上使用的版本和可驗收的輸出。

### 6. fastrepl/anarlog｜Demo content

- **用途**　本機優先的 AI 會議筆記工具，以 SQLite 保存資料，允許自備模型金鑰。 [專案與 README](https://github.com/fastrepl/anarlog)
- **動能**　總星 14,000，日榜新增 378，快照增量 +340（+2.49%，對比 2026-12-23）。最近推送 2026-12-24，README 摘要已取得，最近 release 2026-12-23。 [Releases](https://github.com/fastrepl/anarlog/releases)
- **Issue 活動與風險**　GitHub 開啟數 59。#9250 於 12/23 關閉，回報暫停即時轉錄時可能高估缺漏內容的可恢復性。逐字稿保存需要適當的同意與期限，推論的傳輸範圍取決於模型設定。 [Issue #9250](https://github.com/fastrepl/anarlog/issues/9250)
- **Adam 應用**　用模擬會議展示記錄、待辦、人工覆核與回寫 know metabiz wiki，量測摘要修訂時間。

### 7. Thysrael/Horizon｜Demo content

- **用途**　可自行部署並生成中英文簡報的 AI 資訊雷達，適合觀察來源擷取、摘要與簡報流程。 [專案與 README](https://github.com/Thysrael/Horizon)
- **動能**　總星 16,694，日榜新增 360，快照增量 +399（+2.45%，對比 2026-12-23）。最近推送 2026-12-24，README 摘要已取得，最近 release 2026-12-24。 [Releases](https://github.com/Thysrael/Horizon/releases)
- **Issue 活動與風險**　GitHub 開啟數 6。#310 在 12/24 更新後仍開啟，追蹤文章擷取依賴的更新與設定。上游格式改變可能造成漏抓，摘要也需要來源回查。 [Issue #310](https://github.com/Thysrael/Horizon/issues/310)
- **Adam 應用**　用公開來源製作 Adam 主題簡報，比較來源覆蓋、引用可回查性與人工編輯時間。

### 8. google/skills｜Skill candidate

- **用途**　提供 Google 產品與開發技術的代理技能，可用來研究如何撰寫有前置條件和驗收步驟的技能。 [專案與 README](https://github.com/google/skills)
- **動能**　總星 27,296，日榜新增 265，快照增量 +248（+0.92%，對比 2026-12-23）。最近推送 2026-12-24，README 摘要已取得，最近 release 未取得。 [Releases](https://github.com/google/skills/releases)
- **Issue 活動與風險**　GitHub 開啟數 56。#250 在 12/24（台北時間）仍開啟，有使用者回報部分雲端 CLI 範例失敗。執行前須核對 CLI 版本、帳號和範例預設的權限。 [Issue #250](https://github.com/google/skills/issues/250)
- **Adam 應用**　挑選一項低權限流程改成 Adam 課程案例，要求學員驗證指令、輸入與結果。

### 9. Graphify-Labs/graphify｜Deep research

- **用途**　把程式碼、文件、資料庫結構及設定整理成可查詢的知識圖譜，能用於追查跨文件關係。 [專案與 README](https://github.com/Graphify-Labs/graphify)
- **動能**　總星 164,596，日榜新增 未上榜，快照增量 +311（+0.19%，對比 2026-12-23）。最近推送 2026-12-23，README 摘要已取得，最近 release 2026-12-23。 [Releases](https://github.com/Graphify-Labs/graphify/releases)
- **Issue 活動與風險**　GitHub 開啟數 2,056。#6312 於 12/24 仍開啟，回報增量更新可能遺失某些 JS/TS 關聯。現有索引可能保留過時關係，答案需驗證原始證據。 [Issue #6312](https://github.com/Graphify-Labs/graphify/issues/6312)
- **Adam 應用**　挑 know metabiz wiki 的非敏感技術文件建立小型測試索引，用固定問題驗證路徑、引用與更新後的正確性。

### 10. Zleap-AI/SAG-Wiki｜Watch

- **用途**　提供面向人與代理的輕量知識庫，主打文件索引和檢索。 [專案與 README](https://github.com/Zleap-AI/SAG-Wiki)
- **動能**　總星 2,253，日榜新增 未上榜，快照增量 +13（+0.58%，對比 2026-12-23）。最近推送 2026-12-23，README 摘要已取得，最近 release 2026-12-23。 [Releases](https://github.com/Zleap-AI/SAG-Wiki/releases)
- **Issue 活動與風險**　GitHub 開啟數 5。#276 在 12/24 更新時仍開啟，記錄表格顯示錯誤。表格轉換、來源定位與更新後召回都需要驗證。 [Issue #276](https://github.com/Zleap-AI/SAG-Wiki/issues/276)
- **Adam 應用**　以 know metabiz wiki 的公開範例測試跨文件問答，逐題記錄表格欄列完整性與引用定位。

## 明日觀察清單｜2026-12-25

- **Orca、NOCA、T3 Code**　比較日榜新增與快照相對成長是否同步，查看遠端接續與操作失敗的 issue 是否有重現或修正。
- **Gemini Demolab、Google Skills、UI UX Pro Max Skill**　追蹤近期的 README、技能修訂與 release，確認語言選項、CLI 相容性及 MCP 權限預設。
- **Anarlog、Horizon**　檢查轉錄缺漏的呈現與雙語簡報的來源追溯，再選一個案例做 Adam 內容示範。
- **Graphify、SAG Wiki**　以同一組 know metabiz wiki 問題比較引用命中、表格完整性與更新後的可重複性。
