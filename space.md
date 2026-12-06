# Space の雛形：見るだけの鍵で API を読む

**追加テンプレート（任意）**。見るだけならアプリで足りる。月ごとの合計や推移を画面でいつも眺めたい、アプリを持っていない人に見せたい、というときに使う。

Space は、見る人のための表示。レシートBOX の API を直接読む。データを写して持たないので、処理の結果がそのまま見える。

**API は Space のサーバー側から呼ぶ**。見る人のブラウザーは Space のサーバーとだけ話し、レシートBOX の API は Space のサーバーが呼ぶ。API はブラウザーからの呼び出しを許していない（CORS がない）ので、ブラウザーから直接呼ぶ形で組むと止まる。鍵もブラウザーに出さずに済む。

## 鍵

- アプリの「設定 → エージェントキー → 鍵を作る」で「見るだけ」をオンにして作る（名前の例：「表示（Space）」）。
- 鍵は Space のサーバー側の設定に 1 回だけ入れる。画面・ファイル・ブラウザーで動くコードには書かない。
- 見るだけの鍵は、読む呼び出し（GET）しか通らない。注釈を書く・待ちを直す・レシートを上げると 403 になる。
- なくしたら、アプリで取り消して作り直す。

## 読むもの

入口：`https://asia-northeast1-receipts-bag-family.cloudfunctions.net/api`。ヘッダーは `Authorization: Bearer rb_…`。

| 出すもの | 呼び出し |
|---|---|
| レシートの一覧（新しい順） | `GET /v1/receipts?limit=50`。続きは `nextCursor` を `cursor` に |
| 1 件の中身と注釈の履歴 | `GET /v1/receipts/{id}` |
| 画像 | `GET /v1/receipts/{id}/image`（JPEG） |
| メンバー | `GET /v1/family` |

## 一覧の 1 行

| 出すもの | どこから |
|---|---|
| 店名 | `latest.extraction.body.store`（なければ「読み取り待ち」） |
| 日付・時刻 | `latest.extraction.body.date`・`time`（なければ `capturedAt`） |
| 金額 | `latest.extraction.body.total` |
| 撮った人 | `createdBy.name` |
| 状態 | 下の表 |

| 状態 | 条件 |
|---|---|
| 読み取り待ち | `pending` に `extraction` |
| 確認待ち | `pending` に `review`（理由は `reviewReasons`） |
| 照合済み・家計簿になし・候補が複数・照合しない | `latest.ledger_match.body.status` が `matched`・`unmatched`・`ambiguous`・`skipped` |
| 照合待ち（照合する家族だけ） | 読み取り済みで `latest.ledger_match` がない。または `latest.ledger_match.body.basedOn` が `latest.extraction.id` と違う |
| 重複かも | `latest.extraction.body.duplicateOf` がある |

## 月ごとの合計（あると便利）

`latest.extraction.body.date` の月ごとに `total` を足す。`notReceipt: true` と `duplicateOf` があるものは除く。`deleted: true` は一覧に出てこない（`?deleted=true` を付けたときだけ出る）。

## 気をつけること

- 一覧は 1 回 100 件まで。全部を出すときは `nextCursor` をたどる。
- 画像は大きい（1 枚 1MB ほど）。一覧では出さず、開いたときだけ読む。
- 書く操作はしない（見るだけの鍵では通らない）。
- ブラウザーから API を直接呼ばない（CORS で止まる。鍵も見えてしまう）。サーバー側で呼んで、結果だけをブラウザーに渡す。
