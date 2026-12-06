# コネクター：処理側のエージェントに鍵を登録する

鍵は手順書や Space に書き込まない。エージェントのコネクター（接続の設定）にだけ登録する。

## 鍵を作る

アプリの「設定 → エージェントキー → 鍵を作る」。

- 名前：注釈を書いた人として残る。用途がわかる名前にする（例：「読み取り（Muse）」）。
- 「見るだけ」はオフ（読み書きの鍵）。

鍵（`rb_…`）は作ったときに 1 回だけ見られる。なくしたら、取り消して作り直す。

## つなぎ方

入口：`https://asia-northeast1-receipts-bag-family.cloudfunctions.net/api`。どちらも `Authorization: Bearer rb_…` を付ける。

| つなぎ方 | 向いているもの | 設定 |
|---|---|---|
| MCP | MCP を話せるエージェント（Claude など） | URL `…/api/mcp`、ヘッダー `Authorization: Bearer rb_…` |
| REST（OpenAPI） | OpenAPI の定義を読み込めるエージェント（ChatGPT の GPT など） | 定義は [openapi.yaml](openapi.yaml)。認証はベアラー |

## 手順書が使う呼び出し

| すること | REST | MCP のツール |
|---|---|---|
| 待ちを探す | `GET /v1/receipts?pending=extraction` | `list_receipts`（`pending`） |
| 1 件と注釈を見る | `GET /v1/receipts/{id}` | `get_receipt` |
| 画像を見る | `GET /v1/receipts/{id}/image`（GPT は `?format=openai`） | `get_receipt`（画像も返す） |
| 注釈を書く | `POST /v1/receipts/{id}/annotations` | `add_annotation` |
| 待ちを直す | `POST /v1/receipts/{id}/pending` | `set_pending` |
| 家族の設定（`pipeline`） | `GET /v1/family` | — |

失敗の返事（`{ ok: false, error }`）の `error` は、直し方まで書いてある。読んで直し、送り直す。
