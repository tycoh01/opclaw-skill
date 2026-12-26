---
name: skills-index
description: Master index of Tycoh's OpenClaw skill collection. Use first to route any task to the right skill. Trigger on skills index, 主索引, skill 目錄, 有哪些 skill.
user-invocable: true
---

# Skills Index — OpenClaw Skill 主索引

本檔是 Tycoh 的 OpenClaw skill 收藏的主索引（master index），本身也是一個 skill：先用它找到正確的 skill，再讀那個 skill 的全文執行，不要憑索引裡的一句話摘要就動手。

- Drive 位置：`skills/skills-index-SKILL.md`（放在 `skills/` 資料夾根部）
- 安裝後位置：`~/.openclaw/workspace/skills/skills-index/SKILL.md`
- 呼叫方式：`/skills-index`
- 涵蓋範圍：現有八個 skill（見下方索引表）

## 1. Purpose — 先查索引，再執行

Agent 收到任務時，依下列順序處理：

1. **先查本索引。** 用任務中的關鍵詞比對索引表的 trigger 詞，
   找出對應的 skill。
2. **讀該 skill 全文。** 索引只負責路由，不取代 skill 本身的
   workflow、判準與檢查清單。摘要與全文衝突時，以全文為準。
3. **依該 skill 執行。** 遵守它的核心紀律與順序，
   尤其是「型／假設／來源先於資料與數字」這條共同紀律。
4. **回報時點名用了哪個 skill**，讓使用者一眼能糾正路由錯誤。

### 多個 skill 適用時的組合規則

- **先方法、後產出。** 方法論 skill 決定怎麼想，
  產出型 skill 決定怎麼寫；先讀方法論，再讀產出格式。
- **Weber + Lakatos**：先用 `weber-ideal-type` 建構 ideal type
  與 observable implications，再用 `lakatos-research` 評估
  整個研究綱領是進步還是退化。兩者不可互換：前者管單一因果
  論證，後者管綱領的時間序列。
- **Business plan + memo pricing + stock quote**：
  `business-plan` 定策略與 competence，
  `client-memo-pricing` 把價格落到客戶文件，
  `stock-quote` 只在需要市場報價作證據時介入。
  三者的數字必須互相自洽，來源與日期要標明。
- **Headline gatekeeper + Weber**：先用 Weber 的 ideal type
  設計三種標題類型與預期效果，再用守門人判準寫大小標；
  A/B 測試時內文固定、只變大小標。
- **Prolog + Weber**：Weber 給因果機制的 ideal type，
  Prolog 把機制寫成可執行的 logic；logic 與 control 分開，
  不要為了跑得動而改掉 logic 的意思。
- 組合時**逐一讀完**每個 skill，不要只讀第一個就開始。
  若兩個 skill 的指示衝突，先指出衝突，再選較專門者，
  並在回報中說明。

## 2. 索引表（總表）

| name | 一句話用途 | trigger 詞 | slash command | 路徑 |
|---|---|---|---|---|
| `weber-ideal-type` | 用 Weber ideal type 指導 causal data 蒐集 | ideal type, Weber, 理想型, 因果資料蒐集 | `/weber-ideal-type` | `skills/weber-ideal-type/weber-ideal-type-SKILL.md` |
| `prolog-logic-control` | Prolog 與 Kowalski Algorithm = Logic + Control | Prolog, Kowalski, 邏輯程式 | `/prolog-logic-control` | `skills/prolog-logic-control/prolog-logic-control-SKILL.md` |
| `business-plan` | 商業計畫，含 competence 與 mobility barriers | business plan, 商業計畫, 行銷計畫, 募資 | `/business-plan` | `skills/business-plan/business-plan-SKILL.md` |
| `lakatos-research` | 用 Lakatos 研究綱領評估理論進退 | Lakatos, research programme, 研究綱領 | `/lakatos-research` | `skills/lakatos-research/lakatos-research-SKILL.md` |
| `stock-quote` | 股票報價的取得、驗算與呈現 | stock quote, 股票報價, 股價 | `/stock-quote` | `skills/stock-quote/stock-quote-SKILL.md` |
| `client-memo-pricing` | 在對客戶 memo 中正確填價格 | memo pricing, 報價單, 填價格 | `/client-memo-pricing` | `skills/client-memo-pricing/client-memo-pricing-SKILL.md` |
| `alexander-xiangqi` | 用亞歷山大陣式分析象棋攻防目標 | 象棋, xiangqi, 亞歷山大陣式 | `/alexander-xiangqi` | `skills/alexander-xiangqi/alexander-xiangqi-SKILL.md` |
| `headline-gatekeeper` | 許榮哲大小標守門人：寫不透支信任的標題 | 大小標, 標題, headline, 守門人 | `/headline-gatekeeper` | `skills/headline-gatekeeper/headline-gatekeeper-SKILL.md` |

