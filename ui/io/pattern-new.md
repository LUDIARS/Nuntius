# ひな形を作る (`pattern-new`)

<!-- node ui/tools/build.mjs が作る。手で直さない -->

開く所: `#pattern-new`

必須パーツ:

- `pattern-create`: 何度も送る知らせの文を、1 つにまとめます。

## 行う

### `patterns.create`

ひな形を作る。送る先は、後で決める。段は `write`。使うパーツ: `pattern-create`

今の口: `POST /api/templates`

| 渡す物 | 型 | 必須 | 中身 |
|---|---|---|---|
| `name` | 文字 | 必須 | 入力欄「ひな形の名前」 |
| `description` | 文字 | 任意 | 入力欄「説明 (ここだけで見えます)」 |
| `locale` | `ja` `en` `zh` | 必須 | 入力欄「言葉」 |
| `subject` | 文字 | 任意 | 入力欄「件名」 |
| `body` | 文字 | 必須 | 入力欄「本文」 |

| 受け取って使う欄 | 型 | 必ずあるか |
|---|---|---|
| `id` | 文字 | 必ず |

断り:

- `Missing credentials`: ログインしてください。
- `Invalid or expired session`: ログインが切れました。もう一度ログインしてください。
- `Internal server error`: サーバの中で失敗しました。少し待ってから、もう一度行ってください。
- `Project token required`: 管理者だけが使えます。管理者なのに出る時は、サーバの設定に、受け持つプロジェクトが入っていません。
- `name and body are required`: 名前と本文を書いてください。

## 移る先

`#destination`、`#patterns`
