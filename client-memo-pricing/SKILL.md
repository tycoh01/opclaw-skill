---
name: client-memo-pricing
description: Fill prices into client memos and quotations correctly: unit price, tax, currency, validity, terms. Trigger on memo pricing, quotation, 報價單, 客戶 memo, 填價格.
user-invocable: true
---

# Client Memo Pricing（對客戶 memo 填價格）

A price on a client memo is a commitment, not a number. Once sent, the
client reads it as a promise: this scope, this amount, this currency,
until this date, on these terms. This skill defines how to fill prices
into a client memo or quotation so that every figure can be traced to a
source, every total can be re-computed by the client, and nothing in
the document contradicts anything else in it. A price without a tax
basis, a currency, and a validity period is not a quotation; it is a
future dispute with a dollar sign.

## 1. Purpose, when to use, when not to use

### Purpose

- Fill unit prices, quantities, discounts, tax, and totals into a memo,
  quotation（報價單）, or proposal price table sent to a client.
- Make the arithmetic self-checking: a client with a calculator must
  reach the same total you did, from the numbers printed on the page.
- State the conditions that make the price true — validity, payment
  terms, delivery, exclusions — next to the price, not in a later email.

### When to use

- The user asks to 填價格 / 開報價單 / quote a client, or to check a
  memo's price table before sending.
- A proposal, SOW, or service memo needs a price section that a client
  will approve, sign, or forward to their finance department.
- An existing quotation must be revised: new version, new date, and an
  explicit note of what changed. Never silently edit a sent quote.

### When NOT to use

- **Internal cost estimates stay internal（內部成本不外流）.** Cost,
  margin, and supplier prices are inputs to pricing, not content for
  the client memo. The memo shows what the client pays and what they
  get; it never shows what it costs you.
- **A signed contract governs（合約為準）.** If a contract or purchase
  order already fixes the price, the memo must quote that price
  verbatim and cite the contract. A memo never overrides a contract;
  discrepancies are flagged, not "corrected" in the memo.
- Not tax or legal advice. Taiwan VAT treatment, withholding, and
  invoice rules have exceptions; state the assumption used and defer
  to the client's and your own accountant（會計師）.
- Not negotiation strategy by deception. Presentation techniques in
  §5 are honest framing only; fake discounts and hidden fees are
  prohibited, full stop.

## 2. Price anatomy（價格組成）

Every total decomposes into the same parts. Print the parts; a lone
total asks the client to trust you, a decomposition lets them verify.

| Component | 中文 | Rule |
| --- | --- | --- |
| Unit price | 單價 | Price per one unit; the unit must be named（式／套／人月／台） |
| Quantity | 數量 | Count of units; fractions only if the unit allows them |
| Line amount | 小計（逐項） | Unit price × quantity, per row |
| Subtotal | 未稅小計 | Sum of line amounts, before discount and tax |
| Discount | 折扣 | State rate and basis: 「5% off subtotal」, not just a number |
| Tax | 營業稅 | Taiwan VAT is 5%; state 含稅 or 未稅 on every figure it touches |
| Shipping / handling | 運費／處理費 | Separate line, or explicitly 「含運」; never buried |
| Total | 總額 | Subtotal − discount + tax + shipping; the number they pay |

### Tax basis: 含稅 vs 未稅（最常見的糾紛來源）

- Taiwan business quotations are conventionally quoted **未稅**
  (excluding the 5% 營業稅 / VAT), with tax added as its own line and
  a 含稅總額 at the bottom. Consumer-facing prices are usually 含稅.
- Whichever basis you choose, label it **on the table itself**:
  「以下金額未含 5% 營業稅」 above the table, and 「含稅總額」 on the
  total row. A basis stated only in a covering email does not count.
- Never mix bases in one table. If one line is 含稅 and the rest 未稅，
  convert it and footnote the conversion.

### Currency and exchange rate（幣別與匯率）

- One currency per table, named in the header: NT$ / USD / JPY.
  A bare "$" in Taiwan is ambiguous; write NT$ or 新台幣.
- If the price is set in a foreign currency but paid in NT$ (or vice
  versa), state the rate, its source, and its **basis date**
  （匯率基準日）: e.g. 「以報價日台灣銀行即期賣出匯率 1 USD = NT$32.10
  換算，付款時依發票日匯率調整」. Pick one rule and write it down.
