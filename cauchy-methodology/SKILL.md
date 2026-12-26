---
name: cauchy-methodology
description: Solve and prove the Cauchy way: define by limits, control error by inequalities, check completeness and uniformity. Trigger on Cauchy, 柯西, Cauchy criterion, epsilon-delta, 誤差界, 嚴格化.
user-invocable: true
---

# Cauchy Methodology（柯西方法論）

> 解讀註記：使用者原話的 "chauchy methodolgy" 解讀為
> Cauchy methodology，指 Augustin-Louis Cauchy（1789–1857）
> 在分析學中建立的嚴格化方法。本檔忠實於 Cauchy 本人，
> 後人（Weierstrass、Picard、Kovalevskaya 等）的形式化
> 一律標明歸屬，不倒填給 Cauchy。

## 1. Purpose

用 Cauchy 的紀律處理「極限、收斂、連續、存在性」問題：

- 先用極限把概念定義清楚，再計算。
- 每個「很小」「趨近」都換成不等式給出的誤差界（bound）。
- 收斂結論先查空間完備性（completeness）與一致性（uniformity）。
- 求解之前先證解存在、唯一。
- 用反例壓力測試定義；定義放行反例，就修定義。

一句話：**定義先於計算，bound 先於結論，反例先於相信。**

這與 Weber ideal type 同序：型／定義先行，再決定蒐集什麼資料、做什麼計算；不先算完再貼標籤。

## 2. When to use

- 證明極限、連續、可微、可積，或檢查既有證明是否嚴格。
- 判級數／數列收斂，尤其是不知道極限值時。
- 逐項微分、逐項積分、交換極限次序之前，查合法性。
- 微分方程初值問題（Cauchy problem）：先問存在唯一性。
- 複變函數：用 contour integral、residue 把積分變代數。
- 任何結論依賴「誤差夠小」時：把「夠小」量化成 bound。
- 審查 agent 或程式的數值結論：要求誤差界與停止條件。

## 3. When NOT to use

- 不是數值計算手冊：本 skill 不教你選演算法或調參數， 只要求任何算法附誤差界與收斂條件。
- 直覺探索階段不要先套嚴格化：先用圖像、特例、形式運算 猜出結果（Cauchy 本人也用形式運算發現結果）， 再回頭用本方法驗證；探索與證明是兩個階段，不要混。
- 純代數恆等式、有限組合問題：不需要極限機器。
- 概念本身還在形成、定義未定時：先做概念工作 （見 weber-ideal-type、lakatos-research），再進本 skill。
- 不要把 ε-δ 形式化全歸功 Cauchy（見第 9 節歷史教訓）。

## 4. 核心紀律（方法論五條）

### 4.1 定義先於計算

概念用極限定義，不用直覺圖像。Cauchy 在 *Cours d'analyse*（1821）以極限為中心重建分析：極限、連續、導數、級數收斂、定積分（1823 年 *Résumé des leçons sur le calcul infinitésimal*） 都定義為某個量趨近固定值的過程。

- 寫下定義的量詞順序：∀ε>0，∃δ>0，使得……。
- 量詞順序就是定義的一部分；交換順序是換了概念 （pointwise vs uniform 的差別正在於此）。
- 拒絕「generality of algebra」：有限情形、實數情形 成立的公式，不自動推廣到無限、複數、發散級數。 Cauchy 明言要給方法「幾何所要求的嚴格性」 （*Cours d'analyse* 序言，Grabiner 1981 引述）。
- 每條公式註明適用條件與取值範圍；條件外不使用。

### 4.2 誤差要被不等式控制

- 不說「誤差很小」，說 |error| ≤ bound，並給 bound 的來源。
- 工具是不等式：三角不等式、Cauchy–Schwarz、 majorant（控制級數）、Cauchy estimates。
- bound 要能回答：給定容忍度 ε，需要多少項／多小步長？ 答不出來，結論就還沒成立。
- 估計的方向要對：上界證收斂，下界證發散或最優性； 方向用反等於沒證。

