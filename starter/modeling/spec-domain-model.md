# Mentat 規格摘錄：領域模型（第 3 節）

> 從 Mentat 開發規格摘出，供撰寫模型時查詢完整定義。內文提到的其他章節（例如 4.x、7.x）不在這份摘錄中；標為「暫緩」或記錄設計決定的段落可以略過。

## 3. 領域模型

### 3.1 檔案

- 模型可以是一個 EDN 檔，或一個目錄下的多個 `.edn` 檔（依檔名排序讀入、合併頂層 key；同一個 id 出現在兩個檔是錯誤）。
- 以 `clojure.edn/read` 讀取，不執行任何程式碼。
- 模型雜湊 = 正規化後模型的 SHA-256 前 12 碼；與人工維護的 `:model/version` 一起記入每筆查詢紀錄。

### 3.2 頂層結構

```clojure
{:model/id      :retail
 :model/label   "示範零售（虛構）"
 :model/version "0.1.0"
 :time          {:timezone "Asia/Taipei" :week-start :monday}
 :defaults      {:time-range :last-30-days}
 :entities      {…}
 :relationships [ … ]
 :metrics       {…}
 :dimensions    {…}}
```

完整的模型由驗證情境產生（`scenarios/groupbuy/model/`）。

### 3.3 實體

| 屬性 | 必填 | 說明 |
|---|---|---|
| `:table` | ✓ | 實際表名，可含 schema（`"sales.orders"`） |
| `:pk` | ✓ | 主鍵欄位，keyword 或 keyword 向量 |
| `:grain` | ✓ | 一列代表什麼，例如「一張訂單」 |
| `:label`、`:doc` | | 給人與 LLM 看 |
| `:synonyms` | | 同義詞，供搜尋（實體可被 `describe_concepts` 描述，7.2） |
| `:time-dimension` | | 此實體上指標的預設時間維度 |
| `:fields` | | 公開給 agent 的欄位：`{欄位 {:label :type :doc}}`（`:type` 為 `:number`、`:string`、`:boolean`、`:date`）。只有列在這裡的欄位可以出現在 agent 的計算維度（13.2）、查詢的篩選（4.3）與列表的欄位（4.9），寫成 `實體.欄位`；沒有列出的欄位 agent 看不到。模型層的計算屬性不受限制。2026-11-25；篩選與列表 2026-12-01 |

### 3.4 關係

```clojure
{:name :orders->customers :from :orders :to :customers
 :on [:= :orders/customer_id :customers/id]
 :cardinality :many-to-one}
```

- 選填 `:doc`：關係的白話說明（例如這個外鍵代表哪一種角色）。
- MVP 只有 `:many-to-one`，方向為「多 → 一」；join 只沿這個方向走（從事實往維度）。
- `:on` 只允許 `:=`，或多個 `:=` 以 `:and` 組合；左邊是 `:from` 的欄位，右邊是 `:to` 的欄位。
- `:to` 端的欄位不是主鍵時，lint 發出警告（可能不是真正的多對一，會造成 fan-out）。
- 允許自我參照（`:from` 與 `:to` 相同，例如團主 → 上線團主）。這種關係要經由角色維度的 `:via` 使用；路徑表的有界展開規則不會把它當成到達其他實體的中繼。

### 3.5 指標

**簡單指標**

| 屬性 | 必填 | 說明 |
|---|---|---|
| `:type :simple` | ✓ | |
| `:entity` | ✓ | 粒度所在的實體 |
| `:expr` | ✓ | 聚合運算式（文法如下） |
| `:filter` | | 指標自帶的條件，編譯進聚合（CASE WHEN），不放 WHERE |
| `:additive?` | | 省略時推論 |
| `:time-dimension` | | 省略時用實體的設定 |
| `:matures-after-days` | | 數字要在事件日之後幾天才確定（例如到點 7 天後才知道是否棄單）。查詢期間包含「今天往前 n 天」以內的日期時，發出 `:immature-period` 警告並寫進說明；衍生指標取依賴中最大的天數 |
| `:format` | | `{:type :number｜:currency｜:percent :unit "TWD" :decimals 0}` |
| `:label`、`:doc` | ✓ | 見 3.9 |

