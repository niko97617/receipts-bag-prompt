# エージェント用の API

LLM（エージェント）がレシートを読み、注釈を書き込むための入口。

- 入口：`https://asia-northeast1-receipts-bag-family.cloudfunctions.net/api`
- 鍵：アプリで作る。`Authorization: Bearer rb_…`。鍵は作ったときに1回だけ見られる。取り消した鍵は 401。
- 注釈の書き手（`by.name`）は、鍵の名前になる。
- 鍵には「読み書き」（既定）と「見るだけ」がある。見るだけの鍵は GET だけ通り、ほかは 403。MCP では書くツール（`add_annotation`・`set_pending`）が出てこない。
- ブラウザーからは呼べない（CORS の許可がない）。サーバー側から呼ぶ。
- 連携先ごとのつなぎ方は [README.md](README.md)。

## REST

| メソッド・パス | 何をする |
|---|---|
| `GET /v1/receipts` | レシートの一覧（新しい順）。`?pending=extraction`：その種類がまだのもの（古い順）。`?requires=extraction`：その種類があるものだけ。`?missing={種類}`：その種類がまだないものだけ（エージェントが自分で決めた種類の「まだ」を探す）。`requires`・`missing` はカンマ区切りで複数書ける。`?limit=`（既定 20・最大 100）・`?cursor=`（前の返事の `nextCursor`）・`?deleted=true`（消したものも。`pending` を付けたときは、消したものはいつも出ない）。消したレシートも、ID を指定すれば読め、注釈も書ける |
| `GET /v1/receipts/{id}` | レシート1件と、すべての注釈（古い順） |
| `GET /v1/receipts/{id}/image` | 画像（`image/jpeg`）。`?format=openai` を付けると、ChatGPT の Actions が見られる形（`{ openaiFileResponse: [{ name, mime_type, content（base64） }] }`）で返す |
| `POST /v1/receipts/{id}/annotations` | 注釈を足す。本文 `{ "kind": "extraction", "body": { … }, "supersedes": "前の注釈の ID（任意）" }` |
| `POST /v1/receipts/{id}/pending` | 待ちを直す。本文 `{ "add": ["extraction"], "remove": [] }`（どちらか一方は要る。待ちは 20 個まで。種類の名前の打ち間違いは確かめない） |
| `POST /v1/receipts` | レシートを上げる。本文は JPEG そのもの（`Content-Type: image/jpeg`。10MB まで）。`?capturedAt=`（ISO 8601。任意。省いたときや読めない値のときは上げた時刻） |
| `GET /v1/family` | メンバー |
| `GET /v1/search` | 買ったものを品目で探す。`?q=`（要る。品目の `name`・`genericName`・店・メモで探す。`q=掃除機&q=クリーナー` と並べるか、`\|`・`,` で区切ると「または」。1つの `q` の中を空白で区切ると「すべて含む」（`q=洗剤 西友`））・`?from=`・`?to=`（`YYYY-MM-DD`。日本時間の日付。両端を含む）・`?limit=`（行の数。既定 50・最大 200） |
| `GET /v1/totals` | いくら使ったか（読み取りの `total` を足したもの。まだ読んでいないレシートは `unread` に数える）。`?from=`・`?to=`・`?groupBy=month`（月ごとにも） |

