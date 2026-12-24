<!-- 由 `bb skills:gen` 產生，不要手改；來源：mentat.memory.schema -->

# 工作記憶物件

物件的種類：`metric`、`dimension`、`filter`、`period`、`table`、`query`、`glossary`、`plan`。

**IR 的 `define` 可用：** `metric`、`dimension`、`filter`、`period`、`table`（一次性、不存入記憶；key 是 `$` 開頭的 id，值是下列物件，沒有 `id` 欄位）。其餘種類（`query`、`glossary`、`plan`）只能以工具存入，存入的物件帶 `id`（`$` 開頭）與 `tags`。

物件 id：個人物件 id：「$」加小寫英數字與連字號（開頭必須是小寫字母，不可以連字號結尾或連續連字號），例如 $frozen-units。JSON 寫成字串 "$frozen-units"。

數字格式（`format`）：數字格式：type 為 number／currency／percent，可加 unit（例如 TWD）與 decimals（小數位數）。

## 可放進 define 的種類

一次性的自訂定義：kind 決定 definition 的形狀（metric 的 definition 是 {base, filter}、{expr} 或 {agg, of}；filter 是 {expr}；period 是 {range}；dimension 是 {base, groups, else} 或計算維度 {type, entity, expr}；table 是 {dimension, values}）。

### 通用欄位

每種可 define 的物件都有的欄位（`kind` 與 `definition` 因種類而異，見下）。

| 欄位 | 必填 | 型別 | 說明 |
|---|---|---|---|
| `label` | 是 | 字串 | 顯示名稱（說明與搜尋用）。不可與正式概念的名稱或同義詞相同。 |
| `doc` | 否 | 字串 | 說明。 |
| `synonyms` | 否 | 陣列，元素：字串 | 同義詞。 |
| `format` | 否 | 物件 | 數字格式：type 為 number／currency／percent，可加 unit（例如 TWD）與 decimals（小數位數）。 |

### `metric`：自訂指標。

`kind` 填 `"metric"`。`definition`：指標的定義：變體 {base, filter?, count?}（在某個指標上加條件，或數涵蓋的列裡不重複的實體）、筆數 {count, filter?}（不寫 base：數該實體的列數）、衍生 {expr}（用指標組合出新指標）或彙總 {agg, of}（對數字型維度的 avg、sum、min、max）。個人定義只能組合模型公開的指標與維度。

- 形狀 `variant`：變體指標：沿用基底指標的運算式、時間維度與可加總性，只能再縮小範圍。base 必須是簡單指標（不可是衍生指標）。
  - `base`（必填，id（字串））：基底指標 id（正式或 $ 開頭的自訂變體）。
  - `filter`（選填，篩選條件）：附加條件（維度篩選，格式同查詢的 filters）；併入基底指標自己的條件。
  - `count`（選填，id（字串））：實體 id；有它時改數基底指標涵蓋的列（沿用基底的實體、條件與期間）裡，經多對一路徑到達的該實體有幾個不重複的（例如 leaders：開團團主數）。結果不可加總（同一個實體可能出現在多個群組）；base 必須是可加總的簡單指標（count、sum 類）。可以不寫 filter。
  - `format`（選填，物件）：數字格式：type 為 number／currency／percent，可加 unit（例如 TWD）與 decimals（小數位數）。
- 形狀 `rows`：筆數指標：不寫 base、只寫 count，數該實體的列數（可加總，粒度是該實體，時間維度用實體的；可加 filter）。用來數列表的分布，不代表公司定義的任何「件數」。
  - `count`（必填，id（字串））：實體 id；數這個實體的列數。
  - `filter`（選填，篩選條件）：附加條件（維度篩選，格式同查詢的 filters）。
  - `format`（選填，物件）：數字格式：type 為 number／currency／percent，可加 unit（例如 TWD）與 decimals（小數位數）。
- 形狀 `derived`：衍生指標：以指標組合的運算式（可跨粒度）。
  - `expr`（必填，衍生指標的運算式（見下））
  - `format`（選填，物件）：數字格式：type 為 number／currency／percent，可加 unit（例如 TWD）與 decimals（小數位數）。
