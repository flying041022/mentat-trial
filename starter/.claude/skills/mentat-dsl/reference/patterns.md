# 進階寫法

`SKILL.md` 的補充：遇到對應的情況時再讀。範例的 id 只是示意。

## 常用查詢形態

以下 `json mentat` 區塊的第一個是完整 IR；之後的 `{"base": "$prev", …}` 代表「修改前一個查詢」，實際使用時 `base` 換成上一個 `query-id`。

**各群組的數字，依數字排序：**

```json mentat
{"metrics": ["revenue"],
 "dimensions": ["customer/region"],
 "time": {"range": "last-month"},
 "order-by": [["revenue", "desc"]]}
```

**和上一期比較，找變化最大的群組：** `order-by` 用 `<指標>/delta`。`/cur`、`/prev`、`/delta` 這些後綴只在有 `compare` 時才存在；沒有比較時，排序鍵就是指標 id 本身（例如 `abandon-rate`，不是 `abandon-rate/cur`）。`previous-period` 取前一段可比較的期間：上個月、上一季這類完整的月、季、年，取前一個完整的單位（9 月的上一期是整個 8 月）；不是完整月份的範圍（例如過去 30 天），往前移相同天數。要比兩個指定的期間（例如「九月比八月」「今年第三季比第一季」），用明確的基準期：`"compare": {"range": {"from": "…-08-01", "to": "…-09-01"}}`。兩段都是完整的月份（月數相同）時，即使天數不同也照常有 `/delta`、`/growth`；其他天數不同的組合，可加總指標只輸出 `/cur`、`/prev`，這時只比較大小並說明天數不同。**不要分開查完再自己相減。** 只要變化最大的前 N 個，用 `top`（`"by": "revenue/delta"`），不要 `order-by` + `limit`。

```json mentat
{"metrics": ["revenue"],
 "dimensions": ["customer/region"],
 "time": {"range": "last-quarter", "compare": "previous-period"},
 "order-by": [["revenue/delta", "asc"]]}
```

**問「為什麼變了」：** 步驟見 `mentat-analysis`。查詢上：先確認總變化（上一個形態），再從 `describe_concepts` 的 `compatible-dimensions` 挑維度拆，看 `/delta` 集中在哪些群組。

**交叉拆解，找主要貢獻者：** 一次放兩個維度，取變化最大的前 10 組（`top`，含並列），不必逐一維度查再自己對照。

```json mentat
{"metrics": ["revenue"],
 "dimensions": ["store/name", "product/category"],
 "time": {"range": "last-quarter", "compare": "same-period-last-year"},
 "top": {"n": 10, "by": "revenue/delta", "order": "asc"}}
```

**排除後重查：確認變化是不是來自某幾個群組。** 把找到的群組用 `not-in` 排除，再查一次總變化：變化大部分消失，代表確實集中在這些群組；變化還在，代表還有其他來源。

```json mentat
{"metrics": ["revenue"],
 "filters": [["not-in", "store/name", ["示意店 A", "示意店 B"]]],
 "time": {"range": "last-quarter", "compare": "same-period-last-year"}}
```

**對照組：這群和其他的比較。** 用自訂分組維度把群組分成「這群」與「其他」，在同一個查詢內比較，同時看相關的指標。

```json mentat
{"define": {"$focus": {"kind": "dimension", "label": "關注的門市",
                       "definition": {"base": "store/name",
                                      "groups": [{"label": "關注的門市", "in": ["示意店 A", "示意店 B"]}],
                                      "else": "其他門市"}}},
 "metrics": ["revenue", "return-rate", "order-count"],
 "dimensions": ["$focus"],
 "time": {"range": "last-quarter", "compare": "same-period-last-year"}}
```

**比率連同分母一起查，排名（`top`）用完整而且夠長的期間：**

```json mentat
{"metrics": ["return-rate", "order-count"],
 "dimensions": ["store/name"],
 "time": {"range": "last-quarter"},
 "top": {"n": 5, "by": "return-rate"}}
```

**追問：同一個查詢換期間、加篩選：**

```json mentat
{"metrics": ["revenue", "order-count"],
 "dimensions": ["customer/region"],
 "time": {"range": "last-month"}}
{"base": "$prev", "patch": [["set", ["time", "range"], "last-quarter"]]}
{"base": "$prev", "patch": [["add", ["filters"], ["in", "customer/segment", ["enterprise", "smb"]]],
                            ["set", ["dimensions"], ["store/name"]]]}
```

