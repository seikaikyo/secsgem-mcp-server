# secsgem-mcp-server

把 go-factory-io 的 REST API 包成 MCP 伺服器，讓 Claude Code 用 SECS/GEM 工具查設備狀態、調參數、管 carrier 與 process job。公開 repo，MIT 授權。

## 結構

| 檔案 | 內容 |
| --- | --- |
| `server.py` | 全部程式：FastMCP 實例、10 個 `@mcp.tool()`、`_get` `_put` `_post` 三個 httpx 呼叫，以 stdio 執行 |
| `pyproject.toml` | 相依釘死版本（fastmcp、httpx），入口 `secsgem-mcp = "server:main"` |
| `.mcp.json` | Claude Code 的 MCP 設定範例 |

## 設定

- `SECSGEM_API_URL`：go-factory-io 位址，預設 `http://localhost:8080`。
- `SECSGEM_API_TOKEN`：go-factory-io 的 bearer token。讀取 token 只能用監控類工具，寫入 token 全部可用；沒設就不送 Authorization，只對本機關掉授權的實例有用。

## 相依

版本一律釘死。範圍寫法會被相依掃描列為 unresolved，等於沒掃；沒有上界時新環境會拿到不相容的主版本。升 fastmcp 前後用 in-memory `fastmcp.Client(server.mcp)` 列工具，比對 10 個工具的名稱、參數與必填欄位一致才推。
