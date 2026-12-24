# 模型的格式

`SKILL.md` 最短範本的完整版：每個欄位、運算式的文法、id 規則。範例取自同一個虛構的訂單模型（客戶、員工、商品與類別、訂單、訂單明細、客服案件），都通過 check。

## 工作區與 `mentat.edn`

```
<工作區>/
  mentat.edn      設定
  model/          領域模型（你寫的）
  data/           使用者的資料：CSV 或 DuckDB 檔；Mentat 只從這裡讀
  knowledge/      使用者的業務文件（只有你讀，分析時看不到）
```

```clojure
{:model     "model/"
 :warehouse {:dbtype "duckdb" :dbname ":memory:" :load-csv "data/"}
 :limits    {:max-limit 1000 :timeout-ms 30000}
 ;; 資料只到 2026-10-31：固定「今天」，讓「上個月」「最近 30 天」以資料的最後一天為準
 :clock     {:fixed-now "2026-11-01T09:00:00"}
 :http      {:host "127.0.0.1" :port 7811}}
```

- `:warehouse` 二選一，路徑都相對於工作區、都在 `data/` 之下：
  - CSV：`{:dbtype "duckdb" :dbname ":memory:" :load-csv "data/"}`，每個 `data/<表名>.csv` 載入成同名的表。
  - DuckDB 檔：`{:dbtype "duckdb" :dbname "data/warehouse.duckdb"}`，以唯讀開啟。
- CSV 的欄位型別由 DuckDB 推論。要指定時在 `data/` 放 `schema.edn`，只列要覆寫的欄位。**金額一定要指定 DECIMAL**（否則推論成 DOUBLE，合計有浮點誤差）；日期欄位沒被推論成 DATE 時也在這裡指定：

```clojure
{"orders"      {"amount" "DECIMAL(12,2)" "refund" "DECIMAL(12,2)" "order_date" "DATE" "ship_date" "DATE"}
 "order_lines" {"unit_price" "DECIMAL(12,2)"}
 "products"    {"list_price" "DECIMAL(12,2)"}
 "categories"  {"parent_id" "INTEGER"}
 "customers"   {"signup_date" "DATE"}
 "tickets"     {"opened_date" "DATE"}}
```

- `:clock {:fixed-now "…"}`：固定「今天」。相對期間（上個月、最近 30 天、今年至今）都從今天算，而且「最近 N 天」不含今天；資料只到某一天時，固定在**資料最後一天的隔天**。資料持續更新的工作區不要設。設了要告訴使用者。
- `:http` 的 port：照工作區的說明，不要自己換。

## 檔案與頂層

`model/` 下的 `.edn` 依檔名排序讀入、合併頂層的鍵；同一個 id 只能出現在一個檔。慣例是 `01-model`、`02-entities`、`03-relationships`、`04-metrics`、`05-dimensions`，模型大時可以再依主題拆檔（`04a-…`）。

```clojure
{:model/id :shop :model/label "範例商店（虛構）" :model/version "0.1.0"
 :time     {:timezone "Asia/Taipei" :week-start :monday}
 :defaults {:time-range :last-30-days}}
```

- `:time :timezone` 只用來決定「今天」；時間欄位視為當地時間。`:week-start` 只支援 `:monday`。
- `:defaults :time-range`：查詢沒寫期間時套用（`:last-30-days`、`:last-month`、`:last-quarter`、`:this-year`、`:all`…）。選使用者沒說期間時最可能指的那一段；模型沒有時間維度時用 `:all`。
- 頂層只有這些鍵：`:model/id`、`:model/label`、`:model/version`、`:time`、`:defaults`、`:entities`、`:relationships`、`:metrics`、`:dimensions`、`:unavailable`（見「資料無法支持的概念」）。多寫別的鍵是錯誤。所有的 map 都是封閉的：拼錯欄位名會被 check 擋下。

## 實體

一張表一個實體。

```clojure
:orders     {:table "orders" :pk :id :grain "一張訂單" :label "訂單" :synonyms ["單"]
               :doc "客戶的每一張訂單，含已取消與處理中的。"
               :time-dimension :order-date
               :fields {:amount {:label "訂單金額" :type :number :doc "未稅金額（元），未扣退款。"}
                        :refund {:label "退款金額" :type :number :doc "已退款的金額（元）；沒有退款時為空。"}}}
```