**依指標的值篩選群組**（例如「比率超過 10% 的群組」）：filters 的 ref 寫輸出欄位（指標 id），在合併計算後套用。比率的群組要排除分母太小的，以免少數幾筆就超過門檻。

```json mentat
{"metrics": ["return-rate", "order-count"],
 "dimensions": ["store/name"],
 "filters": [[">", "return-rate", 0.1], [">=", "order-count", 10]],
 "time": {"range": "last-month"}}
```

**這群 vs 其他，群組由條件定義**（「有大額訂單的會員 vs 其他會員」）：分組維度的群組只能用值或名單，條件型的群組用 `has` 與 `not has` 各查一次，期間與指標相同。要固定成名單時，先把列表存成工作表，再用分組（見「列表的進階寫法」與「工作記憶與計畫」）。

```json mentat
{"metrics": ["avg-revenue-per-customer"],
 "filters": [["has", "customers", "orders", {"time": {"range": "last-month", "dimension": "order-date"}}, [">", "orders.amount", 3000]]],
 "time": {"range": "last-month"}}
{"base": "$prev", "patch": [["set", ["filters"], [["not", ["has", "customers", "orders", {"time": {"range": "last-month", "dimension": "order-date"}}, [">", "orders.amount", 3000]]]]]]}
```

## 自訂指標與分組

**模型沒有的比率：用 `define` 臨時定義**（只在這次查詢有效）。比率一律寫成 `["/", 分子指標, 分母指標]`，Mentat 會先各自加總再相除；不要查兩個指標再自己除。

```json mentat
{"define": {"$online-share": {"kind": "metric", "label": "線上訂單占比",
                              "definition": {"expr": ["/", "$online-orders", "order-count"]},
                              "format": {"type": "percent"}},
            "$online-orders": {"kind": "metric", "label": "線上訂單數",
                               "definition": {"base": "order-count",
                                              "filter": ["=", "order/channel", "online"]}}},
 "metrics": ["$online-share", "$online-orders", "order-count"],
 "dimensions": ["customer/region"],
 "time": {"range": "last-month"}}
```

**「有幾位／幾個」（不重複的成員數）：** 模型沒有現成的計數指標時，在變體加 `count`（實體 id），數基底指標涵蓋的列裡有幾個不重複的該實體（條件、期間都沿用基底）。結果不可加總。「平均每位…幾次」就是基底 ÷ 這個計數。不要用結果的列數代替，也不要自己除。

```json mentat
{"define": {"$online-buyers": {"kind": "metric", "label": "線上下單客戶數",
                               "definition": {"base": "order-count",
                                              "filter": ["=", "order/channel", "online"],
                                              "count": "customers"}}},
 "metrics": ["$online-buyers"],
 "dimensions": ["customer/region"],
 "time": {"range": "last-month"}}
```

**依每個成員自己的指標值分級（「下 1 張、2–3 張、4 張以上的客戶各幾位」「依上季營收分三級」）：** 先算每個成員的指標、再依這個值分組，要用自訂的分組維度：`base` 寫指標、**一定要寫 `per`**（每個什麼：實體 id，就是 `model_overview` 裡指標的 `grain`，例如 `orders`；實體有好幾種角色、回「路徑不唯一」時，改寫角色維度 id，例如 `"per": "leader/code"` 是「每位開團團主」），群組只用 `between`（含頭含尾，一端寫 `null` 是開放：`[4, null]` 是 4 以上；相鄰的群組界線要錯開，例如 `[null, 29999.99]` 與 `[30000, 99999.99]`，重疊會有 `overlapping-groups` 警告）。分級的期間寫在 `time`：**不跟查詢的期間走**（不寫就是不限期間；比較模式下兩期用同一份分級，要每期各自分級就查兩次）。分級維度可以當分組，也可以當篩選（`["=", "$order-tier", "4 張以上"]`），經多對一路徑到得了 `per` 的實體都能用；沒有事實列的成員，次數、金額這類可加總的指標以 0 計，其他是空值；所以「期間內沒有任何資料」的成員會落進包含 0 的那一組（例如「低」），要單獨列出時另寫一個 `[0, 0]` 群組，並在回答說明這些成員歸在哪裡。

