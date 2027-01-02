# ひな形 1 つ (`pattern`)

<!-- node ui/tools/build.mjs が作る。手で直さない -->

開く所: `#pattern`。Nuntius 自身の画面でだけ開ける

受け取る値 (`#pattern?名前=値`): `id`

必須パーツ:

- `pattern-edit`: 送る文を直します。
- `pattern-destination`: どこへ送る文かを確かめます。
- `pattern-test`: 使い始める前に、できあがりと届き方を確かめます。

## 読む

### `patterns.get`

ひな形 1 つ。段は `read`。使うパーツ: `pattern-destination`、`pattern-edit`、`pattern-mentions`、`pattern-test`、`pattern-variables`

今の口: `GET /api/templates/:id`

| 渡す物 | 型 | 必須 | 中身 |
|---|---|---|---|
| `id` | 文字 | 必須 | `{$props.id}` |

| 受け取って使う欄 | 型 | 必ずあるか |
|---|---|---|
| `body` | 文字 | 必ず |
| `channel` | `all` `slack` `discord` `discord_bot` `line` `webhook` `email` `sms` `alexa` `voice` `web` `webpush` | 必ず |
| `channelConfig.channelId` | 文字 | 無い時がある |
| `channelConfig.credentialName` | 文字 | 無い時がある |
| `channelConfig.from` | 文字 | 無い時がある |
| `channelConfig.replyTo` | 文字 | 無い時がある |
| `channelConfig.serverId` | 文字 | 無い時がある |
| `description` | 文字 (空あり) | 必ず |
| `locale` | 文字 | 必ず |
| `name` | 文字 | 必ず |
| `subject` | 文字 (空あり) | 必ず |
| `variables[].example` | 文字 | 無い時がある |
| `variables[].label` | 文字 | 無い時がある |
| `variables[].name` | 文字 | 必ず |
| `variables[].required` | 真偽 | 無い時がある |

1 件も無い時: 「説明を付けた物は、まだありません。」

断り:

- `Missing credentials`: ログインしてください。
- `Invalid or expired session`: ログインが切れました。もう一度ログインしてください。
- `Internal server error`: サーバの中で失敗しました。少し待ってから、もう一度行ってください。
- `Project token required`: 管理者だけが使えます。管理者なのに出る時は、サーバの設定に、受け持つプロジェクトが入っていません。
- `Template not found`: このひな形は、もうありません。一覧から選び直してください。

### `patterns.mentions`

このひな形で使える、呼びかける相手。段は `read`。使うパーツ: `pattern-mentions`

**Nuntius (Node) に、まだ口が無い。** 今は画面の側が、全員と、つながっている人への呼びかけを自分で足し、Discord の分 (`POST /api/discord/mentions`) とつないでいる。1 つにして返す口が要る。Discord のほかは空で返す。warnings は、読めなかった物を日本語の文で返す。 想定する口: `GET /api/templates/:id/mentions`

| 渡す物 | 型 | 必須 | 中身 |
|---|---|---|---|
| `id` | 文字 | 必須 | `{$props.id}` |

| 受け取って使う欄 | 型 | 必ずあるか |
|---|---|---|
| `items[].key` | 文字 | 必ず |
| `items[].label` | 文字 | 必ず |
| `items[].type` | `role` `member` `channel` | 必ず |
| `warnings` | 文字の並び | 必ず |

1 件も無い時: 「呼びかけられる相手がいません。Discord を送る先に選ぶと出ます。」

断り:

- `Missing credentials`: ログインしてください。
- `Invalid or expired session`: ログインが切れました。もう一度ログインしてください。
- `Internal server error`: サーバの中で失敗しました。少し待ってから、もう一度行ってください。
- `Project token required`: 管理者だけが使えます。管理者なのに出る時は、サーバの設定に、受け持つプロジェクトが入っていません。
- `Template not found`: このひな形は、もうありません。一覧から選び直してください。

### `patterns.blanks`

文の中にある、差し替える所の名前。段は `read`。使うパーツ: `pattern-test`、`pattern-variables`

**Nuntius (Node) に、まだ口が無い。** 今は画面の側が、件名と本文から拾っている。unexplained は、文にあるのに説明が無い名前。 想定する口: `GET /api/templates/:id/blanks`

| 渡す物 | 型 | 必須 | 中身 |
|---|---|---|---|
| `id` | 文字 | 必須 | `{$props.id}` |

| 受け取って使う欄 | 型 | 必ずあるか |
|---|---|---|
| `names` | 文字の並び | 必ず |
| `unexplained` | 文字の並び | 必ず |

断り:

- `Missing credentials`: ログインしてください。
- `Invalid or expired session`: ログインが切れました。もう一度ログインしてください。
- `Internal server error`: サーバの中で失敗しました。少し待ってから、もう一度行ってください。
- `Project token required`: 管理者だけが使えます。管理者なのに出る時は、サーバの設定に、受け持つプロジェクトが入っていません。
- `Template not found`: このひな形は、もうありません。一覧から選び直してください。

## 行う

### `patterns.update`

ひな形の、送った項目だけを直す。段は `write`。使うパーツ: `pattern-edit`

今の口: `PUT /api/templates/:id`

| 渡す物 | 型 | 必須 | 中身 |
|---|---|---|---|
| `name` | 文字 | 任意 | 入力欄「ひな形の名前」 |
| `description` | 文字 | 任意 | 入力欄「説明 (ここだけで見えます)」 |
| `locale` | `ja` `en` `zh` | 任意 | 入力欄「言葉」 |
| `subject` | 文字 | 任意 | 入力欄「件名」 |
| `body` | 文字 | 任意 | 入力欄「本文」 |
| `id` | 文字 | 必須 | `{$props.id}` |

答えの中身は使わない。行えたかどうかだけを見る。

断り:

- `Missing credentials`: ログインしてください。
- `Invalid or expired session`: ログインが切れました。もう一度ログインしてください。
- `Internal server error`: サーバの中で失敗しました。少し待ってから、もう一度行ってください。
- `Project token required`: 管理者だけが使えます。管理者なのに出る時は、サーバの設定に、受け持つプロジェクトが入っていません。
- `Template not found`: このひな形は、もうありません。一覧から選び直してください。

送る先の細かい設定 (channelConfig) は、丸ごと置き換わる。

### `patterns.remove`

ひな形を消す。段は `human`。行う前に確かめる。使うパーツ: `pattern-edit`

今の口: `DELETE /api/templates/:id`

| 渡す物 | 型 | 必須 | 中身 |
|---|---|---|---|
| `id` | 文字 | 必須 | `{$props.id}` |

答えの中身は使わない。行えたかどうかだけを見る。

断り:

- `Missing credentials`: ログインしてください。
- `Invalid or expired session`: ログインが切れました。もう一度ログインしてください。
- `Internal server error`: サーバの中で失敗しました。少し待ってから、もう一度行ってください。
- `Project token required`: 管理者だけが使えます。管理者なのに出る時は、サーバの設定に、受け持つプロジェクトが入っていません。

無い番号でも、消したと返る。

### `patterns.add-mention`

本文の終わりに、呼びかけを足す。段は `write`。使うパーツ: `pattern-mentions`

**Nuntius (Node) に、まだ口が無い。** 今は画面の側が、本文と、相手の番号の対応の両方を書き換えている。 想定する口: `POST /api/templates/:id/mentions`

| 渡す物 | 型 | 必須 | 中身 |
|---|---|---|---|
| `id` | 文字 | 必須 | `{$props.id}` |
| `key` | 文字 | 必須 | `{key}` |

答えの中身は使わない。行えたかどうかだけを見る。

断り:

- `Missing credentials`: ログインしてください。
- `Invalid or expired session`: ログインが切れました。もう一度ログインしてください。
- `Internal server error`: サーバの中で失敗しました。少し待ってから、もう一度行ってください。
- `Project token required`: 管理者だけが使えます。管理者なのに出る時は、サーバの設定に、受け持つプロジェクトが入っていません。
- `Template not found`: このひな形は、もうありません。一覧から選び直してください。

### `patterns.set-mail`

メールの差出人と返信先を決める。段は `write`。使うパーツ: `pattern-destination`

**Nuntius (Node) に、まだ口が無い。** 今の口は、送る先の設定を丸ごと置き換える。欄の 2 つだけを直す形が無い。 想定する口: `PUT /api/templates/:id/mail`

| 渡す物 | 型 | 必須 | 中身 |
|---|---|---|---|
| `from` | 文字 | 任意 | 入力欄「差出人」 |
| `replyTo` | 文字 | 任意 | 入力欄「返信先」 |
| `id` | 文字 | 必須 | `{$props.id}` |

答えの中身は使わない。行えたかどうかだけを見る。

断り:

- `Missing credentials`: ログインしてください。
- `Invalid or expired session`: ログインが切れました。もう一度ログインしてください。
- `Internal server error`: サーバの中で失敗しました。少し待ってから、もう一度行ってください。
- `Project token required`: 管理者だけが使えます。管理者なのに出る時は、サーバの設定に、受け持つプロジェクトが入っていません。
- `Template not found`: このひな形は、もうありません。一覧から選び直してください。

### `patterns.remove-variable`

差し替える所の説明を消す。文は変わらない。段は `write`。使うパーツ: `pattern-variables`

**Nuntius (Node) に、まだ口が無い。** 同上。 想定する口: `DELETE /api/templates/:id/variables/:name`