### 4.3 收斂要查完備性與一致性

- Cauchy criterion：數列收斂若且唯若它自己跟自己靠近， ∀ε>0，∃N，∀m,n≥N，|x_m − x_n| < ε。 不必先知道極限值——這是它的方法論價值。
- 但「Cauchy ⇒ 收斂」只在完備空間成立（ℝ、ℂ、Banach 空間）。 在 ℚ 中，逼近 √2 的有理數列是 Cauchy 卻無有理極限。 談極限前先確認：極限要落在的空間完備嗎？
- 函數列／級數要分 pointwise 與 uniform convergence。 只證 pointwise，不得逐項微分、不得宣稱和函數連續。
- 交換兩個極限（lim 與 Σ、lim 與 ∫、lim 與 d/dx） 一律需要額外條件，通常是一致性或控制收斂。

### 4.4 存在性先於求解

- 先證解存在、唯一，再談怎麼算、算多準。
- 初值問題 y′ = f(t,y)，y(t₀) = y₀： f 連續只保證存在（Peano），不保證唯一； f 對 y 滿足 Lipschitz 條件 |f(t,y₁) − f(t,y₂)| ≤ L|y₁ − y₂| 才保證局部唯一。 此定理現代形式屬 Picard（1890）與 Lindelöf（1894）， 法語傳統稱 Cauchy–Lipschitz theorem；不要說成 Cauchy 一人證完（見第 5.6 節）。
- 解析係數的 PDE 初值問題：Cauchy 1842 年以 majorant method 證特殊情形，Kovalevskaya 1874 年 博士論文給出一般形式（1875 年刊出）。
- 形式冪級數算得出係數 ≠ 解存在；係數遞迴只是候選， 收斂性要用 majorant 壓住才算數。

### 4.5 反例檢驗定義

- 定義寫完，立刻找邊界案例：端點、奇點、無窮遠、 一致性最差的點（如 xⁿ 在 [0,1] 的 x = 1 附近）。
- 定義若放行反例，修定義（加條件、收窄範圍）， 不修反例、不把反例說成「例外不算」。
- 歷史範例就是 Cauchy 自己的 sum theorem（第 9 節）。

## 5. 工具箱

### 5.1 ε-δ 定義模板

極限 lim_{x→a} f(x) = L：

```text
∀ε > 0，∃δ > 0，使得 0 < |x − a| < δ ⇒ |f(x) − L| < ε
```

連續（f 在 a 連續）：上式取 L = f(a)，且不排除 x = a。導數：差商 [f(a+h) − f(a)]/h 當 h → 0 的極限，存在才叫可微。一致連續／一致收斂：δ（或 N）只依賴 ε，不依賴點 x。

歷史歸屬要準：Cauchy 1821 年的極限定義是文字敘述 （變量無限趨近固定值、差可任意小），連續性用 「無窮小增量產生無窮小增量」表述；他在證明中 已使用 ε、δ 式的不等式技巧（Grabiner 稱 algebra of inequalities），但完整的 ε-δ 量詞形式化 是 Weierstrass 後來完成的。Cauchy 也沒有消除 infinitesimals——他把 infinitesimal 定義為 「以 0 為極限的變量」。寫歷史時三者分開講。

### 5.2 Cauchy criterion 判收斂

- 數列版：∀ε>0，∃N，m,n≥N ⇒ |x_m − x_n| < ε。
- 級數版：尾和任意小，∀ε>0，∃N， n≥N、p≥1 ⇒ |a_{n+1} + … + a_{n+p}| < ε。
- 用法：極限未知或不存在閉式時，先證 Cauchy， 再由完備性得收斂；極限值之後再求。
- 必要條件先篩：a_n → 0 只是必要，不是充分 （調和級數 Σ1/n 是標準反例）。
- 判發散也用它：找到一個 ε₀ 與任意遠的尾段 使尾和 ≥ ε₀，即不收斂。

