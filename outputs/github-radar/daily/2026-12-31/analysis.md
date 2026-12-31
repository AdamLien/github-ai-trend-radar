# GitHub AI 趨勢雷達｜2026-12-31

報告日依台北曆日，採集於 2027-01-01 台北時間執行。「今日星數」採 GitHub Trending Daily 當下頁面顯示的數值。快照差額和相對成長以本次與上一份快照比較，兩者的統計窗口可能不同。首次進入快照的專案缺少比較基線。優先看新增星數、相對成長、最近推送、README、發行和議題互動，再衡量課程與實務價值。[GitHub Trending Daily](https://github.com/trending?since=daily)

## 動能與維護訊號

推送、發行與議題日期採 UTC。議題欄為公開列表最近更新樣本中的一般議題，排除 PR。

| 專案 | 今日星數 | 總星數 | 12-30 快照差額 | 相對成長 | 最近推送 | 最新發行 | 議題更新抽查 |
|---|---:|---:|---:|---:|---|---|---|
| mattpocock/skills | 1,482 | 363,316 | +1,311 | +0.36% | 2026-12-28 | v1.3.2（2026-10-29） | 12-31 |
| opendatalab/MinerU | 971 | 90,349 | +909 | +1.02% | 2026-12-31 | mineru-4.5.8-released（2026-12-30） | 12-31 |
| firecrawl/firecrawl | 1,192 | 227,069 | +1,031 | +0.46% | 2026-12-31 | v2.11.0（2026-06-19） | 12-31 |
| 0x0funky/agent-sprite-forge | 1,251 | 15,669 | +1,172 | +8.08% | 2026-12-29 | v1.2.1（2026-12-29） | 12-31 |
| shinyobjectz/raea | 430 | 9,191 | +494 | +5.68% | 2026-12-31 | v0.3.1（2026-12-30） | 樣本未見 |
| bytedance/deer-flow | 403 | 88,110 | +391 | +0.45% | 2026-12-31 | v2.2.0（2026-11-04） | 12-31 |
| hatchet-dev/hatchet | 22 | 8,664 | 無基線 | — | 2026-12-31 | v0.123.4（2026-12-07） | 12-30 |

採集涵蓋 486 個專案，其中 9 個來自本次 Trending Daily。GitHub API 每組查詢上限 10，採集期間未偵測到限流。

## 優先評估

1. **mattpocock/skills｜Skill candidate**。README 把工程工作拆成可重複的代理技能，近期議題仍有互動。適合 Adam 課程示範如何把需求釐清、除錯和交付整理成明確步驟，也可改寫成辦公流程的檢核技能。導入前逐條審閱工具權限及與本地規範的衝突，避免直接套用整包流程。[專案](https://github.com/mattpocock/skills) · [議題](https://github.com/mattpocock/skills/issues)
2. **opendatalab/MinerU｜Deep research**。將 PDF 和 Office 文件轉成 Markdown／JSON，近期發行與議題互動都值得注意。拿公開的繁中手冊測試表格、掃描頁與欄位順序，評估是否能當作 know metabiz wiki 的匯入前處理。授權欄位為 NOASSERTION，部署前需查閱專案授權與模型權重條款。辨識錯誤可能直接進入知識庫，需抽樣回查原頁。[專案](https://github.com/opendatalab/MinerU) · [發行](https://github.com/opendatalab/MinerU/releases) · [議題](https://github.com/opendatalab/MinerU/issues)
3. **firecrawl/firecrawl｜Deep research**。為代理擷取網頁內容，近期推送及多則議題更新支持持續追蹤。可用公開產品頁做辦公自動化示範，讓 know metabiz wiki 的資料入口保留原網址和擷取時間。需評估 AGPL-3.0、擷取條款、費用及網頁內容帶入提示注入的風險。[專案](https://github.com/firecrawl/firecrawl) · [議題](https://github.com/firecrawl/firecrawl/issues)
4. **0x0funky/agent-sprite-forge｜Demo content**。透過技能產出角色、動畫、地圖與瀏覽器遊戲，近期版本及議題都有活動。相對增幅值得和大型專案一起看。適合 Adam 做一段從文字到可玩的 2D 原型示範，並檢查輸出一致性、第三方素材權利與人工修整成本。[專案](https://github.com/0x0funky/agent-sprite-forge) · [發行](https://github.com/0x0funky/agent-sprite-forge/releases) · [議題](https://github.com/0x0funky/agent-sprite-forge/issues)
5. **shinyobjectz/raea｜Demo content**。用 TypeScript 與本機 GPU 產生動態影像、3D 和遊戲，近期有發行。適合 Adam 用短片比較代理生成與人工調整的工作量。先用公開素材測試渲染穩定性與跨平台輸出，並確認授權。此次抽查未在最近更新的議題與 PR 混合樣本中看到一般議題。[專案](https://github.com/shinyobjectz/raea) · [發行](https://github.com/shinyobjectz/raea/releases) · [議題](https://github.com/shinyobjectz/raea/issues)
6. **bytedance/deer-flow｜Deep research**。把長任務拆成有沙箱、記憶及子代理的研究與產出流程。近期推送和議題互動支持用同一份公開資料測試市場研究摘要，記錄每個步驟的引用、耗時與人工介入。辦公導入要先限制工具權限、外部傳輸和模型成本。[專案](https://github.com/bytedance/deer-flow) · [議題](https://github.com/bytedance/deer-flow/issues)
7. **hatchet-dev/hatchet｜Watch**。為背景任務和代理編排提供持久化工作流。可評估長時間 wiki 匯入的重試、恢復及去重。先觀察熱門榜訊號能否延續，並用測試資料驗證重複執行是否產生重複寫入，衡量營運負擔。[專案](https://github.com/hatchet-dev/hatchet) · [發行](https://github.com/hatchet-dev/hatchet/releases) · [議題](https://github.com/hatchet-dev/hatchet/issues)

## 明日觀察清單

- **mattpocock/skills、agent-sprite-forge、raea**：記錄是否續留 Trending，比較相對增幅與新版本，並追蹤安裝與輸出品質回報。
- **MinerU、firecrawl**：看解析或擷取相關議題的維護者回覆，挑公開繁中 PDF、掃描表格與產品頁作為 wiki 匯入樣本。
- **deer-flow、hatchet**：跟進長任務恢復、權限及重試相關議題，評估哪個值得加入辦公自動化實測。