| 渡す物 | 型 | 必須 | 中身 |
|---|---|---|---|
| `id` | 文字 | 必須 | `{$props.id}` |
| `name` | 文字 | 必須 | `{name}` |

答えの中身は使わない。行えたかどうかだけを見る。

断り:

- `Missing credentials`: ログインしてください。
- `Invalid or expired session`: ログインが切れました。もう一度ログインしてください。
- `Internal server error`: サーバの中で失敗しました。少し待ってから、もう一度行ってください。
- `Project token required`: 管理者だけが使えます。管理者なのに出る時は、サーバの設定に、受け持つプロジェクトが入っていません。
- `Template not found`: このひな形は、もうありません。一覧から選び直してください。

### `patterns.set-variable`

差し替える所の説明を足すか直す。段は `write`。使うパーツ: `pattern-variables`

**Nuntius (Node) に、まだ口が無い。** 今の口は、全部の並びを 1 度に受ける。1 つだけを直す形が無い。 想定する口: `PUT /api/templates/:id/variables/:name`

| 渡す物 | 型 | 必須 | 中身 |
|---|---|---|---|
| `name` | 文字 | 必須 | 入力欄「差し替える所の名前」 |
| `label` | 文字 | 任意 | 入力欄「見せる名前」 |
| `example` | 文字 | 任意 | 入力欄「例」 |
| `required` | 真偽 | 任意 | 入力欄「必ず入れる」 |
| `id` | 文字 | 必須 | `{$props.id}` |

答えの中身は使わない。行えたかどうかだけを見る。

断り:

- `Missing credentials`: ログインしてください。
- `Invalid or expired session`: ログインが切れました。もう一度ログインしてください。
- `Internal server error`: サーバの中で失敗しました。少し待ってから、もう一度行ってください。
- `Project token required`: 管理者だけが使えます。管理者なのに出る時は、サーバの設定に、受け持つプロジェクトが入っていません。
- `Template not found`: このひな形は、もうありません。一覧から選び直してください。

### `patterns.preview`

値を入れた文を見る。送らない。段は `write`。使うパーツ: `pattern-test`

**Nuntius (Node) に、まだ口が無い。** 口はあるが、値を名前の決まらない組で受ける。1 行に 1 つ「名前=値」と書いた文を受ける形が要る。 想定する口: `POST /api/templates/:id/render`

| 渡す物 | 型 | 必須 | 中身 |
|---|---|---|---|
| `values` | 文字 | 任意 | 入力欄「入れる値」 |
| `id` | 文字 | 必須 | `{$props.id}` |

| 受け取って使う欄 | 型 | 必ずあるか |
|---|---|---|
| `body` | 文字 | 必ず |
| `subject` | 文字 (空あり) | 必ず |

断り:

- `Missing credentials`: ログインしてください。
- `Invalid or expired session`: ログインが切れました。もう一度ログインしてください。
- `Internal server error`: サーバの中で失敗しました。少し待ってから、もう一度行ってください。
- `Project token required`: 管理者だけが使えます。管理者なのに出る時は、サーバの設定に、受け持つプロジェクトが入っていません。
- `Template not found`: このひな形は、もうありません。一覧から選び直してください。

### `patterns.test-send`

値を入れて、本物の送り先へ 1 通送る。段は `human`。行う前に確かめる。使うパーツ: `pattern-test`

**Nuntius (Node) に、まだ口が無い。** 口はあるが、値を名前の決まらない組で受ける。1 行に 1 つ「名前=値」と書いた文を受ける形が要る。 想定する口: `POST /api/templates/:id/test-send`

| 渡す物 | 型 | 必須 | 中身 |
|---|---|---|---|
| `values` | 文字 | 任意 | 入力欄「入れる値」 |
| `id` | 文字 | 必須 | `{$props.id}` |

| 受け取って使う欄 | 型 | 必ずあるか |
|---|---|---|
| `error` | 文字 | 無い時がある |
| `httpStatus` | 整数 | 無い時がある |
| `rendered.body` | 文字 | 必ず |
| `rendered.subject` | 文字 (空あり) | 必ず |
| `success` | 真偽 | 必ず |

断り:

- `Missing credentials`: ログインしてください。
- `Invalid or expired session`: ログインが切れました。もう一度ログインしてください。
- `Internal server error`: サーバの中で失敗しました。少し待ってから、もう一度行ってください。
- `Project token required`: 管理者だけが使えます。管理者なのに出る時は、サーバの設定に、受け持つプロジェクトが入っていません。
- `Template not found`: このひな形は、もうありません。一覧から選び直してください。
- `Pattern has no specific channel; cannot test-send`: 送る先が決まっていません。先に送る先を選んでください。

## 移る先

`#destination`、`#patterns`
