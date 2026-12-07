# 例：Space から読む（見るだけの鍵）

見るだけの鍵で API を読み、レシートを一覧にする例。

## 鍵と呼び方

- 見るだけの鍵を作る。GET だけ通り、書く呼び出しは 403。
- 前に書かれた読み取りは、今の決まりに合っていないことがある（項目がない・型が違う）。表示が止まらないように読む。
- API は Space のサーバー側から呼ぶ（ブラウザーからは呼べない）。鍵はサーバー側の設定に置き、ブラウザーで動くコードには書かない。

## 読むもの

| 出すもの | 呼び出し |
|---|---|
| 一覧（新しい順） | `GET /v1/receipts?limit=50`。続きは `nextCursor` を `cursor` に |
| 1 件の中身と注釈 | `GET /v1/receipts/{id}` |
| 画像 | `GET /v1/receipts/{id}/image`（JPEG） |
| 品目で探す | `GET /v1/search?q=…`（言い換えは `q` を並べる） |
| 月ごとの合計 | `GET /v1/totals?groupBy=month`（`from`・`to` で期間） |

## 一覧の 1 行

| 出すもの | どこから |
|---|---|
| 店名 | `latest.shop.body.name`（メンバーが選んだ店）、なければ `latest.extraction.body.store`（どちらもなければ「読み取り待ち」） |
| 日付・時刻 | `latest.extraction.body.date`・`time`（なければ `capturedAt`） |
| 金額 | `latest.extraction.body.total` |
| 撮った人 | `createdBy.name` |
| 読み取り待ち | `pending` に `extraction` |
| 確認待ち | `pending` に `review`（理由は `reviewReasons`） |
| 重複かも | `latest.extraction.body.duplicateOf` がある |

## 月ごとの合計

`GET /v1/totals?groupBy=month` の `months`。レシートと買い物（ネットの注文など）を足し、返金を引いたもの。レシートだけなら `&source=receipt`。消したもの・`notReceipt: true`・取り消した買い物・重なり（`duplicateOf` など）は入っていない。`unknown` は合計が読めていないレシート、`unread` はまだ読んでいないレシートの数（どちらも足した額には入らない）。

## 気をつけること

- 一覧は 1 回 100 件まで。全部を出すときは `nextCursor` をたどる。
- 画像は大きい（大きさは `image.bytes`）。一覧では読まず、開いたときだけ読む。
