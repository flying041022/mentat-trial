<!-- 由 `bb skills:gen` 產生，不要手改；來源：mentat.compiler.errors/catalog -->

# 錯誤與警告

驗證與執行失敗時，每個問題是 `{type, path, value, message, hint, candidates}`：`path` 指出 IR 中的位置，`hint` 說明怎麼修，`candidates` 是相近的候選。依 `hint` 與 `candidates` 修正；警告不會讓查詢失敗，但要在回答中交代。

共 68 種。

| type | 嚴重度 | 什麼情況 | 提示（hint）的內容 |
|---|---|---|---|
| `agg-of-not-number` | 錯誤 | 彙總指標 {agg, of} 的 of 不是數字型（:number）的維度。 | of 要是數字型的維度。 |
| `ambiguous-path` | 錯誤 | 維度沒有 :via，從指標的粒度有兩條以上路徑，無法決定採用哪一條。 | 可用的角色維度。 |
| `column-not-reachable` | 錯誤 | 指標的運算式或條件引用的欄位，從指標的實體找不到唯一的路徑（模型問題）。 | 請資料團隊檢查模型。 |
| `compare-requires-range` | 錯誤 | range 為 all 時搭配 compare。 | 無。 |
| `concept-unavailable` | 錯誤 | IR 用到模型宣告為資料無法支持的概念（模型的 :unavailable，SPEC 3.9）：用在指標、維度、篩選或排序，取代原本的 unknown-metric、unknown-dimension、unknown-sort-key。 | 無（原因寫在訊息中）。 |
| `dimension-domain-mismatch` | 錯誤 | 維度比較（same、differs）的兩個維度值域（實體與欄位）不同，或其中一個是分組維度（時間維度則回報 :time-in-filters）。 | 兩邊的值域，以及與第一個維度值域相同的維度。 |
| `dimension-not-reachable` | 錯誤 | 維度從指標的粒度到不了（路徑表沒有路徑）；列表查詢的欄位或篩選從列表的實體到不了時也是。`has` 也會發這個錯誤：父實體從指標的粒度到不了（或有多條路徑），或內層條件的維度從子實體到不了。查詢篩選的維度到不了、但有實體 C 經唯一路徑到得了指標的粒度且維度從 C 到得了時，hint 附上 `has` 的改寫。 | 可搭配這個維度的指標，或這個指標可用的維度；篩選的維度到不了時另附 has 的改寫；has 的父實體到不了時列出可用的父實體。 |
| `duplicate-object` | 錯誤 | save_object 的 id 已經有物件，而且沒有指定 replace。 | 無。 |
| `execution-error` | 錯誤 | 資料庫錯誤或逾時。 | 查詢 id（SQL 錯誤代表編譯器有 bug）。 |
| `field-not-public` | 錯誤 | 篩選、列表的欄位（`實體.欄位`），或自訂的計算維度（define 或 save_object）引用了實體沒有公開的欄位（實體的 :fields 沒有宣告，或欄位不存在）。 | 有同名的維度時先指出它；接著列出該實體公開的欄位，或說明這個實體沒有公開欄位。 |
| `has-no-path` | 錯誤 | `has` 的子實體到不了父實體（路徑表沒有路徑），或有多條路徑（無法決定採用哪一條）；列表的欄位（實體 id）從列表的實體到不了或有多條路徑；`in-table`／`not-in-table` 左邊的實體從查詢的基底（指標的實體）到不了或有多條路徑；變體指標的 `count` 實體、分組維度（base 是指標）的 `per` 實體到不了或有多條路徑時也用這個錯誤。 | 經唯一路徑到得了父實體的實體。 |
| `invalid-patch` | 錯誤 | patch 的路徑或運算不合法。 | 不合法之處。 |
| `invalid-time-range` | 錯誤 | 絕對範圍 from >= to，或日期格式錯誤。 | 格式與左閉右開的說明。 |
| `limit-exceeded` | 錯誤 | limit 超過工作區設定的上限。 | 上限。 |
| `list-rows-hidden` | 錯誤 | get_query 對列表查詢的結果或列表存成的工作表帶了讀列參數（offset、limit、sort、where、columns、full-precision）。 | 列表的明細不給 agent，以及替代做法。 |
| `metric-filter-not-selected` | 錯誤 | 指標篩選用到的指標不在 metrics 中。 | 把指標加進 metrics。 |
| `mixed-filter-group` | 錯誤 | or／not 群組內混用維度篩選與指標篩選。 | 拆成兩個篩選。 |
| `no-chart` | 錯誤 | write_conclusion 的圖表引用：結果沒有適用的圖（例如只有 1 列），或指定的 kind、metric 不適用。 | 可用的 kind（candidates）；沒有時建議改用表格。 |
| `no-summary-value` | 錯誤 | write_conclusion 的摘要數字引用（total、min、max、distinct、p25、median、p75）：這個欄位的摘要沒有這個數字（例如比率沒有合計、寫了 top 或 limit 的結果沒有合計）；或 row-count 加選列的引用，查詢結果被截斷、寫了 limit（筆數會少算）。 | 為什麼沒有，以及替代做法。 |
| `not-implemented` | 錯誤 | IR 用到尚未實作的功能：`has` 的內層再放 `has`、`has` 的父實體是多欄主鍵、列表的實體或鍵欄是多欄主鍵；由指標衍生的分組或指標值維度（base 是指標）的 base 是衍生指標、per 是多欄主鍵、指標的條件含 has 或再用衍生分組。 | 替代作法。 |
| `number-not-groupable` | 錯誤 | 數字的計算屬性（:type :number）、公開欄位或指標值維度（分組維度的 base 是指標、沒寫 groups）直接放進 dimensions（連續值分組沒有意義）。 | 用分組維度切成區間後再分組；指標值維度另提示加 groups、篩選或當列表的欄。 |
| `object-cycle` | 錯誤 | 自訂物件之間循環引用。 | 無。 |
| `object-depth-exceeded` | 錯誤 | 自訂物件之間的引用深度超過 3 層。 | 無。 |
| `object-in-use` | 錯誤 | delete_object 要刪除的物件仍被其他物件引用。 | 引用者的 id。 |
| `object-invalid` | 錯誤 | 自訂物件的定義本身不合法（結構不符、引用的正式指標或維度不存在、日期不存在…）。 | 不合法之處的修正方式或相近的 id。 |
| `object-kind-mismatch` | 錯誤 | 自訂物件的種類不符合使用的位置（例如把具名篩選放進 metrics）。 | 這個位置需要的種類。 |
| `object-missing-data` | 錯誤 | 引用的工作表資料不在了（工作區的資料表遺失，啟動時標成 missing-data）。 | 無。 |
| `object-not-computable` | 錯誤 | 自訂物件不能用來計算（變體指標的基底是衍生指標、本階段尚未支援的種類…）。 | 替代作法。 |
| `object-other-session` | 錯誤 | delete_object 或 save_object（取代既有 id）要動的項目是其他對話建立的（計畫的取代除外）。 | 建立的對話 id 在 message。 |
| `query-rerun-failed` | 錯誤 | write_conclusion 讀不到引用的查詢結果（失敗的查詢，或結果表已清除）。 | 重新執行查詢再引用新的 id。 |
| `redundant-definition` | 錯誤 | 自訂定義與正式定義完全相同（沒有任何條件的變體、只是一個正式指標的衍生指標、運算式或條件正規化後與某個正式指標相同）。 | 應直接使用的正式指標。 |
| `ref-not-one-row` | 錯誤 | write_conclusion 的數字引用依維度值選出 0 列或多於 1 列（結果有多列卻沒有指定維度值）。 | 實際的值，或還要指定的維度。 |
| `ref-syntax` | 錯誤 | write_conclusion 的數字、表格或圖表引用寫法錯誤、未知的選項，或超過上限（引用 100 個、表格 5 個、圖 3 張）。 | 正確的寫法。 |
| `schema` | 錯誤 | IR 結構不符 schema（欄位缺漏、多餘、型別錯誤、指標或維度重複）。 | Malli 的人類可讀說明。 |
| `set-not-allowed` | 錯誤 | 維度不允許以工作表的值當集合（時間維度，或模型宣告 :sets? false，或省略 :sets? 而且沒有開 :index-values?）。 | 替代作法。 |
| `source-truncated` | 錯誤 | save_object 要存成工作表的來源結果被截斷（超過 :store-max-rows，只存了前幾列）。 | 無。 |
| `table-column-mismatch` | 錯誤 | 工作表的欄位不能用在這個維度：不是維度欄，或值域（實體與欄位）與維度不同，或維度是分組維度。 | 改用的欄位或作法。 |
| `term-shadows-official` | 錯誤 | 個人物件的名稱（label 或同義詞）與正式概念的名稱或同義詞相同。 | 公司定義與應改用的正式概念。 |
| `time-dimension-conflict` | 錯誤 | dimensions 中的「時間維度/粒度」與指標實際使用的時間維度不同。 | 改用 time/<粒度> 或在 time 指定 dimension。 |
| `time-dimension-required` | 錯誤 | 需要時間（期間或時間分組），但指標沒有預設時間維度，IR 也沒有指定（列表查詢寫了 time.range，但列表的實體沒有預設時間維度、也沒有指定 dimension）；或 has 帶了 time，但子實體沒有預設時間維度、time 也沒有指定 dimension。 | 指定 time.dimension。 |
| `time-grain-required` | 錯誤 | 時間維度出現在 dimensions，但沒有帶粒度。 | 可用的粒度。 |
| `time-grain-with-compare` | 錯誤 | 比較模式下依時間維度分組。 | 去掉 compare 看趨勢，或分兩次查詢。 |
| `time-in-filters` | 錯誤 | 時間維度出現在 filters。 | 改用 :time。 |
| `type-mismatch` | 錯誤 | 篩選的值與欄位型別不符。 | 欄位型別。 |
| `unknown-base` | 錯誤 | patch 的 base 查詢不存在。 | 無。 |
| `unknown-column` | 錯誤 | write_conclusion 引用的欄位不在結果中，或選列用的不是結果的維度欄。 | 結果的欄位 id（candidates）。 |
| `unknown-concept` | 錯誤 | write_conclusion 的 concept-ids 中有不存在的概念。 | 無。 |
| `unknown-dimension` | 錯誤 | 維度 id 不存在，或時間維度的粒度不在該維度的 :grains 內。 | 相近的維度 id，或時間維度可用的粒度；列表的欄位另列可當鍵欄的實體。 |
| `unknown-entity` | 錯誤 | `has` 的父實體或子實體、變體指標的 `count`、列表的 `entity` 或欄位的實體不是模型的實體 id。 | 相近的實體 id。 |
| `unknown-metric` | 錯誤 | 指標 id 不存在於模型。 | 相近的指標 id（依 id、標籤、同義詞的字串相似度，最多 5 個）。 |
| `unknown-object` | 錯誤 | 引用的自訂物件（$ 開頭）不存在：不在這次查詢的 define，也不在已存的物件中。 | 相近的自訂物件 id（只列 define 與已存的物件）。 |
| `unknown-query` | 錯誤 | write_conclusion 引用的查詢或工作表不存在，或 query-ids 中有不存在的查詢；圖表引用了工作表。 | query-id 從工具輸出複製。 |
| `unknown-sort-key` | 錯誤 | 排序鍵不是輸出欄位（列表查詢的輸出欄位是鍵欄與 columns 的欄位）。 | 目前可用的輸出欄位。 |
| `unknown-table-column` | 錯誤 | in-table／not-in-table 指定的欄位不在工作表中。 | 工作表的維度欄。 |
| `default-time-applied` | 警告 | IR 沒有 time，套用模型的預設範圍。 | 無。 |
| `empty-table` | 警告 | 工作表沒有任何列（列數為 0），或手動值的工作表剔除空值後沒有值。 | 無。 |
| `immature-period` | 警告 | 查詢期間（本期或基準期，`:all` 視為到今天為止）包含指標尚未確定的日期（指標的 :matures-after-days，SPEC 3.5）。 | 無。 |
| `limit-cuts-ties` | 警告 | limit 切在排序鍵的並列處：第 limit 列與第 limit+1 列的排序值相同，並列的列被截掉了（執行後才知道，放在 run_query 的 warnings）。 | 改用 top。 |
| `local-shadows-saved` | 警告 | define 的 id 與已存的同名物件相同，本次查詢使用 define 的版本。 | 無。 |
| `object-deps-changed` | 警告 | 自訂物件建立後，它依賴的正式指標或維度的定義改版了。 | 無。 |
| `outside-data-range` | 警告 | 本期或比較期間有日期在時間維度的資料範圍（值索引的 :time-ranges，SPEC 6.4）之外（只算到昨天），或整期在今天之後（還沒有資料），或比較模式下一期被今天截斷而兩期到今天為止的天數不同。只是提醒，查詢照常執行。 | 無。 |
| `overlapping-groups` | 警告 | 分組維度的兩個群組有重疊的值（in 有交集、between 區間重疊，或 in 的值落在 between 區間內）。含 in-table 的群組無法判斷，不檢查。 | 無。 |
| `overlapping-periods` | 警告 | 明確指定的比較期間與本期重疊。 | 無。 |
| `plan-output-missing` | 警告 | 計畫的某一步標成 done，但它的 :produces 項目在工作記憶中不存在（計畫照樣寫入）。 | 無。 |
| `prefer-time-compare` | 警告 | 明確指定的比較期間剛好等於 previous-period 或 same-period-last-year 會算出的期間。 | 應使用的 compare 模式。 |
| `set-null-excluded` | 警告 | 工作表的欄位含空值（NULL），或手動值含 null；空值不進集合。 | 無。 |
| `unequal-period-length` | 警告 | 明確指定的比較期間與本期長度不同，而且不是月數相同的完整月份（完整月份、季、年的天數不同視為可比較）。 | 無。 |
| `unknown-value` | 警告 | 篩選的值不在維度的已知值中（維度有 :values 時檢查；維度有 :index-values? 時 :values 只是部分清單，改以值索引檢查，值索引不存在或維度沒有建索引時不檢查）。 | 相近的已知值；沒有相近的值而已知值不超過 20 個時列出全部。 |