### 5.3 不等式估計：三角不等式與 Cauchy–Schwarz

- 三角不等式 |u+v| ≤ |u| + |v|：拆誤差的總工具。 誤差拆成幾段，每段給 bound，再相加；預算分配 （如 ε/2 + ε/2）寫明，不要藏。
- Cauchy–Schwarz：|⟨u,v⟩| ≤ ‖u‖·‖v‖。 有限和形式 Cauchy 1821 年在 *Cours d'analyse* 證明； 積分形式 Bunyakovsky 1859 年、Schwarz 1888 年， 故亦稱 Cauchy–Bunyakovsky–Schwarz inequality。
- 用途：內積、相關、投影的誤差上界； 把「兩個量同時小」換成可計算的乘積 bound。
- 等號條件要查：u、v 線性相關時取等號； 需要嚴格不等式時，排除相關情形。

### 5.4 Majorant／dominating series

- 找一個已知收斂的控制級數 ΣM_n，使 |a_n| ≤ M_n （函數版：|u_n(x)| ≤ M_n 對所有 x）， 則 Σa_n 絕對收斂、Σu_n 一致收斂（Weierstrass M-test， 歸屬 Weierstrass，方法是 Cauchy majorant 的後代）。
- Majorant method 本體：形式冪級數的係數用一個 簡單解析函數（如 C/(1 − (x₁+…+x_n)/s) 型）的係數壓住， 後者收斂 ⇒ 原級數在某鄰域收斂。 Cauchy 1842 年稱 calcul des limites， 用於解析 PDE 初值問題的存在性。
- 選 majorant 的原則：夠大到壓得住，夠簡單到算得動； 壓不住就縮小鄰域，不要放寬結論。

### 5.5 複變函數：integral theorem／formula／residue

- Cauchy integral theorem（1825 年完整形式）： f 在閉曲線內外 holomorphic，則 ∮ f(z) dz = 0。 方法論意義：路徑可變形，積分只看奇點。
- Residue 概念 Cauchy 1826 年在 *Exercices de mathématiques* 引入；integral formula 與 residue theorem 1831 年 （Turin 時期論文）： f(a) = (1/2πi) ∮ f(z)/(z−a) dz； ∮ f(z) dz = 2πi · Σ Res(f, a_k)。
- Integral formula 把局部值連到邊界值： 內部一點的值與各階導數由邊界積分決定； 並給 Cauchy estimates |f⁽ⁿ⁾(a)| ≤ n!·M/Rⁿ （M 為圓周上 |f| 上界）——又是 bound 先行。
- Residue 把積分變代數：先列奇點、判型別 （pole 階數、essential singularity）， 再算留數；奇點在曲線內外先確認，不要先算再說。
- 現代假設（holomorphic 即可、不需假設 f′ 連續） 是 Goursat 後來的改進，不要倒填給 Cauchy。

### 5.6 初值問題（Cauchy problem）

- 形式：方程 + 初始面上的資料，求局部解。 「Cauchy problem」之名來自 Cauchy 對解析 PDE 初值問題的存在性工作（1842 年 majorant 特殊情形； 一般形式 Kovalevskaya 1874/1875， 條件：係數與資料解析、初始面 noncharacteristic）。
- ODE 版存在唯一性：Picard–Lindelöf theorem （Picard 1890、Lindelöf 1894），亦稱 Cauchy–Lipschitz theorem。條件：f 連續且對 y 局部 Lipschitz； 結論是局部存在唯一，區間可能比定義域小， 解可能有限時間爆破（如 y′ = y²）。
- 只連續不 Lipschitz：存在但可能不唯一。 反例 y′ = y^{2/3}，y(0) = 0：y ≡ 0 與 y = x³/27 都是解。
- 證明骨架（Picard iteration）：改寫成積分方程， 在完備函數空間上證算子是 contraction， 不動點即解——完備性與 bound 再次同時出場。

