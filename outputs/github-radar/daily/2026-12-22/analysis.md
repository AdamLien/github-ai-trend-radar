# GitHub AI 趨勢雷達｜2026-12-22

本報以台北 12 月 22 日為目標日，於台北 12 月 23 日抓取 GitHub 即時資料。Trending 的「今日新增」沿用 GitHub 頁面數字，時間窗與台北日界可能不同。共收錄 19 個符合主題的 Trending 專案。快照增量以 12 月 21 日星數為比較基準，相對增幅以該基準星數為分母。總星數取自本次收集。排序綜合單日新增、快照增量、相對增幅、README、推送、release、議題活動及 Adam 的工作用途。未觸發 GitHub API 限流，搜尋上限為每組 10 筆。

[GitHub Trending Daily](https://github.com/trending?since=daily)

## 今日優先觀察

| 專案 | Trending 今日新增 | 快照增量 | 相對增幅 | 總星數 | 最近推送（台北） | 最近正式 release（台北） |
| --- | ---: | ---: | ---: | ---: | --- | --- |
| NVIDIA/NOCA | 2,494 | 無基準 | — | 7,832 | 2026-12-22 | v0.0.1 · 2026-12-17 |
| Leonxlnx/cinetic | 1,932 | +1,785 | +21.51% | 10,082 | 2026-12-20 | v3.0.0 · 2026-12-16 |
| fastrepl/anarlog | 803 | +746 | +6.07% | 13,046 | 2026-12-23 | desktop_v2.0.20 · 2026-12-19 |
| MengTo/Skills | 918 | +890 | +7.36% | 12,978 | 2026-12-21 | bw · 2026-12-01 |
| sickn33/agentic-awesome-skills | 826 | +741 | +1.39% | 54,112 | 2026-12-22 | v23.0.0 · 2026-12-22 |
| google-research/harness2 | 516 | 無基準 | — | 32,113 | 2026-11-02 | — |
| 1jehuang/jcode | 336 | +311 | +1.33% | 23,655 | 2026-12-22 | v1.11.7 · 2026-12-19 |
| earendil-works/pi | 310 | +383 | +0.30% | 128,389 | 2026-12-23 | v1.11.0 · 2026-12-22 |
| google/skills | 109 | +151 | +0.57% | 26,599 | 2026-12-22 | — |

### NVIDIA/NOCA · Deep research

以 computer-use agent 和 CLI 串接桌面、瀏覽器及終端工作。首次進入雷達即有高單日熱度，已有初版 release，追蹤 #116 的回應與後續更新。風險在於操作權限與非預期副作用。適合研究 Adam 的 AI 辦公自動化課程，以隔離環境和測試資料示範文件整理，並在寫入前保留人工確認。 [GitHub](https://github.com/NVIDIA/NOCA) · [Issue #116](https://github.com/NVIDIA/NOCA/issues/116)

### Leonxlnx/cinetic · Demo content

讓 coding agent 用程式碼製作產品發布影片與動態設計。單日熱度和相對成長都突出，已有 v3，近期仍有 #65 等議題，但程式碼推送早於其他高成長候選。風險是素材授權與跨環境渲染一致性。可用於 Adam 內容示範，將同一份 metabiz 功能介紹做成可修改的短片。 [GitHub](https://github.com/Leonxlnx/cinetic) · [Issue #65](https://github.com/Leonxlnx/cinetic/issues/65)

### fastrepl/anarlog · Deep research

本機優先的 AI 會議筆記工具，使用本機 SQLite，並提供自備金鑰模式。Trending、新版桌面 release 和 #9209 的更新都值得追蹤。風險是錄音同意、保存期限，以及選用外部模型時的資料傳輸。最適合驗證 Adam 辦公自動化的「會議筆記 → 人工審核 → know metabiz wiki」流程。 [GitHub](https://github.com/fastrepl/anarlog) · [Issue #9209](https://github.com/fastrepl/anarlog/issues/9209)

### MengTo/Skills · Skill candidate

提供設計師和開發者可用的 agent skills，涵蓋 Codex、Claude 和 Cursor 等工具。Trending 表現與快照成長都突出，#31 近期有動靜，最新正式 release 則早於本輪熱度。風險是不同工具對 skill 的觸發及輸出理解有差異。適合拆出一個設計到實作的範例，做成 Adam 課程練習。 [GitHub](https://github.com/MengTo/Skills) · [Issue #31](https://github.com/MengTo/Skills/issues/31)

### sickn33/agentic-awesome-skills · Skill candidate

以可重複使用的技能目錄與本機選擇工具支援多個 coding agent。除 Trending 熱度，近期 release 和 #3493 更新顯示仍在維護。風險是大量第三方 skill 的來源、權限與維護品質不一。適合挑一個文件整理範例，研究如何讓 know metabiz wiki 記錄來源版本、權限及人工審核要求。 [GitHub](https://github.com/sickn33/agentic-awesome-skills) · [Issue #3493](https://github.com/sickn33/agentic-awesome-skills/issues/3493)

### google-research/harness2 · Reference only

研究遞迴式 agent harness，README 提供論文及基準測試入口。首次收錄且已有 Trending 訊號，#294 近期更新，但程式碼推送較早，未取得正式 release。風險是基準設定、模型選擇和運算成本都會影響重現性。適合納入 Adam agent 課程的評估參考，並用於規劃 wiki 維護任務的成功率與人工介入指標。 [GitHub](https://github.com/google-research/harness2) · [Issue #294](https://github.com/google-research/harness2/issues/294)

### 1jehuang/jcode · Watch

Rust 寫成的 coding agent harness，面向多代理開發流程。Trending 數字較小，但近期有程式碼推送、正式 release 和 #2849 等議題。風險是多代理共享工作區時的檔案衝突及變更歸屬。適合追蹤 Adam 進階課的分工、審查及合併示範。 [GitHub](https://github.com/1jehuang/jcode) · [Issue #2849](https://github.com/1jehuang/jcode/issues/2849)

### earendil-works/pi · Reference only

提供統一 LLM 介面、agent loop、終端介面及 coding agent CLI。相對增速低於今日前段，但有近期 release、程式碼更新及 #13517 關閉紀錄。風險是自訂工具會增加權限管理和升級相容性的維護成本。可當作 Adam 課程拆解 agent 基本元件的參考。 [GitHub](https://github.com/earendil-works/pi) · [Issue #13517](https://github.com/earendil-works/pi/issues/13517)

### google/skills · Skill candidate

集中整理 Google 產品與技術的 agent skills。單日新增較少，仍有近期程式碼推送與 #287 討論，未取得正式 release。採用風險在於各 skill 所用的服務權限、帳號與版本。適合當 Adam 辦公自動化課的技能結構參考，再用 know metabiz wiki 的實際文件流程驗證。 [GitHub](https://github.com/google/skills) · [Issue #287](https://github.com/google/skills/issues/287)

## 明日觀察清單｜2026-12-23

- **NOCA**、**Harness²**：有第一個可比較的星數快照後，檢查熱度是否延續，以及議題有無具體回應。
- **cinetic**、**MengTo/Skills**：追蹤相對增幅與版本或範例更新，決定是否排入 Adam 短片和課程製作。
- **anarlog**：追蹤桌面 release 與議題回應，確認匯出流程是否適合 know metabiz wiki。
- **agentic-awesome-skills**、**google/skills**：比較各一個資料整理 skill 的版本資訊、權限和跨工具可用性。
- **jcode**、**pi**：比較後續 release、議題回應和工作區隔離文件，追蹤多代理流程的教學價值。