路徑皆為 Google Drive 上的相對路徑（以 `skills/` 為根）。
安裝到 OpenClaw 後的路徑見第 6 節。

## 3. 分線地圖

八個 skill 分成四條線，同一條線內的 skill 彼此銜接，跨線組合時遵守第 1 節的組合規則。

### 方法論線：weber → lakatos → prolog

- `weber-ideal-type`：先建構 ideal type，推導因果機制與
  observable implications，再決定蒐集哪些 causal data。
- `lakatos-research`：把一連串理論看成研究綱領，
  以 novel facts 區分進步與退化。
- `prolog-logic-control`：把邏輯寫成可執行的程式，
  Algorithm = Logic + Control，兩者分工不混雜。
- 這條線回答「怎麼想、怎麼證明」，是其他線的地基。

### 商業線：business-plan → client-memo-pricing（stock-quote 為讀數字紀律）

- `business-plan`：市場、strategic groups、mobility barriers、
  competence、行銷與募資，策略先於數字。
- `client-memo-pricing`：把定價落實到客戶文件，
  含稅／未稅、折扣、總額驗算，誠實呈現。
- `stock-quote`：報價要有來源、日期與自洽驗證；
  它是整條商業線共用的「讀數字」紀律，不只是查股價。
- 這條線回答「賣什麼、憑什麼贏、價格怎麼寫」。

### 表達線：headline-gatekeeper

- `headline-gatekeeper`：大小標是守門人，
  用兩難、祕密缺口、反常吸引讀者，但承諾必須在內文兌現。
- 這條線回答「怎麼讓人讀下去，又不透支信任」。
  與方法論線組合時，ideal type 先於標題測試資料。

### 類比線：alexander-xiangqi

- `alexander-xiangqi`：以亞歷山大陣式（方陣、斜線陣、
  夥伴騎兵楔形突擊）類比象棋的攻擊與防守目標。
- 明確標示為類比模型，附限度，不是歷史宣稱。
- 這條線回答「跨領域類比怎麼用才不失真」。

### 共同紀律

> **型／假設／來源，先於資料與數字。**

先建構 ideal type、先寫明假設、先查證來源，再蒐集資料、填數字、下結論。順序倒置——先有資料或數字，事後再貼上型或標籤——是整套收藏共同禁止的反模式。
術語與數字有誤時先更正、再論證；類比要標明是類比。

## 4. 每個 skill 的條目

### 4.1 `weber-ideal-type`

- **用途**：用 Weber 的 ideal type 指導 causal data 的蒐集——
  先建構 ideal type、推導因果機制與 observable implications，
  再據此蒐集資料，以現實偏離理想型的方向做因果歸因。
- **Trigger**：ideal type、Weber、理想型、因果資料蒐集。
- **何時用**：經濟預測、政治論證、說故事模型等需要因果解釋，
  且容易先抓資料再找說法的任務。
- **何時不用**：純描述、純查事實、或評估整個研究綱領的進退
  （那是 `lakatos-research`）。
- **核心紀律**：ideal type 先於 causal data；
  禁止先蒐集資料或預測、事後貼 ideal type 標籤。
- **路徑**：`skills/weber-ideal-type/weber-ideal-type-SKILL.md`
- **安裝後**：`~/.openclaw/workspace/skills/weber-ideal-type/SKILL.md`
- **呼叫**：`/weber-ideal-type`