```json mentat
{"define": {"$order-tier": {"kind": "dimension", "label": "客戶下單分級",
                            "definition": {"base": "order-count", "per": "customers",
                                           "time": {"range": "last-quarter"},
                                           "groups": [{"label": "1 張", "between": [1, 1]},
                                                      {"label": "2–3 張", "between": [2, 3]},
                                                      {"label": "4 張以上", "between": [4, null]}]}}},
 "metrics": ["customer-count"],
 "dimensions": ["$order-tier"],
 "time": {"range": "last-quarter"}}
```

## 篩選的進階寫法

**兩個維度的值相同或不同**（例如「發生地點」和「處理地點」是不是同一個）：`["same", 維度a, 維度b]`、`["differs", 維度a, 維度b]`，兩個維度要是同一種值。

```json mentat
{"metrics": ["order-count"],
 "filters": [["differs", "order-store/name", "pickup-store/name"]],
 "time": {"range": "last-month"}}
```

**「含有…的 X」「沒有…的 X」：** 條件看的是另一邊（多的那一方）的資料時，用 `["has", 父實體, 子實體, 條件?]`。父實體是被篩選的那一方（要算的是什麼的數量或金額，就是那個實體），子實體是多的那一方；兩個都要寫實體 id，不能省略。「沒有任何…」在外面包 `not`。`has` 只決定父實體的哪些列留下，不會改變粒度或放大數字。`has` 預設**不套用**查詢的期間；子實體的事件要限制期間（例如「上一季下過單的客戶」）時，在 `has` 裡寫 `{"time": {"range": …, "dimension": …}}`，並用 `all` 當查詢的 `time.range` 看全部的父實體。條件寫的維度，要從子實體到得了。直接用條件的維度篩選卻得到 `dimension-not-reachable` 時，錯誤的 `hint` 會附上 `has` 的改寫，照它改即可。`has` 也可以寫在自訂變體指標的 `filter`，規則相同；「含有…的 X 占比」就是用它定義分子，再照上面「模型沒有的比率」的寫法相除。

```json mentat
{"metrics": ["order-count"],
 "filters": [["has", "orders", "order-lines", ["in", "product/temp", ["frozen", "chilled"]]]],
 "time": {"range": "last-month"}}
```

```json mentat
{"metrics": ["customer-count"],
 "filters": [["not", ["has", "customers", "orders", {"time": {"range": "last-quarter", "dimension": "order-date"}}, ["!=", "order/status", "cancelled"]]]],
 "time": {"range": "all"}}
```

只看期間、沒有其他條件（「上個月有下單的客戶」）時，條件可以省略：`["has", "customers", "orders", {"time": {"range": "last-month"}}]`。

## 列表的進階寫法

- **題型 → 寫法：**

  | 使用者問 | 寫法 |
  |---|---|
  | 「是哪些」「列出來」 | 列表 |
  | 「這些主要是哪一類、各幾筆」 | 列表摘要的 `top`；那一欄不在列表、或要的不是筆數時，以列表為 `base` 改成彙總 |
  | 「多少、合計、平均、比例、趨勢」 | 彙總查詢；接著列表問的，以列表為 `base` 改寫 |
  | 「這一批」「名單」「之後追蹤」「我挑的這些」 | 列表存成工作表，以實體 `in-table` 引用（見下面的工作記憶） |
  | 「這些〇〇的△△」（換到相關的實體） | `has` 帶同樣的條件，寫新查詢 |
  | 其他（預設） | 沿用條件（`base` + `patch`），不存工作表 |

- **列表的摘要（看不到明細時的眼睛）：** `run_query` 只回摘要，各欄依型別附概況：
  - 類別欄與鍵欄：`distinct`（不同的值有幾個）、`top`（最多的前 5 個值，`[[值, 筆數], …]`，依筆數由多到少）、`other-rows`（不在前 5 名、也不是空值的筆數）。鍵欄的 `distinct` 是不同的實體數（「83 筆來自 80 位會員」）；`distinct` 等於列數就是沒有集中。
  - 數字欄：`min`、`max`、`quartiles`（`[第 25 百分位, 中位數, 第 75 百分位]`；「中間一半落在 a 到 b」）。不給合計與平均。
  - 日期欄：`min`、`max`。
  - 截斷或寫了 `limit` 時沒有 `top`、`quartiles`（只是部分明細）。
  - 「主要集中在哪一類、各幾筆」直接用 `top` 回答，說「筆」；`distinct` 引用 `{q-…:欄位|distinct}`、列數引用 `{q-…:row-count}`；各類的筆數引用 `{q-…:row-count|類別欄=值}`（可選多個欄，例如 `|類型=A,狀態=B`；不限 `top` 的前 5 名）；`other-rows` 不能引用，可以手打（`write_conclusion` 認得）。`quartiles` 只描述這份清單的形狀，不是指標，不要當成正式數字。
