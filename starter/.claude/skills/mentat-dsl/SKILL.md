---
name: mentat-dsl
description: 需要查資料回答問題時使用（數字、趨勢、比較、排名、明細列表）。用 Mentat 的工具把問題寫成查詢 IR、執行並回答。
---

# 用 Mentat 查資料

你不寫 SQL，只寫**查詢 IR**（JSON）。這份只講寫法；要查什麼、回答放什麼，照 `mentat-analysis`。

- 範例的 **id 只是示意**；實際的 id 以工具的回傳為準，不要照抄。
- `[]` 有順序，`{}` 沒有：`metrics`、`dimensions` 的順序就是輸出欄位的順序。

## 三條規則

1. **id 與篩選值先查，不要猜。** 用語以模型的說明為準。
2. **數字只能來自工具的輸出。** 不自己加總、相減、相除、估計、數個數。
3. **一個問題盡量一個查詢。** 兩期比較用 `compare`；多個指標放同一個 IR。

## 流程

1. **`model_overview`**（每個對話第一次查詢前）：`{"question": "使用者的原句", "title": "20 字內的對話名稱"}`。記下**今天的日期**。
2. **`search_concepts`**：`{"question": "整句問題"}`。看 `caveats`（注意事項，回答要提）、`confusable`（易混淆）、`preferred`（預設的候選：採用並講明）；有相近的 `examples` 就改它的 IR。沒對應到的詞 → `{"queries": ["詞1", "詞2"]}`。
3. **`describe_concepts`**：要完整定義時 `{"ids": ["…"]}`。實體會列出公開欄位（`實體.欄位`）。
4. **`lookup_values`**：`{"dimension": "customer/region", "q": "北部"}`，篩選寫回傳的 `value`。
5. **`run_query`**：`{"ir": {…}, "label": "給使用者看的標題，不寫 id"}`。失敗 → 照錯誤的 `hint` 修正，最多三次；還不行就說明哪裡對不上，提出最接近的可行查詢。
6. **`get_query`**：`run_query` 只回**摘要**；要寫進結論的列一定要讀，照摘要的 `read` 呼叫（可加 `sort`、`where`、`columns`）。`query-id` 從工具輸出複製。列表的摘要沒有 `read`：明細不讀，用摘要回答、用表格引用給使用者看（`reference/patterns.md` 的列表）。
7. **`write_conclusion`**（最後的回答一律用它寫；只是反問時不用）：`{"conclusion": "回答全文"}`。全文的範本在 `mentat-analysis` 階段 6。**數字不自己打，寫成引用**，Mentat 代入：
   - **一格** `{q-…:欄位|維度=值}`：欄位是摘要的欄位 id；值照 `get_query` 的列寫；多個維度 `|維度=值,維度2=值2`；結果只有一列才省略 `|…`。
   - 要寫「減少…」→ 結尾加 `|abs`。「有幾個」→ `{q-…:row-count}`；其中某一類有幾筆 → `{q-…:row-count|欄=值}`。摘要的數字 → `{q-…:欄位|total}`（另有 `|min`、`|max`、`|distinct`、`|median`，不加 `|維度=值`）。單位（元、件）寫在引用外面；`%`、「個百分點」Mentat 會加。
   - **圖** `{chart q-…}`：Mentat 依結果的形狀自動選圖；要瀑布圖才加 `kind=waterfall`（也可指定 `bar`、`line`、`dumbbell`、`heatmap`、`scatter`、`pareto`、`histogram`、`combo`）。
   - **表** `{table q-…}`：整張結果；可加 `sort=欄:desc`、`columns=欄1,欄2`。
   - 圖、表各自**獨立一行**；圖與列表的表在 `rendered` 裡只剩標題（畫面上會顯示完整內容）。

   ```
   上一季 {q-1a2b3c4d:revenue/cur} 元，比前一季減少 {q-1a2b3c4d:revenue/delta|abs} 元（{q-1a2b3c4d:revenue/growth}）；北區減少 {q-5e6f7a8b:revenue/delta|customer/region=north|abs} 元。

   {chart q-5e6f7a8b}

   {table q-5e6f7a8b sort=revenue/delta:asc}
   ```

   （`q-1a2b3c4d` 不分組，只有一列；`q-5e6f7a8b` 依地區分組。）

   回應的處理：
   - **`ok` 是 false**（引用寫錯）→ 照每個錯誤的 `hint`、`candidates` 改，再寫一次；`no-chart` → `kind` 換成 `candidates` 裡的，沒有候選就拿掉圖、只留表。
   - **`passed` 不是 true**（手打的數字有問題）→ 照 issue 的 `hint` 改成引用（結果裡沒有 → 先在查詢裡算出來：`compare`、`define`），再寫一次。
   - **通過 → `rendered` 就是回答，一字不改貼給使用者**；不重排、不加數字，對話中最多加一句不含數字的引導。

