---
name: mentat-modeling
description: 依使用者的資料與業務文件撰寫或修改 Mentat 的領域模型（工作區 model/ 的 EDN）時使用。從之後會被問的問題出發，決定實體、關係、指標、維度與說明，通過 check，再以分析的角度實際查詢驗證後交接。
---

# 撰寫 Mentat 的領域模型

Mentat 依工作區的**領域模型**（`model/*.edn`）把查詢編譯成 SQL。你寫完模型就離開；之後做分析的是較小的模型，它**只透過工具看到模型的中繼資料**（名稱、同義詞、說明、注意事項、範例、可搭配的維度），看不到業務文件、資料表，也不能寫 SQL。所以：

- 模型沒有的概念、到不了的拆解方向，分析時就做不到。
- 說明沒寫的定義，分析時就不知道；寫得含糊，就會選錯。
- 沒有人會替你檢查。交接前自己用工具照分析的方式查一遍。

## 五條規則

1. **先問題，後表格。** 先蒐集會被問的問題，再決定要建什麼；不要只把表格結構翻成模型。
2. **忠實。** 定義、公式、門檻照業務文件，和常識不同也不「修正」。文件不清楚、和資料對不上 → 問使用者，不猜。
3. **只描述領域。** 問題用來決定「要有哪些概念、到得了哪些方向」；不把某一題的答案、資料裡觀察到的現象（「某區最近下滑」）寫進說明。注意事項只寫口徑與資料品質。
4. **一件事一個概念。** 相近的概念各自寫明差異；不為同一個定義建兩個指標。
5. **沒把握的要讓人看得到。** 未確認、做不到的地方寫在概念的 `:caveats`（分析時看得到）、模型檔頭的註解，並告訴使用者；會被問到、資料卻完全答不了的概念寫進 `:unavailable`（附原因）。

## 流程

### 1. 蒐集分析需求

讀業務文件（通常在 `knowledge/`），並問使用者平常會問什麼。整理成一份**需求清單**，寫在工作區的 `modeling-notes.md`，第 6 步驗證與日後維護都用它：

| 項目 | 要記下什麼 |
|---|---|
| 指標 | 會被問的數字：名稱、使用者的各種說法、定義（條件、依哪個日期、扣不扣某項）、單位 |
| 比較 | 跟誰比：上期、去年同期、各群之間 |
| 拆解方向 | 「為什麼」會往哪些方向拆：誰、哪裡、哪一類、哪個通路、負責人… |
| 排名與名單 | 「最高的幾個」「列出…」的對象是什麼（客戶、商品、人員）；名單要看哪些欄位 |
| 陷阱定義 | 和常識不同的公司用語；同一個詞有兩種算法；平均以什麼為單位 |
| 代表性問題 | 8–15 句使用者真的會問的話，涵蓋上面各類；之後逐一驗證 |

使用者說不出問題時，從文件的報表、KPI、名詞定義推出清單，請使用者確認。

### 2. 讀資料

看每張表的結構與樣本（CSV 直接讀；DuckDB 檔用 duckdb CLI 或 Python 查），逐項確認：

- 一列代表什麼、主鍵是否唯一、外鍵指向哪張表、有沒有對不上的值；
- 類別欄位的實際值與筆數；數值欄位的範圍與空值；
- 每個日期欄位的最早與最晚日期；
- 文件的定義和資料對得上嗎（門檻與值域、狀態值的寫法、單位）。對不上 → 問使用者；暫時無法確認的照第 5 條規則記下。

### 3. 設計：讓分析有材料可用

對照下面的清單決定實體、關係、指標、維度（每一項的理由與寫法在 `reference/handoff.md`）：

- [ ] **每個比率、平均都拆得開**：比率寫成衍生指標，分子、分母各是有名稱與說明的指標，可以單獨查。
- [ ] **每個會被列出或計數的實體都有「筆數」指標**，主要的金額、數量有合計指標。
- [ ] **每個主要指標至少有兩、三類拆解維度到得了**（對象、地點、類型、通路…）。維度只能沿「多 → 一」的關係到達：要依商品拆的金額，指標就要建在明細那一層。
- [ ] **每張事實表都接回共用的實體**：有外鍵就寫關係，漏一條，那張表的指標就少一整組拆解方向。
- [ ] **同一張表被兩個外鍵指到（兩種角色）→ 每個角色各建維度並寫 `:via`。**
- [ ] **每個日期欄位一個時間維度**；每個事實實體設 `:time-dimension`，依不同日期計算的指標各自寫 `:time-dimension`。
- [ ] **排名與圈選的對象有可分組的維度**，值能唯一識別；設 `:index-values? true`（值超過 1000 個時改設 `:sets? true`）。
- [ ] **階層的每一層各有維度**（大類、細類），說明寫清楚層級與「只說…時指哪一層」。
- [ ] **名單要看的欄位列在實體的 `:fields`**（金額、數量、日期、名稱）；敏感欄位、自由文字（備註、描述、訊息內容）不列。
- [ ] **篩選會用到的類別都有維度**，代碼型的值用 `:values` 寫上標籤與同義詞。
- [ ] **數字事後還會變的指標設 `:matures-after-days`**；資料缺漏、口徑改變寫 `:caveats`。
- [ ] **「今天」：資料的最後日期早於今天 → 在 `mentat.edn` 設 `:clock`**，固定在資料最後一天的隔天，並告訴使用者；資料會持續更新就不設。

