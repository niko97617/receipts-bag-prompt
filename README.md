# レシートBOX 連携キット

レシートBOX の API の使い方と、連携先ごとのつなぎ方。

## API

| ファイル | 中身 |
|---|---|
| [api.md](api.md) | API の決まり（REST・MCP・注釈の形） |
| [openapi.yaml](openapi.yaml) | REST の定義（OpenAPI） |

## 手順書

エージェントに読ませる、API を使った処理の手順。

| ファイル | 中身 |
|---|---|
| [skills/receipt-reading.md](skills/receipt-reading.md) | 読み取り：レシートを読み、`extraction` を書く。確認待ちを見直す |
| [skills/ledger-matching.md](skills/ledger-matching.md) | 家計簿との照合（型）：家計簿の取引を日付と金額で探し、`ledger_match` を書く |
| [skills/ledger-moneyforward.md](skills/ledger-moneyforward.md) | 照合のマネーフォワード ME 用の実装 |

## 連携先

| ファイル | 中身 |
|---|---|
| [integrations/muse.md](integrations/muse.md) | Muse（Meta）：鍵の登録・処理用チャット・ふだんの頼み方 |
| [integrations/chatgpt.md](integrations/chatgpt.md) | ChatGPT：GPT の Actions でつなぐ |
| [integrations/claude.md](integrations/claude.md) | Claude：MCP でつなぐ |

決まりの正は [api.md](api.md)。手順書・連携先の書き方と食い違ったら api.md に合わせる。
