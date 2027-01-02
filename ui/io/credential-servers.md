# BOT が入っているサーバ (`credential-servers`)

<!-- node ui/tools/build.mjs が作る。手で直さない -->

開く所: `#credential-servers`

受け取る値 (`#credential-servers?名前=値`): `name`

必須パーツ:

- `discord-servers`: 鍵が生きていて、BOT が招かれているかを確かめます。

## 読む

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

## 移る先

`#credentials`