### 5.7 收斂判別法的選擇

先問手上有什麼，再選判別法，不要逐個試運氣：

| 手上的資訊 | 判別法 | 結論強度 |
|---|---|---|
| 尾和可估計 | Cauchy criterion（5.2） | 收斂，不需極限值 |
| 有控制級數 ΣM_n | M-test／majorant（5.4） | 絕對／一致收斂 |
| 相鄰項比值極限 < 1 | ratio test | 絕對收斂 |
| \|a_n\|^{1/n} 極限 < 1 | root test（Cauchy） | 絕對收斂 |
| 單調遞減且趨 0、交錯號 | alternating series test | 收斂，可能條件收斂 |
| 只有 a_n → 0 | 不夠 | 調和級數是反例 |

- ratio／root test 極限 = 1 時無結論，不要硬判；
  換 comparison 或積分判別法。
- 條件收斂要標明：重排可改變和（Riemann rearrangement），
  逐項運算前先查絕對收斂或一致收斂。
- 冪級數先求收斂半徑，端點逐個另判；
  半徑內一致收斂只在每個緊子區間成立。

### 5.8 Contraction estimate（收縮估計）

- 若 |T(x) − T(y)| ≤ q|x − y|，0 ≤ q < 1，
  且空間完備，則 T 有唯一不動點，迭代 x_{n+1} = T(x_n)
  收斂，且 |x_n − x*| ≤ qⁿ/(1−q) · |x₁ − x₀|。
  這是 Banach fixed-point theorem（1922），
  方法是 Cauchy 式估計的後代，歸屬 Banach。
- 用途：Picard iteration、數值迭代的停止條件、
  隱函數與方程求解的存在唯一性。
- q 要算出來並寫明 < 1 的依據；
  q 接近 1 時 bound 變弱，結論強度跟著降，不要掩飾。
- 空間不完備時不動點可能落在空間外——
  先查完備性，再談迭代收斂（回到 4.3）。

### 5.9 Residue 小例（illustrative）

算 ∮ dz/(1+z²)，曲線為單位圓逆時針。

- 先列奇點：z = i 與 z = −i，皆為 simple pole。
- 再查位置：兩者都在單位圓外？|i| = 1，
  奇點恰在曲線上——積分不定義，先改曲線。
  改半徑 2 的圓：兩奇點都在內。
- Res at i：1/(2i)；Res at −i：−1/(2i)；和為 0，
  故積分 = 2πi · 0 = 0。
- 若曲線只圍住 i（如中心 i、半徑 1 的圓）：
  積分 = 2πi · 1/(2i) = π。
- 教訓：先查奇點位置與曲線關係，再算留數；
  順序反了，算得再準也是錯題。

## 6. Workflow

每步標明 input、decision、反證（什麼出現就推翻目前讀法）。

1. **寫定義**
   - Input：要處理的概念（極限／連續／收斂／解）。
   - Decision：量詞順序、定義域、取值空間寫死。
   - 反證：定義在邊界點無意義或量詞可交換而不自知。
2. **列假設清單**
   - Input：定義與問題陳述。
   - Decision：逐項回答——空間完備？收斂一致？ 函數連續／可微／解析？初始面 noncharacteristic？ Lipschitz 常數存在？
   - 反證：任一假設只是「應該成立」而無依據， 標記為未證，不准默默使用。
3. **給誤差界**
   - Input：假設清單與容忍度 ε。
   - Decision：選不等式工具，寫出 |error| ≤ bound， 並解出需要的 N／δ／步長。
   - 反證：bound 不隨 N 增大而趨 0，或常數依賴 不該依賴的變量（如 x）——一致性已破。
4. **判收斂／存在唯一**
   - Input：誤差界。
   - Decision：Cauchy criterion、M-test、contraction、 majorant，選一條走完；結論註明局部或全域。
   - 反證：只證了 pointwise 卻需要 uniform； 只證存在卻宣稱唯一；區間外推未證。
