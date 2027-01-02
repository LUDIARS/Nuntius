# 送り先の鍵 (`credentials`)

<!-- node ui/tools/build.mjs が作る。手で直さない -->

Slack や Discord などへ送る時に使う鍵です。鍵の値は、ここには出ません。

開く所: `#credentials`、メニューにある。Nuntius 自身の画面でだけ開ける

必須パーツ:

- `credential-list`: どの送り先が使えるかを見て、もれた鍵をすぐ止めます。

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

### `credentials.list`

送り先のサービスの鍵の一覧。鍵の値は入らない。段は `read`。使うパーツ: `credential-list`

今の口: `GET /api/credentials`

渡す物は無い。

| 受け取って使う欄 | 型 | 必ずあるか |
|---|---|---|
| `credentials[].channel` | `slack` `discord` `discord_bot` `line` `webhook` `email` `sms` `alexa` `voice` `web` `webpush` | 必ず |
| `credentials[].enabled` | 真偽 | 必ず |
| `credentials[].group` | 形の決まらない値 | 無い時がある |
| `credentials[].name` | 文字 | 必ず |
| `credentials[].updatedAt` | ISO 8601 の時刻 | 必ず |

1 件も無い時: 「鍵がまだありません。今の画面で足してください。」

断り:

- `Missing credentials`: ログインしてください。
- `Invalid or expired session`: ログインが切れました。もう一度ログインしてください。
- `Internal server error`: サーバの中で失敗しました。少し待ってから、もう一度行ってください。
- `project context required`: 管理者だけが使えます。管理者なのに出る時は、サーバの設定に、受け持つプロジェクトが入っていません。

## 行う

### `session.end`

ログアウトする。段は `write`。使うパーツ: `me-bar`

今の口: `POST /api/auth/logout`

渡す物は無い。

答えの中身は使わない。行えたかどうかだけを見る。

断り:

- `Internal server error`: サーバの中で失敗しました。少し待ってから、もう一度行ってください。

### `credentials.set-enabled`

鍵を、送信に使うか止めるかを切り替える。段は `human`。行う前に確かめる。使うパーツ: `credential-list`

**Nuntius (Node) に、まだ口が無い。** 今の口は、鍵の値も一緒に送らないと切り替えられない。 想定する口: `PUT /api/credentials/:channel/:name/enabled`

| 渡す物 | 型 | 必須 | 中身 |
|---|---|---|---|
| `channel` | `slack` `discord` `discord_bot` `line` `webhook` `email` `sms` `alexa` `voice` `web` `webpush` | 必須 | `{channel}` |
| `name` | 文字 | 必須 | `{name}` |
| `enabled` | 真偽 | 必須 | `false`、`true` |

答えの中身は使わない。行えたかどうかだけを見る。

断り:

- `Missing credentials`: ログインしてください。
- `Invalid or expired session`: ログインが切れました。もう一度ログインしてください。
- `Internal server error`: サーバの中で失敗しました。少し待ってから、もう一度行ってください。
- `project context required`: 管理者だけが使えます。管理者なのに出る時は、サーバの設定に、受け持つプロジェクトが入っていません。
- `not found`: この鍵は、もうありません。

### `credentials.remove`

鍵を消す。段は `human`。行う前に確かめる。使うパーツ: `credential-list`

今の口: `DELETE /api/credentials/:channel/:name`

| 渡す物 | 型 | 必須 | 中身 |
|---|---|---|---|
| `channel` | `slack` `discord` `discord_bot` `line` `webhook` `email` `sms` `alexa` `voice` `web` `webpush` | 必須 | `{channel}` |
| `name` | 文字 | 必須 | `{name}` |

答えの中身は使わない。行えたかどうかだけを見る。

断り:

- `Missing credentials`: ログインしてください。
- `Invalid or expired session`: ログインが切れました。もう一度ログインしてください。
- `Internal server error`: サーバの中で失敗しました。少し待ってから、もう一度行ってください。
- `project context required`: 管理者だけが使えます。管理者なのに出る時は、サーバの設定に、受け持つプロジェクトが入っていません。

無い鍵でも、消したと返る。

## 移る先

`#credential-servers`、`/`
