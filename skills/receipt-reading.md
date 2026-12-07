# 手順書：レシートを読み取る

レシートBOX の家族が撮ったレシートを読み、読み取り結果（`extraction`）を注釈として書く。

## 毎回の手順

1. 待ちを探す：`pending=extraction` で一覧を取る（古い順）。続きは `nextCursor` で取る。なければ 3 へ。
   - 書いたあと待ちから外れるのは数秒あと。この回のあいだは、書いたレシートの ID を覚えて飛ばす（一覧を取り直すと、同じレシートがまた出ることがある）。
   - 一覧の件数が少なくても、0 件でも、`nextCursor` があれば続きがある。`null` になるまで取る。
2. 1 件ずつ：
   1. 画像を見る（必ず見てから書く）。
   2. 下の「書き方」に沿って `extraction` を書く。
   3. エラーが返ったら、`error` に書いてある場所を直して送り直す。
3. 確認待ちを見直す：`pending=review` で一覧を取る（2 で書いた読み取りが確認待ちになるのも数秒あと。間に合わなかったものは次の回で拾う）。理由は各レシートの `reviewReasons`。画像と見比べて、次のどちらかを書く。
   - 読み取りが間違っていた：直した `extraction` を書く（サーバーがもう一度確かめる。同じ中身を送り直しても確認待ちは外れない）。
   - 読み取りは合っていた：`review` を書く。`{ "notes": "合っている理由", "basedOn": "<latest.extraction.id>" }`。`basedOn` は、一覧や 1 件で読んだレシートの `latest.extraction.id`（書いたときに返る ID ではない）。
4. 1〜3 が終わったら終わり。何件読んだか、自信がないもの、確認待ちに何をしたかを短く報告する。

## 書き方（`extraction`）

```json
{
  "store": "店名（支店まで）",
  "date": "YYYY-MM-DD",
  "time": "HH:MM",
  "total": 878,
  "tax": { "8": 11, "10": 75 },
  "taxBase": { "8": 149, "10": 829 },
  "payment": { "method": "qr", "label": "PayPay" },
  "loyalty": [{ "program": "dポイント", "earned": 8 }],
  "items": [
    { "name": "明治おいしい牛乳", "genericName": "牛乳", "price": 149, "qty": 1, "unitPrice": 199, "discount": 50, "reducedTax": true },
    { "name": "キュキュット 詰替", "genericName": "洗剤", "price": 829, "qty": 1 }
  ],
  "adjustments": [{ "name": "ポイント利用", "amount": -100 }],
  "confidence": 0.95,
  "duplicateOf": null,
  "notReceipt": false,
  "model": "使ったモデル",
  "notes": "読めなかったところなど"
}
```

- 金額はすべて円の整数。外国のレシートは `currency`（`USD` など）を書き、小数も使える。
- `total` は実際に払った額（値引き・ポイント利用のあと）。
- `items[].price` は、その行の値引き後の金額（単価 × 数量 − 値引き）。
- `items[].name` は印字のまま。`genericName` には、人が探すときのいちばんふつうの名前を1語（「ダイソン V12 Detect Slim」→「掃除機」）。迷ったら広いほう。
- 品目の合計が `total` にならないときは、品目の金額を書き換えない。理由に合わせて次のようにする。
  - 外税（品目が税抜き）：`tax` に税額を書けばよい。品目の合計に税を足して合えば、サーバーは合っているとみなす。
  - ポイント・小計への値引き・クーポン：`adjustments` に負の数で書く。
  - それでも合わない：そのまま書き、`notes` に理由を書く（サーバーが確認待ちにする）。
- 読めない値は `null`。推測で埋めない。
- `adjustments` の金額は `amount` に入れる（`price` ではない。必須）。
- 税がない（非課税）なら `tax`・`taxBase` は `{}`。読めないなら `null`（読めないときに `{}` を書かない）。
- 支払いは `payment` に1つ（文字列ではなくオブジェクト）。`method` は `cash`・`card`・`emoney`・`qr`・`voucher`・`other`、`label` は印字のまま。わからなければ `method` は `null`。
  - カードの売上票があれば `payment.card` に `brand`・`issuer`・`last4`（下4桁の数字4桁の文字列）・`approvalNumber`・`slipNumber`・`installment` を書く。カード番号の全部・有効期限・名義は書かない。
  - `amount` は、分けて払ったとき（現金とカードなど）だけ書く。額の大きいほうの額で、預かり金ではない。
- 付与ポイントは `loyalty`（配列）に、`program`・`memberLast4`（会員番号の下4桁）・`earned`・`balance`（このあとの残高）・`expiresAt`。ポイント利用は `adjustments`。
- `payment`・`loyalty` に書いたことを、`attributes` に重ねて書かない。
- 決まりにない付随情報は、`attributes`（名前と値）に書いてよい。品目に項目を足してもよい。
- `confidence` は全体の自信（0〜1）。本当に迷ったら低くする（0.7 未満は確認待ちになる）。
- 同じレシートを 2 回撮ったと思ったら `duplicateOf` に先のレシートの ID。レシートでなければ `notReceipt: true`（ほかは `null` でよい）。
- `kind` は `extraction` の綴りのまま。似た名前は断られる。

## 判断のめやす

- 店名はレシートの上の店名と支店名。チェーン名だけのときはそれだけ。
- 日付と時刻は、レシートに印字された取引の日時。撮った日時ではない。
- 税は「内、消費税等」「(8%対象 ¥149 内税 ¥11)」などの内訳を、税率ごとに書く。
- 品目名は印字のまま。略称を推測で直さない。