5. **找反例壓力測試**
   - Input：結論與假設。
   - Decision：逐一拿掉一個假設，找反例 （端點、奇點、y^{2/3} 型、xⁿ 型、調和級數型）。
   - 反證：反例滿足全部假設卻違反結論—— 定義或證明有洞，回第 1 步修定義。
6. **報告：區分已證與假設**
   - Input：以上全部。
   - Decision：用第 8 節模板輸出；未證事項獨立列， 不混進結論句。
   - 反證：結論句的強度超過證明實際給的 （局部寫成全域、pointwise 寫成 uniform）。

## 7. Worked example（illustrative，自編數字）

問題：迭代 x_{n+1} = (x_n + 2/x_n)/2，x₀ = 1，證它收斂到 √2 並給誤差界。

**第 1–2 步：定義與假設。** 空間取 ℝ（完備）；√2 ∈ ℝ 是完備性的產物，在 ℚ 中此迭代是 Cauchy 數列卻無極限——先講明。x_n > 0 恆成立（由遞迴式直接看出），除法合法。

**第 3 步：誤差界。** 誤差恆等式（直接展開驗證）：

```text
x_{n+1} − √2 = (x_n − √2)² / (2x_n) ≥ 0
```

所以 x₁ = 3/2 起，恆有 x_n ≥ √2。又 x_{n+1} − x_n = (2 − x_n²)/(2x_n) ≤ 0，數列自 x₁ 起單調遞減且下有界 √2。記 e_n = x_n − √2。n ≥ 1 時 x_n ≤ 3/2 且 x_n ≥ √2，故

```text
e_{n+1} = e_n² / (2x_n) ≤ e_n² / (2√2)
e₁ = 1.5 − 1.41421… ≈ 0.0858 < 0.086
e₂ < 0.086² / 2.828 ≈ 0.00262   （實際 x₂ = 17/12 ≈ 1.41667，e₂ ≈ 0.00245）
e₃ < 0.00262² / 2.828 ≈ 2.5×10⁻⁶（實際 x₃ = 577/408 ≈ 1.414216，e₃ ≈ 2.1×10⁻⁶）
```

bound 與實際值同量級且恆在實際值之上，數字自洽。

**第 4 步：收斂結論。** e_n → 0（平方遞減），故 x_n → √2。同時驗 Cauchy criterion：m > n ≥ 1 時 √2 ≤ x_m ≤ x_n，故 |x_m − x_n| ≤ e_n，給定 ε 取 N 使 e_N < ε 即可——不需預知極限 也能判收斂，極限值由恆等式另行確認。

**第 5 步：反例壓力測試。** x₀ = 0：遞迴無定義，定義域必須排除 0。x₀ < 0：迭代收斂到 −√2，結論要加 x₀ > 0 假設。空間換 ℚ：每項有理、Cauchy 成立、極限不存在，完備性假設不可拿掉。三個反例各修一條假設，不修結論的形狀。

## 8. Output template

```markdown
## 定義
- 概念與量詞順序：……
- 定義域／取值空間：……（完備？）

## 假設清單
- [ ] 空間完備：……
- [ ] 收斂一致（pointwise／uniform）：……
- [ ] 連續／可微／解析／Lipschitz：……
- [ ] 其他：……

## 誤差界
- |error| ≤ ……（工具：三角不等式／Cauchy–Schwarz／majorant）
- 給定 ε，需要 N／δ = ……

## 收斂／存在性結論
- 結論：……（局部／全域；存在／唯一分開寫）
- 依據：Cauchy criterion／M-test／contraction／majorant

## 反例檢查
- 拿掉假設 A：反例 ……／無反例（理由）
- 邊界點、奇點、端點：……

## 未證事項
- ……（不混入結論）
```

## 9. 歷史教訓：sum theorem 與一致收斂的誕生

