# GitHub AI 趨勢雷達｜2026-12-23

觀測於台北時間 2026-12-24，歸入前一個日曆日 2026-12-23。本次共收錄 463 個搜尋、歷史追蹤、固定觀察及 Trending 專案，其中 18 個來自即時日榜。頁面顯示的「今日新增」依 GitHub 日榜口徑，與兩次雷達快照的差值分開看。 [GitHub Trending 日榜](https://github.com/trending?since=daily)

## 今日重點

NOCA 的日榜新增與快照增幅同步突出，值得先做隔離環境的操作驗證。cinetic 和 anarlog 各自對應內容製作與辦公自動化，可以用小型案例評估是否節省時間。Graphify 本次未上日榜，仍值得用 know metabiz wiki 的真實文件結構測試引用品質。

GitHub API 收集以 `--limit 10` 完成，未偵測到限流。部分歷史追蹤專案的 API 回傳 404，收集器沿用最後一次取得的資料。

## 優先觀察

快照成長率以增量除以前次星數。排序綜合日榜新增、快照增量與相對成長、近期 push、README、發布及 issue 活動，再按 Adam 的用途取捨。Push 與 release 日期採 UTC，issue 日期採台北時間。

### 1. NVIDIA/NOCA｜Deep research

- **用途**　在隔離主機上以 CLI 驅動桌面、瀏覽器與終端工作流程，適合觀察電腦操作代理如何跨介面完成任務。 [專案與 README](https://github.com/NVIDIA/NOCA)
- **動能**　總星 10,563，日榜新增 2,976，快照增量 +2,731（+34.87%，對比 2026-12-22）。最近 push 2026-12-23，已取得 README 摘要，最近 release 2026-12-23。 [Releases](https://github.com/NVIDIA/NOCA/releases)
- **Issue 活動與風險**　#158 於 12/24 已關閉，2 則留言。畫面辨識誤差可能觸發寫入或誤送資料，瀏覽器畫面也可能含有提示注入。 [Issue #158](https://github.com/NVIDIA/NOCA/issues/158)
- **Adam 應用**　在 Adam 的 AI 辦公自動化課用沙盒展示跨系統讀取與人工確認，量測任務成功率與誤操作。

### 2. Leonxlnx/cinetic｜Demo content

- **用途**　以 coding agent 從程式碼產出產品發表影片與動態設計。 [專案與 README](https://github.com/Leonxlnx/cinetic)
- **動能**　總星 11,261，日榜新增 1,287，快照增量 +1,179（+11.69%，對比 2026-12-22）。最近 push 2026-12-19，已取得 README 摘要，最近 release 2026-12-16。 [Releases](https://github.com/Leonxlnx/cinetic/releases)
- **Issue 活動與風險**　#65 於 12/22 有更新，仍開啟。腳本生成的畫面仍需人工校對，字型、素材和輸出規格也要逐項確認。 [Issue #65](https://github.com/Leonxlnx/cinetic/issues/65)
- **Adam 應用**　把 know metabiz wiki 案例的固定腳本做成 30 秒片段，量測出片時間與修改成本。

### 3. fastrepl/anarlog｜Demo content

- **用途**　提供本機優先的 AI 會議筆記，以 SQLite 保存資料並支援自備模型金鑰。 [專案與 README](https://github.com/fastrepl/anarlog)
- **動能**　總星 13,660，日榜新增 648，快照增量 +614（+4.71%，對比 2026-12-22）。最近 push 2026-12-23，已取得 README 摘要，最近 release 2026-12-23。 [Releases](https://github.com/fastrepl/anarlog/releases)
- **Issue 活動與風險**　#9250 於 12/23 已關閉。本機儲存與推論資料流是兩回事，實際傳輸範圍取決於模型設定，會議逐字稿也涉及同意與保存期限。 [Issue #9250](https://github.com/fastrepl/anarlog/issues/9250)
- **Adam 應用**　用模擬會議展示逐字稿、待辦與人工核准後回寫 know metabiz wiki 的流程。

### 4. nextlevelbuilder/ui-ux-pro-max-skill｜Skill candidate

- **用途**　把版型、色彩、排版與介面設計建議整理成 coding agent 可載入的設計技能。 [專案與 README](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill)
- **動能**　總星 168,178，日榜新增 1,255，快照增量 +1,237（+0.74%，對比 2026-12-22）。最近 push 2026-12-23，已取得 README 摘要，最近 release 2026-08-13。 [Releases](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill/releases)
- **Issue 活動與風險**　#614 於 12/23 有更新，4 則留言。通用建議可能違反品牌和無障礙要求，導入前需檢查技能指令、依賴與輸出。 [Issue #614](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill/issues/614)
- **Adam 應用**　在 Adam 課程比較同一份辦公儀表板設計簡報載入技能前後的成果，用相同的可讀性與任務完成率標準驗收。

### 5. MengTo/Skills｜Skill candidate

- **用途**　提供面向設計師及開發者的 Codex、Claude 與 Cursor 工作流程技能。 [專案與 README](https://github.com/MengTo/Skills)
- **動能**　總星 13,525，日榜新增 571，快照增量 +547（+4.21%，對比 2026-12-22）。最近 push 2026-12-21，已取得 README 摘要，最近 release 2026-12-01。 [Releases](https://github.com/MengTo/Skills/releases)
- **Issue 活動與風險**　#28 於 12/22 有更新，仍開啟。工具之間的安裝路徑、權限和素材來源可能不同，版本更新節奏也需實測。 [Issue #28](https://github.com/MengTo/Skills/issues/28)
- **Adam 應用**　選一項設計技能做跨工具課程練習，保存相同輸入與評分表，方便學生比較。

### 6. google/skills｜Skill candidate

- **用途**　整理 Google 產品與技術的代理技能，提供任務指示及工具使用方式。 [專案與 README](https://github.com/google/skills)
- **動能**　總星 27,048，日榜新增 430，快照增量 +449（+1.69%，對比 2026-12-22）。最近 push 2026-12-23，已取得 README 摘要，API 未回傳正式 release。 [Releases](https://github.com/google/skills/releases)
- **Issue 活動與風險**　#240 於 12/21 有更新，2 則留言。技能能動用的資料取決於實際帳戶權限，API 與技能版本也可能各自更新。 [Issue #240](https://github.com/google/skills/issues/240)
- **Adam 應用**　用測試帳戶練習受限權限的 Google 文件整理與來源連結回填，作為辦公自動化課程單元。

### 7. earendil-works/pi｜Deep research

- **用途**　提供統一 LLM API、代理迴圈、終端介面及 coding agent CLI，可用來研究模型與工具的執行邊界。 [專案與 README](https://github.com/earendil-works/pi)
- **動能**　總星 128,857，日榜新增 534，快照增量 +468（+0.36%，對比 2026-12-22）。最近 push 2026-12-23，已取得 README 摘要，最近 release 2026-12-21。 [Releases](https://github.com/earendil-works/pi/releases)
- **Issue 活動與風險**　#9656 於 12/23 有更新，17 則留言。工具可用範圍和模型相容性會影響可重現性，延伸功能仍需逐項檢查權限。 [Issue #9656](https://github.com/earendil-works/pi/issues/9656)
- **Adam 應用**　把 wiki 查找、引用驗證與草稿核准拆成可觀察的步驟，作為 Adam 的進階 agent 編排教材。

### 8. Graphify-Labs/graphify｜Watch

- **用途**　把程式碼、文件、SQL schema 與 PDF 轉成可查詢的知識圖譜。 [專案與 README](https://github.com/Graphify-Labs/graphify)
- **動能**　總星 164,285，本次未列日榜，快照增量 +417（+0.25%，對比 2026-12-22）。最近 push 2026-12-20，已取得 README 摘要，最近 release 2026-12-20。 [Releases](https://github.com/Graphify-Labs/graphify/releases)
- **Issue 活動與風險**　#6289 於 12/23 有更新，1 則留言。解析涵蓋率、過期索引與權限繼承會影響答案可靠性，查詢結果需要回查原始頁面。 [Issue #6289](https://github.com/Graphify-Labs/graphify/issues/6289)
- **Adam 應用**　用 know metabiz wiki 的非敏感樣本對照 Markdown 原文搜尋與圖譜查詢，記錄來源命中率與更新成本。

## 明日觀察清單｜2026-12-24

- **NOCA**　核對下一份日榜、快照相對成長和新 issue，優先檢查失敗復原及瀏覽器與終端的權限邊界。 [Issues](https://github.com/NVIDIA/NOCA/issues)
- **anarlog**　追蹤匯出格式、模型資料流與逐字稿修正相關 issue，確認能否產出帶來源的 wiki 待辦。 [Issues](https://github.com/fastrepl/anarlog/issues)
- **cinetic**　確認星數加速是否持續，並檢查近期發布與可重現的範例輸出。 [Releases](https://github.com/Leonxlnx/cinetic/releases)
- **Graphify**　追蹤 Markdown 引用及增量更新相關 issue，評估是否適合成為 know metabiz wiki 練習。 [Issues](https://github.com/Graphify-Labs/graphify/issues)
- **google/skills、MengTo/Skills**　比較技能更新、跨工具支援和課程範例所需權限。 [Google skills](https://github.com/google/skills) · [MengTo Skills](https://github.com/MengTo/Skills)
