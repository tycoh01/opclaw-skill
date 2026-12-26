---
name: meek-rules-cause-tracking
description: Track causal direction with Meek orientation rules on a PAG: skeleton, v-structures, background knowledge, then R1-R4 closure. Trigger on Meek rules, causal search, FCI, PAG, 因果方向, 追蹤因果.
user-invocable: true
---

# Meek Rules Cause Tracking：用 Meek rules 追蹤因果方向

## 1. Purpose

- 追蹤一組變數之間「哪個方向被邏輯蘊含、哪個方向仍未定」。
- 輸入是 skeleton、v-structures、背景知識（background knowledge）；輸出是 closure 後的圖，加上一份逐邊的定向紀錄。
- 核心問題不是「最可能的圖是哪一張」，而是：「在所有與資料和背景知識相容的因果圖中，哪些方向都成立？」

先講清版本分界，免得術語錯位：

- **Meek rules R1–R4**（Meek 1995）原本作用在 PDAG 上：假設 causal sufficiency、無 selection bias，輸出 CPDAG；加入背景知識後輸出 MPDAG（maximally oriented PDAG）。
- 容許 latent confounder 或 selection bias 時，圖要換成PAG（partial ancestral graph），定向規則換成 Zhang（2008）完成的 FCI orientation rules R0–R10。其中 R1–R3 與 Meek 版形狀相近但邊端標記不同，R4 則完全不同（discriminating path），不可混用編號。
- 本 skill 以 Meek R1–R4 為主軸；一旦不能假設causal sufficiency，就切換到 PAG／FCI 表示法，並在報告中明說切換，不要把 Meek closure 硬套在 ○ 標記上。

## 2. When to use

- 已有條件獨立（conditional independence, CI）檢定結果，或已有 skeleton，想知道哪些邊的方向被迫如此。
- 有時間順序、介入結果、領域知識等背景知識，想看它能連鎖定向多少條邊。
- 設計下一步資料蒐集：先找出未定邊，再決定要量什麼、介入什麼，才能定向。
- 檢查一份因果宣稱：宣稱的方向是被蘊含的，還是只是與資料相容的其中一種選法。

## 3. When NOT to use

- 不是統計檢定工具本身：skeleton 怎麼估計、CI test 用哪一種、顯著水準怎麼定，不在本 skill 範圍。
- 不替代實驗設計：closure 推不出的方向，要靠介入、時間序或工具變數去定，不是靠再套一次規則。
- 相關不等於方向已定：skeleton 有邊只表示「任何條件集都分不開」，不表示誰造成誰。
- 不要用來估計效應大小：方向被蘊含，不代表 effect size 已識別，更不代表數值可信。
- 有回饋迴路（cycle）或同時性時不要硬套：Meek rules 假設底層是 DAG（無環）。

## 4. 核心紀律：方向不是猜的，是被蘊含的

1. **只定向被蘊含的方向。**一條邊定向為 A → B，意思是：每一個與 CI 事實和背景知識相容的 DAG（或 MAG）裡，這條邊都是 A → B。少一個反例圖都不行。
2. **推不出來就留未定。** PDAG 裡留 A — B，PAG 裡留 circle mark ○。未定不是失敗，未定是誠實的輸出；硬定向才是錯誤。
3. **closure 是邏輯，不是投票。** R1–R4 反覆套用到不再變化為止（fixed point）。套用順序不影響最終結果（在輸入可擴展的前提下）；若順序影響結果，表示輸入互相矛盾，先停下來查。
4. **sound 與 complete 是相對假設說的。** Meek 證明：無背景知識時 R1–R3 給出 maximally oriented graph；背景知識與 pattern 相容時，R1–R4 加背景知識定向給出相對該知識的 maximally oriented graph。假設（Markov、faithfulness、causal sufficiency）不成立，保證就不成立。
5. **型先於資料。**這與 Weber ideal type 同一條紀律：先建構假設結構——變數、時間順序、禁止與必須的方向——再讓規則告訴你：哪些方向已被蘊含、哪些未定邊值得去蒐集新資料。不要先蒐集一堆資料、跑出圖，再事後貼上因果故事。

## 5. 前置概念

### 5.1 DAG、PDAG、CPDAG、MPDAG