- **明細不給 agent：** `get_query` 對列表（與列表存成的工作表）只回說明與欄位，不回列；帶了讀列參數回 `list-rows-hidden`。要知道的事從摘要、篩選或彙總查詢得到；使用者要看「是哪些」→ 結論放摘要的 `table`（`{table q-…}`），回傳的 `rendered` 只有一行「［表：…］」，畫面上的結論卡顯示完整的表。
- **每列附指標**（「每位會員上季的訂單數」「上季下單 3 次以上的會員」）：`define` 一個維度 `{"kind": "dimension", "label": "上季訂單數", "definition": {"base": "指標id", "per": "列表的entity", "time": {"range": "last-quarter"}}}`（不寫 `groups`，就是每個成員的指標值），放進 `columns`，篩選寫 `[">=", "$id", 3]`、排序寫 `order-by`；`list` 查詢的 `time` 篩的是 entity 自己（例如會員的加入日），要全部成員寫 `{"range": "all"}`（`define` 裡的 `time` 不寫就是不限期間）；沒有事實列的成員，次數、金額這類可加總的指標是 0，其他是空值；不能放進 `dimensions`（要分級才加 `groups`，見「依每個成員自己的指標值分級」）。
- **縮小範圍**：對列表的 `query-id` 加 patch（`["add", ["filters"], […]]`），不要讀完列表再自己挑。
- **下鑽**：彙總看到某一組異常時，以那個彙總查詢為 `base`，patch 拿掉 `metrics`、`dimensions`，加上 `list` 與那一組的條件。列表的期間預設套在實體自己的時間維度，可能和指標用的不同（例如營收依取貨日、訂單依下單日）：看 `explanation` 的期間說明，需要時在 `time.dimension` 指定和指標相同的時間維度。
- **列表與指標的範圍可能不同：** 列表是實體的原始列，不套指標自帶的條件（例如指標排除了取消的訂單，列表沒有）。同條件下列表 39 筆、指標只算 36 筆是正常的；要對得上時，列表加上相同的條件，或在回答中說明差異（摘要中狀態欄的 `top` 通常就看得出來）。
- **金額合計、平均、依列表沒有的欄分組、換期間：** 用彙總查詢（同樣的篩選與期間）。對單筆欄位的門檻做彙總，在變體指標的 `filter` 寫公開欄位：`{"base": "order-amount", "filter": [">", "orders.amount", 3000]}`。
- **彙總時的筆數**：模型沒有對應的件數指標時，用自訂變體 `{"count": 實體}` 數筆數；篩選與期間和列表相同時，各組總和等於列表的列數。這是「筆數」，不是公司定義的件數指標；回答時說「筆」。

```json mentat
{"define": {"$n": {"kind": "metric", "label": "訂單筆數", "definition": {"count": "orders"}}},
 "metrics": ["$n"],
 "dimensions": ["customer/region"],
 "filters": [[">", "orders.refund", 300]],
 "time": {"range": "last-quarter"}}
```

- **從列表接著統計**：以列表的 `query-id` 為 `base`，拿掉 `list` 與 `order-by`，加上指標與分組；篩選與期間沿用列表的，不必重寫：

```json
{"base": "q-…", "label": "這批訂單依地區的分布",
 "patch": [["unset", ["list"]], ["unset", ["order-by"]],
           ["set", ["define"], {"$n": {"kind": "metric", "label": "訂單筆數", "definition": {"count": "orders"}}}],
           ["set", ["metrics"], ["$n"]], ["set", ["dimensions"], ["customer/region"]]]}
```

## 工作記憶與計畫

一個問題要好幾步才能回答時（「表現最差的 3 家店，它們的商品類別分布？」），先規劃**中繼結果**，依序算出並存起來，後面的查詢用 `$id` 引用：

| 中繼結果 | 用途 | 怎麼存 |
|---|---|---|
| 要追蹤的群組 | 後面只看這些群組 | 查詢結果存成工作表：`save_object` kind `table`，`{"from-query": "q-…"}` |
| 基準期 | 多個查詢共用同一段期間 | kind `period`，`{"range": {"from": …, "to": …}}` |
| 自訂比率 | 多個查詢都要用 | kind `metric`（變體 `{base, filter}` 或衍生 `{expr}`） |
| 群組對比 | 「這些」對「其他」 | kind `dimension`，`groups` 用 `in-table` 引用工作表 |
| 會重複看的問題 | 之後再跑一次 | kind `query` |

