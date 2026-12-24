# Mentat 試用說明

Mentat 是給資料分析 agent 用的工具：agent 透過 MCP 查詢資料，Mentat 依公司的領域知識（指標定義、用語、注意事項）產生並執行查詢。這次試用的資料是**虛構的社區團購公司**，「今天」固定為 2026-11-23。

| 目錄 | 用途 |
|---|---|
| `workspace/` | 示範工作區：資料與領域模型都已備妥，直接開始問（第 1–4 節） |
| `starter/` | 空白工作區：放自己的資料與業務文件，由 agent 建立領域模型後再分析（第 5 節） |
| `Mentat介紹.md` | Mentat 是什麼、為什麼這樣設計、和使用者怎麼協作、目前的成果與限制 |

## 這一版（2026-12-09）

和 2026-12-08 的版本相比：

- **原始資料不進 agent**：agent 只看得到摘要與分組後的數字，逐筆的明細（例如「上個月金額超過 3,000 元的訂單」的每一張）由 Mentat 直接給你看，不經過 agent。所以 **Claude Code 的對話中，逐筆列表的表格只會顯示一行標題**「［表：…（共 N 列，完整內容見網頁）］」，完整的表請在網頁（<http://localhost:7791>）的結論卡點開查看。分組後的表格照舊顯示在對話中。
- **「各幾筆」寫成引用**：「主要集中在哪一類、各幾筆」的筆數也由 Mentat 代入，在網頁的結論卡點數字可以追到來源。
- **建模的檢查**：`starter/` 建模時，看起來像自由文字（備註、描述）的欄位會收到警告，建議不要公開給 agent。
- 新增 `Mentat介紹.md`；skill 一併更新（`workspace/.claude/skills/`、`starter/.claude/skills/`）。之前的紀錄可以沿用；換版時先停掉舊的 Mentat，再載入新映像。

<details>
<summary>2026-12-08 版的變更</summary>

- 逐筆列表可以附上每一筆的數字（例如「上一季取貨 3 張以上、這一季還沒取貨的會員」）。
- 圖表：新增熱圖、散佈圖、柏拉圖、直方圖與多指標並排；比較期間的圖以綠色、紅色表示改善或惡化。
- 代碼顯示成中文標籤；篩選的值不存在時明確提示；支援「上半年／下半年」；資料無法支持的概念會直接說明原因。

</details>

## 需要

- Apple Silicon Mac，與 Docker（Docker Desktop、OrbStack 或其他相容工具）
- Claude Code

## 1. 載入映像（每個版本一次）

適用 Apple Silicon Mac（M 系列晶片）：

```sh
docker load -i mentat-trial-arm64.tar.gz
```

載入後映像名稱是 `mentat:trial`。

## 2. 啟動 Mentat

在 `workspace` 目錄執行（這個終端機保持開著）：

```sh
cd workspace
docker run --rm --name mentat -p 127.0.0.1:7791:7791 -v "$PWD":/workspace --user "$(id -u):$(id -g)" mentat:trial
```

看到 `[mentat] 網頁服務：http://0.0.0.0:7791/` 就是好了。用瀏覽器開 <http://localhost:7791> 可以看 agent 的分析歷程。

停止：按 Ctrl-C，或在另一個終端機執行 `docker stop mentat`。再次啟動時，之前的紀錄都還在。

## 3. 開 Claude Code 開始問

另開一個終端機：

```sh
cd workspace
claude
```

第一次會詢問是否使用這個專案的 MCP server `mentat`，選同意。`/mcp` 可以確認已連線。

接著像問公司的資料分析師一樣提問，例如：

- 上個月的認列營收多少？
- 上個月一處的團效
- 平均每張訂單多少錢？上一季和去年同期比
- 今年各月、各溫層的商品銷售額
- 八月各物流站的準點率和棄單率
- 三處 8 月的棄單為什麼變多？
- 新會員的回購率是多少？
- 最近狀況怎樣？

也可以自由發問、追問（「改成跟去年同期比」「只看冷凍」）。這家公司有些用語和常識不同，這是刻意的設計，可以觀察 agent 有沒有照公司的定義回答。

## 4. 回饋

- 覺得答錯、卡住、工具不好用的地方，請 agent 記到 `workspace/回饋.md`（agent 已被告知要這樣做），或自己寫進去。
- 試用結束後，請把 `workspace/回饋.md` 和 `workspace/mentat-data/log/` 目錄（工具呼叫與查詢的紀錄）壓縮後回傳。

## 5. 用自己的資料

`starter/` 是空白的工作區，讓 agent 依你的資料與文件建立領域模型，再開始分析。

1. 複製一份：`cp -R starter my-analysis`（每個分析主題一個目錄）。
2. 放資料到 `my-analysis/data/`：CSV（每個 `<表名>.csv` 一張表，最簡單）或一個 DuckDB 檔。
3. 放業務文件到 `my-analysis/knowledge/`：指標定義、公司用語、欄位說明、計算規則、已知的資料問題。這些就是「領域知識」，寫得越清楚，答案越可靠。
4. 在 `my-analysis` 開 Claude Code，請 agent 建立模型，例如：「依 data 和 knowledge 建立領域模型」。agent 會照 skill `mentat-modeling`：先問你平常會問哪些問題，再撰寫 `model/`、執行檢查、啟動 Mentat，並用工具實際查過才交給你。
5. agent 啟動 Mentat 後，在 Claude Code 執行 `/mcp` 重新連線 `mentat`，就可以開始提問。

注意：

- **建模建議用能力較強的模型**（例如 Sonnet 以上）；分析可以用較小的模型。
- 模型有錯時 Mentat 不會啟動；改了模型或資料都要重新啟動 Mentat，並在 Claude Code 執行 `/mcp` 重新連線。
- agent 建模時會讀資料檔與文件，這些內容會傳給 agent 所用的模型服務；敏感資料請先確認是否可以這樣使用。Mentat 本身只在本機執行，不連網路。
- 資料要先整理成乾淨的表格（欄名一致、日期格式一致）；資料清理工具還在開發中。

## 其他

- 要從頭開始：停止 Mentat 後刪掉 `workspace/mentat-data/` 與 `workspace/memory/`。
- 7791 被占用時，把 `-p 127.0.0.1:7791:7791` 改成例如 `-p 127.0.0.1:7801:7791`，並把 `workspace/.mcp.json` 的網址改成 `7801`。
- Mentat 只對本機開放，不需要網路連線。