- **DAG**（directed acyclic graph）：每條邊有方向、無有向環。A → B 讀作 A 是 B 的直接原因（相對變數集而言）。
- **PDAG**（partially directed acyclic graph）：有些邊已定向（→），有些未定（—）。未定邊表示兩個方向各有相容的 DAG。
- **CPDAG**（completed PDAG，又稱 essential graph）：代表一整個 Markov equivalence class——所有蘊含相同 CI 事實的 DAG。定向邊＝在 class 每個 DAG 中方向相同；未定邊＝方向在 class 內可翻轉。
- **MPDAG**：CPDAG 再加入相容的背景知識並 closure 後的結果；代表「equivalence class ∩ 背景知識」。

兩個 DAG Markov equivalent，若且唯若skeleton 相同且 v-structures 相同（Verma–Pearl）。所以 CI 事實最多只能定到 equivalence class，這正是未定邊存在的根本原因。

### 5.2 Skeleton 與 v-structure

- **Skeleton**：把圖的邊只留相鄰關係、去掉方向。A、B 相鄰，若且唯若不存在條件集 S 使 A ⊥ B | S。刪邊時要記錄 separating set（sepset），定向階段要用。
- **Unshielded triple**：A — B — C，且 A、C 不相鄰。
- **V-structure**（unshielded collider）：unshielded triple 定向為 A → B ← C。判準：B 不在 sepset(A, C) 裡，則定向為 collider；B 在 sepset 裡，則不是 collider。這是 CI 事實能直接給出的第一批方向。

### 5.3 d-separation 與 m-separation

- **d-separation**：DAG 中判斷 CI 的圖形判準。路徑被條件集 S 阻斷，若路徑上有 chain／fork 的中間點在 S，或 collider 的中間點及其後代都不在 S。
- **m-separation**：d-separation 在 ancestral graph（容許 ↔ 與 — 邊）上的對應版本，FCI／PAG 使用。
- **Causal Markov condition**：圖中的 d-separation蘊含分布中的 CI。
- **Faithfulness**：反過來也成立——分布中每個 CI都對應圖中的 d-separation，沒有參數剛好抵消出來的假獨立。近似違反（弱效應、近抵消）會讓有限樣本定向不穩。

### 5.4 Causal sufficiency：PC 與 FCI 的分界

- **Causal sufficiency**：任兩個觀測變數的共同原因若存在，也在觀測變數集裡；且無 selection bias。成立時用 PC 類方法，輸出 CPDAG，Meek rules 適用。
- 不成立（可能有 latent confounder 或 selection bias）時用 FCI，輸出 PAG，定向用 Zhang R0–R10。
- 選哪邊是假設問題，不是偏好問題：該用 FCI 卻用 PC，會得到「看似定向、其實是假象」的邊。

### 5.5 PAG 與三種邊端標記

PAG 代表一組 MAG（maximal ancestral graph）的 equivalence class。每條邊的兩個端點各有一個標記：

- **Tail（—）**：A —* B 的 tail 在 A 端，表示 A 是 B 的 ancestor（在 class 每個 MAG 中）。
- **Arrowhead（→ 的箭頭端）**：A *→ B，表示 B 不是 A 的 ancestor（在任何相容 MAG 中都不是）。
- **Circle（○）**：該端是 tail 還是 arrowhead 未定，兩種在 class 內都出現。

常見邊型讀法：

- A → B：A 是 B 的 ancestor，B 不是 A 的 ancestor。注意：ancestor 不必然是直接原因。
- A ↔ B（bidirected）：兩端 arrowhead，表示有 latent confounder，A、B 互不為 ancestor。
- A — B（undirected，PAG 中）：兩端 tail，典型來源是 selection bias（條件在共同後代上）。
- A ○→ B：B 不是 A 的 ancestor 已定，但 A 是否為 B 的 ancestor 未定（可能是 →，也可能是 ↔）。
- A ○—○ B：兩端皆未定，方向資訊最少。

### 5.6 Latent confounder 與 selection bias 如何表現

- **Latent confounder** L：L → A、L → B，L 未觀測。在 MAG 中畫成 A ↔ B；它會製造無法用觀測變數條件掉的相鄰。
- **Selection bias**：樣本條件在 selection variable S 上（S 常是某變數的後代）。在 MAG 中可表現為 undirected edge。
- 兩者都破壞 causal sufficiency；看到 ↔ 或 PAG 的 —，先想這兩個來源，不要急著讀成直接因果。