做法：

1. 每一步：`run_query` → 確認結果合理 → `save_object`（`tags` 寫任務名稱）。
2. 後面的查詢用 `["in-table", 維度, ["$工作表", 欄位]]` 篩選，或用自訂維度分組。

**縮小範圍後怎麼接續：先問「是否需要固定這一批？」**

- **不需要（預設）**：這一群是由條件定義的（「退款超過 300 的訂單」）。後續查詢沿用同一組篩選（`base` + `patch` 改成彙總或換分組）；換到相關的實體用 `has`（「有這類訂單的會員」：`["has", "customers", "orders", {"time": {…}}, [">", "orders.refund", 300]]`）。不必存工作表。
- **需要**：使用者逐筆看過挑出的一批、某個時點的名單、之後要追蹤同一批。把列表存成工作表，之後以**實體**引用它的鍵欄：

```json mentat
{"metrics": ["orders"],
 "dimensions": ["order-date/month"],
 "filters": [["in-table", "customers", ["$refund-orders", "customers"]]],
 "time": {"range": "last-12-months"}}
```

  `in-table` 的左邊寫實體 id（例如 `orders`、`customers`），右邊是工作表的鍵欄（列表的鍵欄，欄名就是實體 id）。實體要從查詢的指標經唯一的多對一路徑到得了。工作表的 `doc` 寫明名單的時點與用途。

### 計畫

**什麼時候建立計畫：** 任務會分好幾次做（使用者說「下次再做」、可能中斷或換對話），或步驟多到記不住時，把計畫存進工作記憶。工作表只記得「存了什麼」，計畫記得「為什麼、下一步要做什麼」，換一個對話也接得回來。只有 3、4 步、這次就會做完的分析，用工作表串起來即可，不必建立計畫。

開始任何分析前，先看 `model_overview` 的 `memory.plans`：使用者說「接著做」「上次那個」時，從進行中的計畫接續。

建立與使用計畫：

1. 先 `search_concepts`（`{"queries": ["*"], "source": "memory"}` 或搜關鍵字）找可以重用的工作表、定義，也看有沒有同一件事的計畫；`model_overview` 的 `memory.plans` 列出進行中的計畫。
2. 沒有就用 `save_object` 建立計畫（`kind` 為 `plan`）：`definition` 是依序的 `steps`，每步寫 `goal`、`status`（`pending`／`in-progress`／`done`），要存下產出的步驟寫 `produces`（`$` id）；`doc` 用 Markdown 寫背景、假設、判斷標準。
3. 依序做：做第一個沒完成的步驟（`model_overview` 的 `next`），產出用步驟寫的 `produces` id 存；做完就把計畫再存一次（`replace: true`），更新那一步的 `status`。狀態由你自己更新，Mentat 不會替你算。標成 `done` 但 `produces` 的項目不存在時會有 `plan-output-missing` 警告：先把產出存好。
4. 中斷或換對話後：`model_overview` 找到 `plans`，`describe_concepts` 讀計畫的步驟與 `doc`，從 `next` 接續。
5. 全部做完才回答使用者（用 `write_conclusion`），然後把計畫改成 `"status": "done"`；放棄就改成 `"dropped"`。

```json
{"id": "$plan-north-returns", "kind": "plan", "label": "北區退貨率上升的原因",
 "doc": "# 背景\n北區 8 月退貨率為什麼上升？\n## 假設\n1. 集中在少數門市\n2. 集中在特定商品類別\n## 判斷標準\n類別退貨率上升超過 3 個百分點才算顯著",
 "definition": {"status": "active",
                "steps": [{"goal": "找出 8 月退貨率超過 10% 的北區門市", "status": "done", "produces": "$high-return-stores"},
                          {"goal": "比較這些門市各類別的退貨率", "status": "in-progress", "produces": "$return-by-category"},
                          {"goal": "和 7 月比較，找出上升最多的類別"}]}}
```