### 4.2 `prolog-logic-control`

- **用途**：Prolog 邏輯程式與 Kowalski 的
  Algorithm = Logic + Control，含 query、`is` 求解與
  lifting lemma 等核心概念。
- **Trigger**：Prolog、Kowalski、邏輯程式。
- **何時用**：寫或解釋 Prolog 程式、把規則寫成可執行邏輯、
  討論 logic 與 control 的分工。
- **何時不用**：一般命令式程式設計、與邏輯無關的除錯，
  或需要因果論證而非形式邏輯的任務。
- **核心紀律**：logic（是什麼）與 control（怎麼算）分開；
  改 control 不得改變 logic 的意思。
- **路徑**：`skills/prolog-logic-control/prolog-logic-control-SKILL.md`
- **安裝後**：`~/.openclaw/workspace/skills/prolog-logic-control/SKILL.md`
- **呼叫**：`/prolog-logic-control`

### 4.3 `business-plan`

- **用途**：撰寫 business plan，涵蓋市場分析、行銷
  （marketing）與募資（fundraising），含 competence 與
  Porter 的 mobility barriers、strategic groups。
- **Trigger**：business plan、商業計畫、行銷計畫、募資。
- **何時用**：新事業計畫、行銷定位、募資簡報的策略部分，
  尤其是要回答「在哪個 strategic group、憑什麼跨越障礙」。
- **何時不用**：只填一張報價單（用 `client-memo-pricing`）、
  只查股價（用 `stock-quote`），或沒有商業模式問題的寫作。
- **核心紀律**：competence 是跨越或築起 mobility barriers
  的資產；定位必須落在 competence 支撐得起的群組，
  禁止空喊先行者優勢。注意術語是 mobility barriers，
  不是 mobile barriers。
- **路徑**：`skills/business-plan/business-plan-SKILL.md`
- **安裝後**：`~/.openclaw/workspace/skills/business-plan/SKILL.md`
- **呼叫**：`/business-plan`

### 4.4 `lakatos-research`

- **用途**：用 Lakatos 的 research programme（研究綱領）
  評估理論：hard core、protective belt、正反 heuristic，
  以 novel facts 判斷綱領進步或退化。
- **Trigger**：Lakatos、research programme、研究綱領。
- **何時用**：評估一個理論傳統長期是進步還是退化、
  區分 ad hoc 修正與真正的新預測。
- **何時不用**：單一因果論證的建構（用 `weber-ideal-type`），
  或只需查單一事實的任務。
- **核心紀律**：進步 = 預測並證實 novel facts；
  只事後吸收反例的修正是退化，必須明說。
- **路徑**：`skills/lakatos-research/lakatos-research-SKILL.md`
- **安裝後**：`~/.openclaw/workspace/skills/lakatos-research/SKILL.md`
- **呼叫**：`/lakatos-research`

### 4.5 `stock-quote`

- **用途**：股票報價的取得、驗算與呈現，
  文中以 IBM 報價為 worked example，示範報價卡格式。
- **Trigger**：stock quote、股票報價、股價。
- **何時用**：查詢或呈現個股報價、把市場數字寫進文件或簡報，
  需要標明來源、日期與幣別時。
- **何時不用**：投資建議或買賣推薦（本 skill 只管報價正確），
  或對客戶的報價單填價（用 `client-memo-pricing`）。
- **核心紀律**：每個數字有來源與日期，彼此自洽驗算；
  過期數字要註明日期，不假裝即時。
- **路徑**：`skills/stock-quote/stock-quote-SKILL.md`
- **安裝後**：`~/.openclaw/workspace/skills/stock-quote/SKILL.md`
- **呼叫**：`/stock-quote`

### 4.6 `client-memo-pricing`

- **用途**：在對客戶的 memo／報價文件中填價格：
  單價、數量、小計、折扣、營業稅、總額與中文大寫金額，
  以及有效期、付款條件、交期與不含項目。
