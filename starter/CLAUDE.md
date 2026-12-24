# Mentat 工作區：用自己的資料分析

Mentat 是查資料的工具：你透過 MCP server `mentat` 的工具查詢，Mentat 依這個目錄的**領域模型**（`model/`）把問題轉成查詢並執行。工作分兩個階段。

## 階段一：建立領域模型

使用者把資料放進 `data/`、業務文件放進 `knowledge/` 之後，請你建立模型：

1. 讀 `modeling/model-authoring.md`（寫法與檢查清單）；需要完整定義時查 `modeling/spec-domain-model.md`。`modeling/example/` 是最小的完整範例。
2. 看資料：CSV 直接讀前幾十列；DuckDB 檔用 Python 的 `duckdb` 套件或 duckdb CLI 查表結構與抽樣。看每個欄位的意思、值的分布、空值與日期範圍。
3. 讀 `knowledge/` 的文件。定義不清楚、文件與資料對不上時，**問使用者**，不要猜。
4. 設定 `mentat.edn` 的 `:warehouse`（CSV 或 DuckDB 檔，檔案內有說明），撰寫 `model/` 的 02–05 檔案。模型至少要有一個實體。
5. 檢查：先停止 Mentat，再執行 check，修到 0 個錯誤，警告逐一看過：

   ```bash
   docker stop mentat
   docker run --rm -v "$PWD":/workspace --user "$(id -u):$(id -g)" mentat:trial check
   ```

6. 啟動 Mentat（在背景執行）：

   ```bash
   docker run -d --rm --name mentat -p 127.0.0.1:7791:7791 -v "$PWD":/workspace --user "$(id -u):$(id -g)" mentat:trial
   docker logs mentat
   ```

   看到「網頁服務」那一行就是好了；模型有錯時會啟動失敗，錯誤在 `docker logs mentat`（容器加了 `--rm`，失敗後要立刻看，或先拿掉 `--rm`）。
7. 請使用者在 Claude Code 執行 `/mcp` 重新連線 `mentat`（Mentat 每次重新啟動，連線都要重連）。用 `model_overview`、`search_concepts` 確認模型載入了，再挑一兩個問題試查，數字和自己用 SQL 算的對照。

把做不到或沒把握的地方（知識無法表達、定義不清楚）寫在模型檔頭的註解，並告訴使用者。

## 階段二：分析

模型確認後，回答使用者的業務問題：

- **一律透過 `mentat` 工具取得資料**（`search_concepts`、`run_query`、`write_conclusion` 等），**不要直接讀 `data/` 或用 SQL 回答**；這樣答案才會照模型裡的定義與注意事項。
- 開始分析前先讀 skill `mentat-dsl`（工具與查詢的寫法）與 `mentat-analysis`（分析方法），照著做。
- 回答的數字要來自查詢結果；查不到或工具做不到時直接說明，不要推測數字。
- 發現模型缺了某個定義或寫錯時，告訴使用者，經同意後回到階段一修改模型（改完要 check、重新啟動、`/mcp` 重連）。

## 記錄回饋

遇到工具錯誤而你認為查詢應該成立、看不懂錯誤訊息、模型寫不出某個知識、或想做但工具做不到的事，在 `回饋.md` 追加一段：

```markdown
## <日期時間>：<一句話摘要>

- 情況：<在做什麼、使用者的問題>
- 發生了什麼：<呼叫的工具、得到的回應或錯誤>
- 期望：<你原本期望怎麼做>
```