- `kind` は英小文字・数字・`_`・`-`（40 文字まで）。`body` は JSON のオブジェクト（100KB まで）。
- 決まった種類（`extraction`・`note`・`review`・`shop`）に似た名前は、打ち間違いとして 400（「`review` の間違いでは」）。そのまま受けると、待ちから外れず毎回やり直すことになるため。断るのは、`_`・`-` を除くと同じ名前（`re-view`）・1〜2文字違い（`reviewd`・`notes`）・4文字以上で決まった種類と前方が重なる名前（`extract`・`review_flag`・`notebook`）。ほかの名前は自由（「自由な種類」）。
- 中身が最新と同じ読み取り（`extraction`）を送り直しても、最新は変わらず、確認し直しにもならない（待ちからは外れる）。中身は body 全体で比べるので、`attributes` だけを変えても、読み取りが変わった扱いになる。同じ中身を送り直しても、確認待ち（`review`）は外れない。
- `supersedes` は記録のためだけ（最新はいつも後から書いた注釈）。同じレシートにない注釈の ID なら 400。
- 同じ注釈を2回送っても（タイムアウトで送り直した・2つのエージェントが同時に同じレシートを処理した）、2つ積まれるだけで壊れない。後から書いたほうが最新になる。
- `pending`・`latest`・`reviewReasons` は、注釈を書いてから数秒あとに変わる（書く呼び出しの中では変わらない）。1回の処理の中では、済ませた ID を覚えて飛ばし、一覧は取り直さずに `nextCursor` で先へ進む。
- 書く呼び出しが返す `id` は、その注釈の ID。中身が最新と同じ読み取りは最新にならないので、返った ID が `latest.extraction.id` になるとは限らない。`basedOn` には、読み直したレシートの `latest.extraction.id` を入れる。
- 新しいレシートには、読み取りの待ち（`extraction`）だけが付く。
- 探す・合計に入るのは、消していない・読み取りがある・`notReceipt` でないレシート。`duplicateOf`（撮り直し）は、先のレシートが数えられているときだけ効く（先を消した・レシートでないとしたら、撮り直しのほうを数える。印が連なれば1つずつたどる）。日付は読み取りの `date`、なければ撮った日（日本時間）。店はメンバーが選んだ店（`shop`）、なければ読み取りの `store`。
- 探す文字は、全角・半角、大文字・小文字、カタカナ・ひらがな、空白をそろえて、含むかで比べる。意味では探さないので、言い換え（「掃除機」「クリーナー」「ダイソン」）は呼ぶ側が並べる。
- 返事はどれも JSON（画像を除く）。失敗は `{ ok: false, error }` と、401（鍵が違う）・403（見るだけの鍵で書こうとした）・400（中身がだめ）・404（ない。レシートが見つからないときは、受け取った ID をメッセージに返す。一覧の `id` と1文字ずつ見比べる）・413（大きすぎる）・500。

### 返事の形

| 呼び出し | 返事 |
|---|---|
| 一覧 | `{ ok: true, receipts: [レシート], nextCursor }`（続きがなければ `nextCursor` は `null`。`pending`・`requires`・`missing` を付けると、`limit` より少なくても、0 件でも続きがあることがある。`nextCursor` が `null` になるまで取る） |
| 1件 | `{ ok: true, receipt: { レシート, annotations: [{ id, kind, by, createdAt, supersedes, body }] } }` |
| 注釈を足す | `{ ok: true, id, kind }` |
| 待ちを直す | `{ ok: true, id, pending }` |
| レシートを上げる | `{ ok: true, receipt: レシート }` |
| 家族 | `{ ok: true, id, members: [{ id, name }] }` |
| 探す | `{ ok: true, rows: [{ id, source, date, store, total, currency, item: { name, genericName, price, qty } }], truncated }`（`source` は今は `receipt` だけ。1行に品目1つ。`total` はレシートの合計で、同じレシートの行に繰り返し出る（行を足さない。使った額は合計で）。新しい順（同じ日は撮った時刻の新しい順）。品目の名前は 120 文字まで。店・メモだけで当たったレシートは `item: null` の1行。`truncated` が `true` なら `limit` を超えた行がある。期間を絞る） |
| 合計 | `{ ok: true, from, to, totals: [{ currency, total, count, unknown }], unread, months: [{ month: "2026-12", totals: […], unread }] }`（通貨ごと。`count` は数えたレシートの数、`unknown` はそのうち合計が読めていないものの数で、`total` には入っていない。`unread` はまだ読み取りがないレシートの数（日付は撮った日）。`months` は `groupBy=month` のときだけ） |

レシート：

