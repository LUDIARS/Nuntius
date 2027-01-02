# 送る先を選ぶ (`destination`)

<!-- node ui/tools/build.mjs が作る。手で直さない -->

開く所: `#destination`

受け取る値 (`#destination?名前=値`): `id`、`bot`、`server`、`title`

必須パーツ:

- `destination-list`: どのサービスの、どの鍵で送るかを決めます。
- `discord-channels`: Discord の時は、届くチャンネルまで決めます。

## 読む

### `credentials.list`

送り先のサービスの鍵の一覧。鍵の値は入らない。段は `read`。使うパーツ: `destination-list`

今の口: `GET /api/credentials`

渡す物は無い。

| 受け取って使う欄 | 型 | 必ずあるか |
|---|---|---|
| `credentials[].channel` | `slack` `discord` `discord_bot` `line` `webhook` `email` `sms` `alexa` `voice` `web` `webpush` | 必ず |
| `credentials[].enabled` | 真偽 | 必ず |
| `credentials[].group` | 形の決まらない値 | 無い時がある |
| `credentials[].name` | 文字 | 必ず |

1 件も無い時: 「使える鍵がありません。先に「送り先の鍵」で足してください。」

断り:

- `Missing credentials`: ログインしてください。
- `Invalid or expired session`: ログインが切れました。もう一度ログインしてください。
- `Internal server error`: サーバの中で失敗しました。少し待ってから、もう一度行ってください。
- `project context required`: 管理者だけが使えます。管理者なのに出る時は、サーバの設定に、受け持つプロジェクトが入っていません。

### `discord.servers`

BOT が入っている Discord のサーバ。段は `read`。使うパーツ: `discord-servers`

今の口: `POST /api/discord/guilds`

| 渡す物 | 型 | 必須 | 中身 |
|---|---|---|---|
| `channel` | `discord_bot` | 必須 | `discord_bot` |
| `credentialName` | 文字 | 必須 | `{$props.credential}` |

| 受け取って使う欄 | 型 | 必ずあるか |
|---|---|---|
| `guilds[].id` | 文字 | 必ず |
| `guilds[].name` | 文字 | 必ず |

1 件も無い時: 「サーバが見つかりません。鍵が合っているか、BOT をサーバに招いたかを確かめてください。」

断り:

- `Missing credentials`: ログインしてください。
- `Invalid or expired session`: ログインが切れました。もう一度ログインしてください。
- `Internal server error`: サーバの中で失敗しました。少し待ってから、もう一度行ってください。
- `project context required`: 管理者だけが使えます。管理者なのに出る時は、サーバの設定に、受け持つプロジェクトが入っていません。
- `no bot token available`: この名前の BOT の鍵がありません。止めてあるか、消されています。

口は botToken も受けるが、画面からは渡さない。Discord が断った時も、空の一覧で返る。

### `discord.channels`

サーバの、文字を送れるチャンネル。段は `read`。使うパーツ: `discord-channels`

今の口: `POST /api/discord/channels`

| 渡す物 | 型 | 必須 | 中身 |
|---|---|---|---|
| `channel` | `discord_bot` | 必須 | `discord_bot` |
| `credentialName` | 文字 | 必須 | `{$props.credential}` |
| `serverId` | 文字 | 必須 | `{$props.server}` |

| 受け取って使う欄 | 型 | 必ずあるか |
|---|---|---|
| `channels[].id` | 文字 | 必ず |
| `channels[].name` | 文字 | 必ず |

1 件も無い時: 「送れるチャンネルが見つかりません。BOT の権限を確かめてください。」

断り:

- `Missing credentials`: ログインしてください。
- `Invalid or expired session`: ログインが切れました。もう一度ログインしてください。
- `Internal server error`: サーバの中で失敗しました。少し待ってから、もう一度行ってください。
- `project context required`: 管理者だけが使えます。管理者なのに出る時は、サーバの設定に、受け持つプロジェクトが入っていません。
- `serverId is required`: サーバを選んでください。
- `no bot token available`: この名前の BOT の鍵がありません。止めてあるか、消されています。

口は botToken も受けるが、画面からは渡さない。Discord が断った時も、空の一覧で返る。

## 行う

### `patterns.update`

ひな形の、送った項目だけを直す。段は `write`。使うパーツ: `destination-list`、`discord-channels`

今の口: `PUT /api/templates/:id`

| 渡す物 | 型 | 必須 | 中身 |
|---|---|---|---|
| `id` | 文字 | 必須 | `{$props.id}` |
| `channel` | `all` `slack` `discord` `discord_bot` `line` `webhook` `email` `sms` `alexa` `voice` `web` `webpush` | 任意 | `{channel}`、`discord_bot` |
| `channelConfig` | 組 | 任意 | `{"credentialName":"{name}"}`、`{"credentialName":"{$props.credential}","serverId":"{$props.server}","channelId":"{id}"}` |

答えの中身は使わない。行えたかどうかだけを見る。

断り:

- `Missing credentials`: ログインしてください。
- `Invalid or expired session`: ログインが切れました。もう一度ログインしてください。
- `Internal server error`: サーバの中で失敗しました。少し待ってから、もう一度行ってください。
- `Project token required`: 管理者だけが使えます。管理者なのに出る時は、サーバの設定に、受け持つプロジェクトが入っていません。
- `Template not found`: このひな形は、もうありません。一覧から選び直してください。

送る先の細かい設定 (channelConfig) は、丸ごと置き換わる。

## 移る先

`#destination`、`#pattern`