## 6. Workflow

每步寫清 input、decision、反證（什麼證據會推翻這一步）。

### Step 1：定義變數與背景知識（型先於資料）

- Input：研究問題、候選變數、時間順序、已知機制。
- Decision：列變數表（定義、量測時點、單位）；背景知識分兩類寫：required（必須 A → B）與 forbidden（禁止 A → B，含時間上不可能的方向）；明說是否假設 causal sufficiency、無 selection bias。
- 反證：變數定義含糊、量測時點倒置、背景知識只是「覺得應該如此」而非可查的來源——這類知識只能當假設標籤，不能當 required 邊。

### Step 2：找 skeleton

- Input：資料或 CI 事實清單、CI test 與其假設。
- Decision：從完全圖出發，逐對尋找 sepset；找到 A ⊥ B | S 就刪 A—B 邊並記錄 S。FCI 路線還要做 Possible-D-SEP 階段的額外刪邊。
- 反證：刪邊只靠單一檢定、p 值貼著門檻、換 test 或換 α skeleton 就大變——標記這些邊為不穩，後續定向結論要附條件。

### Step 3：定向 v-structures

- Input：skeleton、每對非相鄰變數的 sepset。
- Decision：對每個 unshielded triple A — B — C，若 B ∉ sepset(A, C)，定向 A → B ← C；若 B ∈ sepset(A, C)，不定向為 collider。同一條邊被兩個 v-structure 要求相反方向＝衝突，先記錄。
- 反證：sepset 不唯一且結論隨 sepset 選擇而變（ambiguous triple）——用 conservative／majority 規則或標記未定，不要挑一個順眼的。

### Step 4：套用背景知識邊

- Input：Step 1 的 required／forbidden 清單、Step 3 的圖。
- Decision：逐條把 required 邊定向；forbidden 邊若相鄰，定向為反方向。每套一條就檢查：是否與既有定向衝突、是否製造有向環、是否製造新的 v-structure。衝突表示背景知識與 CI 事實不相容，停下來報告，不要默默改資料或改知識。
- 反證：背景知識本身來源不可查，或與時間順序矛盾——降級為假設，不進 closure。

### Step 5：Meek rules R1–R4 closure

- Input：Step 4 的 PDAG（或 PAG 路線的圖，改用 Zhang 規則）。
- Decision：反覆掃描所有未定邊，任一規則前提成立就定向，並記錄「哪條規則、用了哪些邊」；直到完整一輪無新定向（fixed point）。無背景知識時 R1–R3 已足夠；有背景知識時 R4 可能用得上，一併檢查。
- 反證：同一邊被不同規則要求相反方向，或 closure 結果隨套用順序而變——輸入不可擴展（non-extendable），回到 Step 2–4 查哪個 CI 判斷或知識條目出錯。

### Step 6：讀出被蘊含與未定

- Input：closure 後的圖與定向紀錄。
- Decision：分三份清單：(a) 被蘊含的方向（附規則鏈）；(b) 未定邊（PDAG 的 —、PAG 的 ○）；(c) 非相鄰對（CI 事實支持無直接邊）。對每條被蘊含方向，能說出「反方向會製造什麼」（新 v-structure 或有向環），才算真的讀懂。
- 反證：說不出反方向的代價，或定向只來自背景知識而非規則——分開標記「知識給的」與「規則推的」。

### Step 7：設計能定向未定邊的下一步資料

- Input：未定邊清單。
- Decision：逐邊選手段：介入（do-operator，隨機或自然實驗）、時間序量測（縱貫資料）、工具變數、量測疑似 latent confounder、或加入新變數改變 unshielded triple 結構。先寫預測：若 A → B 應看到什麼、若 B → A 應看到什麼，再去蒐集——這是 ideal type 指導資料蒐集的落點。
- 反證：新資料對兩個方向的預測相同（例如只增加同型相關資料）——換設計，不要浪費樣本。

### Step 8：報告，區分「被蘊含」與「假設」