```json
{
  "id": "…",
  "createdAt": "2026-12-04T09:12:00.000Z",
  "capturedAt": "2026-12-04T09:11:58.000Z",
  "createdBy": { "type": "member", "id": "uid…", "name": "メンバー名" },
  "image": { "width": 1240, "height": 2000, "bytes": 412345, "sha256": "…", "url": "/v1/receipts/…/image" },
  "pending": [],
  "reviewReasons": [],
  "latest": { "extraction": { "id": "…", "by": { "type": "agent", "id": "…", "name": "読み取り" }, "at": "…", "body": { … } } },
  "annotationCount": 1,
  "deleted": false
}
```

## MCP

`POST /mcp`（Streamable HTTP。状態を持たない）。同じ `Authorization: Bearer` の鍵を使う。

| ツール | 何をする |
|---|---|
| `list_receipts` | 一覧（`pending`・`requires`・`missing`・`limit`・`cursor`） |
| `get_receipt` | 1件と注釈。`include_image: true`（既定）で画像も返す |
| `add_annotation` | 注釈を足す（`receipt_id`・`kind`・`body`・`supersedes`） |
| `set_pending` | 待ちを直す（`receipt_id`・`add`・`remove`） |
| `search_records` | 品目で探す（`q`（言葉の配列。「または」）・`from`・`to`・`limit`）。返事は `GET /v1/search` と同じ |
| `record_totals` | いくら使ったか（`from`・`to`・`group_by: "month"`）。返事は `GET /v1/totals` と同じ |

- ツールの失敗（形が違う・ないなど）は、`isError: true` の結果で返る。中身に直し方が書いてある。
- `GET /mcp` は 405。まとめて送る（JSON-RPC の配列）ことはできない。

## 種類ごとの中身（決まり）

`extraction`・`note`・`review`・`shop` は、サーバーが `body` の形を確かめる。崩れていれば 400 で、直す場所（`body.total は円の整数か null にしてください` など）をまとめて返す。

- 確かめるのは、書いてある項目の型だけ。どの項目も省いてよく、`null` も通る（例外：`note` の `text` と、`extraction` の `adjustments[].amount` は要る）。
- 決まりにない項目は足してよい（品目の中など、入れ子の中の項目も）。サーバーは確かめずにそのまま残し、そのまま返す。ただし `extraction` の `payment.card` だけは、決まった項目しか入れられない（カード番号の全部などを残さないため）。
- `extraction` には `schemaVersion`（今は `2`）が入る。省けばサーバーが `2` を入れる。ほかの版を書くと 400。形を変えるときは版を上げる。
  - 版 2（2026-12-06〜）：`payment` を文字列からオブジェクトにし、付与ポイントの `loyalty` を足した。版 1 の読み取り（`payment` が文字列）は版 2 で読み直してそろえるので、読む側は版 2 だけを読めばよい。
- `review` は `notes`（文字列）と `basedOn` の型だけ見る。
- ほかの種類（エージェントが自分で決めた `kind`）は確かめない。
- 前に書かれた注釈は、今の決まりに合っていないことがある（2026-12-06 より前の `adjustments` に `amount` がないもの、読み直す前の版 1 の読み取り、アプリから書いた `note`・`review`）。読む側は、形が崩れていても止まらないように読む。

### `extraction`（読み取り）

```json
{
  "store": "スーパー〇〇 △△店",
  "date": "2026-12-04",
  "time": "18:32",
  "total": 3456,
  "tax": { "8": 210, "10": 45 },
  "payment": {
    "method": "card",
    "label": "イオンカード",
    "amount": 3456,
    "card": { "brand": "Mastercard", "issuer": "イオン", "last4": "2317", "approvalNumber": "123456", "slipNumber": "01234", "installment": "1回払い" }
  },
  "items": [{ "name": "明治おいしい牛乳 900ml", "genericName": "牛乳", "price": 238, "qty": 1 }],
  "currency": "JPY",
  "confidence": 0.9,
  "duplicateOf": null,
  "notReceipt": false,
  "model": "claude-…",
  "notes": "読めなかったところなど"
}
```