`:expr` 文法：

```
agg-expr := [:sum col-expr] | [:avg col-expr] | [:min col-expr] | [:max col-expr]
          | [:count col-ref] | [:count-distinct col-ref]
          | [op agg-expr|number …]           ; op ∈ :+ :- :* :/
col-expr := col-ref | number | [op col-expr …] | [:coalesce col-expr …] | [:dim 維度 id]   ; [:dim] 引用計算屬性或一般維度（3.6.1）
col-ref  := :<實體 id>/<欄位>                 ; 實體為指標的實體，或從它經唯一多對一路徑可到達
```

`:filter` 的文法與 IR 的維度篩選相同（4.3，含維度比較 `:same`、`:differs`），差別是引用欄位（col-ref）而不是維度。M2b 起也可以用 `[:dim 維度 id]` 引用維度（13.6），讓角色維度也能出現在指標條件中，自訂定義晉升為正式指標時語意不變。

**衍生指標**

```clojure
:aov {:type :derived :expr [:/ :revenue :order-count] :label "客單價" :doc "營收 ÷ 訂單數"}
```

- `:expr` 只能引用其他指標 id、數字，以及 `:+ :- :* :/`。
- 不可有循環（lint 錯誤）。
- 可以跨粒度，例如「每張訂單件數」= 商品件數 ÷ 訂單數。

**可加總性推論**（`:additive?` 省略時）

- `:sum`、`:count` 可加總；`:count-distinct`、`:avg`、`:min`、`:max` 不可。
- 只以 `:+`、`:-`、乘以常數組合可加總的項 → 可加總；兩個聚合（或指標）相乘、任何相除 → 不可。
- 明確宣告與推論結果不同時，以宣告為準，lint 發出警告。

### 3.6 維度

```clojure
:customer/region {:entity :regions :column :name
                  :via [:orders->customers :customers->regions]
                  :label "客戶所在區域" :synonyms ["區域" "地區" "各區"]
                  :preferred? true :index-values? true}
```

| 屬性 | 說明 |
|---|---|
| `:entity`、`:column` | 維度值所在的實體與欄位 |
| `:via` | 選填。角色路徑（關係名稱的序列），終點必須是 `:entity` |
| `:type` | `:category`（預設）、`:time`、`:number`、`:boolean`、`:date`。後三種只用於計算屬性（見 3.6.1）；`:column` 與 `:expr` 二選一 |
| `:expr` | 計算屬性的運算式，取代 `:column`（3.6.1） |
| `:grains` | 時間維度可用的粒度，為 `[:day :week :month :quarter :year]` 的子集合 |
| `:values` | 選填。列舉值 → 標籤的 map；標籤也可以寫成 `{:label "企業" :synonyms ["大客戶" "法人"]}`。同時是值索引的來源。沒有 `:index-values?` 時是**完整清單**，篩選值不在其中時編譯器發出 `:unknown-value`；有 `:index-values? true` 時是**部分清單**（只補標籤與同義詞），編譯器不檢查，改由 API 層以值索引檢查（2026-11-24，設備維護情境發現） |
| `:index-values?` | 從資料庫建立值索引；只開給低基數、非敏感的維度 |
| `:sets?` | 是否允許工作表的這個值域當集合使用（13.2）；省略時 `:index-values? true` 的非時間維度視為允許。敏感維度設為 false |
| `:preferred?` | 同義詞相同的多個維度中，預設採用這一個（agent 仍須在回答中說明） |
| `:rollup` | 選填。階層歸屬（見下），`{:rel 自我參照關係 :max-depth n}` |

