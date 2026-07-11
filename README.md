# mcp-tax

> **Your MCP servers are taxing every message you send. Get the receipt.**
> 你裝的每個 MCP 工具，AI 每一句話都要先重讀一遍它的說明書——這張稅單，算給你看。

```bash
npx mcp-tax
```

One command. One receipt. Zero dependencies.

![mcp-tax receipt demo](docs/tax-receipt-demo.png)

*示範稅單：5 個常見的公開 MCP server（playwright／filesystem／memory／everything／sequential-thinking），61 個工具、9,244 tokens——AI 還沒聽你說半句話，4.62% 的腦容量就先繳出去了。*

## The idea / 核心概念

Every MCP tool you install ships an instruction manual (its tool schema). Your AI has to re-read **all** of them on **every single message** — before it even starts working on your question. Manuals aren't free: they eat your context window and, on API pricing, your money.

`mcp-tax` scans your MCP configs, talks to every server for real (actual JSON-RPC handshake, not guesswork), and turns the invisible cost into a bill:

```text
MCP Token Tax 稅單（估算值，約 ±20%）

server           | 工具數 | 估算 token | 佔 context % | 狀態
-----------------+-----+----------+-------------+------
playwright       | 24  | 3,975    | 1.99%       | OK
firecrawl 頭號稅務大戶 | 26  | 16,728   | 8.36%       | OK
總計               | 50  | 20,703   | 10.35%      | 估算值

每 100 則訊息 ≈ $6.21 USD
```

…plus a shareable HTML **tax receipt**（`tax-receipt.html`）: your brain-capacity tax rate in big type, an itemized list of who's charging you, and the single most expensive manual you own.

## Quick start

```bash
# Scan automatically (Claude Code + Claude Desktop configs)
npx mcp-tax

# Or point it at a specific config
npx mcp-tax --config ./.mcp.json
```

Auto-scan order (merged, first occurrence wins for duplicate names):

1. `./.mcp.json`
2. `~/.claude.json` (top-level `mcpServers` + every project's `mcpServers`)
3. `~/Library/Application Support/Claude/claude_desktop_config.json`

## Options / 參數

| 參數 | 預設 | 說明 |
|---|---:|---|
| `--config <path>` | 自動掃描 | 指定 MCP 設定檔 |
| `--context <tokens>` | `200000` | AI 腦容量上限（context window） |
| `--price <usd>` | `3` | 換算金額用的 API 輸入價，USD／百萬 token |
| `--timeout <秒>` | `15` | 單一 server 等多久算連不上 |
| `--out <path>` | `tax-receipt.html` | HTML 稅單輸出位置 |

## How the math works / 錢怎麼算的

- 每個工具取 `JSON.stringify({ name, description, inputSchema })` 的字元數 ÷ 4、無條件進位——是粗估不是 tokenizer，所以到處都標「估算值（約 ±20%）」。
- 金額＝總 token × 100 則訊息 × 價格假設（預設 API 輸入每百萬 token $3 美元），假設直接印在稅單上。
- 如果你是訂閱制（Claude Pro／Max 那種），不會真的按 token 扣錢——金額是「換算成 API 會花多少」的參考值，但被吃掉的腦容量是真的。

## Honest limits / 誠實限制

- v0.1 只支援 stdio 型 MCP server；HTTP／SSE 型會列出來，標「未計入」。
- 只算 tool schema，不算 server 回傳內容、系統 prompt 或對話歷史。
- `npx` 型 server 第一次啟動要從 registry 下載、或你對 registry.npmjs.org 的網路較慢時，可能需要 `--timeout 60` 拉長等待。
- 連不上的 server 會標明原因（含它的 stderr），不會靜默跳過。
- 執行本工具＝會實際啟動你設定檔裡的 `command`，請只掃你信任的設定檔。
- 本工具自己不發任何網路請求、不裝任何套件、不回傳任何資料。

## 繳太多怎麼辦 / Paying too much?

看完稅單發現稅率嚇人？四招減稅，由快到慢：

1. **退租沒在用的。** MCP 是「常駐」稅：不管這則訊息有沒有用到它，AI 都要重讀一遍它的說明書。一個月沒碰過的 server 直接從設定拆掉，要用再裝回來，立刻減稅。
2. **分專案裝，不要全域裝。** Claude Code 支援專案層的 `.mcp.json`——爬蟲用的 server 只放在爬蟲專案的資料夾，寫文件的專案不必背著它。最有感的一招。
3. **同類服務挑輕的。** 同樣功能不同家，說明書重量可以差好幾倍（看看上面 demo：sequential-thinking 一個工具 996 tokens，比 memory 全家 9 個工具還重）。裝之前先跑一次 `npx mcp-tax` 比價。
4. **改用「按需載入」的形態。** 很多事不必用 MCP：CLI 工具和 skill 是用到才載入、不佔常駐空間。部分 client（如新版 Claude Code）已有工具延遲載入可以緩解，但不是每個 client 都有——稅單上的數字就是你最壞情況的底。

## Test

```bash
npm test   # 4 zero-dependency regression tests (mock MCP server incl. pagination, broken server, timeout with stderr)
```

## Born on Day 7 / 出身

這支工具誕生於 [100 天 Vibe Coding 馬拉松](https://github.com/KevinChen0718/100-days-vibe-coding) 的第 7 天——一個非軟體工程師（半導體實驗室工程師）每天用 AI 做一個小專案的公開紀錄。分家成獨立 repo 是為了讓你可以 `npx mcp-tax` 一行安裝。

## License

MIT © [Kevin Chen](https://github.com/KevinChen0718)