```json mentat
{"define": {"$worst-stores": {"kind": "table", "label": "退貨率最高的 3 家店",
                              "definition": {"dimension": "store/name", "values": ["示意店 A", "示意店 B", "示意店 C"]}}},
 "metrics": ["order-count", "return-rate"],
 "dimensions": ["product/category"],
 "filters": [["in-table", "store/name", ["$worst-stores", "store/name"]]],
 "time": {"range": "last-quarter"}}
```

（上例用 `define` 手動列出值只是為了示意；實際分析時把第一步的查詢結果存成工作表，`$worst-stores` 就是那張表。）

**工作記憶的規則：**

- 先用正式的指標與維度。只有找不到正式概念、而且會重複使用或要組合時，才存自訂定義；一次性的需求用 `define`。
- 使用者用常識理解領域術語（例如以為某個指標是另一種算法）時：說明模型中的定義，改用正式指標，**不要**另外建立一個自訂指標去迎合常識。和正式指標完全相同的自訂定義會被拒絕（`redundant-definition`）。
- 使用者要你「記住」某個詞改成另一種意思時：說明模型中這個詞的正式定義不能由對話改變（要改請找維護模型的人），並告訴使用者他要的意思對應哪個正式指標（有的話直接查給他看），之後請用那個名稱。不要存成自訂定義或偏好。
- 工作表只用來篩選、分組與讀取；要算數字，回到 `run_query` 重新計算。
- 沿用工作記憶的項目前，先看 `about` 與 `provenance`，確認期間、篩選與定義符合這次的問題；不符時重查或另存新的項目，不要直接沿用（`origin` 是 `other-session`，即其他對話建立的，特別注意）。
- 回答時標出用了哪些自訂定義，以及工作表的建立時間。
- 任務結束時刪除不再需要的物件（`delete_object`）。
- 最終結論用 `write_conclusion` 寫，不要存成物件；計畫的 `doc` 可以寫背景、假設與判斷標準。

## 使用者提供的定義

使用者說明了公式或條件時：**模型已有的概念，一律用正式的**（照上面的規則，不另建同名定義）。條件只用到一個公開欄位（「金額大於 1000」）時，直接在 `filters` 寫 `[">", "orders.amount", 1000]`。**模型沒有、使用者給了公式**時，用計算維度定義：`kind` 為 `dimension`，`definition` 寫 `{type, entity, expr}`。

- `entity` 是公式的基底實體（指標的 `grain`）；欄位寫成 `"實體.欄位"`，**只能用 `describe_concepts` 查實體時列出的公開欄位**（`fields`、`reachable-fields`），也可以引用正式或自訂的維度（寫 id）。`type` 為 `category`、`boolean`、`number`、`date`；`number` 不能直接分組，用在篩選，或用 `{"agg": "avg"|"sum"|"min"|"max", "of": 維度}` 的彙總指標。
- 使用者的條件（例如「訊號品質大於 0」）寫成 `filters` 引用計算維度；公式引用了沒有公開的欄位（`field-not-public`），告訴使用者這個欄位目前不能用，不要改用別的欄位替代。
- 回答時講明「依你提供的定義」，並寫出公式（`explanation` 的 `assumptions` 會附）；不要把使用者的公式說成公司的定義。

```json mentat
{"define": {"$net": {"kind": "dimension", "label": "訂單淨額",
                     "definition": {"type": "number", "entity": "orders",
                                    "expr": ["-", "orders.amount", ["coalesce", "orders.refund", 0]]}},
            "$avg-net": {"kind": "metric", "label": "平均訂單淨額", "definition": {"agg": "avg", "of": "$net"}}},
 "metrics": ["$avg-net"],
 "filters": [[">", "$net", 500]],
 "time": {"range": "last-month"}}
```

## 對應概念的判斷

**同一個詞有多個候選時，依序判斷：**

1. **問句中的線索**（例如「取貨的」「下單的」）指向哪一個，就用哪一個。
2. **模型已經決定**：候選標了 `preferred`（`lookup_values` 的 `note` 會寫「預設採用…」），或某個概念的 `doc`、`caveats` 寫明「這個說法指的就是這個概念」→ 直接採用，**不要問**。在回答的「我理解為」講明採用了哪一個，並列出其他候選（例如「若你指的是 X，我可以改查」）。
3. **模型也沒有決定**（沒有 `preferred`、說明也沒有界定），而且候選會得出不同的答案 → 先把各候選的數字查出來，再**問使用者**：一次只問一個問題，列出候選與差異。
4. **問題太模糊**，連要看哪個指標都決定不了（例如「最近狀況怎樣」），或使用者的說法在模型中找不到對應的概念 → 先問；可以順便提出幾個可行的方向（模型中相近的概念）。

