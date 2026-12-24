# 領域模型撰寫指引

把業務文件、知識庫、資料表結構寫成 Mentat 的領域模型（EDN）。正式定義以同目錄的 `spec-domain-model.md`（Mentat 規格第 3 節）為準；這份指引是精簡的寫法與檢查清單。最小的完整範例在 `example/`（一張 CSV、三個模型檔）；較大的實例是試用包 `workspace/model/`（虛構的社區團購，有多張表、關係、計算屬性與注意事項）。

## 1. 檔案

一個目錄，多個 `.edn` 檔依檔名排序讀入、合併頂層 key（同一個 id 只能出現在一個檔）：

```
01-model.edn          基本設定
02-entities.edn       實體
03-relationships.edn  關係
04-metrics.edn        指標
05-dimensions.edn     維度（含計算屬性）
```

```clojure
;; 01-model.edn
{:model/id :example :model/label "範例" :model/version "0.1.0"
 :time {:timezone "UTC" :week-start :monday}
 :defaults {:time-range :all}}          ; 沒有時間維度時用 :all
```

## 2. 實體與關係

```clojure
;; 02-entities.edn
{:entities
 {:orders {:table "orders" :pk :id :grain "一張訂單" :label "訂單"
           :doc "這張表代表什麼、包含哪些資料。"
           :time-dimension :order-date                  ; 選填：指標的預設時間維度
           :fields {:amount {:label "訂單金額" :type :number :doc "…"}}}}}   ; 公開給 agent 寫公式的欄位

;; 03-relationships.edn
{:relationships
 [{:name :orders->customers :from :orders :to :customers
   :on [:= :orders/customer_id :customers/id] :cardinality :many-to-one}]}
```

- 模型至少要有一個實體才能啟動。
- 實體 id 用 kebab-case；欄位引用寫成 `:實體/欄位`（欄位名照資料庫）。
- 關係只寫「多 → 一」。一對一的表也寫成多對一，從附屬表指向主表。
- `:fields`：列出 agent 可能需要寫公式的數值或分類欄位，`:type` 為 `:number :string :boolean :date`。敏感欄位不要列。

## 3. 指標

```clojure
;; 04-metrics.edn
{:metrics
 {:order-count {:type :simple :entity :orders :expr [:count :orders/id]
                :format {:type :number :decimals 0}
                :label "訂單數" :doc "…" :synonyms ["orders" "number of orders"]}
  :revenue     {:type :simple :entity :orders :expr [:sum :orders/amount]
                :filter [:= :orders/status "paid"]           ; 指標自帶的條件
                :label "營收" :doc "已付款訂單的金額。" …}
  :aov         {:type :derived :expr [:/ :revenue :order-count] :label "客單價" :doc "…"}
  :avg-score   {:type :simple :entity :orders :expr [:avg [:dim :order/score]]   ; 對計算屬性取平均
                :label "平均分數" :doc "…"}}}
```

- 聚合：`:sum :avg :min :max :count :count-distinct`。`:expr` 可以引用欄位、數字、四則運算，以及 `[:dim 維度]`。
- 「符合條件的筆數」寫成 `:count` 加上 `:filter`，例如 `:filter [:= [:dim :order/large?] true]`。
- `:doc` 必填：寫定義，例如含不含退款、依哪個日期。

## 4. 維度與計算屬性

```clojure
;; 05-dimensions.edn
{:dimensions
 {;; 時間維度：每個日期欄位一個；實體的 :time-dimension 指向其中一個（指標的預設時間維度）
  :order-date      {:type :time :entity :orders :column :created_at :grains [:day :week :month :quarter :year]
                    :label "下單日" :synonyms ["訂單日期"] :doc "哪個事件的日期；哪些指標依它計算。"}
  :customer/region {:entity :customers :column :region :index-values? true
                    :label "客戶區域" :synonyms ["region" "地區"] :doc "…"}
  ;; 計算屬性：用 :expr 取代 :column
  :order/score     {:entity :orders :type :number
                    :expr [:- :orders/amount [:* 0.1 [:abs :orders/discount]]]
                    :label "訂單分數" :synonyms […] :doc "公式與意思。"}
  :order/large?    {:entity :orders :type :boolean :expr [:> [:dim :order/score] 1000]
                    :label "是否大額" :doc "分數 > 1000。"}
  :order/tier      {:entity :orders :type :category
                    :expr [:case [[:< [:dim :order/score] 100] "Low"] [[:< [:dim :order/score] 500] "Mid"] :else "High"]
                    :label "訂單等級" :doc "…"}}}
```

計算屬性的運算式：
- 四則運算 `:+ :- :* :/`；
- 函數 `:abs :sqrt :ln :log10 :pow :round :coalesce :least :greatest :days-between`；
- 比較 `:= :!= :< :<= :> :>=`、`:between`、`:in`、`:is-null`、`:not-null`、`:and`、`:or`、`:not`；
- `[:case [條件 值] … :else 值]`；
- `[:dim 其他維度]`。

欄位必須在屬性的實體上，或經唯一的多對一路徑可以到達。

`:type`：
- `:category` 可以分組；
- `:boolean` 可以分組、篩選；
- `:number` 只能篩選或取平均、加總，**不能直接分組**；
- `:date` 可以篩選。

## 5. 把知識轉成模型

| 知識的形式 | 寫成 | 例子 |
|---|---|---|
| 逐列公式（某個分數、比率、指數） | `:type :number` 的計算屬性，加上需要的平均、加總指標 | 「X 指數 = A × (1 − B)」 |
| 門檻或條件（大於某值、多個條件同時成立） | `:type :boolean` 的計算屬性；常用的計數另外做成指標（`:count` + `:filter`） | 「X > 0.5 視為高風險」 |
| 分級（Low／Medium／High） | `:type :category` 的計算屬性，用 `:case` | 「< 0.25 為 Low…」 |
| 公式引用其他公式 | 用 `[:dim …]` 引用，不要重抄一遍 | 「Y = X × 2」 |
| 欄位值的意思 | 維度的 `:values`（值 → 標籤與同義詞）或 `:doc` | 「Clear 代表透明度高」 |
| 術語、縮寫 | `:label` 用正式名稱，縮寫與口語說法放 `:synonyms` | 「SNQI」「signal quality」 |

原則：
- **完整轉換：** 知識庫的每一條都要處理。做不到的（模型無法表達、知識本身不清楚）記在檔頭註解中，寫明原因。
- **忠實：** 公式與門檻照原文，不要「修正」或簡化。原文不清楚的地方寫在 `:doc` 裡，不要猜。
- **可搜尋：** 使用者可能用原文名稱、縮寫或口語說法。`:synonyms` 要涵蓋這些，`:doc` 要寫清楚意思。
- **不要針對特定問題撰寫：** 模型描述的是領域，不是某幾個問題的答案。

## 6. 檢查

先停止 Mentat（`docker stop mentat`；同一個工作區同時只能有一個程序開啟），在工作區目錄執行：

```bash
docker run --rm -v "$PWD":/workspace --user "$(id -u):$(id -g)" mentat:trial check
```

修到「0 個錯誤」（錯誤訊息裡的「bb check」指的就是這個指令）。警告要逐一看過：缺同義詞要補；NULL 比例過高的計算屬性，要檢查公式有沒有寫錯。通過後再啟動 Mentat；模型有錯時 Mentat 會啟動失敗，錯誤訊息在啟動的終端機或 `docker logs mentat`。

也可以用 SQL 抽查計算屬性的值是否合理，例如直接在 DuckDB 用同一個公式算幾列來比對。