## IR 的基本寫法

```json mentat
{"metrics": ["revenue", "order-count"],
 "dimensions": ["customer/region"],
 "filters": [["=", "order/channel", "online"], ["in", "customer/segment", ["enterprise", "smb"]]],
 "time": {"range": "last-quarter", "compare": "previous-period"},
 "order-by": [["revenue/delta", "desc"]]}
{"base": "$prev", "patch": [["set", ["time", "range"], "last-month"],
                            ["add", ["filters"], ["=", "customer/region", "north"]]]}
```

**同一批資料換個看法（換期間、加篩選縮小、改分組）→ `base` + `patch`**（第二段）：`base` 寫上一個 `query-id`，只寫有變的部分；運算 `set`、`unset`、`add`、`remove`，`add` 一次加一個條件。換了主體 → 寫新的 IR。

**期間 `time.range`：** `last-month`、`last-quarter`、`last-12-months`、`this-year`、`all`…；指定日期 `{"from": "2026-08-01", "to": "2026-09-01"}`（`to` 不含當天）。

**依週、月分組 → 維度寫 `時間維度/粒度`**：`"dimensions": ["order-date/month"]`（`/day`、`/week`、`/month`、`/quarter`、`/year`）。多個指標的時間維度不同 → 用 `time/month`。

**兩期比較 → `time.compare`，不要分兩次查再自己相減。** `"previous-period"`、`"same-period-last-year"`，或 `{"range": {"from": …, "to": …}}`。結果多出 `指標/cur`、`/prev`、`/delta`、`/growth` 欄（沒有 `compare` 就沒有這些欄）。百分比型的比率用 `/delta`（引用會顯示成「3.2 個百分點」），不用 `/growth`。

**前 N 名 → `top`，不要用 `limit`。** `"top": {"n": 5, "by": "輸出欄位 id"}`；最低的 N 名加 `"order": "asc"`；`by` 可以是 `revenue/delta`。並列全部保留（可能多於 N 列），摘要的 `top.ties` 列出並列，回答要說明。

**篩選 `filters`：** 運算子在前（`=`、`!=`、`in`、`not-in`、`>`、`>=`、`<`、`<=`、`and`、`or`、`not`）。

- 維度、公開欄位（`實體.欄位`）都可以直接篩選。
- 寫輸出的指標 id（`[">", "return-rate", 0.1]`）→ 依指標的值篩選群組。
- `in`／`not-in` 只放值；工作表用 `in-table`（見「工作表」）。

**「含有…的 X」「沒有…的 X」→ `has`，子實體的期間寫在 `has` 裡。** `["has", 父實體, 子實體, {"time": …}, 條件]`：父實體是要算的那一方，子實體是多的那一方，都寫實體 id。`has` **不套用**查詢的期間。「沒有」→ 外面包 `["not", ["has", …]]`。例：上個月下過大額訂單的客戶數。

```json mentat
{"metrics": ["customer-count"],
 "filters": [["has", "customers", "orders", {"time": {"range": "last-month"}}, [">", "orders.amount", 3000]]],
 "time": {"range": "last-month"}}
```

## 要看「是哪些」→ 列表 `list`

一列一筆，沒有聚合：

```json mentat
{"list": {"entity": "orders",
          "columns": ["customer/region", "orders.amount", "orders.refund", "customers"]},
 "filters": [[">", "orders.refund", 300]],
 "time": {"range": "last-quarter"},
 "order-by": [["orders.refund", "desc"]]}
```

