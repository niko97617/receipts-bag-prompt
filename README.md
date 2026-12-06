# レシートBOX 連携キット

レシートBOX（家族でレシートを撮って貯める iPhone アプリ）を、エージェント（Muse・ChatGPT・Claude など）と表示（Space）につなぐための手順書と API の決まり。処理するエージェントも、見る Space も、API のクライアントとして別々につく。

## 1世帯の形

| 役 | 人数 | 使うもの | 鍵 |
|---|---|---|---|
| 処理する人 | 1 人 | エージェント ＋ 手順書（スキル） | 読み書きの鍵（コネクターに登録） |
| 見る人 | 何人でも | Space | 見るだけの鍵（Space の設定に入れる） |

- レシートを上げるのは家族のだれでもよい（アプリの同じ家族に上げる）。
- 読み取り・照合をするのは 1 人のエージェントに寄せる。2 人で処理しても壊れはしないが、同じ注釈が二重に積まれる。
- 鍵はアプリの「設定 → エージェントキー → 鍵を作る」で作る。見る人の鍵は「見るだけ」をオンにする。どちらもアプリから取り消せる。

## 中身

| ファイル | 何か | 要るか |
|---|---|---|
| [setup.md](setup.md) | セットアップ：エージェントが最初に1回だけ行う初期設定（鍵の登録・照合するか・タイミング・Space） | 必須（最初に1回） |
| [skills/receipt-reading.md](skills/receipt-reading.md) | 手順書の本体：レシートを読み、`extraction` を書く。確認待ちを見直す | 必須 |
| [skills/ledger-matching.md](skills/ledger-matching.md) | 照合モジュールの型：家計簿の取引を日付と金額で探し、`ledger_match` を書く | 任意 |
| [skills/ledger-moneyforward.md](skills/ledger-moneyforward.md) | 照合モジュールのマネーフォワード ME 用の実装 | 任意（MF を使う人） |
| [connector.md](connector.md) | 処理側のエージェントに鍵を登録する手順と、API の呼び方 | 必須 |
| [space.md](space.md) | Space の雛形：見るだけの鍵で API を読んで出す | 見る人がいれば |
| [api.md](api.md) | API の決まり（REST・MCP・注釈の形） | 参照 |
| [openapi.yaml](openapi.yaml) | REST の定義（ChatGPT の GPT の Actions などに読み込ませる） | REST でつなぐとき |

照合しない家族は、手順書の本体だけ入れる。照合はアプリの決まった処理ではなく、照合モジュールが自分で管理する（`missing=ledger_match` で探し、`label` でアプリに出す）。

## 決まりの正

注釈の形と API の細かい決まりは [api.md](api.md) が正。手順書はそれを、エージェントが従う手順に直したもの。食い違ったら api.md に合わせる。

API はアプリのリポジトリ（非公開）で作っていて、変わったらここも直す。
