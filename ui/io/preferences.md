# 受け取り方 (`preferences`)

<!-- node ui/tools/build.mjs が作る。手で直さない -->

利用者ごとに、どの送り方で知らせるかを決めます。

開く所: `#preferences`、メニューにある

必須パーツ:

- `preference-find`: 直す人を、番号で選びます。

## 読む

### `me.get`

ログインしている人。段は `read`。使うパーツ: `me-bar`

今の口: `GET /api/auth/me`

渡す物は無い。

| 受け取って使う欄 | 型 | 必ずあるか |
|---|---|---|
| `email` | 文字 | 必ず |
| `name` | 文字 | 必ず |
| `role` | 文字 | 必ず |

断り:

- `Not authenticated`: ログインしてください。
- `Invalid or expired token`: ログインが切れました。もう一度ログインしてください。
- `Internal server error`: サーバの中で失敗しました。少し待ってから、もう一度行ってください。

## 行う

### `session.end`

ログアウトする。段は `write`。使うパーツ: `me-bar`

今の口: `POST /api/auth/logout`

渡す物は無い。

答えの中身は使わない。行えたかどうかだけを見る。

断り:

- `Internal server error`: サーバの中で失敗しました。少し待ってから、もう一度行ってください。

## 移る先

`#preference`
