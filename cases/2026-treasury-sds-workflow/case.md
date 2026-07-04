# 出納資金作業系統——原型驅動需求收斂與 AI 規格書產線

**一句話摘要**：以互動原型收斂需求，AI 管線產出正式設計規格書。

## 問題背景
一家大型機構進行會計系統更新，其中出納（資金收付）作業橫跨收入、支出、資金調度、投資與保管品等多條業務線。需求散落在需求文件、歷次會議決議與承辦人口述之間，舊系統文件殘缺，若靠傳統文字規格往返，客戶難以想像未來系統的實際樣貌，需求收斂緩慢且容易反覆。

## 我的角色
於產業科技智庫的團隊專案中獨立負責出納模組：系統分析、與客戶討論流程優化、介面版面設計、互動原型與設計規格書（SDS）撰寫；訪談安排與整體專案推進由團隊協同進行。

## 做法
- **原型先行，畫面即規格**——不以文字規格開場，先把每個作業畫面做成可點擊的網頁互動原型，讓客戶「看得到才拍得了板」，把模糊需求連同流程優化與版面配置一次收斂成畫面層級的具體規格。
- **來源分級制度**——每條規格標注證據等級（需求文件明文 → 會議決議 → 客戶提供資料 → 原型畫面 → 分析師建議 → AI 推論），不確定的一律標記待確認、交回客戶決策，絕不替客戶做決定。
- **結構化單一事實來源**——規格內容以結構化文字檔維護，經自動化管線組裝成正式 Word 交付文件；改一處、全書一致。
- **批次節奏：每階段產出即停手**——AI 每完成一段即停，等分析師審閱、退修或放行後才進下一階段；判斷權永遠在人手上，AI 放大的是產能、不是決策。
- **術語治理**——術語決議表與撰寫禁令（不得自造詞、不得沿用舊系統過時用語），確保全書用語與客戶的實際作業慣例一致。

## 成果
- 完成涵蓋收入、支出、資金調度、投資、保管品、查詢報表與系統管理的設計規格書交付。
- 互動原型成為需求確認會議的共同討論基準，流程與版面的爭點在畫面上直接定案。
- 規格書全書術語一致、每條規格可追溯至證據來源。

## 技術棧
`React` `Vite` `Python` `Pandoc` `Mermaid` `SQLite` `Claude Code`

## 架構圖

```mermaid
flowchart LR
  subgraph sources[需求來源]
    A1[需求文件]
    A2[會議決議]
    A3[客戶提供資料]
  end
  B[互動原型<br>畫面驗證] --> C[結構化規格檔<br>單一事實來源]
  A1 --> B
  A2 --> B
  A3 --> B
  C --> D[自動組裝管線] --> E[正式 Word 交付文件]
  subgraph agents[多代理 AI 協作]
    F1[撰寫] --- F2[審查]
    F3[圖表] --- F4[格式檢查]
  end
  agents <--> G[(協調資料庫)]
  agents --> C
```

## 畫面

![互動原型 wireframe（示意重製）](assets/mock-treasury-wireframe.png)
*圖：互動原型線框稿（示意重製版・通用欄位重繪）——「畫面即規格」：每個欄位掛證據等級徽章，不確定項一律交回客戶決策。*

---
*EN: Systems analysis for the treasury module of a large-scale accounting system modernization — converging scattered requirements, process optimization and screen design through an interactive prototype, then producing the formal design specification via a structured single-source pipeline with multi-agent AI collaboration.*
