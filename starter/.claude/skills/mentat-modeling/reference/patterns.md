# 寫法與歧義的模式

各種知識怎麼寫進模型，以及最容易讓分析選錯的幾種情況。格式的細節見 `format.md`。範例取自同一個虛構的訂單模型。

## 把知識轉成模型

| 文件裡的形式 | 寫成 |
|---|---|
| 一個會被問的數字（金額、件數、人數） | 簡單指標；條件寫在 `:filter`，不要留給分析的人自己加 |
| 比率、平均每…（A ÷ B） | 分子、分母各一個簡單指標，再用衍生指標相除 |
| 逐列的公式（分數、天數、差額） | `:type :number` 的計算屬性；需要的平均、合計另外做成指標 |
| 門檻或條件（超過某值視為…） | `:type :boolean` 的計算屬性；常用的件數做成指標（`:count` ＋ `:filter [:= [:dim …] true]`） |
| 分級（低／中／高） | `:type :category` 的計算屬性，用 `:case` |
| 公式引用另一個公式 | 用 `[:dim …]` 引用，不重抄 |
| 代碼表、欄位值的意思 | 維度的 `:values`（值 → 標籤與同義詞） |
| 術語、縮寫、口語 | `:label` 用正式名稱，其他說法放 `:synonyms` |
| 分類的方式（地區、類型、通路、負責人） | 維度 |
| 「X 的 Y」有兩種可能的 X（下單的人、收貨的人） | 每個角色一個維度，寫 `:via` |
| 上下層（大類 → 細類、部 → 課） | 每一層一個維度；「最上層」用 `:rollup` |
| 資料的缺漏、口徑的改變、尚未確認的定義 | 相關概念的 `:caveats` |
| 數字要過幾天才確定 | 指標的 `:matures-after-days` |
| 模型表達不了的（字串處理、視窗計算、一對多的聚合再聚合） | 請資料端先算成欄位或表；做不到就記在檔頭註解，告訴使用者 |

業務文件的每一條都要有去處：寫進模型，或記在檔頭註解說明為什麼沒寫。公式與門檻照原文；資料對不上時不要自己調整（見「待確認事項」）。

## 說明怎麼寫

分析的模型靠 `search_concepts` 用使用者的原句找概念，再看 `:doc` 決定用哪一個。

- **`:label`**：使用者最常用的正式說法，簡短、不重複。兩個概念的 label 不要只差一個字。
- **`:synonyms`**：口語（「業績」）、縮寫（「GMV」）、英文、文件裡的別稱、問句裡會出現的片段（「幾張訂單」）。不要放太泛的詞（「數量」「金額」「比例」），會讓不相干的問題也對到它。
- **同一個詞不要放進兩個概念的同義詞**，除非真的兩個都可能：指標撞名時搜尋會把兩個都列為容易混淆，要用 `:confusable-with` 寫清楚差異；維度撞名時用 `:preferred?` 決定預設。
- **`:doc`** 依這個順序寫，第一句要能單獨成立：
  1. 定義：算什麼、哪些列算進來、扣不扣某項、依哪個日期。
  2. 單位與計法：元、件、人；平均「每…算一次」；比率的分子分母。
  3. 何時用：「使用者說 A、B 時用這個」。
  4. 和相近概念的差異；公司的定義和一般理解不同時明講。
- 門檻、天數這類數字寫在 `:doc`（「超過 3 天視為延遲」）：分析的人要在回答裡說明定義時，這是它唯一的來源。
- **不寫**：SQL、表名與欄位名（分析的人用不到）、資料的涵蓋期間（Mentat 會自動顯示）、資料裡觀察到的現象或結論。

```clojure
:customer-count
  {:type :simple :entity :customers :expr [:count :customers/id]
   :format {:type :number :decimals 0}
   :label "客戶數" :synonyms ["註冊客戶數" "新客戶數" "新註冊" "會員數"]
   :doc "註冊的客戶人數，依註冊日計算：查某段期間得到的是那段期間新註冊的人數；要全部客戶用期間 all。"}
```

**和常識不同的公司定義**是最需要寫清楚的地方：小模型會照常識理解用語。三處都要寫：`:doc` 明講「公司說的 X 是指…，不是…」；一般理解的那個算法如果也有人問，另外做成一個指標，兩邊用 `:confusable-with` 互指；把公司的說法放在公司定義那個指標的同義詞。

## 歧義的三種形式

| 形式 | 寫法 |
|---|---|
| 一個說法對到多個概念或資料值 | 兩邊的 `:doc` 都寫出差異；指標用 `:confusable-with` 互指；維度用 `:preferred?` 定預設並在 `:doc` 寫「只說…時指這個」 |
| 同一個概念有多種算法 | 做成兩個指標，各自命名，`:confusable-with` 互指，寫一句差異 |
| 平均、比率的單位不明 | `:doc` 寫明「每…算一次」；兩種單位都有人用就做成兩個指標 |

**同一個金額有兩種算法**（含不含未完成的訂單、扣不扣退款）：

