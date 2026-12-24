# Mentat 試用說明

Mentat 是給資料分析 agent 用的工具：agent 透過 MCP 查詢資料，Mentat 依公司的領域知識（指標定義、用語、注意事項）產生並執行查詢。這次試用的資料是**虛構的社區團購公司**，「今天」固定為 2026-11-23。

| 目錄 | 用途 |
|---|---|
| `workspace/` | 示範工作區：資料與領域模型都已備妥，直接開始問（第 1–4 節） |
| `starter/` | 空白工作區：放自己的資料與業務文件，由 agent 建立領域模型後再分析（第 5 節） |

## 需要

- Docker（Docker Desktop、OrbStack 或其他相容工具）
- Claude Code

## 1. 載入映像（只要一次）

依電腦的架構選一個檔案（macOS／Linux 執行 `uname -m` 查看）：

| 電腦 | 檔案 |
|---|---|
| Apple Silicon Mac（`arm64`） | `mentat-trial-arm64.tar.gz` |
| Intel Mac、Windows、一般 Linux（`x86_64`） | `mentat-trial-amd64.tar.gz` |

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

Windows（PowerShell）：

```powershell
cd workspace
docker run --rm --name mentat -p 127.0.0.1:7791:7791 -v "${PWD}:/workspace" mentat:trial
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
4. 在 `my-analysis` 開 Claude Code，請 agent 建立模型，例如：「依 data 和 knowledge 建立領域模型」。agent 會照 `CLAUDE.md` 與 `modeling/` 的指引撰寫 `model/`、執行檢查、啟動 Mentat。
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
