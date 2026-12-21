# GitHub AI 趨勢雷達｜2026-12-21

## 今日重點

本次依台北日期歸檔，使用 GitHub Trending daily、十組搜尋及歷史追蹤名單，共保留 476 個專案，其中 13 個來自當日 Trending。搜尋上限為 10，未收到 API rate-limit 錯誤，無須降至 5。人工排除主要用途為智慧家庭韌體的 HuskerMinion/techo5。少數歷史專案回傳 404，收集器沿用上次資料。

下列排序綜合 Trending 新增星數、與 12/20 快照的星數差及相對成長、最近 push、README 摘要、版本發布、未結 issue 數變化，以及 Adam 的實際應用價值。Trending 星數與快照差值的時間窗口不同；新收錄專案無法計算快照成長。未結 issue 含 PR，數量變化僅是活動代理指標，尚未逐筆檢查討論品質。資料來自本次實際擷取，日期標籤為目標日，並非回溯至午夜的精確歷史數值。

| 專案 | 總星數 | Trending 今日 | 快照差值 | 相對成長 | 最近 push | 最新 Release | 未結 issue（變化） | 建議 |
|---|---:|---:|---:|---:|---|---|---:|---|
| [knolo-core](https://github.com/HiveForensics-AI/knolo-core) | 1,102 | 471 | +442 | 66.97% | 12/21 | v5.5.1 (10/10) | 1,222 (+114) | Deep research |
| [cinetic](https://github.com/Leonxlnx/cinetic) | 8,297 | 1,919 | +1,955 | 30.83% | 12/19 | v3.0.0 (12/16) | 25 (+8) | Demo content |
| [anarlog](https://github.com/fastrepl/anarlog) | 12,300 | 791 | +830 | 7.24% | 12/21 | desktop_v2.0.20 (12/18) | 21 (+1) | Deep research |
| [agentic-awesome-skills](https://github.com/sickn33/agentic-awesome-skills) | 53,371 | 752 | +815 | 1.55% | 12/21 | v22.9.0 (12/20) | 19 (+13) | Skill candidate |
| [orca](https://github.com/stablyai/orca) | 201,551 | — | +3,175 | 1.60% | 12/21 | v1.4.317 (12/21) | 15,327 (+321) | Watch |
| [jcode](https://github.com/1jehuang/jcode) | 23,344 | 454 | +431 | 1.88% | 12/21 | v1.11.7 (12/19) | 1,182 (+10) | Watch |
| [context-mode](https://github.com/mksglu/context-mode) | 43,598 | — | +486 | 1.13% | 12/21 | v2.2.23 (12/21) | 41 (+6) | Skill candidate |
| [graphify](https://github.com/Graphify-Labs/graphify) | 163,490 | — | +415 | 0.25% | 12/20 | v0.9.132 (12/20) | 2,062 (+1) | Deep research |
| [MengTo/Skills](https://github.com/MengTo/Skills) | 12,088 | 462 | 新收錄 | — | 12/21 | bw (12/01) | 22 (—) | Demo content |

## 專案分析

1. **knolo-core｜知識交換與 MCP**。README 說明可將知識打包為可驗證的 Knowledge Image，以 digest 固定版本並透過 MCP 掛載。相對成長最高，適合研究 know metabiz wiki 的跨 agent 知識版本管理與出處追蹤。風險是未結 issue 遠多於星數，近期增加 114，且 release 距今逾兩個月；需要先檢視 issue 分布、格式相容性與權限控制，再用公開文件驗證。
2. **cinetic｜程式化動態影片**。README 展示 v3 動態設計影片，適合 Adam 課程預告、產品發布短片與 AI 內容製作示範。今日 Trending 1,919 星、快照成長 30.83%，且近期發布新版本。風險為素材授權、渲染品質、字型與不同裝置輸出一致性；可用自製素材做短片測試。
3. **anarlog｜本機 AI 會議筆記**。README 定位為本機優先的開源會議筆記，描述包含 SQLite、BYOK 與免會議機器人模式。適合 AI 辦公自動化課程及會議摘要轉 wiki 草稿。近期版本與成長同時具備，風險是錄音同意、模型呼叫是否傳輸內容、繁中辨識品質與逐字稿保存政策，需逐項驗證。
4. **agentic-awesome-skills｜跨平台技能目錄**。README 記錄 3,882 個技能與版本 v22.9.0，描述包含 CLI、MCP 及技能選擇能力。適合 Adam 課程的 Skills 探索流程與內部技能庫選材。風險是大量第三方技能的來源、授權、品質與執行權限差異；先挑單一辦公技能做人工審查。
5. **orca｜多 agent 編排**。以既有訂閱執行多個 coding agent，涵蓋桌面、行動及遠端環境。快照增加 3,175 星且當日發布版本，適合研究 Adam 團隊跨 agent 分工及遠端任務追蹤。未結 issue 增加 321，需評估維護負荷、訂閱服務限制、任務隔離及遠端權限。
6. **jcode｜Rust coding agent harness**。面向高負載多 agent 開發，近期 push 與 release 搭配 Trending 454 星。適合課程比較多 agent 任務排程、回饋與工作區隔離。未結 issue 1,182，需檢視穩定性、模型支援及跨平台安裝；先觀察版本修復。
7. **context-mode｜本機工具輸出管理**。README 描述將大量工具輸出移出 agent context 與本機索引能力。適合 Adam 的 Codex Skills、長時間資料收集與辦公報表工作流，驗證節省 token 同時維持資訊完整。最新 release 為當日，授權欄位為 NOASSERTION，需確認實際授權、索引資料保留及結果截斷風險。
8. **graphify｜程式與文件知識圖譜**。描述涵蓋程式、文件、SQL 與 PDF 的可查詢知識圖譜，可用於 know metabiz wiki 的專案關係索引與開發交接課程。雖相對成長較低，近期 release 和 push 顯示持續維護。風險是關聯抽取正確率、索引更新成本以及內部程式碼與文件存取邊界。
9. **MengTo/Skills｜設計與開發案例技能**。README 提供由 landing page、遊戲及影片案例抽出的技能，適合 Adam 設計實作課程與內容案例。今日新增 462 星，首次收錄，明日才有可比較快照。風險是示範效果是否可重現、案例素材授權，以及技能對模型版本的依賴。

## 明日觀察清單（2026-12-22）

- knolo-core：確認相對成長能否持續，檢查 issue 是否集中於自動化與重大缺陷，追蹤新 release。
- cinetic、MengTo/Skills：追蹤影片與設計技能第二日星數、文件新增及範例可重現性。
- anarlog：追蹤桌面版本修復與會議資料匯出，評估繁中會議摘要到 wiki 的最小流程。
- agentic-awesome-skills、context-mode：檢查技能目錄更新、授權與本機資料管理，挑一個技能做小規模測試。
- orca、jcode：觀察多 agent 任務隔離相關 issue 及版本修復速度。
- graphify：觀察知識圖譜增量更新與來源追溯能力，對照 know metabiz wiki 的需求。

資料來源：[GitHub Trending daily](https://github.com/trending?since=daily)、同目錄 repos.json、report.md 與 snapshots，以及 2026-12-20 快照。專案功能依本次 GitHub 描述及 README 摘要整理，尚未實際安裝測試。