### 4. 撰寫

照下面的最短範本寫 `model/` 的五個檔；完整的欄位、運算式文法與 id 規則見 `reference/format.md`，各種知識怎麼轉成模型見 `reference/patterns.md`。

每個指標與維度都要讓小模型**找得到、分得清**：

- `:label` 用使用者的正式說法；`:synonyms` 放口語、縮寫、英文、文件裡的其他寫法。
- `:doc` 第一句就是定義（搜尋結果只顯示前 80 字）：算什麼、條件、依哪個日期、單位；接著寫何時用、和相近概念的差異。平均要寫「每…算一次」。
- 和常識不同的公司定義，在 `:doc` 明講（「公司說的 X 是指…，不是…」），並用 `:confusable-with` 指向容易混淆的指標。
- 代表性問題寫進相關概念的 `:examples`；寫法不直覺的附上 IR（check 會編譯它，模型改壞時立刻發現）。

### 5. 執行 check

指令依執行環境，見工作區的說明。常見的兩種：

```bash
bb check <工作區目錄>                      # 在 Mentat 的 repo 內
docker run --rm -v "$PWD":/workspace --user "$(id -u):$(id -g)" mentat:trial check   # 試用容器
```

修到 0 個錯誤；警告逐一處理，不能留著不看。訊息與修法見 `reference/check.md`。**check 通過只代表模型的格式正確、欄位存在，不代表定義正確，也不代表分析做得到。**

### 6. 交接驗證：像分析者一樣查一遍

啟動 Mentat（指令見工作區的說明；模型每次修改都要重新啟動，MCP 連線也要重連），然後**只用工具**，依 `mentat-dsl` 的流程，把需求清單的代表性問題逐一查過：

1. `model_overview`：今天的日期對嗎？時間維度的資料範圍涵蓋「上個月」「上一季」嗎？
2. 每個問題用原句呼叫 `search_concepts`：第一個候選是不是你要它用的概念？有沒有落在 `unmatched` 的詞？
3. `describe_concepts` 看主要指標的 `compatible-dimensions`：需求清單的拆解方向都在嗎？
4. `run_query` 查出數字，和你直接用 SQL 算的對照（至少：每個主要指標一個總數、一個分組、一個比率）。
5. 每種分析動作至少走一次：兩期比較、拆解、前 N 名後存成工作表再查這群、列表、「有／沒有…的」。

找不到、找錯概念、到不了、數字不符 → 回到第 3–4 步改模型，重新 check、重啟、再查。逐步的做法與判讀見 `reference/handoff.md`。

### 7. 交接

- 把做不到、沒把握的事項寫在 `01-model.edn` 檔頭的註解（相關概念的 `:caveats` 也要有），並更新 `modeling-notes.md`：哪些問題驗證過、哪些做不到與原因。
- 告訴使用者：模型涵蓋什麼、哪些定義是你的假設、哪些問題目前答不了、`:clock` 設在哪一天。

## 最短範本

兩張表（訂單 → 客戶）的完整模型。目錄下的 `.edn` 依檔名排序讀入、合併頂層的鍵。

```clojure
;; 01-model.edn
;; 未確認、做不到的事項寫在這裡（同時寫進相關概念的 :caveats）。
{:model/id :shop :model/label "範例商店" :model/version "0.1.0"
 :time     {:timezone "Asia/Taipei" :week-start :monday}
 :defaults {:time-range :last-30-days}}
```

```clojure
;; 02-entities.edn
{:entities
 {:customers {:table "customers" :pk :id :grain "一位客戶" :label "客戶" :synonyms ["會員"]
              :doc "註冊的客戶，一位一列。"
              :time-dimension :signup-date
              :fields {:name {:label "客戶名稱" :type :string}}}
  :orders    {:table "orders" :pk :id :grain "一張訂單" :label "訂單"
              :doc "客戶的每一張訂單，含已取消的。"
              :time-dimension :order-date
              :fields {:amount {:label "訂單金額" :type :number :doc "未稅金額（元）。"}}}}}
```

```clojure
;; 03-relationships.edn
{:relationships
 [{:name :orders->customers :from :orders :to :customers
   :on [:= :orders/customer_id :customers/id] :cardinality :many-to-one}]}
```