```clojure
:order-amount
  {:type :simple :entity :orders :expr [:sum :orders/amount]
   :filter [:!= :orders/status "cancelled"]
   :format {:type :currency :unit "TWD" :decimals 0}
   :label "下單金額" :synonyms ["GMV" "訂單金額" "成交額"]
   :doc "未取消訂單的未稅金額合計，不扣退款，依下單日計算。使用者說「營收」「業績」時不是這個指標。"
   :confusable-with [{:id :revenue :difference "下單金額含處理中的訂單、不扣退款；營收只算已完成訂單、扣退款"}]}
```

**平均的單位**（每張訂單，還是每位客戶）：分母不同就是兩個指標。

```clojure
:aov
  {:type :derived :expr [:/ :revenue :completed-orders]
   :format {:type :currency :unit "TWD" :decimals 0}
   :label "客單價" :synonyms ["平均訂單金額" "每單金額" "AOV"]
   :doc "營收 ÷ 已完成訂單數：平均每張已完成訂單的金額（每張訂單算一次，不是每位客戶）。"
   :confusable-with [{:id :revenue-per-customer :difference "客單價是每張訂單；每客營收是每位下單客戶"}]}
```

**件數還是人數**：「有幾個客戶下單」是去重計數，和訂單數不同，也不能把各月的數字相加。寫進 `:doc`：

```clojure
:buying-customers
  {:type :simple :entity :orders :expr [:count-distinct :orders/customer_id]
   :filter [:= :orders/status "completed"]
   :format {:type :number :decimals 0}
   :label "下單客戶數" :synonyms ["購買客戶數" "活躍客戶" "有下單的客戶"]
   :doc "期間內有已完成訂單的客戶人數（同一位客戶只算一次），依下單日計算。不可加總：各月相加會重複計算。"
   :caveats ["「活躍客戶」文件沒有正式定義，這裡以「期間內有已完成訂單」處理，尚未向業務單位確認。"]
   :confusable-with [{:id :customer-count :difference "下單客戶數是期間內有訂單的客戶；客戶數是依註冊日計算的註冊人數"}]}
```

**說法和資料值撞名**：概念的 label 或同義詞和某個維度的值相同（指標叫「退貨」，案件類型也有一個值叫「退貨」）時，搜尋會兩個都回傳。在兩邊的 `:doc` 寫出差異，或改掉其中一邊的同義詞。

## 指標建在哪一層

維度只能沿「多 → 一」到達，所以**指標的 `:entity` 決定它能往哪些方向拆**：

- 建在訂單上的營收，可以依客戶、通路、業務拆，**不能依商品拆**（一張訂單有多項商品）。
- 要依商品、類別看金額，就要有建在訂單明細上的指標，並在兩邊的 `:doc` 與 `:confusable-with` 說明差異（明細金額不含訂單層的退款、折扣、運費時，兩個合計不會相等）。

```clojure
:line-sales
  {:type :simple :entity :order-lines
   :expr [:sum [:* :order-lines/qty :order-lines/unit_price]]
   :filter [:= :orders/status "completed"]
   :format {:type :currency :unit "TWD" :decimals 0}
   :label "商品銷售額" :synonyms ["商品營收" "品項銷售額"]
   :doc "已完成訂單的明細數量 × 成交單價合計，不扣退款，依下單日計算。要依商品、類別看金額時用這個。"
   :confusable-with [{:id :revenue :difference "商品銷售額不扣退款，可以依商品與類別拆解；營收扣退款，不能依商品拆解"}]}
```

反過來，不要把上層的欄位放在下層聚合：在明細上 `[:sum :orders/amount]` 會把每張訂單的金額重複加好幾次。金額欄位在哪張表，指標就建在那張表。

## 角色：同一張表被兩個外鍵指到

從某個實體到另一個實體有兩條路徑時（案件 → 處理人員，案件 → 訂單 → 負責業務，終點都是員工），Mentat 不會替你挑：沒有 `:via` 的維度對那個實體的指標就不能用，check 會警告 `ambiguous-path`。

每個角色寫一條關係，並為每個角色各建一組維度，用 `:via` 指定路徑：

```clojure
{:name :orders->reps :from :orders :to :staff
   :on [:= :orders/rep_id :staff/id] :cardinality :many-to-one
   :doc "訂單的負責業務。"}
```

```clojure
{:name :tickets->handlers :from :tickets :to :staff
   :on [:= :tickets/handler_id :staff/id] :cardinality :many-to-one
   :doc "案件的處理人員（客服）。"}
```

```clojure
:rep/name     {:entity :staff :column :name :via [:orders->reps] :index-values? true
                 :label "負責業務" :synonyms ["業務" "業務員" "sales"]
                 :doc "訂單的負責業務。"}
  :rep/team     {:entity :staff :column :team :via [:orders->reps] :index-values? true
                 :label "業務組別" :synonyms ["業務組" "組別"]
                 :doc "負責業務所屬的組。"}
  :handler/name {:entity :staff :column :name :via [:tickets->handlers] :index-values? true
                 :label "案件處理人員" :synonyms ["客服人員" "處理人" "客服"]
                 :doc "處理客服案件的人員；只能搭配客服案件的指標。"}
```