| 屬性 | 必填 | 說明 |
|---|---|---|
| `:table` | ✓ | 資料庫的表名，可含 schema（`"sales.orders"`） |
| `:pk` | ✓ | 主鍵欄位；多欄寫成向量。**盡量用單欄主鍵**：多欄主鍵的實體不能列表，也不能當「有／沒有…的」的對象 |
| `:grain` | ✓ | 一列代表什麼（「一張訂單」）；分析時會看到 |
| `:label`、`:doc`、`:synonyms` | | 實體也能被搜尋與描述；會被列出、被計數的實體都要寫 |
| `:time-dimension` | | 這個實體上的指標、列表預設依哪個時間維度。**有指標的實體都要設**：沒有時間維度的指標只能用期間 `all` 查。可以指向經關係到得了的時間維度（明細用訂單的下單日） |
| `:fields` | | 公開給分析的欄位：`{欄位 {:label :type :doc}}`，`:type` 為 `:number`、`:string`、`:boolean`、`:date`。只有列在這裡的欄位能出現在列表、直接當篩選、用來定義自訂的計算。敏感欄位不列 |

實體 id 用 kebab-case、以字母開頭（`:order-lines`）；表名與欄位名照資料庫。

## 關係

```clojure
{:name :orders->customers :from :orders :to :customers
   :on [:= :orders/customer_id :customers/id] :cardinality :many-to-one}
```

```clojure
{:name :categories->parent :from :categories :to :categories
   :on [:= :categories/parent_id :categories/id] :cardinality :many-to-one
   :doc "細類 → 所屬的大類（自我參照）。"}
```

- 只有 `:many-to-one`，方向「多 → 一」（事實 → 維度）。一對一的附屬表也寫成多對一，從附屬表指向主表。
- `:on` 只能是 `[:= 左 右]`，或多個以 `[:and [:= …] [:= …]]` 組合；左邊是 `:from` 的欄位，右邊是 `:to` 的欄位（應該是 `:to` 的主鍵）。
- 名稱慣例 `:<from>-><to 或角色>`（`:orders->reps`）。同一對實體有兩個外鍵時各寫一條，名稱用角色區分，並寫 `:doc`。
- 自我參照（`:from`、`:to` 相同）只用在角色維度的 `:via` 與階層的 `:rollup`。
- 維度最多沿 3 跳的關係到達；更遠的用 `:via` 指定，或請資料端提供較平的表。

## 指標

### 簡單指標

```clojure
:revenue
  {:type :simple :entity :orders
   :expr [:sum [:- :orders/amount [:coalesce :orders/refund 0]]]
   :filter [:= :orders/status "completed"]
   :format {:type :currency :unit "TWD" :decimals 0}
   :label "營收" :synonyms ["業績" "營業額" "銷售額" "收入" "revenue"]
   :doc "已完成訂單的未稅金額扣除退款，依下單日計算。公司說的「營收」「業績」都是這個；處理中與已取消的訂單不算。"
   :caveats ["退款可能在下單後 14 天內發生，最近兩週的營收之後還會下修。"]
   :confusable-with [{:id :order-amount :difference "營收只算已完成訂單、扣退款；下單金額含處理中的訂單、不扣退款"}
                     {:id :line-sales :difference "營收是訂單金額扣退款；要依商品或類別拆解時用商品銷售額（明細數量 × 單價，不扣退款）"}]
   :examples ["上個月的業績" "各區的營收排名"
              {:q "上個月各通路的營收，和前一個月比"
               :ir {:metrics [:revenue] :dimensions [:order/channel]
                    :time {:range :last-month :compare :previous-period}}}
              {:q "上一季營收最高的 10 位客戶"
               :ir {:metrics [:revenue] :dimensions [:customer/name]
                    :top {:n 10 :by :revenue} :time {:range :last-quarter}}}]}
```