Cauchy 在 *Cours d'analyse*（1821）宣稱：連續函數組成的收斂級數，其和函數連續。以現代 pointwise convergence 的讀法，此敘述為假。

- Abel 1826 年在二項級數論文的註腳指出例外： 級數 sin φ − (1/2)sin 2φ + (1/3)sin 3φ − … 在 φ 為 π 的奇數倍處不連續，雖然每項連續、級數收斂。
- Seidel 與 Stokes 1847 年各自觸及同一缺口； Weierstrass 的一致收斂概念（1841 年手稿未刊， 後來講授）給出現代修法：uniform limit of continuous functions is continuous。
- Cauchy 1853 年重訪此定理，加了更強的收斂條件 （餘項對區間內所有 x 同時變小，接近一致收斂）， 並承認原敘述「不能無限制地接受」。
- 史學爭議要保留：Cauchy 1821 年的收斂概念是否 本就內含一致性、infinitesimal 讀法下定理是否成立， 學者至今有不同解讀（Grabiner、Bottazzini 與 Robinson 以降的非標準分析讀法）。本 skill 不裁決， 只取方法論教訓。

教訓三條：

1. 定義不夠精確時，「證明」會跟著錯—— Cauchy 的證明在餘項那一步把「對每個 x 小」 滑成了「對所有 x 同時小」。
2. 反例不是羞辱，是定義的修訂工具： Abel 的例外逼出 uniform convergence 這個新概念。
3. 歸屬要分層：Cauchy 給概念與不等式技巧， Weierstrass 給 ε-δ 形式化與一致性語言； 混為一談，歷史與數學都會錯。

## 10. Common failures

| 失敗 | 症狀 | 修法 |
|---|---|---|
| 用直覺代替定義 | 「趨近」「很小」無量詞 | 寫 ∀ε∃δ 模板（5.1） |
| 只證 pointwise 就逐項微分 | 和函數不連續／導數不對 | 查 uniform 或控制收斂（4.3） |
| 誤差只說「很小」不給 bound | 答不出需要多少項 | 給 \|error\| ≤ bound（4.2） |
| 完備性缺席還談極限 | ℚ 中談 √2 極限 | 先確認空間完備（4.3） |
| 存在性未證就求解 | 形式級數當解 | majorant／contraction 先行（4.4） |
| 只連續就宣稱唯一 | y^{2/3} 型多解 | 查 Lipschitz 條件（5.6） |
| 交換極限無條件 | lim Σ 隨意互換 | 一致性或控制收斂（4.3） |
| ε-δ 全歸功 Cauchy | 歷史歸屬錯誤 | Cauchy 技巧／Weierstrass 形式化分開（5.1、9） |
| 公式超出適用條件 | generality of algebra | 每式註明條件與範圍（4.1） |
| 局部結論寫成全域 | ODE 解外推爆破區 | 結論標局部／全域（6） |

## 11. Quality checklist

- [ ] 定義寫出量詞順序、定義域、取值空間。
- [ ] 假設清單逐項有依據，未證者標記未證。
- [ ] 每個「小」都有 bound，bound 能解出 N／δ。
- [ ] 完備性已確認；pointwise／uniform 已區分。
- [ ] 存在與唯一分開宣稱；局部／全域分開標明。
- [ ] 交換極限處有合法性依據。
- [ ] 至少一個反例壓力測試做過（拿掉一條假設）。
- [ ] 歷史歸屬正確：Cauchy／Weierstrass／Picard／ Lindelöf／Kovalevskaya／Bunyakovsky／Schwarz 不混。
- [ ] 結論強度不超過證明；未證事項獨立列出。
- [ ] 數字自洽：bound ≥ 實際誤差、量級相符。

## 12. 與姊妹 skill 的關係

