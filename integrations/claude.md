# Claude（MCP）でつなぐ

1. アプリの「設定 → エージェントキー → 鍵を作る」で読み書きの鍵を作る（名前の例：「読み取り（Claude）」）。
2. MCP サーバーとして足す。鍵はヘッダー（`Authorization: Bearer rb_…`）で送る。

   Claude Code：

   ```bash
   claude mcp add --transport http receipts-bag https://asia-northeast1-receipts-bag-family.cloudfunctions.net/api/mcp --header "Authorization: Bearer rb_…"
   ```

   Claude Desktop（`claude_desktop_config.json`。[mcp-remote](https://www.npmjs.com/package/mcp-remote) でヘッダーを付ける）：

   ```json
   {
     "mcpServers": {
       "receipts-bag": {
         "command": "npx",
         "args": ["mcp-remote", "https://asia-northeast1-receipts-bag-family.cloudfunctions.net/api/mcp", "--header", "Authorization: Bearer rb_…"]
       }
     }
   }
   ```

   claude.ai（ウェブ）のカスタムコネクターは、ヘッダーで鍵を送れないので使えない。

3. 手順書 [skills/receipt-reading.md](../skills/receipt-reading.md) を読ませて、処理を頼む（Claude Code なら `@skills/receipt-reading.md`、Desktop ならプロジェクトの指示に貼る）。

ツールは `list_receipts`・`get_receipt`・`add_annotation`・`set_pending`。決まりは [api.md](../api.md)。