- Amounts in words follow the currency: 新台幣…元整 / US Dollars … only.

### Rounding（四捨五入）

- Decide **where** rounding happens and be consistent: round each line
  amount to whole NT dollars, then sum; compute tax on the rounded
  discounted subtotal, rounded to whole dollars. State nothing if this
  is the convention — but never let the printed rows fail to add up
  to the printed total by a rounding dollar.
- If the client must see cents (USD), keep two decimals throughout;
  do not round some rows and not others.
- The total in words（大寫金額）is derived from the final rounded
  total, never from an unrounded intermediate.

## 3. Required fields checklist（必填欄位）

A client memo price section is complete only when all of these are
present. Missing fields are not neutral; each one is a question the
client will ask later, at a worse time.

**Document header**

- [ ] Quotation / memo number（文件編號）and date（報價日期）
- [ ] Client name（客戶名稱）and contact person
- [ ] Issuer: company, 報價人， contact（公司／報價人／聯絡方式）
- [ ] Subject / project name, and version if revised（版次）

**Price table, per line**

- [ ] Item name and specification（品名／規格）— enough to tell two
      similar items apart
- [ ] Unit（單位）: 式、套、台、人月、月、年…
- [ ] Unit price（單價）, quantity（數量）, line amount（小計）

**Totals block**

- [ ] Subtotal（未稅小計）, discount with rate（折扣）, tax at 5%
      （營業稅）, shipping if any（運費）
- [ ] Grand total in figures（總額）, labelled 含稅 or 未稅
- [ ] Grand total in Chinese capital numerals（中文大寫金額）:
      新台幣貳拾伍萬壹仟參佰柒拾元整 — Taiwan convention; if figures
      and words ever disagree, the words are what finance will honour,
      so they must agree
- [ ] Currency（幣別）named once, unambiguously

**Conditions（條件，緊鄰價格）**

- [ ] Validity period（報價有效期）: 「本報價有效期至 2027-01-22」
      — a date, not "30 days" alone
- [ ] Payment terms（付款條件）: deposit / balance split（訂金／尾款）,
      due dates or milestones, 票期 if paying by cheque
      （如：月結 30 天、票期 60 天）
- [ ] Delivery / schedule（交期）: lead time from order or deposit
- [ ] Warranty and after-sales（保固／售後）: period and scope
- [ ] Exclusions（不含項目）: what the price does **not** cover —
      third-party fees, travel, content production, overtime…
- [ ] Invoice type if relevant（發票：三聯式／二聯式）, and whether
      prices assume 統一編號 provided by the client

## 4. Workflow（填價流程）

1. **Confirm client and requirement version（確認客戶與需求版本）.** Which
   client, which scope document, which revision? Price the scope that
   exists, and cite it: 「依 2026-12-20 需求確認版」. If scope is still
   moving, quote with stated assumptions instead of false precision.
2. **Fill each line from a source（逐項填價，禁止憑空填）.** Every unit
   price comes from somewhere nameable: the current price list
   （價目表， with its date), a supplier quote, or cost plus an approved
   margin. If you cannot name the source, the number is not ready to
   send. Keep the source note in your working file, not in the memo.
3. **Compute and cross-check（計算並驗算）.** Three numbers must agree:
   the sum of line amounts = subtotal; subtotal − discount + 5% tax
   (+ shipping) = total; total in figures = total in words. Recompute
   from the printed page, not from your spreadsheet — typos live in
   transcription.
4. **Attach validity and terms（有效期與條件）.** Validity date,
   payment split, delivery, warranty, exclusions — from §3, every time,
   even for a "quick" quote. A quick quote without terms becomes the
   binding one.
5. **Consistency pass（一致性檢查）.** One currency throughout; units
   consistent between table and text; discount rate, discount amount,
   and discounted price mutually consistent; dates in one format;
   client name spelled as on their 統一編號 registration.
6. **Pre-send review（寄出前覆核）.** Read the memo as the client's
   finance department: Can I approve this without asking a question?
   Is anything here I could read two ways? Would I be surprised by
   any charge later? Fix surprises now; they are free now and
   expensive later.

## 5. Pricing presentation（呈現技巧，誠實為限）