- 同じレシートを2回撮ったと思ったら `duplicateOf` に先のレシートの ID。レシートでなければ `notReceipt: true`。
- `payment`（支払い）は1つのオブジェクト（文字列は 400）。
  - `method`：`cash`（現金）・`card`（クレジット・デビット・iD・QUICPay・Apple Pay など）・`emoney`（交通系・WAON などの電子マネー）・`qr`（PayPay など）・`voucher`（商品券・ギフトカード）・`other`。わからなければ `null`（推測しない）。
  - `label`：印字のままの名前（「イオンカード」「PayPay」）。
  - `amount`：その支払いに充てた額（預かり金ではない）。省けば `total` と同じ。分けて払ったときは、額の大きいほうを書き、残りは書かなくてよい。合計とずれても確認待ちにはならない。
  - `card`：カードの売上票などに印字された情報。入れられるのは `brand`・`issuer`・`last4`・`approvalNumber`・`slipNumber`・`installment` だけ（ほかは 400。カード番号の全部・有効期限・名義は書かない）。`last4` は数字4桁の文字列、`approvalNumber`・`slipNumber` は英数字とハイフンで 12 文字まで。
  - そのほかの項目（電子マネーの残高、QR の取引番号など）は、`payment` に自由に足してよい。
- 金額はすべて円の整数。外国のレシートは `currency`（`USD` など）を書く。`JPY` 以外なら小数も可。`total` は支払った額（値引き・ポイント利用のあと）。`tax` は税額（内税なら「内、消費税等」の内訳）。
- `tax`・`taxBase` は、税がない（非課税）なら `{}`（空のオブジェクト）、読めていないなら `null` か省略。読めていないときに `{}` を書かない（2026-12-06 からの決まり。それより前の `{}` はどちらの意味か決まっていない）。
- `items[].genericName` は、人が探すときのいちばんふつうの名前を1語（「ダイソン V12 Detect Slim」→「掃除機」、「キュキュット 詰替」→「洗剤」）。迷ったら広いほう。品目の名前が商品名でも、探して当たるように。
- `items[].price` はその行の**値引き後の金額**（単価 × 数量 − 値引き）。品目の `price` を足すと `total` になるのが基本。合わないときは `notes` に理由を書く。
- 読めない値は `null`。推測で埋めない。`confidence` は全体の自信（0〜1）。

あってもよい項目：

| 項目 | 中身 |
|---|---|
| `taxBase` | 税率ごとの対象額 `{ "8": 149, "10": 729 }` |
| `items[].unitPrice`・`items[].discount` | 単価・その行の値引き額 |
| `items[].reducedTax` | 軽減税率（8%）なら `true` |
| `items[].code` | 品目の前に印字された部門などの番号 |
| `phone`・`invoiceNumber` | 店の電話番号・インボイスの登録番号（`T` で始まる） |
| `adjustments` | 品目にない増減 `[{ "name": "ポイント利用", "amount": -300 }]`（ポイント・小計への値引きなど。値引きは負の数）。品目の合計にこれを足すと `total` になるように書く。`amount` は必須（`price` ではない） |
| `loyalty` | 付与ポイント `[{ "program": "WAON", "memberLast4": "1120", "earned": 12, "balance": 3456, "expiresAt": "2027-03-31" }]`。1枚に店と共通のポイントが並ぶので配列。`balance` はこの買い物のあとの残高。`memberLast4` は会員番号の下4桁だけ（数字4桁の文字列）。ポイント利用は `adjustments` に書く |
| `attributes` | 付随情報。名前と値のオブジェクト（値は文字列・数・真偽値・`null`。オブジェクトや配列は入れない。50 個まで、名前は 40 文字まで）。アプリで名前と値の組として利用者に見せる（`null`・空の文字列の値は出さない） |

### 確認待ち（`review`）

最新の読み取りが怪しいとき、サーバーが待ちに `review` を足し、レシートの `reviewReasons` に理由を書く（`notReceipt: true` の読み取りは確かめない）。

- 合計（`total`）が読めていない
- `confidence` が 0.7 未満
- 品目の `price` がすべて読めているのに、品目の合計 ＋ `adjustments` の合計が `total` にならず、さらに税（`tax`）を足しても（外税）ならない。差は 2 円まで許す（`JPY` 以外は 0.05）