- **Trigger**：memo pricing、報價單、填價格。
- **何時用**：寄給客戶的報價、提案價格頁、合約金額欄位。
- **何時不用**：內部成本估算、股市報價（用 `stock-quote`），
  或還沒決定商業模式的定價策略討論（先用 `business-plan`）。
- **核心紀律**：逐項填價須有來源，禁止憑空填；
  含稅／未稅必須標明，小計、稅、總額三數驗算自洽，
  禁止假折扣與隱藏費用。
- **路徑**：`skills/client-memo-pricing/client-memo-pricing-SKILL.md`
- **安裝後**：`~/.openclaw/workspace/skills/client-memo-pricing/SKILL.md`
- **呼叫**：`/client-memo-pricing`

### 4.7 `alexander-xiangqi`

- **用途**：以亞歷山大陣式的攻擊目標與防守目標，
  類比分析象棋（xiangqi）的攻防：方陣正面壓力、
  斜線陣集中一翼、夥伴騎兵楔形突擊決定點、掩護接縫。
- **Trigger**：象棋、xiangqi、亞歷山大陣式。
- **何時用**：象棋局面分析、攻防目標排序，
  或用軍事陣式類比說明棋理。
- **何時不用**：需要引擎級精算的殘局、歷史軍事考證，
  或把類比當史實宣稱的場合。
- **核心紀律**：這是類比模型，不是歷史宣稱；
  每項映射附棋理理由與類比限度，先補最弱接縫。
- **路徑**：`skills/alexander-xiangqi/alexander-xiangqi-SKILL.md`
- **安裝後**：`~/.openclaw/workspace/skills/alexander-xiangqi/SKILL.md`
- **呼叫**：`/alexander-xiangqi`

### 4.8 `headline-gatekeeper`

- **用途**：許榮哲（原指令誤寫「許哲榮」）的大小標守門人：
  大標＝人物 × 目標 × 阻礙／兩難 × 祕密缺口，
  小標補背景、代價與閱讀承諾，守住不透支信任的底線。
- **Trigger**：大小標、標題、headline、守門人。
- **何時用**：新聞、文章、貼文的大小標撰寫與檢查，
  或判斷標題是否淪為標題黨。
- **何時不用**：內文本身的論證建構（先用方法論線），
  或不需要吸引閱讀的內部文件標題。
- **核心紀律**：兩難、祕密缺口、反常是吸引力來源，
  但承諾必須在內文兌現、缺口必須在內文關閉。
- **路徑**：`skills/headline-gatekeeper/headline-gatekeeper-SKILL.md`
- **安裝後**：`~/.openclaw/workspace/skills/headline-gatekeeper/SKILL.md`
- **呼叫**：`/headline-gatekeeper`

## 5. 路由決策規則

### 關鍵詞比對優先序

1. **使用者明說 skill 名稱或 slash command**（如
   `/business-plan`、「用 headline-gatekeeper」）：
   直接採用，不再比對。
2. **trigger 詞精確命中**：任務出現索引表的 trigger 詞，
   路由到該 skill。中文與英文 trigger 同等有效。
3. **用途比對**：沒有 trigger 詞時，用「一句話用途」與
   「何時用」判斷任務性質最接近哪個 skill。
4. **何時不用排除**：命中 trigger 但落入「何時不用」的範圍時，
   改路由到該條目指名的替代 skill。

### 歧義時如何選

- **兩個 skill 都適用且互補**：依第 1 節組合規則一起用，
  先方法、後產出，並在回報中點名兩個 skill。
- **兩個 skill 都適用但互相排斥**：選較專門者
  （範圍小、判準具體的那個），並說明為什麼不用另一個。
- **歧義會實質改變結果**（例如「報價」是股價還是客戶報價單）：
  先看上下文——提到股票代號或市場是 `stock-quote`，
  提到客戶、memo、含稅是 `client-memo-pricing`；
  上下文仍無法判斷時，問使用者一句，不要猜。
- **名稱或術語疑似誤寫**（如「許哲榮」「mobile barrier」）：
  在回覆中點明正確讀法（許榮哲、mobility barriers），
  然後照正確版本執行，讓使用者一眼能糾正。

