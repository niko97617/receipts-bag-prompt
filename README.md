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
| [skills/purchase-import.md](skills/purchase-import.md) | 買い物の取り込み：注文確認のメール・明細の行を読んで記録し、重なりに印を付ける |

## 連携先

| ファイル | 中身 |
|---|---|
| [integrations/muse.md](integrations/muse.md) | Muse（Meta）：鍵の登録・処理用チャット・ふだんの頼み方 |
| [integrations/chatgpt.md](integrations/chatgpt.md) | ChatGPT：GPT の Actions でつなぐ |
| [integrations/claude.md](integrations/claude.md) | Claude：MCP でつなぐ |

## 例

| ファイル | 中身 |
|---|---|
| [examples/space.md](examples/space.md) | Space から見るだけの鍵で読み、レシートを一覧にする |

決まりの正は [api.md](api.md)。手順書・連携先の書き方と食い違ったら api.md に合わせる。
