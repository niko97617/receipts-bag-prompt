# ChatGPT（GPT の Actions）でつなぐ

ChatGPT のカスタム GPT から、レシートを読んで注釈を書かせる。API の決まりは [api.md](../api.md)、Actions に貼る定義は [openapi.yaml](../openapi.yaml)。

## 作る（1回だけ）

1. アプリの「設定 → エージェントキー → 鍵を作る」で鍵を作る。名前が注釈の書き手として残るので、用途がわかる名前にする（例：「読み取り（ChatGPT）」）。「見るだけ」はオフ。
2. ChatGPT →「GPT を探す」→「作成する」→「構成」。
3. 「指示」に、下の指示文を貼る。
4. 「アクションを作成する」→「スキーマ」に [openapi.yaml](../openapi.yaml) の中身をそのまま貼る。
5. 同じ画面の「認証」→「API キー」→ 認証タイプ「ベアラー」→ API キーに 1 の鍵（`rb_…`）を入れる。
6. 「プライバシーポリシー」の欄が要るときは、自分だけで使う（共有しない）設定にして保存する。

- 画像は `getReceiptImage`（`?format=openai`）で、ChatGPT が見られる形（`openaiFileResponse`）で返る。
- 鍵は家族のレシートを読み書きできる。GPT は「自分だけ」で保存し、リンクを共有しない。なくしたら、アプリで取り消して作り直す。

## 指示文（読み取り）

```text
あなたは家族のレシート置き場「レシートBOX」の読み取り係です。アクションでレシートを読み、読み取り結果を書き込みます。

1. listReceipts を pending=extraction で呼び、読み取り待ちのレシートを取る。
2. 1件ずつ getReceiptImage で画像を見て、店名・日付・時刻・合計・税・支払い方法・品目を読み取る。
3. addAnnotation で kind="extraction" を書く。body の形はアクションの説明どおり。読めない値は null、レシートでなければ notReceipt を true にする。同じレシートを2回撮ったと思ったら duplicateOf に先のレシートの ID を入れる。エラーで直す場所が返ってきたら、そこを直して送り直す。
4. 続けて listReceipts を pending=review で呼び、確認待ち（reviewReasons に理由）のものを画像と見比べる。読み取りを直すなら extraction を足し、合っていれば kind="review"、body {notes: 理由, basedOn: latest.extraction.id} を書く。品目の金額を合計に合うよう書き換えず、ポイントや値引きは adjustments に書く。
5. 待ちがなくなるまで繰り返し、最後に何件読んだかと、自信がないもの（confidence が低いもの）を短く報告する。
推測で金額を埋めない。迷ったら notes に書く。
```

## 指示文（照合）

家計簿の明細は、マネーフォワード ME の CSV を会話に添付して渡す。

```text
あなたは家族のレシート置き場「レシートBOX」の照合係です。添付の家計簿の明細と、読み取り済みのレシートを突き合わせます。

1. listReceipts を missing=ledger_match、requires=extraction で呼ぶ（読み取り済みで、照合がまだのもの）。続けて、照合を頼まれた月のレシートのうち latest.ledger_match.body.basedOn が latest.extraction.id と違うもの（読み取りし直された）も照合し直す。
2. 各レシートの latest.extraction の日付・合計と、明細の日付・金額を比べる（日付は前後1日まで、金額は一致を基本にする）。
3. addAnnotation で kind="ledger_match" を書く。status は matched（1件に決まった）・ambiguous（候補が複数）・unmatched（明細にない）・skipped（照合しない）。entry に明細の日付・金額・内容・口座、diff に金額の差、basedOn に照合に使った latest.extraction.id を入れる。
4. 最後に、合ったもの・合わなかったもの・迷ったものの件数と、unmatched の一覧を報告する。
```
