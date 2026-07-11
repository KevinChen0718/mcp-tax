# Changelog

## 0.1.0 — 2026-07-11

首發版。誕生於 [100 天 Vibe Coding 馬拉松](https://github.com/KevinChen0718/100-days-vibe-coding) Day 7，因為想獨立安裝（`npx mcp-tax`）而分家成獨立 repo。

- 自動掃描 Claude Code（`~/.claude.json`、`./.mcp.json`）與 Claude Desktop（`claude_desktop_config.json`）的 MCP 設定，同名 server 去重
- 對每台 stdio MCP server 做真實 JSON-RPC 握手（initialize → tools/list，含分頁）
- 估算 tool schema 吃掉的 context token（字元數 ÷ 4，標示 ±20% 估算值）
- 終端機表格＋可截圖的 HTML「稅單」（腦容量稅率、每聊 100 句先繳多少、頭號稅務大戶）
- `--config` / `--context` / `--price` / `--timeout` / `--out` 參數
- 連不上的 server 標明原因（含 stderr），不靜默跳過；逾時整組 process group 一起收掉，不留孤兒行程
- 4 條零依賴回歸測試（mock MCP server 含分頁、壞 server、逾時保留 stderr）

已知限制：只支援 stdio 型 server（HTTP／SSE 型會列出但不計入）；token 為估算非精準 tokenizer。