| 屬性 | 必填 | 說明 |
|---|---|---|
| `:type :simple` | ✓ | |
| `:entity` | ✓ | 指標的粒度：在哪個實體上聚合。**決定它能依哪些維度拆**（只有從這個實體沿多對一到得了的維度） |
| `:expr` | ✓ | 聚合運算式，文法如下 |
| `:filter` | | 指標自帶的條件（只算符合的列） |
| `:time-dimension` | | 省略時用實體的設定；依別的日期計算的指標要寫（出貨類的指標依出貨日） |
| `:matures-after-days` | | 數字在事件日之後幾天才確定；查詢期間含最近這幾天時，分析會收到警告 |
| `:format` | | `{:type :number｜:currency｜:percent :unit "TWD" :decimals 0}`。決定回答裡數字的顯示：比率一定要 `:percent`（變化才會顯示成「幾個百分點」） |
| `:better` | | `:higher`（越大越好，如營收、準點率）或 `:lower`（越小越好，如棄單率、延誤天數）。只在方向明確時寫；不寫就是中性（如訂單數，漲跌沒有好壞）。比較的圖表依它把變化畫成「改善」「惡化」（綠、紅），結果摘要與概念說明也會附上 |
| `:additive?` | | 可否加總，通常省略讓 Mentat 推論（`:sum`、`:count` 可以；`:count-distinct`、`:avg`、`:min`、`:max`、相除不行） |
| `:label`、`:doc` | ✓ | 見下方「給分析看的說明」 |

```
:expr   := [:sum 欄位式] | [:avg 欄位式] | [:min 欄位式] | [:max 欄位式]
         | [:count 欄位] | [:count-distinct 欄位]
         | [:+｜:-｜:*｜:/ 聚合或數字 …]
欄位式  := 欄位 | 數字 | [:+｜:-｜:*｜:/ 欄位式 …] | [:coalesce 欄位式 …] | [:dim 維度 id]
欄位    := :<實體 id>/<欄位>      指標的實體，或從它經唯一的多對一路徑到得了的實體

:filter := [:= ｜:!=｜:<｜:<=｜:>｜:>= 對象 值] | [:in｜:not-in 對象 [值 …]] | [:between 對象 下 上]
         | [:is-null｜:not-null 對象] | [:contains｜:starts-with 對象 "字串"]
         | [:same｜:differs [:dim 維度] [:dim 維度]]
         | [:and …] | [:or …] | [:not …]
對象    := 欄位 | [:dim 維度 id]   （不能是時間維度；期間由查詢決定）
```

- 「符合條件的筆數」＝ `:count` 加 `:filter`。條件已經做成計算屬性時用 `[:dim …]` 引用，不要重抄門檻：

```clojure
:late-shipments
  {:type :simple :entity :orders :expr [:count :orders/id]
   :filter [:= [:dim :order/late?] true]
   :time-dimension :ship-date
   :format {:type :number :decimals 0}
   :label "延遲出貨訂單數" :synonyms ["延遲出貨" "出貨延遲件數" "晚出貨"]
   :doc "出貨天數超過 3 天的訂單張數，依出貨日計算。延遲出貨率的分子。"}
```

- 對計算屬性取平均、加總：`[:avg [:dim :order/ship-days]]`。
- `:filter` 可以引用上層實體的欄位（明細的指標用訂單的狀態：`[:= :orders/status "completed"]`）。

### 衍生指標

```clojure
:refund-rate
  {:type :derived :expr [:/ :refund-orders :completed-orders]
   :format {:type :percent :decimals 1}
   :label "退款率" :synonyms ["退貨率" "退款比例"]
   :doc "退款訂單數 ÷ 已完成訂單數（以訂單張數計，不是金額）。公司沒有另外記錄退貨，「退貨率」也指這個。"
   :examples [{:q "上一季各通路的退款率"
               :ir {:metrics [:refund-rate :refund-orders :completed-orders]
                    :dimensions [:order/channel] :time {:range :last-quarter}}}]}
```

- `:expr` 只能有其他指標的 id、數字與 `:+ :- :* :/`；不可循環。沒有 `:entity`、`:filter`、`:time-dimension`（來自它引用的指標）。
- 可以跨粒度（明細的件數 ÷ 訂單數）；能搭配的維度是各個依賴指標的交集。
- 衍生指標的 `:better` 要自己寫，不從依賴推論（棄單數 ÷ 訂單數越小越好，但訂單數本身是中性）；沒寫就是中性。

## 維度