**階層歸屬維度**（`:rollup`，2026-11-24 決定，設備維護情境發現）

資料的階層用自我參照關係表示時（主機 → 子系統、部 → 課、大類 → 細類），使用者說「一台設備」「一個部」通常指**最上層連同它底下的全部**。階層歸屬維度的值是「沿著關係往上走，最上層那一筆的欄位值；沒有上層時取自己」：

```clojure
:host/code {:entity :equipment :column :code
            :rollup {:rel :equipment->parent :max-depth 1}
            :label "主機" :synonyms ["主機" "一台設備"] :doc "…"}
```

- `:rel` 必須是 `:entity` 上的自我參照關係（`:from`、`:to` 都是 `:entity`）。`:max-depth` 是往上最多幾層（1–5），即資料中最深的層數減一。
- 語意：`COALESCE(上 n 層.欄位, …, 上 1 層.欄位, 自己.欄位)`。到達 `:entity` 的方式照一般規則（含 `:via`），之後沿 `:rel` 再 join `:max-depth` 次（LEFT JOIN）。
- 只取最上層，不提供「從上往下第 k 層」：層數不固定時需要遞迴，交給資料端提供欄位。
- 不能與 `:type :time` 並用。值域與 `:entity`、`:column` 相同（同一種值可以比較、當集合用）。
- `bb check` 檢查資料的實際深度不超過 `:max-depth`；超過時是錯誤（結果會靜默地錯）。
- 值索引照常建立（值是最上層那些列的欄位值）；說明與 `describe_concepts` 的路徑後面附「→ 往上取最上層（最多 n 層）」。
- 用語指哪一層（「台」是主機還是設備代碼）由 `:preferred?`、`:doc` 界定，和角色維度相同。

#### 3.6.1 計算屬性（2026-11-25 決定，設計見 `docs/proposals/computed-attributes.md`）

維度可以用 `:expr` 取代 `:column`：值由同一列（或經唯一多對一路徑可到達的列）的欄位計算，查詢時編成 SQL 運算式，不儲存。

```clojure
:signal/snqi {:entity :signals :type :number
              :expr [:- :signals/snr_ratio [:* 0.1 [:abs :signals/noise_floor_dbm]]]
              :label "訊號品質指標（SNQI）" …}
:signal/tols-level {:entity :signals :type :category
                    :expr [:case [[:< [:dim :signal/tols] 0.25] "Low"] [[:< [:dim :signal/tols] 0.75] "Medium"] :else "High"]
                    :label "TOLS 等級"}
```

- `:type`：`:category`（預設，可分組）、`:boolean`（可分組、篩選）、`:number`（可篩選、在指標中引用、當分組維度的基底；**不能直接分組**，`:number-not-groupable`）、`:date`（可篩選；分組時以日期值為單位）。`:expr` 與 `:column` 二選一；可以有 `:via`（到達 `:entity` 的角色路徑）；不能與 `:rollup`、`:type :time` 並用。
- 文法：

```
attr-expr := col-ref | [:dim 維度 id] | number | string | boolean
           | [op attr-expr …]                         ; op ∈ :+ :- :* :/
           | [:abs x] | [:sqrt x] | [:ln x] | [:log10 x] | [:pow x n] | [:round x d]
           | [:coalesce x …] | [:least x …] | [:greatest x …] | [:days-between 起 迄]
           | 條件 | [:case [條件 值] … :else 值]       ; :else 必填
條件      := [cmp x y]（cmp ∈ := :!= :< :<= :> :>=）| [:between x 下 上] | [:in x [值 …]]
           | [:is-null x] | [:not-null x] | [:and …] | [:or …] | [:not …]
           | [:in-table 維度 [$表 欄]]                ; 只在 agent 的計算維度（13.2）
```

