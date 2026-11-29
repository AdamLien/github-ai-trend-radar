# GitHub AI 趨勢雷達｜2026-11-29

## 資料範圍與判讀

- 本次於 2026-11-30（Asia/Taipei）執行，目標為前一個台北日曆日 2026-11-29。十組指定查詢均從專案根目錄以 `--limit 10 --include-trending-daily --include-readme` 執行；共 459 筆累積追蹤資料。
- [GitHub Trending daily](https://github.com/trending?since=daily) 是擷取當下的滾動訊號，並非重建台北 11/29 午夜日結。16 張卡片保留 14 個相關項目，排除 NGINX 與一般下載器；解析證據見 `trending-evidence.json`，執行時間見 `collection-status.json`。
- 星差以 2026-11-28 快照為基準，是兩次採集間的差值；相對成長＝星差 ÷ 前次總星數。stars today 來自 Trending，不能與快照星差視為相同時間窗。未上榜代表沒有此項訊號，不代表零成長。
- 以下順序綜合 stars today、星差、相對成長、近期 push、release、README 與 issue／PR 活動，再評估 Adam 課程、內容、AI 辦公自動化及 know metabiz wiki 的實用性；不是總星數排名。
- README 僅有前 700 字元，部分為徽章；用途主要由本次 description 與可讀摘要判讀，尚未安裝測試。最新更新 5 筆 issue／PR 只是樣本，open_issues 也含 PR，不能推論回覆品質或合併狀態。
- 未觀察到 API rate-limit 錯誤，未觸發 `--limit 5` 重跑。7 筆歷史項目取得失敗而沿用舊資料，已在 JSON 標註 `metadata_fresh: false`；以下精選均非此類。release 欄位為 API 取得的 latest release，空值不能推論專案沒有更新。

## 10 個值得投入的 repo

| 專案 | 總 stars | stars today | 快照星差 | 相對成長 | 處置 |
|---|---:|---:|---:|---:|---|
| [HKUDS/CLI-Anything](https://github.com/HKUDS/CLI-Anything) | 67,971 | 617 | +639 | 0.95% | Demo content |
| [zhouxiaoka/autoclip](https://github.com/zhouxiaoka/autoclip) | 18,513 | 559 | +553 | 3.08% | Demo content |
| [cathrynlavery/diagram-design](https://github.com/cathrynlavery/diagram-design) | 75,307 | 532 | +530 | 0.71% | Skill candidate |
| [mvanhorn/last30days-skill](https://github.com/mvanhorn/last30days-skill) | 77,254 | 556 | +561 | 0.73% | Demo content |
| [obra/superpowers](https://github.com/obra/superpowers) | 329,630 | 825 | +773 | 0.24% | Skill candidate |
| [firecrawl/firecrawl](https://github.com/firecrawl/firecrawl) | 212,720 | 657 | +635 | 0.30% | Deep research |
| [toeverything/AFFiNE](https://github.com/toeverything/AFFiNE) | 80,184 | 461 | +433 | 0.54% | Deep research |
| [SamurAIGPT/llm-wiki-agent](https://github.com/SamurAIGPT/llm-wiki-agent) | 3,737 | 未上榜 | +0 | 0.00% | Deep research |
| [google-labs-code/stitch-skills](https://github.com/google-labs-code/stitch-skills) | 14,158 | 329 | +361 | 2.62% | Watch |
| [elementalsouls/Claude-BugHunter](https://github.com/elementalsouls/Claude-BugHunter) | 28,120 | 1219 | +1,208 | 4.49% | Watch |

### 1. HKUDS/CLI-Anything — Demo content

**用途：**將既有軟體的功能整理成 agent 可操作的 CLI。

**與 Adam 的關聯：**用一個可復原的辦公任務拍攝「自然語言 → CLI → 可檢查結果」示範，適合 Adam 的 agent 工具課；把前置條件與失敗處理收進 know metabiz wiki。

**維護動能：**最近 push 2026-11-20T10:05:15Z；latest release：[v0.4.0](https://github.com/HKUDS/CLI-Anything/releases/tag/v0.4.0)（2026-06-25T15:17:49Z）。未結 issue／PR 合計 342，授權中繼資料 `Apache-2.0`。

**風險：**不同軟體版本、安裝依賴與實際操作可靠度仍須逐一驗證；高星數不等於所有工具均可用。

近期活動樣本：

- [PR #671](https://github.com/HKUDS/CLI-Anything/pull/671)：2026-11-29T11:11:46Z 更新，狀態 open，留言 3。
- [PR #753](https://github.com/HKUDS/CLI-Anything/pull/753)：2026-11-29T10:01:13Z 更新，狀態 closed，留言 3。

來源：[repo／README](https://github.com/HKUDS/CLI-Anything)、[GitHub API](https://api.github.com/repos/HKUDS/CLI-Anything)；中繼資料見 `repos.json`，活動證據見 `activity-evidence.json`。

### 2. zhouxiaoka/autoclip — Demo content

**用途：**把長影片轉為短片、字幕、封面與發布文案，並提供 MCP 介面。

**與 Adam 的關聯：**優先用 Adam 自有課程影片試做繁中短片，量測人工修字幕與切點的時間；AI 辦公的內容再製流程與素材來源可寫進 know metabiz wiki。

**維護動能：**最近 push 2026-11-29T16:10:57Z；latest release：[v1.6.3](https://github.com/zhouxiaoka/autoclip/releases/tag/v1.6.3)（2026-11-28T08:22:05Z）。未結 issue／PR 合計 39，授權中繼資料 `MIT`。

**風險：**繁中辨識、專有名詞、直式裁切與片段語境要人工驗收；README 的零訂閱宣稱不代表模型與硬體成本為零。

近期活動樣本：

- [PR #741](https://github.com/zhouxiaoka/autoclip/pull/741)：2026-11-29T16:11:57Z 更新，狀態 open，留言 1。
- [PR #737](https://github.com/zhouxiaoka/autoclip/pull/737)：2026-11-29T16:10:14Z 更新，狀態 open，留言 1。

來源：[repo／README](https://github.com/zhouxiaoka/autoclip)、[GitHub API](https://api.github.com/repos/zhouxiaoka/autoclip)；中繼資料見 `repos.json`，活動證據見 `activity-evidence.json`。

### 3. cathrynlavery/diagram-design — Skill candidate

**用途：**供 Claude Code、Codex 等 agent 產生可獨立交付的 HTML／SVG 圖解。

**與 Adam 的關聯：**可抽成 Adam 課程圖解與 AI 辦公 SOP 的 skill，將可編輯圖、文字解釋及來源一併保存於 know metabiz wiki。

**維護動能：**最近 push 2026-11-26T19:48:58Z；latest release：本次 API 未取得公開 release。未結 issue／PR 合計 38，授權中繼資料 `MIT`。

**風險：**圖面美觀不能證明流程與數值正確；繁中換行、字型與匯出需要實測。

近期活動樣本：

- [Issue #556](https://github.com/cathrynlavery/diagram-design/issues/556)：2026-11-29T14:17:02Z 更新，狀態 open，留言 1。
- [PR #190](https://github.com/cathrynlavery/diagram-design/pull/190)：2026-11-29T10:08:38Z 更新，狀態 open，留言 13。

來源：[repo／README](https://github.com/cathrynlavery/diagram-design)、[GitHub API](https://api.github.com/repos/cathrynlavery/diagram-design)；中繼資料見 `repos.json`，活動證據見 `activity-evidence.json`。

### 4. mvanhorn/last30days-skill — Demo content

**用途：**跨社群與網路來源彙整近期討論，協助研究與選題。

**與 Adam 的關聯：**用於 Adam 課程更新、影音題材與 AI 辦公工具掃描；know metabiz wiki 應保存查詢時間窗、原始來源與待查證結論。

**維護動能：**最近 push 2026-11-29T06:28:26Z；latest release：[v4.8.1](https://github.com/mvanhorn/last30days-skill/releases/tag/v4.8.1)（2026-11-28T07:33:36Z）。未結 issue／PR 合計 11，授權中繼資料 `MIT`。

**風險：**來源覆蓋、平台存取與樣本偏差會改變結論；討論熱度不能直接當成產品品質。

近期活動樣本：

- [PR #1662](https://github.com/mvanhorn/last30days-skill/pull/1662)：2026-11-29T15:21:32Z 更新，狀態 open，留言 1。
- [PR #1661](https://github.com/mvanhorn/last30days-skill/pull/1661)：2026-11-29T15:17:18Z 更新，狀態 open，留言 1。

來源：[repo／README](https://github.com/mvanhorn/last30days-skill)、[GitHub API](https://api.github.com/repos/mvanhorn/last30days-skill)；中繼資料見 `repos.json`，活動證據見 `activity-evidence.json`。

### 5. obra/superpowers — Skill candidate

**用途：**將 coding agent 的開發流程整理成可組合的技能與方法。

**與 Adam 的關聯：**適合 Adam 的 agent 工作流課程，挑選驗證與交接模式改編；AI 辦公任務可借用完成條件，know metabiz wiki 記錄實測效果。

**維護動能：**最近 push 2026-11-28T05:13:56Z；latest release：[v7.0.2](https://github.com/obra/superpowers/releases/tag/v7.0.2)（2026-11-03T22:17:54Z）。未結 issue／PR 合計 377，授權中繼資料 `MIT`。

**風險：**流程規則可能增加上下文與執行時間；應比較任務完成品質，外部 skill 文件一律先當成待審資料。

近期活動樣本：

- [PR #2358](https://github.com/obra/superpowers/pull/2358)：2026-11-29T11:42:57Z 更新，狀態 open，留言 3。
- [PR #2359](https://github.com/obra/superpowers/pull/2359)：2026-11-29T11:07:45Z 更新，狀態 open，留言 2。

來源：[repo／README](https://github.com/obra/superpowers)、[GitHub API](https://api.github.com/repos/obra/superpowers)；中繼資料見 `repos.json`，活動證據見 `activity-evidence.json`。

### 6. firecrawl/firecrawl — Deep research

**用途：**為 agent 提供網頁搜尋、擷取與資料來源存取能力。

**與 Adam 的關聯：**評估作為課程研究及 AI 辦公資料蒐集層，know metabiz wiki 可保存來源網址、擷取時間與可引用內容。

**維護動能：**最近 push 2026-11-28T13:04:53Z；latest release：[v2.11.0](https://github.com/firecrawl/firecrawl/releases/tag/v2.11.0)（2026-06-19T15:09:30Z）。未結 issue／PR 合計 847，授權中繼資料 `AGPL-3.0`。

**風險：**動態網站與反爬機制影響完整性；自架維運、服務費用與授權適用範圍需另行確認。

近期活動樣本：

- [PR #5602](https://github.com/firecrawl/firecrawl/pull/5602)：2026-11-29T15:30:06Z 更新，狀態 open，留言 1。
- [PR #5530](https://github.com/firecrawl/firecrawl/pull/5530)：2026-11-29T14:48:04Z 更新，狀態 open，留言 1。

來源：[repo／README](https://github.com/firecrawl/firecrawl)、[GitHub API](https://api.github.com/repos/firecrawl/firecrawl)；中繼資料見 `repos.json`，活動證據見 `activity-evidence.json`。

### 7. toeverything/AFFiNE — Deep research

**用途：**整合文件、白板與規劃的知識工作空間。

**與 Adam 的關聯：**用一份教案與一個辦公 SOP 評估協作、匯出及搜尋；可研究作為 know metabiz wiki 的編輯入口，先做小範圍比較。

**維護動能：**最近 push 2026-11-29T16:05:19Z；latest release：[v0.27.4](https://github.com/toeverything/AFFiNE/releases/tag/v0.27.4)（2026-08-18T16:51:39Z）。未結 issue／PR 合計 654，授權中繼資料 `NOASSERTION`。

**風險：**權限、備份還原、遷移與 AI 資料流尚未驗證；API 授權欄位 NOASSERTION 不能推定可無條件商用。

近期活動樣本：

- [PR #649](https://github.com/toeverything/AFFiNE/pull/649)：2026-11-29T15:43:04Z 更新，狀態 closed，留言 1。
- [PR #166](https://github.com/toeverything/AFFiNE/pull/166)：2026-11-29T15:43:03Z 更新，狀態 closed，留言 3。

來源：[repo／README](https://github.com/toeverything/AFFiNE)、[GitHub API](https://api.github.com/repos/toeverything/AFFiNE)；中繼資料見 `repos.json`，活動證據見 `activity-evidence.json`。

### 8. SamurAIGPT/llm-wiki-agent — Deep research

**用途：**由 coding agent 讀取來源，維護持久、互相連結的 Markdown wiki。

**與 Adam 的關聯：**與 know metabiz wiki 最直接相關；先以非敏感課程資料測試增量匯入、引用、矛盾與人工覆核，累積 Adam 的知識管理教學案例。

**維護動能：**最近 push 2026-11-23T12:47:33Z；latest release：本次 API 未取得公開 release。未結 issue／PR 合計 8，授權中繼資料 `MIT`。

**風險：**本次星差為零，熱度訊號弱；自動改寫可能產生錯誤與來源混淆，需比較差異並可回復。

近期活動樣本：

- [Issue #87](https://github.com/SamurAIGPT/llm-wiki-agent/issues/87)：2026-11-27T06:55:53Z 更新，狀態 open，留言 0。
- [PR #86](https://github.com/SamurAIGPT/llm-wiki-agent/pull/86)：2026-10-20T12:40:51Z 更新，狀態 open，留言 0。

來源：[repo／README](https://github.com/SamurAIGPT/llm-wiki-agent)、[GitHub API](https://api.github.com/repos/SamurAIGPT/llm-wiki-agent)；中繼資料見 `repos.json`，活動證據見 `activity-evidence.json`。

### 9. google-labs-code/stitch-skills — Watch

**用途：**為 Stitch MCP 與多種 coding agent 提供設計技能及 plugin。

**與 Adam 的關聯：**可作 Adam 的設計到實作教學觀察題；AI 辦公介面原型可先小測，know metabiz wiki 保存可重現的安裝版本與範例。

**維護動能：**最近 push 2026-11-28T19:39:59Z；latest release：[v1.0](https://github.com/google-labs-code/stitch-skills/releases/tag/v1.0)（2026-05-18T18:02:32Z）。未結 issue／PR 合計 26，授權中繼資料 `Apache-2.0`。

**風險：**依賴外部 Stitch 服務及各 agent 的相容性；先確認登入、可用功能與輸出品質，再考慮納入正式課程。

近期活動樣本：

- [PR #121](https://github.com/google-labs-code/stitch-skills/pull/121)：2026-11-29T09:58:52Z 更新，狀態 open，留言 0。
- [PR #120](https://github.com/google-labs-code/stitch-skills/pull/120)：2026-11-29T05:08:58Z 更新，狀態 open，留言 0。

來源：[repo／README](https://github.com/google-labs-code/stitch-skills)、[GitHub API](https://api.github.com/repos/google-labs-code/stitch-skills)；中繼資料見 `repos.json`，活動證據見 `activity-evidence.json`。

### 10. elementalsouls/Claude-BugHunter — Watch

**用途：**把漏洞研究與授權紅隊工作的模式整理為 Claude Code skills。

**與 Adam 的關聯：**本次日增星數最突出，可作 Adam 的安全邊界與 skill 審查課程案例；AI 辦公及 know metabiz wiki 僅記錄防護與審查方法。

**維護動能：**最近 push 2026-11-29T04:27:31Z；latest release：[v2.1](https://github.com/elementalsouls/Claude-BugHunter/releases/tag/v2.1)（2026-06-05T16:15:13Z）。未結 issue／PR 合計 24，授權中繼資料 `MIT`。

**風險：**高熱度不等於案例與規則均已驗證；只適合授權測試環境，不能直接套用於正式辦公系統。

近期活動樣本：

- [Issue #312](https://github.com/elementalsouls/Claude-BugHunter/issues/312)：2026-11-29T15:31:17Z 更新，狀態 open，留言 1。
- [PR #315](https://github.com/elementalsouls/Claude-BugHunter/pull/315)：2026-11-29T13:30:53Z 更新，狀態 open，留言 0。

來源：[repo／README](https://github.com/elementalsouls/Claude-BugHunter)、[GitHub API](https://api.github.com/repos/elementalsouls/Claude-BugHunter)；中繼資料見 `repos.json`，活動證據見 `activity-evidence.json`。

## 明日觀察清單

- **autoclip：**相對成長高且 push 活躍；追蹤下一次 release 與字幕／裁切相關 issue，安排自有繁中影片小樣本驗收。
- **CLI-Anything：**星數持續增加，但最新 push 與 release 較早；確認熱門操作是否有可重現範例與近期修復。
- **diagram-design／Stitch skills：**追蹤 agent 相容性與版型變更；用同一張繁中 SOP 比較輸出可編輯性與錯誤。
- **last30days-skill：**檢查 v4.8.1 後更新，觀察來源可用性與引用可追溯性，測一個課程選題。
- **llm-wiki-agent／AFFiNE：**前者成長持平仍值得做 wiki 增量匯入小測；後者檢查匯出、權限與備份，先保留現有 wiki 為基準。
- **Claude-BugHunter：**明日比較高日增是否延續；先審查 skill 邊界與證據，維持 Watch。

## 沿用歷史資料的例外

以下項目本次無法刷新，不能拿沿用的數值推論即時成長：

- `BarberNumber/Midjourney-Software`
- `BrickOrioleLoad/aion-2-trainer-tool`
- `HunYiSage/dsh-purge`
- `YuJunZhiXue/dsh-purge`
- `hanshaze/Awesome-Prediction-Market-Trading-Tools`
- `mingrath/obsidian-ai-knowledge-agent`
- `onestardao/WFGY`

執行器的既有本機修改均予保留；本次未修改收集器。