| 屬性 | 說明 |
|---|---|
| `:entity` | 值所在的實體 |
| `:column`／`:expr` | 二選一：資料庫欄位，或計算屬性的運算式 |
| `:type` | `:category`（預設）、`:time`；計算屬性另有 `:number`、`:boolean`、`:date` |
| `:grains` | 時間維度必填：`[:day :week :month :quarter :year]` 的子集合 |
| `:via` | 角色路徑：關係名稱的序列，最後一個關係的 `:to` 是 `:entity` |
| `:values` | 值 → 標籤的 map；標籤可以是字串，或 `{:label "…" :synonyms […]}` |
| `:index-values?` | 啟動時從資料建立值索引，讓使用者的說法對得到值。只開給低基數（1000 個值以內）、非敏感的維度 |
| `:sets?` | 這個維度能不能拿工作表的值當篩選（「先圈出一群再查這群」）。省略時，`:index-values? true` 的維度允許、其他不允許；高基數的排名對象寫 `:sets? true`，敏感的寫 `false` |
| `:preferred?` | 同義詞相同的幾個維度中，預設採用這一個 |
| `:rollup` | 階層歸屬：`{:rel 自我參照關係 :max-depth n}` |
| `:label`（必填）、`:doc`、`:synonyms`、`:caveats`、`:examples` | 見「給分析看的說明」 |

**時間維度**：每個會被拿來算期間的日期欄位一個。欄位必須是 DATE 或 TIMESTAMP。`:grains` 照資料的密度給（按月彙總的資料不要給 `:day`）。

```clojure
:ship-date   {:type :time :entity :orders :column :ship_date :grains [:day :week :month :quarter :year]
                :label "出貨日" :synonyms ["出貨日期"]
                :doc "訂單出貨的日期；尚未出貨時為空。出貨類的指標依它計算。"}
```

**值的清單**有兩種：

- 只有 `:values`（沒有 `:index-values?`）：**完整清單**，不讀資料。適合固定的狀態、代碼；清單必須和資料一致（漏列的值，分析時查不到，篩選它還會收到「沒有這個值」的警告）。

```clojure
:customer/segment {:entity :customers :column :segment
                     :values {"ent" {:label "企業" :synonyms ["企業客戶" "大客戶" "法人"]}
                              "smb" {:label "中小企業" :synonyms ["中小型" "SMB"]}
                              "ind" {:label "個人" :synonyms ["個人客戶" "散客"]}}
                     :label "客戶分群" :synonyms ["客群" "客戶類型" "分群"]
                     :doc "業務單位對客戶的分類。"}
```

- `:index-values? true`（可再加 `:values`）：值以資料為準，`:values` 只補標籤與同義詞；適合會增加的值。

```clojure
:order/channel {:entity :orders :column :channel :index-values? true
                  :values {"web" {:label "網站" :synonyms ["官網" "網頁"]}
                           "app" {:label "App" :synonyms ["手機" "行動裝置"]}
                           "store" {:label "門市" :synonyms ["實體店" "店面"]}}
                  :label "通路" :synonyms ["下單通路" "管道" "來源"]
                  :doc "訂單從哪個通路成立。"}
```

**角色（`:via`）**與**階層（`:rollup`）**的寫法見 `patterns.md`。

### 計算屬性

用 `:expr` 取代 `:column`：值由同一列（或經唯一多對一路徑到得了的列）的欄位算出，查詢時才計算。

```clojure
:order/ship-days {:entity :orders :type :number
                    :expr [:days-between :orders/order_date :orders/ship_date]
                    :label "出貨天數" :synonyms ["出貨花了幾天"]
                    :doc "出貨日 − 下單日的天數；尚未出貨時為空。"}
  :order/late?     {:entity :orders :type :boolean
                    :expr [:> [:dim :order/ship-days] 3]
                    :label "是否延遲出貨" :synonyms ["延遲" "晚出貨的訂單"]
                    :doc "出貨天數超過 3 天視為延遲（剛好 3 天不算）。"}
  :order/size-tier {:entity :orders :type :category
                    :expr [:case [[:< :orders/amount 500] "小單"] [[:< :orders/amount 2000] "中單"] :else "大單"]
                    :label "訂單規模" :synonyms ["大單小單" "訂單大小"]
                    :doc "依訂單金額分級：未滿 500 元為小單、500 到未滿 2000 元為中單、2000 元以上為大單。"}
```