拾うのは `GET /v1/receipts?pending=review`。画像を見直して、どちらかを書く。

- 読み取りを直すなら、新しい `extraction` を足す。サーバーがもう一度確かめ、合っていれば `review` を外す。
- 読み取りが合っていれば、`review` の注釈（`{ "notes": "ポイント 300 円を使ったため", "basedOn": "見た読み取りの ID" }`）を足す。待ちから外れる。
- `basedOn` が最新の読み取りと違えば、確認待ちに残る（見ていない読み取りを「合っている」にしない）。`basedOn` を省くと、書いた時刻で比べる（最新の読み取りより後に書いた `review` なら外れる）。
- 読み取りを直すつもりで同じ中身を送っても、確認待ちは外れない。
- 品目の金額を、合計に合うように書き換えない。ポイントや値引きの行は `adjustments` に書く。
- 確認待ちでないときは、`reviewReasons` は空で返る。

### `note`（メモ）

`{ "text": "実家へのお土産" }`。

### `shop`（買った店）

```json
{ "name": "ロピア　ノースポートモール店", "lat": 35.5501, "lng": 139.5785, "address": "住所", "source": "nearby" }
```

- メンバーが選んだ店。`name` は地図の店の名前のまま（支店名まで。100 文字まで）。`name` が `null` は「店なし」。
- `lat`（緯度 -90〜90）と `lng`（経度 -180〜180）は店の場所で、組で書く（名前だけの店は省く）。`address`・`source` は省いてよい。
- `source`：`nearby`（撮ったあとに近くの店から選んだ）・`map`（地図や名前で探して選んだ・直した）。
- 最新は `latest.shop`。読み取りの `store` はレシートに印字された名前、`shop` は利用者が選んだ店。`shop` があれば、`store` よりそちらを確かなものとする。
- エージェントも書ける（読み取った店名と住所から店を足すなど）。ただし、利用者が選んだ店を勝手に置き換えない。

### 自由な種類

決まった種類は `extraction`・`note`・`review`・`shop` だけ。ほかの処理は、エージェントが種類の名前と中身を決め、自分の処理の記録として注釈に書く。サーバーは中身を見ない（形も確かめない）。

- 名前は自由（英小文字・数字・`_`・`-`）。決まった種類に似た名前だけは断る（上の「REST」の決まり）。
- まだのものは `GET /v1/receipts?missing={種類}&requires=extraction` で探す（読み取り済みで、その種類がまだのもの）。
- 読み取りし直されたかは、エージェントが確かめる。もとにした読み取りの ID を `basedOn` に残しておき、`latest.extraction.id` と違えばやり直す。サーバーは待ちに戻さない。
- `body.attributes`（名前と値のオブジェクト。値は文字列・数・真偽値にする。サーバーは確かめない）があれば、アプリで名前と値の組として利用者に見せる（`null`・空の文字列の値は出さない）。`body.notes`（文字列）も見せる。どちらも任意。


## エージェントの動かし方の例

読み取り：

1. `GET /v1/receipts?pending=extraction` で、まだのものを取る。
2. 1件ずつ `GET …/image` で画像を見て、`POST …/annotations` に `extraction` を書く（待ちから外れる）。

確認：

1. `GET /v1/receipts?pending=review` で、怪しい読み取りを取る。`reviewReasons` に理由がある。
2. 画像を見直し、直すなら `extraction`、合っていれば `review` を書く。

「掃除機はいつ買った？」「今月いくら使った？」：

1. 言い換えを並べて `GET /v1/search?q=掃除機&q=クリーナー&q=ダイソン` を呼ぶ。くわしく見たいレシートは `GET /v1/receipts/{id}`。
2. 使った額は `GET /v1/totals?from=2026-12-01&to=2026-12-31`。`unknown`・`unread` が 0 でなければ、合計が読めていない・まだ読んでいないレシートがあり、そのぶん少ないと伝える。