- Input：Step 6 三份清單、假設清單。
- Decision：報告開頭先列假設（Markov、faithfulness、causal sufficiency 有無、selection bias 有無）；結論逐邊標記來源：CI 事實／v-structure／背景知識／Meek 規則編號。未定邊明說未定，並附 Step 7 的下一步。
- 反證：讀者無法分辨哪條方向是推出來的、哪條是假設進去的——重寫報告，這是本 skill 的紅線。

## 7. Meek rules R1–R4 逐條

以下採 Meek（1995）PDAG 版的現代標準陳述。記號：A — B 未定邊，A → B 已定向邊，「不相鄰」指 skeleton 中無邊。四條規則的共同邏輯：反方向會製造新的 v-structure 或有向環，兩者都被 CI 事實與無環假設禁止，所以只剩一個方向。

### R1：避免新 v-structure

陳述：若 A → B — C，且 A、C 不相鄰，則定向 B → C。

```text
A ──→ B ─── C      A、C 不相鄰
        ⇒
A ──→ B ──→ C
```

直覺：若反過來 C → B，就形成 A → B ← C，一個新的 unshielded collider；但 v-structures 已由 sepset 定完，這個 collider 不在其中，矛盾。所以 B — C 只能是 B → C。

### R2：避免有向環

陳述：若 A — B，且已有有向路徑 A → C → B（更一般地 A → … → B），則定向 A → B。

```text
A ─── B
│     ▲
▼     │
C ────┘   即 A → C → B
        ⇒  A ──→ B
```

直覺：若反過來 B → A，就形成 A → C → B → A 的有向環，違反 DAG 無環假設。所以 A — B 只能是 A → B。

### R3：兩條路都逼出同一方向

陳述：若 A — B、A — C、A — D 皆未定，C → B、D → B，且 C、D 不相鄰，則定向 A → B。

```text
    C ──→ B
   ╱     ▲
  A      │
   ╲     │
    D ───┘   C、D 不相鄰；A—B、A—C、A—D 未定
        ⇒  A ──→ B
```

直覺：若反過來 B → A，為避免在 A 處形成新 collider C → A ← D，A — C 與 A — D 至少一條要背離 A，例如 A → C；但 A → C 與 C → B、B → A 又成環。兩條路都走不通，所以 A — B 只能是 A → B。

### R4：背景知識下才需要的規則

陳述：若 A — B、A — C 未定，C → D → B，A 與 D 相鄰，且 C、B 不相鄰，則定向 A → B。

```text
A ─── B
│╲    ▲
│ ╲   │
C ──→ D    A—B、A—C 未定；A、D 相鄰；C、B 不相鄰
        ⇒  A ──→ B
```

直覺：若反過來 B → A，看 A — C：若 C → A，形成 C → A ← B，而 C、B 不相鄰，是新 v-structure，禁止；若 A → C，則 A → C → D → B → A 成環，禁止。所以 A — B 只能是 A → B。R4 只在加入背景知識定向後才可能觸發；純 CI 事實的 pattern 用 R1–R3 已 complete。

### 編號警告：不要與 Zhang FCI 規則混編

- Zhang（2008）FCI 規則也叫 R1–R10，但作用在 PAG 的邊端標記上：例如 Zhang R1 是「α *→ β ○—* γ 且 α、γ 不相鄰⇒ β → γ」（* 為任意標記）。
- Zhang R4 是 discriminating path 規則，與 Meek R4 毫無關係。
- 報告中寫規則編號時，註明版本：「Meek R1」或「Zhang R1」，不要只寫 R1。

## 8. Worked example

以下 CI 事實為 illustrative（示意），不是真實資料的檢定結果。

變數：

| 變數 | 定義 |
|---|---|
| G | 遺傳傾向分數 |
| X | 吸菸量 |
| M | 肺部焦油沉積 |
| Y | 肺癌發生 |

假設：causal sufficiency、無 selection bias、faithfulness。背景知識一條：X → M（吸菸造成焦油沉積，有介入與機制證據，列為 required）。

Step 2，skeleton（示意 CI 事實）：

- G ⊥ M | {X}、G ⊥ Y | {X}、X ⊥ Y | {M}、G ⊥ Y | {M} 等；相鄰只剩 G—X、X—M、M—Y。

```text
G ─── X ─── M ─── Y
```