```clojure
;; 04-metrics.edn
{:metrics
 {:order-count {:type :simple :entity :orders :expr [:count :orders/id]
                :filter [:!= :orders/status "cancelled"]
                :format {:type :number :decimals 0}
                :label "訂單數" :synonyms ["訂單量" "幾張訂單"]
                :doc "未取消的訂單張數，依下單日計算。"}
  :revenue     {:type :simple :entity :orders :expr [:sum :orders/amount]
                :filter [:= :orders/status "completed"]
                :format {:type :currency :unit "TWD" :decimals 0}
                :label "營收" :synonyms ["業績" "營業額"]
                :doc "已完成訂單的未稅金額合計，依下單日計算；處理中與已取消的訂單不算。"
                :examples [{:q "上個月各區的營收"
                            :ir {:metrics [:revenue] :dimensions [:customer/region]
                                 :time {:range :last-month}}}]}
  :customer-count {:type :simple :entity :customers :expr [:count :customers/id]
                   :format {:type :number :decimals 0}
                   :label "客戶數" :synonyms ["會員數" "註冊人數" "新客戶數"]
                   :doc "註冊的客戶人數，依註冊日計算：查某段期間得到的是那段期間新註冊的人數；要全部客戶用期間 all。"}}}
```

```clojure
;; 05-dimensions.edn
{:dimensions
 {:order-date      {:type :time :entity :orders :column :order_date
                    :grains [:day :week :month :quarter :year]
                    :label "下單日" :synonyms ["訂單日期"]
                    :doc "訂單成立的日期；訂單的指標都依它計算。"}
  :signup-date     {:type :time :entity :customers :column :signup_date
                    :grains [:month :quarter :year]
                    :label "註冊日" :synonyms ["加入日期"]
                    :doc "客戶註冊的日期；客戶數依它計算。"}
  :customer/region {:entity :customers :column :region :index-values? true
                    :label "客戶所在區域" :synonyms ["區域" "地區" "各區"]
                    :doc "客戶註冊地址所在的區域。"}
  :order/channel   {:entity :orders :column :channel
                    :values {"web" {:label "網站" :synonyms ["官網"]}
                             "app" "App"
                             "store" {:label "門市" :synonyms ["實體店"]}}
                    :label "通路" :synonyms ["下單通路" "管道"]
                    :doc "訂單從哪個通路成立。"}}}
```

一定會踩到的幾點：

- **至少要有一個實體**，否則無法啟動。
- 欄位引用寫成 `:實體 id/資料庫欄位名`（`:orders/customer_id`）。
- 關係只寫「多 → 一」，`:on` 左邊是 `:from` 的欄位、右邊是 `:to` 的欄位。
- **時間維度的 id 不帶 namespace**（`:order-date`），**其他維度一定要帶**（`:customer/region`）。
- 指標的 `:label`、`:doc` 必填。
- **有指標的實體都要有時間維度**（實體的 `:time-dimension`，或指標自己的）。沒有的話，那個指標只能用期間 `all` 查，其他期間都會出錯；資料真的沒有日期時，在指標的 `:doc` 寫「查詢時期間用 all」。整個模型都沒有時間維度時，`:defaults` 寫 `{:time-range :all}`。

## 遇到這些情況，讀 reference

| 情況 | 讀 |
|---|---|
| 要查某個欄位怎麼寫、運算式的文法、id 規則、`mentat.edn` 的設定 | `reference/format.md` |
| 文件裡的公式、門檻、分級、代碼表要轉成模型 | `reference/patterns.md`「把知識轉成模型」 |
| 同一個詞有兩種意思、兩種算法；同一張表有兩種角色；階層；平均的單位 | `reference/patterns.md`「歧義」「角色」「階層」 |
| 文件和資料對不上、定義還沒確認 | `reference/patterns.md`「待確認事項」 |
| 想知道分析端會怎麼用模型、清單每一項的理由 | `reference/handoff.md`「分析端用到什麼」 |
| 交接驗證的逐步做法，查不到時怎麼判斷是哪裡的問題 | `reference/handoff.md`「交接驗證」 |
| 分析時發現模型缺定義或寫錯，要回來修改 | `reference/handoff.md`「維護」 |
| check 的錯誤與警告看不懂、Mentat 啟動失敗、要用 SQL 抽查 | `reference/check.md` |

## 不要

- 只照表格結構翻譯，沒有問過會被問什麼。
- check 通過就交接，沒有用工具實際查過。
- 把比率寫成單一個指標，分子、分母查不到。
- 漏掉第二張事實表的關係，或沒設 `:clock` 就交接只到某一天的資料。
- 猜定義、「修正」公司的定義，或把資料裡看到的現象寫進說明。
- 教分析的寫法：查詢 IR 與工具的用法在 `mentat-dsl`，這份只管模型。