- 確定性：除法編成 `x / NULLIF(y, 0)`；`ln`、`log10`、`sqrt` 的輸入不合法時為 NULL（`CASE WHEN x > 0 THEN LN(x) END`）；`days-between` 為迄 − 起的天數。沒有字串函數、聚合、視窗函數、子查詢。值以參數傳入。
- 使用：IR 的分組與篩選（照一般維度）；指標的 `:expr` 與 `:filter` 以 `[:dim …]` 引用；分組維度（13.2）的基底。
- 可到達：運算式引用的欄位所在的實體都加入 join 規劃（同 3.5 指標運算式的欄位引用）；`[:dim …]` 引用的維度遞迴展開，不可循環，也不可引用階層歸屬維度（`:attr-dim-rollup`；指標的 `:expr`、`:filter` 頂層的 `[:dim]` 不受限）。計算屬性不能當集合值域（沒有欄位可對）。
- 值索引：`:category` 取 `:case` 的字面值，`:boolean` 為 true／false，`:number`、`:date` 不建。
- 說明：`describe_concepts` 與查詢說明附公式的文字版本。
- lint：型別（數字與字串不能運算、條件要是布林、`:case` 各分支型別一致）、循環、引用的欄位存在於資料庫（3.10）。`bb check` 以資料執行運算式：引用的欄位都不是 NULL、結果卻是 NULL 的列（不合法的輸入，例如 ln 的輸入 ≤ 0、除以 0）超過一半時警告；資料本身稀疏不警告。
- `:rollup` 維持獨立（需要沿自我參照多次 join）。

**到達規則**（從子查詢的基底實體 B 到維度）

1. 維度實體就是 B、而且維度沒有 `:via`（或 `:via` 上的實體 B 都到不了）：不需要 join。有 `:via` 時先套用規則 2，否則自我參照的角色（例如上線團主，維度實體與基底同為團主）會誤用基底自己的值。
2. 有 `:via`（路徑上的實體依序為 N0 → N1 → … → Nk，Nk 是維度實體）：
   - 在 N0 … N(k−1) 中找出 B 能到達的第一個實體 Ni（B 就是 Ni 時不需要 join）。B → Ni 必須只有一條路徑，再接上 `:via` 中 Ni 之後的部分。
   - 例：「門市所在區域」的 `:via` 是 訂單 → 門市 → 區域。從明細出發是 明細 → 訂單，再接整條 `:via`；從門市來客出發是 來客 → 門市，再接 門市 → 區域。
   - 不可以從 B 另外找路徑直接到 Nk，那樣會換成別的角色（例如從會員直接到區域，得到的是客戶所在區域，不是門市所在區域）。
   - 都到不了時視為到不了。
3. 沒有 `:via`：查路徑表。0 條 = 到不了，1 條 = 使用，2 條以上（不論長度）= 歧義。不同外鍵通常代表不同角色，所以不自動挑最短的路徑。

實際採用的路徑會出現在 `describe_concepts` 與說明中（例如「來客 → 門市 → 區域」），讓模型維護者與 agent 都能檢查。

到不了或有歧義時，這個維度不能搭配該粒度的指標（錯誤 `:dimension-not-reachable`、`:ambiguous-path`）。

**id 規則**

- 維度 id 使用帶 namespace 的 keyword，namespace 表示角色或群組（`:customer/region`）。
- 時間維度用「維度 id/粒度」引用（`:order-date/month`）。解析時先找完全相同的維度 id；找不到、而且 namespace 是時間維度、name 是粒度時，才視為時間粒度引用。
- `:time/<粒度>`（例如 `:time/month`）表示「依每個指標自己的時間維度分組」，用在跨事實表的時間序列（例如各月的來客數與訂單數，兩者的時間欄位不同）。IR 的 `:time :dimension` 有指定時，以指定的為準。
- lint：維度 id 的 namespace 不可等於任何指標 id 或時間維度 id，也不可為保留字 `time`，以免與 `:revenue/growth`、`:order-date/month`、`:time/month` 混淆。

