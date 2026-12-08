# Claude（MCP）でつなぐ

1. 書き込み権限のある鍵を作る。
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

3. 手順書 [skills/receipt-reading.md](../skills/receipt-reading.md) を読ませて、処理を頼む（Claude Code なら `@skills/receipt-reading.md`、Desktop ならプロジェクトの指示に貼る）。買い物を取り込むときは、手順書 [skills/purchase-import.md](../skills/purchase-import.md) も同じように読ませる。

ツールは `list_receipts`・`get_receipt`・`add_annotation`・`set_pending`・`search_records`・`record_totals`・`list_records`・`get_family`・`get_purchase`・`submit_purchases`・`add_purchase_annotation`。決まりは [api.md](../api.md)。
