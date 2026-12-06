# 照合モジュール（型）：家計簿と突き合わせる

読み取り済みのレシートを、家計簿の取引と日付・金額で突き合わせ、結果（`ledger_match`）を注釈として書く。探し先の家計簿は差し替える。マネーフォワード ME 用は [ledger-moneyforward.md](ledger-moneyforward.md)。

照合しない家族は、このモジュールを入れない（何もしなくてよい）。

照合はアプリの決まった処理ではない。種類の名前（`ledger_match`）と中身の形は、このモジュールの決め事で、サーバーは確かめない。どれが照合済みか・やり直すかは、このモジュールが注釈を見て決める。

## 家計簿の実装が用意するもの

| もの | 中身 |
|---|---|
| `ledger` | 家計簿の名前（`moneyforward` など）。注釈の `ledger` に入れる |
| 取引の取り出し方 | 期間を決めて取引を並べる方法（CSV を読む・API を呼ぶなど） |
| 取引の形への直し方 | 家計簿の 1 行を `{ id, date "YYYY-MM-DD", amount（支出は負の円）, description, account }` に直す方法 |
| 外す取引 | 振替・計算対象外など、レシートと突き合わせない取引の見分け方 |

## 毎回の手順

1. まだのものを探す：`missing=ledger_match`・`requires=extraction` で一覧を取る（読み取り済みで、照合の注釈がないもの）。
   - 照合する月のレシートのうち、`latest.ledger_match.body.basedOn` が `latest.extraction.id` と違うもの（照合のあとで読み取りし直された）も、照合し直す。
2. 家計簿の取引を、待ちのレシートの日付の範囲（前後 1 日を足す）で取り出し、取引の形に直す。外す取引は除く。
3. 1 件ずつ、`latest.extraction` の `date` と `total` で候補を探す。
   - 日付：前後 1 日まで（カード決済は計上日がずれることがある）。
   - 金額：`-total` と一致するもの（支出は負）。
4. 結果を書く（下の形）。`basedOn` に、照合に使った `latest.extraction.id` を必ず入れる（あとで読み取りし直されたかを見分けるため）。`label` に状態の言葉を入れると、アプリの一覧に出る。
5. まだのものがなくなったら終わり。matched・unmatched・ambiguous・skipped の件数と、unmatched の一覧を報告する。

## 決め方（`status`）

| 状態 | `label` | いつ |
|---|---|---|
| `matched` | 照合済み | 候補がちょうど 1 件 |
| `ambiguous` | 候補が複数 | 候補が 2 件以上（同じ日に同じ金額など）。`notes` に候補を書く |
| `unmatched` | 家計簿になし | 候補がない（まだ家計簿に入っていない・現金で記録していないなど） |
| `skipped` | 照合しない | 照合しない（レシートでない・家計簿の対象外と決めたもの） |

- 金額が少しだけ違う（ポイント充当など）ときは、`matched` にせず `ambiguous` にして、`diff` と `notes` に書く。
- `notReceipt: true` のレシートは `skipped`。

## 書き方（`ledger_match`）

```json
{
  "status": "matched",
  "label": "照合済み",
  "ledger": "moneyforward",
  "entryId": "家計簿の取引の ID",
  "entry": { "date": "2026-12-04", "amount": -878, "description": "マツモトキヨシ", "account": "PayPay" },
  "diff": 0,
  "basedOn": "<latest.extraction.id>",
  "notes": ""
}
```

- `diff` は「取引の金額の大きさ − レシートの合計」（円）。合っていれば 0。
- `kind` は `ledger_match` の綴りのまま（ほかの名前でも書けてしまうが、探すときに見つからなくなる）。
