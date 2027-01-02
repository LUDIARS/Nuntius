# 1 人の受け取り方 (`preference`)

<!-- node ui/tools/build.mjs が作る。手で直さない -->

開く所: `#preference`。Nuntius 自身の画面でだけ開ける

受け取る値 (`#preference?名前=値`): `userId`

必須パーツ:

- `preference-order`: この人に、どの順で知らせを試すかを決めます。
- `preference-address`: 知らせが、本人の宛先へ届くようにします。

## 読む

### `preferences.order`

1 人に通知を試す順番。段は `read`。使うパーツ: `preference-order`

**Nuntius (Node) に、まだ口が無い。** 今の口は、順番を名前だけの並びで返す。1 件ずつの操作を置くには、番号の代わりになる欄の付いた並びが要る。使う物を順番どおりに先に、使わない物を後に返す。 想定する口: `GET /api/notify/preferences/order`

| 渡す物 | 型 | 必須 | 中身 |
|---|---|---|---|
| `userId` | 文字 | 必須 | `{$props.userId}` |

| 受け取って使う欄 | 型 | 必ずあるか |
|---|---|---|
| `items[].channel` | `slack` `discord` `discord_bot` `line` `webhook` `email` `sms` `alexa` `voice` `web` `webpush` | 必ず |
| `items[].first` | 真偽 | 必ず |
| `items[].last` | 真偽 | 必ず |
| `items[].used` | 真偽 | 必ず |

1 件も無い時: 「まだ選んでいません。」、「全部使っています。」

断り:

- `Missing credentials`: ログインしてください。
- `Invalid or expired session`: ログインが切れました。もう一度ログインしてください。
- `Internal server error`: サーバの中で失敗しました。少し待ってから、もう一度行ってください。
- `auth required`: 管理者だけが使えます。管理者なのに出る時は、サーバの設定に、受け持つプロジェクトが入っていません。
- `userId required`: 利用者の番号を入れてください。

### `preferences.get`

1 人の、受け取り方の設定。段は `read`。使うパーツ: `preference-address`

今の口: `GET /api/notify/preferences`

| 渡す物 | 型 | 必須 | 中身 |
|---|---|---|---|
| `userId` | 文字 | 必須 | `{$props.userId}` |

| 受け取って使う欄 | 型 | 必ずあるか |
|---|---|---|
| `preferences.email` | 文字 (空あり) | 無い時がある |
| `preferences.id` | 文字 | 無い時がある |
| `preferences.lineCredentialName` | 文字 (空あり) | 無い時がある |
| `preferences.lineUserId` | 文字 (空あり) | 無い時がある |
| `preferences.slackUserId` | 文字 (空あり) | 無い時がある |

断り:

- `Missing credentials`: ログインしてください。
- `Invalid or expired session`: ログインが切れました。もう一度ログインしてください。
- `Internal server error`: サーバの中で失敗しました。少し待ってから、もう一度行ってください。
- `auth required`: 管理者だけが使えます。管理者なのに出る時は、サーバの設定に、受け持つプロジェクトが入っていません。
- `userId required`: 利用者の番号を入れてください。

設定が無い人も、知らない番号の人も、空の設定で返る。

## 行う

### `preferences.move-channel`

試す順番を 1 つ動かす。段は `human`。行う前に確かめる。使うパーツ: `preference-order`

**Nuntius (Node) に、まだ口が無い。** 同上。 想定する口: `POST /api/notify/preferences/order/:channel/move`

| 渡す物 | 型 | 必須 | 中身 |
|---|---|---|---|
| `userId` | 文字 | 必須 | `{$props.userId}` |
| `channel` | `slack` `discord` `discord_bot` `line` `webhook` `email` `sms` `alexa` `voice` `web` `webpush` | 必須 | `{channel}` |
| `to` | `up` `down` | 必須 | `up`、`down` |

答えの中身は使わない。行えたかどうかだけを見る。

断り:

- `Missing credentials`: ログインしてください。
- `Invalid or expired session`: ログインが切れました。もう一度ログインしてください。
- `Internal server error`: サーバの中で失敗しました。少し待ってから、もう一度行ってください。
- `auth required`: 管理者だけが使えます。管理者なのに出る時は、サーバの設定に、受け持つプロジェクトが入っていません。
- `userId required`: 利用者の番号を入れてください。

### `preferences.set-channel`

試す送り方に足すか、外す。足した物は最後になる。段は `human`。行う前に確かめる。使うパーツ: `preference-order`

**Nuntius (Node) に、まだ口が無い。** 今の口は、並びの全部を受ける。1 つだけを変える形が無い。 想定する口: `PUT /api/notify/preferences/order/:channel`

| 渡す物 | 型 | 必須 | 中身 |
|---|---|---|---|
| `userId` | 文字 | 必須 | `{$props.userId}` |
| `channel` | `slack` `discord` `discord_bot` `line` `webhook` `email` `sms` `alexa` `voice` `web` `webpush` | 必須 | `{channel}` |
| `used` | 真偽 | 必須 | `false`、`true` |

答えの中身は使わない。行えたかどうかだけを見る。

断り:

- `Missing credentials`: ログインしてください。
- `Invalid or expired session`: ログインが切れました。もう一度ログインしてください。
- `Internal server error`: サーバの中で失敗しました。少し待ってから、もう一度行ってください。
- `auth required`: 管理者だけが使えます。管理者なのに出る時は、サーバの設定に、受け持つプロジェクトが入っていません。
- `userId required`: 利用者の番号を入れてください。

### `preferences.save`

1 人の宛先を直す。この人への通知が、ここへ届く。段は `human`。行う前に確かめる。使うパーツ: `preference-address`

今の口: `PUT /api/notify/preferences`

| 渡す物 | 型 | 必須 | 中身 |
|---|---|---|---|
| `lineUserId` | 文字 | 任意 | 入力欄「LINE の利用者の番号」 |
| `lineCredentialName` | 文字 | 任意 | 入力欄「LINE で使う鍵の名前」 |
| `slackUserId` | 文字 | 任意 | 入力欄「Slack の利用者の番号」 |
| `email` | 文字 | 任意 | 入力欄「メール」 |
| `userId` | 文字 | 必須 | `{$props.userId}` |

答えの中身は使わない。行えたかどうかだけを見る。

断り:

- `Missing credentials`: ログインしてください。
- `Invalid or expired session`: ログインが切れました。もう一度ログインしてください。
- `Internal server error`: サーバの中で失敗しました。少し待ってから、もう一度行ってください。
- `auth required`: 管理者だけが使えます。管理者なのに出る時は、サーバの設定に、受け持つプロジェクトが入っていません。
- `userId required`: 利用者の番号を入れてください。

null を送ると、前の値が残る。消す時は、空の文字を送る。

## 移る先

`#preferences`