`preferred` 的維度不能搭配問題中的指標時（`validate_query` 回 `dimension-not-reachable`），改用候選中能搭配的那一個，並講明。

**一個詞同時可以指件數或比率**（「棄單變多」）：兩個都查（放在同一個 IR），回答時分開說。

## 讀取與寫結論的細節

**`get_query`：**

- 全部選填：`columns` 選欄、`sort` 排序、`where` 依維度值篩列、`offset` 與 `limit` 分頁（沒寫 `limit` 讀 50 列，最多 200 列）。只有選欄、排序、篩選與分頁，**不做再彙總**；要整體的特性（總計、平均）就發新的 `run_query`。
- 讀回來的列已依欄位格式四捨五入：百分比格式的值就是要顯示的精度（0.71 就是 71.0%），不要再進位；成長率、貢獻度 4 位小數。寫成引用時 Mentat 依同樣的格式顯示，不必自己換算。使用者要求更多位數時，加 `"full-precision": true` 取得原始值，再依要求的位數四捨五入。（`run_query` 沒有這個參數。）
- 要在文字裡說的列先用 `get_query` 讀（選列的維度值也從這裡照抄）；沒讀過的列，不要憑摘要猜。只讀彙總結果；列表不回列（見「列表」）。

**時間分組的頭尾：** 依週、月分組時，第一列與最後一列的期間可能只涵蓋一部分（例如範圍從週三開始，第一列的「週」只有週三到週日）。比較時要說明，或把範圍對齊到完整的週、月。

**`truncated` 的意思：**

- 沒寫 `limit` 時，結果最多存 `store-max-rows` 列（`model_overview` 的 `limits` 會寫）。`truncated: true` 代表超過了，只存了前面的列。這通常是分組太細（接近逐筆明細）。
- 這時**不要**把讀到的列加總當成總計，也不要說「只有 N 個」；截斷的結果也不能存成工作表。縮小範圍（加篩選、時間）或改用更粗的分組，重新查詢。
- 你自己寫了 `top` 或 `limit`（例如最高的 3 個）不算截斷；但它的合計不是總計，摘要也不會給 `total`。要總計就另外查一次不分組的。

**`write_conclusion` 的完整寫法**（核心只寫最常用的）：

- **輸入：** `conclusion`（Markdown：標題、段落、條列、粗體、引用區塊；表格一律用表格引用，不手寫 Markdown 表格）。選填 `query-ids`（引用之外、手打數字仍依據的查詢；引用到的查詢自動算進來，不必重列）、`concept-ids`（回答提到模型說明或注意事項裡的數字，例如門檻、成熟天數時，放那個概念的 id）。
- **數字引用：** `{來源:欄位}`、`{來源:欄位|維度=值,維度2=值2}`、`{來源:row-count}`、`{來源:row-count|維度=值}`（符合條件的列數，至少一列；被截斷或寫了 `limit` 的查詢不能用）。來源是 `q-…` 或 `$工作表`。選列只能用維度欄、列表的鍵欄與公開欄位；引用欄位值時必須選出剛好一列。值照 `get_query` 的列寫（不是顯示的標籤；日期寫 ISO）；值含 `,`、`=`、`|`、`}` 或前後空白時加雙引號（`維度="A, B"`，裡面的 `"` 寫成 `\"`）；空值寫 `null`。`|abs` 只改顯示（絕對值），和 `|維度=值` 的順序不拘。
- **顯示：** 依欄位格式四捨五入、加千分位；百分比格式與 `/growth` 顯示成 `-15.0%`；百分比指標的 `/delta` 顯示成「4.5 個百分點」；有標籤的維度值顯示標籤；空值顯示 `—`。所以單位只寫元、件這類文字，不要再加 `%`。
- **表格引用：** `{table 來源 columns=欄1,欄2 sort=欄:desc,欄2:asc limit=10}`，獨立一行。`columns` 預設全部欄位、`sort` 預設結果的順序、`limit` 預設 20、最多 50；列數超過 `limit` 時自動註明「共 N 列」。只有選欄、排序、取前幾列，不做再彙總。
- **圖表引用：** `{chart q-… kind=dumbbell metric=指標}`，獨立一行，只接受查詢（工作表要畫圖時，從它重新 `run_query`）。`kind`（`combo`、`bar`、`line`、`dumbbell`、`waterfall`、`heatmap`、`scatter`、`pareto`、`histogram`）與 `metric`（指標 id 或圖上的名稱）都選填：沒寫就取第一張適用的圖。哪種結果能畫哪種圖：一個分組維度、沒有 `compare` → `bar`；時間粒度的維度、沒有 `compare` → `line`；一個分組維度加 `compare` → `dumbbell`、分類 2 到 10 個時的本期對上期直條 `bar`，指標可加總時還有 `waterfall`；多個指標或兩期比較時另有並排的 `combo`，沒寫 `kind` 會先取它；兩個分組維度 → `heatmap`；列表的數值欄 → `histogram`；只有一列、三個以上的分組維度、依時間分組又加 `compare` → 沒有圖。`rendered` 裡那一行變成「［圖：標題］」，所以要說的數字仍寫成引用或放表。
- **上限：** 100 個數字引用、5 個表格、3 張圖。
- **結果：** `ok: false` 時沒有寫入，一次列出全部引用錯誤；`ok: true` 就會記錄成結論卡，`passed` 不是 true 時卡上有警示，要修正後再寫一次。最後的回答是最後一張通過的結論卡的 `rendered`。

