# 檢查與常見錯誤的修法

## 執行 check

check 載入工作區、編譯模型、和資料庫比對，列出錯誤與警告。指令依執行環境，以工作區的說明為準；常見的兩種：

```bash
bb check <工作區目錄>                      # 在 Mentat 的 repo 內
docker run --rm -v "$PWD":/workspace --user "$(id -u):$(id -g)" mentat:trial check   # 試用容器，在工作區目錄執行
```

- 工作區的說明要求先停止 Mentat 的話，照做（DuckDB 檔同時只能被一方以讀寫開啟）。
- 最後一行是「N 個錯誤，M 個警告」。**錯誤修到 0**（有錯誤時 Mentat 無法啟動）；**警告逐一處理**，確定不需要改的，把理由記在 `modeling-notes.md`。
- 一次會列出全部的錯誤，但前面的錯誤可能擋住後面的檢查（結構錯誤時不會做引用與資料庫的比對），修完再跑一次，直到乾淨。
- 每則訊息有「位置」（模型裡的路徑，例如 `[:dimensions :ticket-date :column]`）與「建議」。

check 做的事：結構、引用、關係與路徑、範例 IR 的編譯、欄位是否存在、時間欄位的型別、階層的深度、計算屬性能否執行。
check **不做**的事：定義對不對、漏了哪條關係、同義詞夠不夠、`:clock` 該不該設、分析做不做得到。這些靠 `SKILL.md` 第 6 步的交接驗證。

## 錯誤

| 訊息的類型 | 意思 | 修法 |
|---|---|---|
| `read-error` | EDN 讀不進來 | 括號不成對、字串少了引號、map 的鍵值不成對 |
| `schema`「缺少必要欄位」 | 少了必填的欄位 | 實體要 `:table :pk :grain`；指標要 `:type :label :doc`（簡單指標另要 `:entity :expr`）；維度要 `:entity :label`。訊息說缺 `:entities`：模型沒有任何實體（空的 `{}` 也算），至少建一個 |
| `schema`「不認得的欄位」 | 欄位名拼錯，或寫在不對的地方 | 對照 `format.md`；常見的是把 `:filter`、`:time-dimension` 寫在衍生指標上，或 `:synonyms` 寫成字串而不是向量 |
| `schema`「無法辨識的運算或型別」 | 運算式的寫法不在文法內 | 對照 `format.md` 的文法；指標的 `:expr` 最外層要是聚合；衍生指標只能引用指標 id |
| `duplicate-id` | 同一個 id 出現兩次（可能在不同的檔） | 改名或合併 |
| `unknown-entity`、`unknown-metric`、`unknown-dimension`、`unknown-relationship` | 引用了不存在的 id | 訊息會列出已定義的；多半是拼錯，或欄位引用的前半段寫成表名而不是實體 id（`:order_lines/qty` 應為 `:order-lines/qty`） |
| `relationship-on-direction` | `:on` 的左右寫反 | 左邊是 `:from` 的欄位，右邊是 `:to` 的欄位 |
| `table-missing`、`column-missing` | 資料庫沒有這張表或欄位 | 訊息會列出實際的欄位；CSV 的表名是檔名（不含 `.csv`） |
| `time-column-not-temporal` | 時間維度的欄位不是 DATE／TIMESTAMP | CSV：在 `data/schema.edn` 指定為 `DATE`；資料的日期格式不標準時請資料端修正 |
| `missing-grains` | 時間維度沒有 `:grains` | 加上 |
| `time-dimension-id-qualified`、`dimension-id-no-namespace` | 時間維度的 id 帶了 namespace；或一般維度沒帶 | `:order-date`；`:customer/region` |
| `id-collision` | 維度的 namespace 和某個指標或時間維度同名，或用了 `time` | 換一個 namespace（指標叫 `:refund` 時，維度不能叫 `:refund/…`） |
| `alias-collision` | 兩個 id 把 `/`、`-` 換成 `_` 之後相同 | 改其中一個 |
| `invalid-id` | id 不是以字母開頭 | 改名 |
| `not-time-dimension`、`time-dimension-not-reachable` | `:time-dimension` 指向的不是時間維度，或從這個實體到不了 | 指向該實體（或它沿多對一到得了的實體）上的時間維度 |
| `column-not-reachable`、`ambiguous-column-path` | 指標引用的欄位，從指標的實體沒有路徑，或有兩條 | 補關係；或把指標建在欄位所在的實體；兩條路徑時改引用路徑唯一的欄位 |
| `dimension-not-reachable`（在指標的 `:filter`） | `[:dim …]` 引用的維度從指標的實體到不了 | 同上；有角色時引用有 `:via` 的維度 |
| `time-dimension-in-metric-filter`、`time-dimension-in-attr` | 在指標條件或計算屬性裡引用了時間維度 | 改引用日期欄位（`:orders/ship_date`）；期間由查詢決定，不寫在指標裡 |
| `derived-metric-cycle`、`attr-cycle` | 互相引用成環 | 拆開 |
| `confusable-self` | `:confusable-with` 指向自己 | 指向另一個指標 |
| `via-not-contiguous`、`via-wrong-end` | `:via` 的關係沒有首尾相接，或終點不是維度的實體 | 依序列出關係，最後一個的 `:to` 是 `:entity` |
| `rollup-unknown-relationship`、`rollup-not-self-reference`、`rollup-with-time` | `:rollup` 的關係不存在、不是該實體的自我參照，或用在時間維度 | 見 `patterns.md`「階層」 |
| `rollup-too-deep` | 資料的層數超過 `:max-depth` | 調高（最多 5）；更深的請資料端提供欄位 |
| `dimension-no-source`、`attr-column-and-expr`、`attr-type-without-expr` | 維度沒有 `:column` 也沒有 `:expr`；兩個都寫了；`:type :number／:boolean／:date` 卻沒有 `:expr` | `:column` 與 `:expr` 二選一 |
| `attr-type-mismatch`、`attr-type-error` | 計算屬性的結果和 `:type` 不符，或運算的型別不對（數字和字串運算、條件不是布林、`:case` 各分支型別不同） | 對照 `format.md` 的型別表 |
| `attr-with-rollup`、`attr-with-time`、`attr-dim-rollup` | 計算屬性和 `:rollup`、時間維度並用，或引用了階層歸屬維度 | 分成不同的維度 |
| `invalid-example-ir`、`example-compile-failed` | `:examples` 的 IR 結構不對，或以這個模型編譯失敗 | 訊息附編譯錯誤。IR 用 EDN 的 keyword（`:metrics [:revenue]`）；確認維度搭配得了指標。**範例編譯失敗常常代表模型真的少了東西**（關係、維度），先想是不是模型的問題，再考慮改範例 |

