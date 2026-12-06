# Claude（MCP）でつなぐ

1. アプリの「設定 → エージェントキー → 鍵を作る」で読み書きの鍵を作る（名前の例：「読み取り（Claude）」）。
2. MCP サーバーとして足す。Claude Code なら：

```bash
claude mcp add --transport http receipts-bag https://asia-northeast1-receipts-bag-family.cloudfunctions.net/api/mcp --header "Authorization: Bearer rb_…"
```

3. 手順書 [skills/receipt-reading.md](../skills/receipt-reading.md) を読ませて、処理を頼む。

ツールは `list_receipts`・`get_receipt`・`add_annotation`・`set_pending`。決まりは [api.md](../api.md)。