### 3.7 時間設定與預設值

```clojure
:time     {:timezone "Asia/Taipei" :week-start :monday}
:defaults {:time-range :last-30-days}
```

- `:timezone` 只用來決定「今天」。時間欄位視為當地時間，不做時區轉換。
- MVP 只支援 `:week-start :monday`（DuckDB 的 `date_trunc('week')` 以週一為起點，已實測）。
- IR 沒有 `:time` 時套用 `:defaults :time-range`，並列入說明的假設。

### 3.8 列級權限政策（2026-11-27 暫緩）

一個工作區只有一個使用者（7.3），列級權限暫緩，移到範圍外（1.4）。設計保留在 tag `with-row-security` 的 SPEC 本節（`:security {:row-policies …}`、`:applies-to`、政策維度、`:ctx-key`、多個政策同時套用）。

B0 已移除相關程式：模型含 `:security` 時報 schema 錯誤（未知的頂層鍵）。

### 3.9 給 LLM 的中繼資料

指標與維度共用：

| 屬性 | 必填 | 說明 |
|---|---|---|
| `:label` | ✓ | 顯示名稱（繁中） |
| `:doc` | 指標必填 | 定義（扣不扣退款、含不含稅） |
| `:synonyms` | | 同義詞，供搜尋 |
| `:caveats` | | 注意事項，會出現在查詢說明 |
| `:examples` | | 典型問句，可附對應的 IR（見下） |
| `:confusable-with` | | 只用在指標：常被混淆的其他指標與一句差異，`[{:id :avg-revenue-per-member :difference "客單價是每位取貨會員，不是每張訂單"}]`；`search_concepts` 以 `confusable` 回傳（7.2）。lint 檢查 id 存在 |

**典型問句與範例 IR**

`:examples` 的每一項是純問句字串，或「問句 + IR」：

```clojure
:examples ["今年各月的業績"
           {:q  "上個月各處的營收"
            :ir {:metrics [:recognized-revenue]
                 :dimensions [:leader-zone/name]
                 :time {:range :last-month}}}]
```

- 用途：問句供概念搜尋比對（6.4）；IR 是寫法範本，`describe_concepts` 回傳給 agent（7.2），示範這個概念的正確用法（該選哪個角色維度、比較怎麼寫、預設時間維度）。
- 範例 IR 必須用到所屬的概念；時間一律用相對範圍；每個概念建議 2–5 個。
- 由模型作者撰寫，屬於領域知識：與其他說明一樣，不可寫入驗證情境埋入的模式；對照實驗的「去除說明的模型」會一併移除（9.5）。
- 載入時以編譯器檢查每個範例 IR（3.10），模型改動使範例失效時載入失敗，範例不會過時。

### 3.10 載入、驗證與 lint

載入步驟：讀檔 → Malli 結構驗證 → 引用檢查 → 算出路徑表（3.11）→ 相容性表 → 範例 IR 檢查 → lint → 定義雜湊（13.8）→（有資料庫時）欄位比對、階層深度檢查、計算屬性的資料檢查（NULL 比例，3.6.1）。概念搜尋不在載入時建索引：`search_concepts` 呼叫時由編譯後模型計算評分（6.4）。

**錯誤**（載入失敗，一次列出全部）