## 警告

| 訊息的類型 | 意思 | 處理 |
|---|---|---|
| `missing-synonyms` | 指標或維度沒有同義詞 | 補上使用者的說法；真的只有一種說法才留著 |
| `ambiguous-path` | 某個實體的指標搭配不了某個維度：有兩條路徑 | 維度加 `:via`（`patterns.md`「角色」）。不處理的話，那個組合分析時會出錯 |
| `path-too-long` | 要超過 3 跳才到得了，視為到不了 | 用 `:via` 指定，或請資料端提供較平的表 |
| `to-not-pk` | 關係的 `:to` 端欄位不是主鍵 | 用 SQL 確認那個欄位唯一。不唯一就不是多對一，join 會讓數字變大：改接到正確的鍵 |
| `additive-mismatch` | `:additive?` 的宣告和推論不同 | 通常拿掉宣告即可 |
| `example-unused-concept` | 範例 IR 沒有用到所屬的概念 | 把範例搬到它真正用到的概念 |
| `computed-mostly-null` | 計算屬性在欄位有值時，結果過半是空值 | 公式多半寫錯：除數常為 0、`ln` 的輸入 ≤ 0、欄位的單位或值域和文件不同。用 SQL 抽查 |
| `free-text-column` | 字串維度或公開欄位幾乎每列都不同、平均又長，看起來是自由文字 | 從 `:fields` 或維度拿掉（`patterns.md`「敏感與高基數的欄位」）；其實是名稱或代碼時留著，把理由記在 `modeling-notes.md` |
| `too-many-values`（建立值索引時） | 開了 `:index-values?` 的維度超過 1000 個值，不建索引 | 拿掉 `:index-values?`；需要圈選時改寫 `:sets? true` |

## Mentat 啟動失敗

- 模型有錯：和 check 列出的相同，先跑 check。
- port 被占用、工作區已被另一個 Mentat 開啟：先停掉舊的。
- 找不到資料：`:warehouse` 的路徑要相對於工作區、在 `data/` 之下。
- 試用容器加了 `--rm` 時，失敗後容器會消失：立刻看輸出，或先拿掉 `--rm`。

## 用 SQL 抽查資料

寫模型前（`SKILL.md` 第 2 步）與數字對不上時用。CSV 用 duckdb 直接讀檔；DuckDB 檔以唯讀開啟。

```sql
-- 主鍵唯一嗎
SELECT id, count(*) FROM orders GROUP BY id HAVING count(*) > 1;
-- 外鍵都對得到嗎（對不到的列，依那個方向分組時會落在空值）
SELECT count(*) FROM orders o LEFT JOIN customers c ON o.customer_id = c.id WHERE c.id IS NULL;
-- 類別欄位的實際值（對照文件的代碼表、決定 :values）
SELECT status, count(*) FROM orders GROUP BY status ORDER BY 2 DESC;
-- 每個日期欄位的範圍（決定 :clock 與預設期間）
SELECT min(order_date), max(order_date), count(*) - count(ship_date) AS ship_date_nulls FROM orders;
-- 數值欄位的範圍與空值（對照文件的門檻與單位）
SELECT min(amount), max(amount), count(*) - count(refund) AS refund_nulls FROM orders;
-- 階層的深度（決定 :rollup 的 :max-depth）
SELECT count(*) FROM categories c JOIN categories p ON c.parent_id = p.id WHERE p.parent_id IS NOT NULL;
-- 計算屬性：用同一個公式算幾列，和文件的例子比
SELECT id, order_date, ship_date, ship_date - order_date AS ship_days FROM orders LIMIT 20;
```