- **weber-ideal-type**：同序。ideal type 先於 causal data 蒐集；Cauchy 定義先於計算。型／定義決定 什麼算證據、什麼算誤差，資料與計算在後。 差別：Weber 的型是詮釋建構，Cauchy 的定義是 量詞陳述，可被反例直接擊倒。
- **meek-rules-cause-tracking**：closure 與被蘊含。 Meek rules 只定向被蘊含的方向；Cauchy 只宣稱 被 bound 蘊含的結論。兩者都拒絕「大概成立」。
- **prolog-logic-control**：定義是 Logic， 求解策略是 Control。ε-δ 定義與假設清單是 Logic； 選哪個不等式、哪個 majorant、迭代順序是 Control。 結論錯時先分清：定義錯（Logic）還是估計太鬆（Control）。
- **secure-the-defense**：誤差界就是防守線， bound 內的點就是 witness。給定 ε，N／δ 是 守門人：門內每點都滿足 |error| < ε， 檢查放哪裡、覆蓋是否一致，與 gate placement 同構。 （此為類比模型，非歷史宣稱。）
- **lakatos-research**：反例驅動定義修正。 Abel 反例 → uniform convergence， 正是 Lakatos 意義下 proof 與 refutation 共同改進概念的範例；本 skill 第 4.5、9 節 是它的分析學版本。

組合順序建議：概念未定先 weber-ideal-type／ lakatos-research；定義定稿後進本 skill 驗證；結論要落地成檢查規則時接 secure-the-defense；因果方向問題交 meek-rules-cause-tracking，不要用收斂語言冒充因果語言。

## 13. Sources

查證日期：2026-12-26。術語與年代以下列來源為準；短引不超過 20 字並註出處，不杜撰引文。

- Cauchy, A.-L. *Cours d'analyse de l'École Royale Polytechnique. Première partie: Analyse algébrique* (1821). 極限、連續、收斂、有限和 Cauchy–Schwarz、sum theorem。
- Cauchy, A.-L. *Résumé des leçons sur le calcul infinitésimal* (1823). 導數與定積分的極限定義。
- Grabiner, J. V. *The Origins of Cauchy's Rigorous Calculus* (MIT Press, 1981); "Who Gave You the Epsilon?" *American Mathematical Monthly* 90(3), 1983, 185–194. https://isidore.co/misc/Physics%20papers%20and%20books/Philosophy%20&%20History/Who%20Gave%20You%20the%20Epsilon%3f%20Cauchy%20and%20the%20Origins%20of%20Rigorous%20Calculus%20(Judith%20V.%20Grabiner).pdf
- Bottazzini, U. *The Higher Calculus: A History of Real and Complex Analysis from Euler to Weierstrass* (Springer, 1986). Cauchy 嚴格化與 sum theorem 的史學討論。
- Abel, N. H. 論二項級數 (1826), *Crelle's Journal* 1. sum theorem 的例外（註腳）。
- Błaszczyk, P. et al. "A two-track tour of Cauchy's Cours" (arXiv:2107.00207). infinitesimal 讀法與 ε-δ 讀法的爭議。 https://ar5iv.labs.arxiv.org/html/2107.00207
- "Cauchy, Augustin-Louis", *Encyclopedia.com* （Dictionary of Scientific Biography 條目）。 https://www.encyclopedia.com/people/science-and-technology/mathematics-biographies/augustin-louis-cauchy
- Cauchy–Schwarz inequality 歷史（1821／1859／1888）： https://en.wikipedia.org/wiki/Cauchy%E2%80%93Schwarz_inequality
- Cauchy–Kovalevskaya theorem（1842／1874，majorant）： http://en.wikipedia.org/wiki/Cauchy–Kovalevskaya_theorem

## 14. Install

- Drive 檔名：`cauchy-methodology-SKILL.md`， 存放於 Drive `skills/cauchy-methodology/` 目錄。
- 安裝到 OpenClaw 時改回 `SKILL.md`，路徑： `~/.openclaw/workspace/skills/cauchy-methodology/SKILL.md`
- 呼叫方式：`/cauchy-methodology`