- 結構不符 schema；id 重複；引用不存在（實體、關係、欄位所屬實體、指標、維度）
- 衍生指標有循環
- 關係的 `:on` 不是等值條件，或方向不符
- `:via` 不連續，或終點不是維度實體
- 時間維度沒有 `:grains`
- 指標缺 `:label` 或 `:doc`
- id namespace 衝突（3.6）；輸出欄位的 SQL 別名衝突（4.5）
- id 不是以字母開頭（`$` 保留給自訂定義，13.4）
- 範例 IR（3.9）不符 IR 結構，或編譯失敗（以固定日期編譯到 SQL，不執行）
- 欄位比對（有資料庫時）：表或欄位不存在；時間維度欄位不是 DATE／TIMESTAMP
- 階層歸屬維度（`:rollup-*`，3.6）：`:rel` 不存在或不是自我參照、與時間維度並用；資料實際深度超過 `:max-depth`（`:rollup-too-deep`）
- 計算屬性（`:attr-*`，3.6.1）：型別不符、循環、`:column` 與 `:expr` 並用、`:type` 缺 `:expr`、與 `:rollup` 或時間維度並用、引用階層歸屬維度；以資料執行運算式失敗（`:computed-attr-failed`）
- 計算屬性或指標 `:filter` 引用時間維度（`:time-dimension-in-attr`、`:time-dimension-in-metric-filter`）
- 指標的 `:confusable-with` 指向自己（`:confusable-self`，3.9；指向不存在的 id 同屬引用檢查）

**警告**（仍可載入，由 `bb check` 列出）

- 指標或維度沒有同義詞
- 某個（指標粒度, 維度）組合因歧義而無法使用
- 關係 `:to` 端不是主鍵
- `:additive?` 宣告與推論不符
- 需要超過 3 跳才到得了的維度（路徑規則的上限）
- 範例 IR 沒有用到所屬的概念
- 計算屬性以資料執行時，引用的欄位都不是 NULL、結果卻是 NULL 的列超過一半（`:computed-mostly-null`，3.6.1）

### 3.11 路徑表與相容性表

- 載入模型時從多對一關係展開 1–3 跳，算出所有（起點, 終點, 路徑），整理成路徑表 `{[from to] #{[rel …]}}`，放在記憶體（`mentat.model.paths`，純 Clojure）。
- 語意：路徑上的實體彼此不同（中繼不可等於起點、終點，中繼之間不可重複）；只有 1 跳允許 from = to（自我參照），所以真正的環（a→b→c→a）不會產生 a→a 的路徑。
- **決定（2026-12-04）：拿掉 Datalevin。** 原本（2026-11-23，Q9）以 Datalevin 有界展開規則計算；改成純 Clojure 後與規則版、有界 DFS、DuckDB 遞迴 CTE 在合成圖與隨機圖上逐項相同，且快 3–10 倍（`docs/proposals/no-datalevin.md`）。另一份獨立寫法的有界 DFS（`dfs-path-table`）保留為測試對照。
- 相容性表：`{粒度實體 {維度 id {:status :ok|:unreachable|:ambiguous :path […]}}}`，供編譯、`describe_concepts`、lint 使用。
- 編譯器只讀路徑表與相容性表，不做 IO。

### 3.12 內部儲存

2026-12-04 起不用 Datalevin，也沒有另外的內部資料庫：DuckDB 只處理資料（資料倉儲唯讀、`memory.duckdb` 存結果表與工作表），紀錄寫成純文字的 log 檔。需要資料庫時再評估。

| 用途 | 存放 | 階段 |
|---|---|---|
| 模型、路徑表、相容性表 | 記憶體；載入時由模型檔算出（3.10、3.11），不持久化 | 已有 |
| 查詢紀錄、工具呼叫紀錄 | `mentat-data/log/queries.log`、`calls.log`：一行一筆 EDN，append-only（6.3） | 已有 |
| 具名項目（自訂定義、工作表的定義、計畫） | `memory/` 的 EDN 與 Markdown 檔（13.9）；進度、譜系、使用紀錄等算出來的東西在記憶體 | 已有 |
| 結果表、工作表的資料 | `mentat-data/memory.duckdb`（13.9） | 已有 |
| 白板定義 | 標題、區塊、版本、狀態（14.3）；存放位置 B2 定案（候選：`memory/boards/` 的 EDN 檔，QUESTIONS Q21 #9） | M3（B2） |
| 值索引 | 記憶體，啟動時由模型與資料重建（6.4） | 已有 |