- 形狀 `agg`：彙總指標：對數字型維度（模型的計算屬性或自訂的計算維度）彙總，粒度是該維度的實體；可再被變體與衍生指標使用。
  - `agg`（必填，其中之一：`avg`、`sum`、`min`、`max`）：彙總方式：avg 平均、sum 加總（可加總）、min、max。
  - `of`（必填，id（字串））：數字型維度的 id（例如 $snqi）。
  - `format`（選填，物件）：數字格式：type 為 number／currency／percent，可加 unit（例如 TWD）與 decimals（小數位數）。

### `dimension`：自訂維度（分組維度或計算維度）。

`kind` 填 `"dimension"`。`definition`：維度的定義：分組維度 {base, groups, else}（base 也可以是指標：加 per、time，依每個成員的指標值分組；指標值維度 {base 指標, per, time} 不寫 groups），或計算維度 {type, entity, expr}。

- 形狀 `grouping`：分組維度：以某個維度為基底，把值歸成群組（依群組順序，先符合的先算）；其餘歸入 else。base 也可以是指標：加 per（實體），依每個成員在 time 期間的指標值分組（群組只用 between）；base 是指標時可以不寫 groups，成為指標值維度（數字型，值是每個成員的指標值，用在列表的欄、篩選、彙總指標的 of；不能直接放進 dimensions）。
  - `base`（必填，id（字串））：基底維度 id（正式維度）、實體 id（以實體的鍵當基底，群組用 in-table 的鍵欄：「這群 vs 其他」），或指標 id（簡單指標，含自訂變體與彙總指標；要寫 per）。
  - `per`（選填，id（字串））：base 是指標時必填：實體 id（路徑要唯一），或模型的角色維度 id（例如 leader/code：實體有多種角色時用，沿該維度的路徑），一個成員是這個實體的一列（例如 members：每位會員），值是只看屬於該成員的事實列、在 time 期間算出的指標值。維度掛在這個實體上，經多對一路徑到得了它的實體都能用。
  - `time`（選填，物件）：base 是指標時的計算期間（預設不套用查詢的 time，比較模式下不移動：兩期用同一份分級）。不寫就是不限期間；range 不接受 all。
    - `range`（必填，依形狀分支（見下））：時間範圍：相對範圍的名稱、"all"（不限；不可搭配 compare）、{from, to} 絕對範圍（左閉右開 [from, to)），或 $ 開頭的具名期間 id。
      - 形狀 `abs`：絕對範圍 [from, to)，to 必須晚於 from。
        - `from`（必填，字串）：日期，格式 "YYYY-MM-DD"（實際日期是否存在由結構檢查確認）。
        - `to`（必填，字串）：日期，格式 "YYYY-MM-DD"（實際日期是否存在由結構檢查確認）。
      - 形狀 `ref`：具名期間 id（define 或已存的 period 物件），展開成它的絕對範圍。
      - 形狀 `relative`：相對範圍。today=今天；yesterday=昨天；last-7-days=過去 7 天（不含今天）；last-30-days=過去 30 天（不含今天）；last-90-days=過去 90 天（不含今天）；this-week=本週至今；this-month=本月至今；this-quarter=本季至今；this-year=本年至今；last-week=上一個完整的週；last-month=上一個完整的月；last-quarter=上一個完整的季；last-year=上一個完整的年；last-12-months=過去 12 個完整月；all=不限（不可搭配 compare）。
    - `dimension`（選填，id（字串））：時間維度 id；省略時用指標的預設時間維度。
  - `groups`（選填，陣列（至少 1 個），元素：依形狀分支（見下））：群組清單，依序比對。base 是維度時必填；base 是指標時不寫就是指標值維度：數字型的維度，值是每個 per 成員在 time 期間的指標值（沒有事實列的成員：可加總的指標為 0，其他為空值），格式沿用指標；要分組才寫 groups。
    - 形狀 `in`
      - `label`（必填，字串）
      - `in`（必填，陣列（至少 1 個），元素：字串、數字或布林）
    - 形狀 `between`
      - `label`（必填，字串）
      - `between`（必填，固定長度 2 的陣列）：[下限, 上限]（含頭含尾）；一端寫 null 表示開放（例如 [4, null] 是 4 以上）。
    - 形狀 `in-table`
      - `label`（必填，字串）
      - `in-table`（必填，固定長度 2 的陣列）：[$表, 欄]：工作表 id 與要用的欄位（建表時的維度 id）。
  - `else`（選填，字串）：沒有符合任何群組的歸類名稱（要有 groups 才能寫）。
