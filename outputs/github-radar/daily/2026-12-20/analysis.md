# GitHub AI 趨勢雷達｜2026-12-20

本次保留 467 筆 repo，其中 8 筆符合主題的 GitHub Trending daily 項目。採用十組查詢，各取 10 筆，合併歷史追蹤清單。Collector 未回報 API rate-limit 錯誤，無須降至 5 筆重跑；部分歷史 repo 回傳 404，沿用舊資料。README 與 release 查詢失敗可能被 collector 略過。

## 動能與取樣說明

- Trending 今日新增星數取自執行時的 [GitHub Trending](https://github.com/trending?since=daily)，是滾動熱門訊號，與台北日曆日不一定完全一致。
- 已追蹤 repo 的星數差額多以 2026-11-29 為基準，相隔 21 天。相對成長率為差額除以前次星數；新收錄項目缺少基準，今日星數占總星數可衡量熱度集中度。
- 綜合 Trending 動能、相對成長、最近 push、release、README 用途與業務適配排序。Issue 數為 API 回傳的未結 issue/PR 數，未取得近期開關單時間序列，僅作維護負荷參考。

## 優先研究與實作候選

### 1. [Leonxlnx/cinetic](https://github.com/Leonxlnx/cinetic) — Demo content

- 用途：讓 coding agent 以程式碼製作產品發表影片和 motion design。README 提供 v3 發表影片展示。
- 動能：今日 +1,368，總星數 6,342（今日占比約 21.6%），首次追蹤。12/19 push、12/16 v3.0.0，17 個未結 issue/PR。
- 風險：渲染依賴、動態素材授權、字型與輸出品質需要實測。
- Adam 應用：以同一份 metabiz 產品介紹腳本製作 30 秒短片，作為 AI 內容課程 demo，並與現有 HyperFrames 流程比較。

### 2. [HiveForensics-AI/knolo-core](https://github.com/HiveForensics-AI/knolo-core) — Deep research

- 用途：將知識封裝為可驗證、可攜式 Knowledge Image，以 digest 固定版本並透過 MCP 本機掛載；README 說明跨 agent 知識共享。
- 動能：今日 +326，總星數 660（今日占比約 49.4%），首次追蹤。12/20 push，10/10 v5.5.1，1,108 個未結 issue/PR。
- 風險：issue 數與規模不成比例，需釐清 backlog 組成、存取權限、更新及撤回機制。高集中度可能是短期注意力。
- Adam 應用：用公開測試文件驗證 know metabiz wiki 版本固定、來源追溯與 MCP 查詢，評估是否適合企業知識分發。

### 3. [sickn33/agentic-awesome-skills](https://github.com/sickn33/agentic-awesome-skills) — Skill candidate

- 用途：Claude Code、Codex、Cursor 等 agent 的大型 Skills 目錄與本機搜尋、選擇、計畫預覽功能。README 登錄資訊顯示約 3,873 項 Skills。
- 動能：今日 +613，總星數 52,556（約 1.17%），首次追蹤。12/20 push、12/19 v22.8.0，6 個未結 issue/PR。
- 風險：大量 Skills 的品質與權限需求不一致，逐項審查來源、依賴及可執行指令。
- Adam 應用：整理 AI 辦公室自動化課程中可重複使用的工作流程，挑選文件、媒體及編輯類候選，先小規模驗證。

### 4. [fastrepl/anarlog](https://github.com/fastrepl/anarlog) — Demo content

- 用途：local-first AI 會議筆記，採本機 SQLite、自備模型服務金鑰、原生桌面介面。README 定位為會議記事本。
- 動能：今日 +532，總星數 11,470（約 4.64%），首次追蹤。12/20 push、12/18 desktop_v2.0.20，20 個未結 issue/PR。
- 風險：錄音同意、模型服務的資料流向與中文辨識品質仍須驗證；本機儲存與模型推論隱私需分別評估。
- Adam 應用：展示會議記錄轉行動清單、再產出 know wiki 條目的 AI 辦公室流程，使用合成會議資料。

### 5. [1jehuang/jcode](https://github.com/1jehuang/jcode) — Watch

- 用途：Rust 實作的高效能 coding agent harness，主攻多 agent 開發工作流。
- 動能：今日 +180，總星數 22,913；較 11/29 +760（約 3.43%）。12/20 push、12/19 v1.11.7，1,172 個未結 issue/PR。README 提供專案入口與趨勢資訊。
- 風險：多 agent 並行的工作區隔離、費用與失敗恢復需要實作驗證，維護負荷偏高。
- Adam 應用：比較多 agent 平行開發與 Codex/Claude Code 的教學案例，觀察小任務能否穩定完成。

### 6. [ag-ui-protocol/ag-ui](https://github.com/ag-ui-protocol/ag-ui) — Deep research

- 用途：連結 agent 與前端應用的 Agent-User Interaction Protocol；README 提供文件與套件入口。
- 動能：今日 +94，總星數 23,201；較 11/29 +1,069（約 4.83%）。12/20 push、12/18 release，745 個未結 issue/PR。
- 風險：事件相容性、串流中斷恢復、認證與前端狀態一致性需要測試。
- Adam 應用：設計 metabiz AI 助理的操作進度與人機協作介面，作為 agent 應用架構課程案例。

### 7. [magnitudedev/magnitude](https://github.com/magnitudedev/magnitude) — Watch

- 用途：開源推論引擎，將模型配置於 GPU、RAM 與 SSD，支援多平台及純 CPU。
- 動能：總星數 23,228；較 11/29 +14,022（約 152.3%），此次未列入 Trending daily。12/20 push 與 CLI 0.3.44 release，145 個未結 issue/PR，README 有專案介紹。
- 風險：硬體支援、實際吞吐量、磁碟延遲與模型相容性須以基準測試確認。
- Adam 應用：研究低成本本機 LLM 教學環境，測試企業知識查詢的離線可行性。

### 8. [heygen-com/hyperframes](https://github.com/heygen-com/hyperframes) — Demo content

- 用途：開源 AI 影片編輯器，藉 HTML 與 coding agent 生成或編輯影片並渲染 MP4。
- 動能：總星數 110,879；較 11/29 +18,390（約 19.9%），此次未列入 Trending daily。12/20 push 與 v0.10.57 release，290 個未結 issue/PR，README 提供專案介紹。
- 風險：快速版本變動、渲染重現性、第三方素材授權。
- Adam 應用：用固定腳本及素材對照 Cinetic，建立可重複的短影音製作課程與內容模板。

## 明日觀察清單（2026-12-21）

| Repo | 觀察重點 |
| --- | --- |
| cinetic | 今日新增星數是否持續、渲染安裝及 v3 範例可重現性 |
| knolo-core | 持續成長、知識版本與 MCP 實測、issue backlog 組成 |
| anarlog | 中文會議摘要、離線/外部推論資料流與新 release |
| agentic-awesome-skills | 新技能更新、來源審查與 Codex 相容性 |
| magnitude | 相對成長是否持續、本機推論基準測試與新版本 |
| ag-ui | 協定變更、事件重播和串流 issue 的處理進度 |
| hyperframes | 版本穩定性與 Cinetic 對照 demo |

資料來源為本日 [repos.json](repos.json)、[report.md](report.md) 與各 repo 的 GitHub API metadata；以上用途與風險屬初步篩選，尚未完成安裝或程式碼審查。