**`write_conclusion` 的錯誤（`ok: false`，引用寫錯）：**

- `ref-syntax`：寫法錯誤。照 `hint` 的寫法改；值含逗號、等號、`|`、`}` 時加雙引號，空值寫 `null`。
- `unknown-column`：欄位不在結果中。從 `candidates` 挑（比較查詢的欄位是 `指標/cur`、`指標/delta`…）。
- `ref-not-one-row`：選不到或選出多列。0 列 → 值寫錯，照 `hint` 列出的實際值改；多列 → 再加 `hint` 列出的維度。
- `unknown-query`：查詢 id 寫錯，從工具輸出複製（`hint` 列出最近的查詢）；圖表引用寫了工作表也是這個錯誤。
- `query-rerun-failed`：引用的查詢失敗過，或結果已被清除。用原本的 IR 重新 `run_query`，引用新的查詢 id。
- `unknown-concept`：`concept-ids` 裡有不存在的概念 id。
- `no-chart`：這個結果不適合畫圖（例如只有一列、兩個以上的分組維度），或指定的 `kind`／`metric` 不適用。從 `candidates` 挑 `kind`；沒有候選就改用 `{table …}`。

**`write_conclusion` 的 issue（`passed` 不是 true，手打的數字有問題）：**

- `unverified-number`：手打的數字找不到來源。改成引用；結果裡沒有這個數字 → 先用查詢算出來。
- `self-computed`：這個數字是你自己算的，而且不能這樣算（例如比率取平均、兩個不同查詢的數字相減、兩個指標相除）。照 `hint` 改：兩段期間的變化用 `time.compare` 的 `/delta`、`/growth`；兩個指標相除用 `define`；跨查詢的數字放進同一個查詢再比。
- `ratio-growth`：百分比型的比率用了成長率。改用 `/delta`，說成「幾個百分點」。
- `truncated-total`：把截斷的結果加總當成總計。另外查不分組的總計。

少數簡單計算是允許的（`computed`、`accepted: true`，不算 issue）：同一列的本期與基準期相減（或變化率），以及兩個群組的差額——**後者要同時寫出兩個群組各自的數字**（寫成引用即可）。所以使用者問「A 比 B 多多少」時，最好的寫法是查詢直接算出差額再引用；不然寫「A 是 {引用}、B 是 {引用}，A 多 z」。合計、平均、「有幾個群組符合」不要自己加或數：分組結果摘要的 `total`（可加總的指標才有）引用 `{q-…:欄位|total}`；沒有 `total` 就另查不分組的總計再引用；「有幾個」用篩選讓工具回傳列數，再引用 `{q-…:row-count}`。

修正後再寫一次，通過才回答；回答原樣用 `rendered`，對話中只加不含數字的引導。

## 做不到的事

cohort、漏斗、預測、模型沒有的指標（例如問的是件數，但模型只記錄金額）：說明目前無法回答的原因，提出最接近的可行查詢，並說清楚它和原問題的差別。

**假設情境**（「如果改成 X，會怎樣」）：只有模型提供了對應的算法（例如說明中寫了怎麼用 define 計算）時才能回答。否則**不要拿實際發生的數字代替假設的結果**；最終答案要說做不到，可以另外附上實際值，並標明那不是題目要的。
