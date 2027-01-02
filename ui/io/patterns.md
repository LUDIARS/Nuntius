# 通知のひな形 (`patterns`)

<!-- node ui/tools/build.mjs が作る。手で直さない -->

開く所: `#patterns`、メニューにある

必須パーツ:

- `pattern-list`: 直すひな形と、送る先が決まっていないひな形を見つけます。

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

### `patterns.list`

通知の文のひな形の全部。段は `read`。使うパーツ: `pattern-list`

今の口: `GET /api/templates`

渡す物は無い。

| 受け取って使う欄 | 型 | 必ずあるか |
|---|---|---|
| `templates[].channel` | `all` `slack` `discord` `discord_bot` `line` `webhook` `email` `sms` `alexa` `voice` `web` `webpush` | 必ず |
| `templates[].description` | 文字 (空あり) | 必ず |
| `templates[].id` | 文字 | 必ず |
| `templates[].locale` | 文字 | 必ず |
| `templates[].name` | 文字 | 必ず |

1 件も無い時: 「ひな形がまだありません。「ひな形を作る」から足してください。」

断り:

- `Missing credentials`: ログインしてください。
- `Invalid or expired session`: ログインが切れました。もう一度ログインしてください。
- `Internal server error`: サーバの中で失敗しました。少し待ってから、もう一度行ってください。
- `Project token required`: 管理者だけが使えます。管理者なのに出る時は、サーバの設定に、受け持つプロジェクトが入っていません。

## 行う

### `session.end`

ログアウトする。段は `write`。使うパーツ: `me-bar`

今の口: `POST /api/auth/logout`

渡す物は無い。

答えの中身は使わない。行えたかどうかだけを見る。

断り:

- `Internal server error`: サーバの中で失敗しました。少し待ってから、もう一度行ってください。

## 移る先

`#pattern`、`#pattern-new`