Step 3，v-structures：unshielded triples 是G — X — M（X ∈ sepset(G, M)）與 X — M — Y（M ∈ sepset(X, Y)），中間點都在 sepset 裡，所以沒有 v-structure，一條邊都還沒定向。這正是 equivalence class 的樣子：整條鏈可以往任一方向讀，CI 事實分不出來。

Step 4，套背景知識 X → M：

```text
G ─── X ──→ M ─── Y
```

Step 5，closure：看 M — Y。X → M — Y 且 X、Y 不相鄰，Meek R1 觸發，定向 M → Y。理由：若 Y → M，就形成 X → M ← Y 這個新 v-structure，與 Step 3 的 sepset 結論矛盾。

```text
G ─── X ──→ M ──→ Y
```

再看 G — X：沒有規則觸發。G → X 與 X → G 各有相容的 DAG（X → G 時 G 是 X 的效果，不製造 collider 也不成環），所以 G — X 留未定。closure 結束。

Step 6，讀出：

- 被蘊含：X → M（背景知識給的）、M → Y（Meek R1 推的，條件是背景知識與假設成立）。
- 未定：G — X。
- 非相鄰：G—M、G—Y、X—Y，即無直接邊（X 對 Y 的作用全經 M，這是模型的蘊含，不是額外假設）。

Step 7，下一步資料：要定向 G — X，時間序最便宜——G 是出生即定的遺傳分數，量測時點先於吸菸行為，forbidden X → G 一加，G — X 立刻定向 G → X。注意這條方向來自背景知識，不是規則推出來的，報告時要分開標。

反例提醒：若拿掉 causal sufficiency，容許 latent confounder（例如未量測的職業暴露同時影響 M、Y），就要改走 FCI／PAG；此時 M — Y 可能只是 ○→ 或 ↔，上面的 R1 結論不再自動成立。假設換了，被蘊含的清單就換了——這正是要先寫假設的原因。

## 9. Output template

```text
## 因果方向追蹤報告
假設：Markov／faithfulness／causal sufficiency（有或無）／
      selection bias（有或無）；路線：PC-CPDAG 或 FCI-PAG

### 變數表
| 變數 | 定義 | 量測時點 |
|---|---|---|

### Skeleton 與 sepsets
相鄰邊：…
非相鄰對與 sepset：A ⊥ B | {…}；…

### V-structures
A → B ← C（依據：B ∉ sepset(A, C)）；…
ambiguous triples：…

### 背景知識
required：A → B（來源：…）
forbidden：禁止 A → B（來源：…）

### 定向紀錄
| 邊 | 定向 | 依據 |
|---|---|---|
| M—Y | M → Y | Meek R1（X → M，X、Y 不相鄰） |

### 最終圖（ASCII）
G ─── X ──→ M ──→ Y

### 被蘊含的方向
- …（逐條附規則鏈）

### 未定邊與下一步資料
- G — X：下一步量測時間序／介入／工具變數；
  預測：若 G → X 應看到…；若 X → G 應看到…
```

## 10. Common failures

| 失敗 | 症狀 | 修法 |
|---|---|---|
| 把相關當方向 | skeleton 有邊就宣稱 A 造成 B | 相鄰只表示分不開；方向要 v-structure、背景知識或規則 |
| 未定邊硬定向 | CPDAG 的 — 或 PAG 的 ○ 被畫成 → | 留未定；寫明兩個方向各有相容圖 |
| 該用 FCI 卻用 PC | 忽略 latent confounder，定向看似乾淨 | 先問 causal sufficiency 憑什麼；不能保證就走 PAG |
| Faithfulness 違反 | 弱效應或路徑抵消，skeleton 刪錯邊 | 標記不穩邊；做敏感度分析；結論附條件 |
| 背景知識與資料衝突不檢查 | required 邊與 v-structure 打架還硬套 | 衝突即停；報告哪條知識與哪個 CI 事實不相容 |
| 把 closure 當唯一真圖 | 「規則跑完，所以這就是因果圖」 | closure 給的是 equivalence class；未定邊就是未定 |
| 混用規則編號 | 把 Zhang R4 當 Meek R4 引用 | 編號必註版本：Meek R1–R4 或 Zhang R0–R10 |
| 背景知識冒充推導 | 時間序給的方向寫成「規則證明」 | 定向紀錄逐邊標來源：知識給的／規則推的 |
| 效應大小偷渡 | 方向被蘊含就報 effect size | 識別與估計是兩件事；另做 identification 分析 |
| 樣本選擇未申報 | 只分析住院者、只分析存活者 | 申報 selection 機制；有 selection bias 走 FCI |