| `:type` | 能做什麼 |
|---|---|
| `:category` | 分組、篩選 |
| `:boolean` | 分組、篩選 |
| `:number` | 篩選、在指標裡取平均或加總；**不能直接分組**（要分組就另外做一個 `:case` 的分級） |
| `:date` | 篩選 |

```
運算式 := 欄位 | [:dim 維度 id] | 數字 | 字串 | true｜false
        | [:+｜:-｜:*｜:/ x …]
        | [:abs x] | [:sqrt x] | [:ln x] | [:log10 x] | [:pow x n] | [:round x 位數]
        | [:coalesce x …] | [:least x …] | [:greatest x …] | [:days-between 起 迄]
        | 條件 | [:case [條件 值] … :else 值]          :else 必填，各分支的型別要相同
條件   := [:=｜:!=｜:<｜:<=｜:>｜:>= x y] | [:between x 下 上] | [:in x [值 …]]
        | [:is-null x] | [:not-null x] | [:and …] | [:or …] | [:not …]
```

- 沒有字串函數、聚合、視窗函數、子查詢；要用到的話請資料端先算成欄位。
- 除以 0、`ln`／`log10`／`sqrt` 的輸入不合法 → 空值，不報錯。
- 不能引用時間維度與階層歸屬維度；不能和 `:rollup` 並用。
- 公式引用別的公式用 `[:dim …]`，不要重抄。

## 給分析看的說明

| 屬性 | 用在 | 分析時出現在哪裡 |
|---|---|---|
| `:label` | 指標、維度（必填）；實體、公開欄位 | 所有工具的輸出；回答裡用它稱呼 |
| `:doc` | 指標必填；維度、實體、欄位建議都寫 | 搜尋結果（前 80 字）、概念的完整定義 |
| `:synonyms` | 指標、維度、實體、`:values` 的值 | 搜尋的比對來源 |
| `:caveats` | 指標、維度 | 搜尋結果（最多 3 則）、概念的定義、**每次用到這個概念的查詢結果** |
| `:examples` | 指標、維度 | 搜尋的比對來源；相近的問句會連同 IR 回傳，當寫法的範本 |
| `:confusable-with` | 指標 | 搜尋結果的「容易混淆」 |

`:examples` 的每一項是問句字串，或 `{:q "問句" :ir {…}}`。IR 用 EDN 寫（keyword），必須用到所屬的概念，期間一律用相對範圍（`:last-month`），每個概念 2–5 個。check 會編譯每個 IR：模型改壞時範例會先失敗。IR 的寫法見 `mentat-dsl`。

`:confusable-with` 是 `[{:id 另一個指標 :difference "一句差異"}]`，兩邊各寫一次。

## 資料無法支持的概念

使用者會問、業務上也存在，但資料回答不了的概念（欄位整欄空白、沒有收集、品質不能用），寫在頂層的 `:unavailable`。分析時搜尋到它會得到原因，不會拿別的欄位代替；查詢用到它會被擋下。

```clojure
{:unavailable
 {:delivery-rating {:label    "配送評分"
                    :synonyms ["顧客評分" "滿意度"]
                    :reason   "評分欄位自 2024 年起停止收集，資料中整欄空白"}}}
```

- 只有 `:label`、`:synonyms`、`:reason`（`:label`、`:reason` 必填），不對應欄位。
- id 不能和指標、維度、實體同名。
- 有欄位、只是部分期間或部分資料有問題的，仍建成指標或維度，問題寫在 `:caveats`。

## id 規則

- 實體、指標、維度的 id 都以字母開頭（`$` 保留給分析時的自訂定義）；指標與維度不能同名。`rank` 保留給排名結果的名次欄，指標與維度不能用。
- **時間維度不帶 namespace**（`:order-date`）；查詢時寫成 `order-date/month`。
- **其他維度一定帶 namespace**，表示角色或群組（`:customer/region`、`:rep/name`）。namespace 不能等於任何指標 id、任何時間維度 id，也不能是 `time`。
- `/` 與 `-` 在內部都會換成 `_`：`:a-b/c` 與 `:a/b-c` 會衝突，check 會指出。
- 布林的計算屬性慣例以 `?` 結尾（`:order/late?`）。