- 形狀 `computed`：計算維度：用實體公開的欄位算出一個屬性（欄位公式只有這一個入口）。欄位寫 "實體.欄位"（只能是實體 :fields 公開的，describe_concepts 查得到），維度寫 id，其他字串是字面值。
  - `type`（必填，其中之一：`category`、`boolean`、`number`、`date`）：值的型別：category 文字（可分組）、boolean（可分組、篩選）、number（可篩選、被引用、當分組維度的基底，不能直接分組）、date。
  - `entity`（必填，id（字串））：運算式的基底實體 id（一列代表什麼）。欄位可以是這個實體，或經唯一多對一路徑可到達的實體的公開欄位。
  - `expr`（必填，陣列、字串、數字或布林）：運算式：[運算子, 引數…]。算術 + - * /；函數 abs sqrt ln log10 pow round coalesce least greatest days-between；比較 = != < <= > >=、between、in、is-null、not-null；and or not；case（["case", [條件, 值]…, "else", 值]）；["in-table", 維度, [$表, 欄]]。除以 0、ln／log10／sqrt 的輸入不合法時結果為空值。

### `filter`：具名篩選。

`kind` 填 `"filter"`。`definition`：具名篩選：一個篩選條件（維度篩選，格式同查詢的 filters），可用 ["segment", $id] 引用。

- `expr`（必填，篩選條件）：篩選條件。

### `period`：具名期間。

`kind` 填 `"period"`。`definition`：具名期間：絕對日期範圍（相對時間只能寫在查詢裡）。

- `range`（必填，物件）：絕對範圍 [from, to)，to 必須晚於 from。
  - `from`（必填，字串）：日期，格式 "YYYY-MM-DD"（實際日期是否存在由結構檢查確認）。
  - `to`（必填，字串）：日期，格式 "YYYY-MM-DD"（實際日期是否存在由結構檢查確認）。

### `table`：工作表（手動值）。

`kind` 填 `"table"`。`definition`：手動值的工作表：列出某個維度的值。

- `dimension`（必填，id（字串））：維度 id。
- `values`（必填，陣列（至少 1 個），元素：字串、數字或布林 或 null）：維度的值（字串、數字、布林；null 會被剔除並發出警告）。

### 衍生指標的運算式

衍生指標的運算式：指標 id（正式或 $ 開頭的自訂指標）、數字，或 [算符, 運算式…]，算符為 + - * /。比率一律是分子總和除以分母總和。

- `metric`：指標 id（正式指標，或 $ 開頭的自訂指標）。
- `number`：數字常數。
- `+`：["+", 運算式…]
- `-`：["-", 運算式…]
- `*`：["*", 運算式…]
- `/`：["/", 分子, 分母]

## 只能存入的種類

### `query`：儲存查詢：IR，或來源查詢 id。

- 形狀 `ir`
  - `ir`（必填，物件）：查詢 IR（EDN 形式）。
- 形狀 `from-query`
  - `from-query`（必填，字串）

### `glossary`：詞彙：只供搜尋與說明，不能用在查詢。

- `text`（必填，字串）
- `reason`（選填，字串）

### `plan`：計畫：依序的步驟清單；Markdown 敘述放在物件的 doc。狀態由你自己更新（再存一次，replace: true）。

- `status`（選填，其中之一：`active`、`done`、`dropped`）：計畫狀態：active 進行中（預設）、done 已回答使用者、dropped 放棄。
- `steps`（必填，陣列（至少 1 個），元素：物件）：依序的步驟。
  - `goal`（必填，字串）：這一步要做什麼（一句話）。
  - `status`（選填，其中之一：`pending`、`in-progress`、`done`）：步驟狀態，由你更新：pending 未開始（預設）、in-progress 進行中、done 完成。
  - `produces`（選填，string）：個人物件 id：「$」加小寫英數字與連字號（開頭必須是小寫字母，不可以連字號結尾或連續連字號），例如 $frozen-units。JSON 寫成字串 "$frozen-units"。

## 篩選與期間共用的格式

篩選條件的格式同查詢的 `filters`（見 `ir.md`）；期間的 `range`：絕對範圍 [from, to)，to 必須晚於 from。