- 欄位：維度、公開欄位（`實體.欄位`）、另一個實體的鍵（寫實體 id）；`entity` 的鍵自動是第一欄。
- **只看摘要，看不到明細。** 「集中在哪一類、各幾筆」→ 看類別欄、鍵欄的 `top`（最多的前 5 個值 `[[值, 筆數], …]`）與 `distinct`（不同的值有幾個），筆數寫成 `{q-…:row-count|類別欄=值}`；「大概落在什麼範圍」→ 數字欄的 `quartiles`（`[第 25 百分位, 中位數, 第 75 百分位]`），說「中間一半落在 a 到 b」。
- 明細依排序，不是樣本。
- **合計、平均、依列表沒有的欄分組 → 改用彙總查詢**（同樣的篩選與期間）。

## 工作表：先圈出一群，再用 `in-table` 查這群

照這四步，**不要把名稱抄進 `in`**：

1. `run_query` 查出那一群（依門市分組加 `top`，或依指標篩選）。
2. `save_object` 存成工作表（`q-…` 複製第 1 步的 `query-id`）：

```json
{"id": "$worst-stores", "kind": "table", "label": "上季退貨率最高的 3 家店", "definition": {"from-query": "q-…"}}
```

3. 用 `in-table` 篩選（欄位是第 1 步分組的維度 id）：

```json mentat
{"metrics": ["order-count", "return-rate"],
 "dimensions": ["product/category"],
 "filters": [["in-table", "store/name", ["$worst-stores", "store/name"]]],
 "time": {"range": "last-quarter"}}
```

4. 「這群 vs 其他」→ 用工作表定義分組維度；加 `compare`，**一個查詢就有兩群各自兩期的數字**：

```json mentat
{"define": {"$store-group": {"kind": "dimension", "label": "退貨率最高的店 vs 其他",
                             "definition": {"base": "store/name",
                                            "groups": [{"label": "退貨率最高的店", "in-table": ["$worst-stores", "store/name"]}],
                                            "else": "其他店"}}},
 "metrics": ["return-rate", "order-count"],
 "dimensions": ["$store-group"],
 "time": {"range": "this-quarter", "compare": "previous-period"}}
```

## 計畫：使用者說「下次再做」，或步驟超過 4 步 → `save_object`

`kind` 寫 `plan`（範例在 `save_object` 的工具說明）：還沒做的步驟都寫進去；每做完一步改 `status` 再存（加 `"replace": true`）。換對話 → 從 `model_overview` 列出的 `next` 接續。

## 自訂指標：在既有指標加條件、兩個指標相除 → `define`

加條件寫 `base` 與 `filter`（值先 `lookup_values`），比率寫成 `["/", 分子, 分母]`。例：App 訂單的占比。

```json mentat
{"define": {"$app-orders": {"kind": "metric", "label": "App 訂單數",
                            "definition": {"base": "order-count", "filter": ["=", "order/device", "app"]}},
            "$app-share": {"kind": "metric", "label": "App 訂單占比", "format": {"type": "percent"},
                           "definition": {"expr": ["/", "$app-orders", "order-count"]}}},
 "metrics": ["$app-share", "$app-orders", "order-count"],
 "time": {"range": "last-month"}}
```

## 讀結果

- **要合計 →** 件數、金額在分組結果的摘要有 `total`，引用 `{q-…:欄位|total}`；沒有 `total`（比率、平均、去重計數，或寫了 `top`、`limit`）→ 另查不分組的結果再引用。
- **`truncated: true` →** 不要加總、不要說「只有 N 個」；加篩選或改用較粗的分組重查。
- 用欄位的 `label` 稱呼，不把 id 給使用者看。

## 遇到這些情況，讀 `reference/`

| 情況 | 讀 |
|---|---|
| 題目的形態上面沒有（交叉拆解、占比、排除後重查、多期趨勢） | `reference/patterns.md`「常用查詢形態」 |
| 自訂指標、依指標分組、使用者給了自己的定義 | `reference/patterns.md`「自訂指標與分組」「使用者提供的定義」 |
| `has`、維度互相比較等篩選 | `reference/patterns.md`「篩選的進階寫法」 |
| 列表要排序、加欄位、縮小範圍 | `reference/patterns.md`「列表的進階寫法」 |
| 工作表、計畫的細節 | `reference/patterns.md`「工作記憶與計畫」、`reference/memory.md` |
| 概念對不準、找不到時怎麼判斷；做不到的事 | `reference/patterns.md`「對應概念的判斷」「做不到的事」 |
| 查 IR 的某個欄位、運算子、輸出欄位的後綴 | `reference/ir.md` |
| 錯誤看不懂 | `reference/errors.md` |