### 無匹配時怎麼辦

- **不要硬套。** 沒有對應 skill 時，明說「目前收藏中
  沒有對應的 skill」，再以一般能力完成任務。
- 不要把最接近的 skill 的判準搬到不相干的任務上；
  類比線的映射尤其不可外推成事實宣稱。
- 若同類任務反覆出現，可提議新建 skill；
  使用者同意後，依第 5 節末段更新本索引。

### 新 skill 加入時如何更新本索引

1. 在 Drive 建立 `skills/<name>/<name>-SKILL.md`，
   資料夾名與 skill name 一致。
2. 在索引表新增一列：name、一句話用途、trigger 詞、
   slash command、路徑。
3. 歸入分線地圖的一條線（或新增一條線並說明），
   寫明它與同線 skill 的銜接關係。
4. 在第 4 節新增條目：用途、trigger、何時用、何時不用、
   核心紀律一句、路徑、安裝後路徑、呼叫方式。
5. 若與既有 skill 有常見組合，補進第 1 節組合規則。
6. 在維護紀錄表新增一列，註明日期與變更內容。
7. 同步更新 Drive 上的 `skills/skills-index-SKILL.md`，
   不要留下第二份同名索引。

## 6. 安裝說明

### Drive 結構

```text
skills/
├── skills-index-SKILL.md        ← 本主索引
├── weber-ideal-type/weber-ideal-type-SKILL.md
├── prolog-logic-control/prolog-logic-control-SKILL.md
├── business-plan/business-plan-SKILL.md
├── lakatos-research/lakatos-research-SKILL.md
├── stock-quote/stock-quote-SKILL.md
├── client-memo-pricing/client-memo-pricing-SKILL.md
├── alexander-xiangqi/alexander-xiangqi-SKILL.md
└── headline-gatekeeper/headline-gatekeeper-SKILL.md
```

Drive 上的檔名加了 `<name>-` 前綴，避免八個檔案同名 `SKILL.md` 在搜尋時無法分辨。資料夾名即 skill name。

### 安裝到 OpenClaw

OpenClaw 只認資料夾內的 `SKILL.md`，所以安裝時把前綴拿掉、改回 `SKILL.md`：

```text
~/.openclaw/workspace/skills/<name>/SKILL.md
# <name> = skills-index, weber-ideal-type, prolog-logic-control,
# business-plan, lakatos-research, stock-quote,
# client-memo-pricing, alexander-xiangqi, headline-gatekeeper
```

步驟：

1. 從 Drive 下載整個 `skills/` 資料夾。
2. 對每個 skill，把 `skills/<name>/<name>-SKILL.md`
   改名為 `SKILL.md`，放入
   `~/.openclaw/workspace/skills/<name>/`。
3. 本索引同理：`skills/skills-index-SKILL.md` 改名為
   `SKILL.md`，放入
   `~/.openclaw/workspace/skills/skills-index/`。
4. 安裝後可用 `/skills-index` 呼叫本索引，
   再依索引路由到各 skill 的 slash command。

只安裝單一 skill 也可以：下載該資料夾、改名、放入對應位置。但建議連本索引一起安裝，agent 才知道何時用哪個。

## 7. 維護紀錄

| 日期 | 變更 |
|---|---|
| 2026-12-23 | 建立七個 skill：`weber-ideal-type`、`prolog-logic-control`、`business-plan`（含 competence 與 mobility barriers）、`lakatos-research`、`stock-quote`、`client-memo-pricing`、`alexander-xiangqi` |
| 2026-12-24 | 七個檔案改名加 `<name>-` 前綴，解決同名 `SKILL.md` 無法分辨的問題 |
| 2026-12-24 | 建立 Drive 的 `skills/` 目錄，將各 skill 資料夾移入 |
| 2026-12-24 | 新增 `headline-gatekeeper`（許榮哲大小標守門人），收藏增至八個 |
| 2026-12-24 | 建立本主索引 `skills-index`，放在 Drive `skills/` 根部 |

更新本索引時，在此表新增一列，格式：日期 | 變更內容。