## 11. Quality checklist

- [ ] 假設寫在報告開頭：Markov、faithfulness、causal sufficiency、selection bias，各自有無。
- [ ] 路線選對：causal sufficiency 可假設才用PDAG／Meek；否則 PAG／Zhang FCI 規則。
- [ ] 每對非相鄰變數都有 sepset 紀錄。
- [ ] 每個 v-structure 都能指出 sepset 依據；ambiguous triple 有標記、沒硬選。
- [ ] 背景知識逐條有來源，分 required／forbidden，且與 CI 事實的相容性檢查過。
- [ ] closure 跑到 fixed point，定向紀錄逐邊寫規則編號（含版本）與所用邊。
- [ ] 未定邊原樣保留（— 或 ○），沒有硬定向。
- [ ] 每條被蘊含方向說得出反方向的代價（新 v-structure 或有向環）。
- [ ] 「知識給的」與「規則推的」分開標記。
- [ ] 未定邊附下一步資料設計與雙向預測。
- [ ] 沒有把方向結論偷換成效應大小或政策效果。

## 12. 與姊妹 skill 的關係

- **weber-ideal-type**：同一條紀律的兩面。ideal type 先建構假設結構、推導 observable implications，再決定蒐集什麼資料；本 skill 的 Step 1 與 Step 7就是這個順序。現實偏離預測時，先查哪條假設（faithfulness？sufficiency？背景知識？）被違反，做偏離歸因，不要重寫定義遷就資料。
- **lakatos-research**：未定邊是 research programme下一個 novel fact 的位置——它精確指出「新資料要能區分哪兩個方向」才算有進步，而不是再累積同型相關。
- **prolog-logic-control**：Meek closure 是 Horn-clause 式推導：規則集是 Logic（定向的蘊含關係），掃描順序、sepset 搜尋策略是 Control。Logic 不變時，換 Control 不該換結論；結論隨順序變，表示 Logic 的輸入已矛盾。
- **secure-the-defense**：witness 紀律。每條定向都要有可查的 witness—— sepset、背景知識來源、規則編號與所用邊；沒有 witness 的方向只是宣稱，就像沒有 witness 的守住只是宣稱。

## 13. Sources

- Meek, C. (1995). Causal inference and causal explanation with background knowledge. In *Proceedings of the Eleventh Conference on Uncertainty in Artificial Intelligence* (UAI-95), pp. 403–411. Morgan Kaufmann.（R1–R4、soundness 與 completeness 的原始出處。）
- Spirtes, P., Glymour, C., & Scheines, R. (2000). *Causation, Prediction, and Search* (2nd ed.). MIT Press.（PC、FCI、skeleton 與 v-structure 定向的標準文本。）
- Zhang, J. (2008). On the completeness of orientation rules for causal discovery in the presence of latent confounders and selection bias. *Artificial Intelligence*, 172, 1873–1896.（FCI orientation rules R0–R10 的 completeness；PAG 邊端標記的完整定向。）
- Pearl, J. (2009). *Causality: Models, Reasoning, and Inference* (2nd ed.). Cambridge University Press.（d-separation、Markov equivalence、介入語意。）
- Verma, T., & Pearl, J. (1990). Equivalence and synthesis of causal models. In *Proceedings of UAI-90*, pp. 255–270.（同 skeleton＋同 v-structures ⇔ Markov equivalent。）

查證日期：2026-12-26。規則陳述採 Meek（1995）PDAG 版；FCI／PAG 部分採 Zhang（2008）版本，編號差異已在第 7 節註明。

## 14. 安裝

- Drive 檔名：`meek-rules-cause-tracking-SKILL.md`，放在 Drive `skills/meek-rules-cause-tracking/` 目錄。
- 安裝到 OpenClaw 時改回 `SKILL.md`，路徑：`~/.openclaw/workspace/skills/meek-rules-cause-tracking/SKILL.md`
- 呼叫方式：`/meek-rules-cause-tracking`