- `:via` 從「角色的外鍵所在的實體」寫起，一路到維度的實體；更下層的實體（明細 → 訂單）會自動接上。
- 維度的 namespace 用角色命名（`rep/`、`handler/`），`:label` 也用角色，不要兩個都叫「員工」。
- 兩個角色的維度同義詞相同（都叫「區域」）時，在使用者最常指的那一個加 `:preferred? true`，兩邊的 `:doc` 寫明各自是誰的。
- 只有一個角色用得到，也要為它寫 `:via`；另一個角色之後再補。

## 階層

資料用自我參照表示上下層（類別的 `parent_id`）時，使用者說「類別」通常指最上層連同底下全部。兩層各建一個維度：

```clojure
:product/category     {:entity :categories :column :name :index-values? true
                         :label "商品細類" :synonyms ["細類" "子類別" "小類"]
                         :doc "商品直接所屬的類別（最細的一層）；沒有細類的大類，商品直接掛在大類底下。"}
  :product/top-category {:entity :categories :column :name
                         :rollup {:rel :categories->parent :max-depth 1}
                         :preferred? true :index-values? true
                         :label "商品大類" :synonyms ["類別" "品類" "大類" "商品類別"]
                         :doc "商品所屬的最上層類別。使用者只說「類別」「品類」時指大類。"}
```

- `:rollup` 的值是「沿自我參照關係往上，最上層那一筆的欄位值；沒有上層就取自己」。`:max-depth` 是資料中最深的層數減一（1–5）；資料比它深時 check 報錯。
- 只能取最上層。要中間某一層、或層數不固定時，請資料端提供該層的欄位。
- 上下層分在不同的表（商品 → 細類表 → 大類表）時不需要 `:rollup`，各層是一般的維度，沿關係就到得了。
- 兩層的 `:doc` 都寫出層級關係；分析在說「集中在哪些細類」之前會先看大類的合計，兩層都要查得到。

## 時間

- 一個事件一個時間維度（下單日、出貨日、註冊日）。`:doc` 寫是哪個事件的日期、哪些指標依它計算、什麼情況是空值。
- 同一個實體上的指標可以依不同的日期：實體的 `:time-dimension` 設最常用的，其他指標各自寫 `:time-dimension`。**依哪個日期計算一定寫進指標的 `:doc`**（「依出貨日計算」）：這是比率的分子分母對不上、月份數字和使用者的報表不符最常見的原因。
- 比率的分子、分母要依同一個日期，否則同一段期間算到的是不同的一批。
- 數字事後還會變（退款、取消、補登）→ `:matures-after-days`，並在 `:doc` 或 `:caveats` 說明：

```clojure
:refund-orders
  {:type :simple :entity :orders :expr [:count :orders/id]
   :filter [:and [:= :orders/status "completed"] [:> :orders/refund 0]]
   :matures-after-days 14
   :format {:type :number :decimals 0}
   :label "退款訂單數" :synonyms ["退款張數" "退款件數" "退貨訂單數"]
   :doc "有退款（全額或部分）的已完成訂單張數，依下單日計算（不是退款發生的日期）。退款率的分子。"
   :caveats ["文件寫退款期限為 14 天，但資料沒有退款日可以核對，尚未確認。"]}
```

## 待確認事項

文件與資料對不上、定義不清楚時：

1. **先問使用者。** 把矛盾講具體：「文件的門檻是 50，但欄位的值都在 0 到 1 之間，是 0.5 嗎？」
2. 使用者當下無法確認 → 照文件原文（或使用者同意的暫定做法）寫，並在**三處**留下紀錄：
   - 概念的 `:caveats`：一句話，寫出不確定的是什麼。分析時每次用到這個概念都會看到，可以主動提醒或向使用者確認。
   - `01-model.edn` 檔頭的註解：給之後維護模型的人。
   - 交接時告訴使用者。
3. 確認之後改掉定義、拿掉那則 `:caveats`。

`:caveats` 每則一句、最重要的放前面（搜尋結果只帶前 3 則）。適合寫的：尚未確認的定義、資料缺漏的期間、口徑在某一天改變、哪些列被排除。不適合寫的：分析的結論、用法教學。

## 敏感與高基數的欄位

- 個資、不該被分析看到的欄位：不列入 `:fields`，不建維度。
- 自由文字（備註、描述、訊息內容：幾乎每列都不同、長度不固定）：不列入 `:fields`，不建維度。分析的 agent 不讀明細，這類欄位不能分組、也篩不出有意義的集合；放進值索引只會干擾比對。
- 值很多的名稱或代碼（客戶、商品）：仍然要建維度（排名、分組需要），但不要開 `:index-values?`（超過 1000 個值不會建索引）；要能「圈出一群再查這群」就寫 `:sets? true`：

```clojure
:customer/name    {:entity :customers :column :name :sets? true
                     :label "客戶" :synonyms ["客戶名稱" "哪些客戶" "哪位客戶"]
                     :doc "客戶名稱（每位客戶不同）。用來依客戶分組、排名。"}
```

- 分組維度的值要能唯一識別對象：名稱可能重複時改用代碼，或請資料端提供「名稱＋代碼」的欄位，否則同名的會被併成一列。