Presentation shapes how a fair price is perceived. It must never
change what the price actually is.

- **Options, good / better / best（選項分級）.** Two or three scoped
  options with honest differences let the client choose a level instead
  of haggling over one number. Each option must be genuinely buyable
  at its stated price; a decoy option you would refuse to deliver is
  deception.
- **Anchoring（錨點）.** Showing the full-scope option first gives the
  reduced option context. The anchor must be a real price for real
  scope, not an inflated number invented to make the real one look
  small.
- **Bundle vs itemized（打包 vs 逐項）.** Itemize when the client may
  cut scope or must justify lines internally; bundle when lines are
  inseparable and itemizing invites cherry-picking that breaks the
  work. Either way, the total must decompose on request.
- **Discount presentation（折扣呈現）.** Show three columns or rows:
  原價 (list), 折扣 (discount amount and rate), 淨價 (net). A discount
  is only real if the list price was actually charged or published;
  **fake discounts（假折扣）— raising the list price to discount it —
  are prohibited.**
- **No hidden fees（禁止隱藏費用）.** Every charge the client will
  eventually see appears in the memo or in its exclusions. 「另計」
  without an amount or a rate is a hidden fee wearing a label.
- **No tax-basis games（禁止含稅未稅混淆）.** Quoting 未稅 to look
  cheaper while the client's budget is 含稅 is a misquote, even if
  the footnote was technically present. Match the basis to how the
  client budgets, and label it in large print.

## 6. Templates（範本）

### (a) Price table skeleton（價格表骨架，中英對照）

```markdown
報價編號 Quotation No.: Q-YYYYMMDD-01        報價日期 Date: YYYY-MM-DD
客戶 Client: ______                        報價人 Issued by: ______
以下金額以新台幣計，未含 5% 營業稅。All amounts in NT$, excl. 5% VAT.

| # | 品名／規格 Item & specification | 單位 Unit | 單價 Unit price | 數量 Qty | 小計 Amount |
|---|---|---|---:|---:|---:|
| 1 |  | 式 |  | 1 |  |
| 2 |  |  |  |  |  |

未稅小計 Subtotal (excl. tax):            NT$ ______
折扣 Discount ( __% ):                   −NT$ ______
營業稅 VAT 5%:                            NT$ ______
含稅總額 Grand total (incl. tax):         NT$ ______
中文大寫金額 Amount in words: 新台幣____________元整

報價有效期 Validity: 至 YYYY-MM-DD
付款條件 Payment terms: 訂金 __% / 尾款 __%（里程碑：______）
交期 Delivery: ______    保固 Warranty: ______
不含項目 Exclusions: ______
```

### (b) Short quotation memo, full text（簡式報價 memo 範例）

> **報價 memo — 官網改版專案**
>
> 致：○○股份有限公司（統編：________）　日期：2026-12-23
> 自：△△設計有限公司，報價人：王小明　編號：Q-20261223-01
>
> 依貴公司 2026-12-20 確認之需求版本，報價如下。金額以新台幣計，
> 未含 5% 營業稅，含稅總額見表末。
>
> （價格表同骨架 (a)，數字見 §7 範例。）
>
> 本報價有效期至 2027-01-22。付款：簽約訂金 50%，驗收上線後尾款
> 50%，發票開立後 30 天內匯款。交期：訂金入帳後 45 個工作天。
> 保固：上線後 90 天免費修正程式錯誤。不含：文案撰寫、攝影、
> 第三方授權費用（如字型、圖庫），如需代購另行報價。
>
> 如蒙同意，請於有效期內回簽本 memo 或開立採購單。謝謝。

## 7. Worked example（範例，數字自洽）

*Illustrative only（虛構範例）: a Taiwan studio quoting a client for
「網站建置 + 一年維護」. All amounts NT$, excl. tax unless labelled.*

| # | 品名／規格 | 單位 | 單價 | 數量 | 小計 |
|---|---|---|---:|---:|---:|
| 1 | 網站設計與建置（企業官網，含 RWD） | 式 | 180,000 | 1 | 180,000 |
| 2 | 主機代管與網域（一年） | 年 | 12,000 | 1 | 12,000 |
| 3 | 維護服務（內容更新、備份、監控） | 月 | 5,000 | 12 | 60,000 |

Step-by-step verification（逐步驗算）:

1. Line amounts: 180,000 × 1 = 180,000; 12,000 × 1 = 12,000;
   5,000 × 12 = 60,000.
2. 未稅小計 Subtotal = 180,000 + 12,000 + 60,000 = **252,000**.
3. 折扣 Discount 5%（新客專案折扣，依價目表 2026-12 版）:
   252,000 × 5% = 12,600 → 折扣後未稅金額 = 252,000 − 12,600
   = **239,400**.
4. 營業稅 VAT 5% = 239,400 × 5% = **11,970**.
5. 含稅總額 Grand total = 239,400 + 11,970 = **NT$251,370**.
6. 中文大寫金額：**新台幣貳拾伍萬壹仟參佰柒拾元整** — matches the
   figures digit by digit: 貳拾伍萬 (250,000) 壹仟 (1,000)
   參佰 (300) 柒拾 (70) 元整.
7. 付款條件 Payment 50/50: 訂金 50% = 125,685 on signing;
   尾款 50% = 125,685 on acceptance. 125,685 + 125,685 = 251,370 ✓.
8. 報價有效期 Validity: quoted 2026-12-23, valid **30 days, to
   2027-01-22** — both the span and the calendar date are printed.

Note what the example models: the discount is taken **before** tax
(tax applies to the amount actually charged), the tax basis is
labelled on the subtotal and the total, and every derived number —
discount, tax, total, words, instalments — is recomputed from the
printed rows, not copied from a spreadsheet cell.

## 8. Common failures（常見錯誤）

| Failure | 中文 | Consequence | Fix |
| --- | --- | --- | --- |
| Tax basis unlabelled | 含稅未稅未標 | Client budgets 5% short; dispute at invoicing | Label 未稅／含稅 on table and total row |
| Total ≠ sum of lines | 總額與小計不符 | Finance rejects the memo; trust damage | Recompute from printed rows (§4.3) |
| Words ≠ figures | 大寫金額錯誤 | The words are honoured; you eat the difference | Derive words from final rounded total |
| Mixed currencies | 幣別混用 | NT$ read as USD, or the reverse | One currency per table, named in header |
| No validity date | 有效期缺失 | Client accepts a stale price after costs rose | Print a calendar expiry date |
| Discount inconsistency | 折扣後單價與總額矛盾 | Rate, amount, and net price tell three stories | Show 原價／折扣／淨價； verify all three |
| Vague units | 單位不清（式／套／人月） | 「1 式」of what? Scope creep by ambiguity | Define the unit's scope in 品名／規格 |
| Silent revision | 默默改版 | Client holds two "final" quotes | New number/version + change note |
| Exclusions omitted | 不含項目未列 | Client assumes it was included | List exclusions next to the price |
| Internal cost leaked | 內部成本外流 | Margin becomes the negotiation | Memo shows price and scope only (§1) |

## 9. Quality checklist and references

### Pre-send checklist（寄出前檢查表）

- [ ] Every unit price traces to a price list, supplier quote, or
      approved margin — none invented
- [ ] Line amounts sum to the subtotal; discount, 5% tax, and total
      recomputed from the printed page
- [ ] 含稅／未稅 labelled; one currency; units defined
- [ ] Total in figures = total in Chinese capital numerals
- [ ] Validity date, payment terms, delivery, warranty, exclusions
      all present (§3)
- [ ] Client name, 統編 handling, document number, date, version
      correct; no internal cost or margin anywhere in the file
- [ ] Read once as the client's finance department (§4.6)

### References（參考）

- 台灣《加值型及非加值型營業稅法》: standard VAT rate 5%
  （營業稅稅率）; invoicing and 統一發票 rules per 財政部 guidance.
- Taiwan commercial-document convention: amounts in figures plus
  中文大寫金額， quotation validity and payment terms stated on the
  document itself.
- Tax treatment varies by industry, client type, and cross-border
  status. This skill states the assumption used on the memo; it is
  not tax advice — confirm with an accountant（以會計師意見為準）.

---

Install path（安裝路徑）: `~/.openclaw/workspace/skills/client-memo-pricing/SKILL.md`
Invoke with（呼叫方式）: `/client-memo-pricing`
