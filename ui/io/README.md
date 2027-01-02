# シーンごとの IN/OUT

<!-- node ui/tools/build.mjs が作る。手で直さない -->

シーンが、どの操作に何を渡し、答えのどの欄を使うか。宣言と操作の形から作る。同じ名前の `.json` は機械が読む物、`.md` は人が読む物で、中身は同じ。

| シーン | 題 | 読む | 行う | まだ口が無い物 |
|---|---|---|---|---|
| [`credential-servers`](credential-servers.md) | BOT が入っているサーバ | 1 | 0 |  |
| [`credentials`](credentials.md) | 送り先の鍵 | 2 | 3 | 1 |
| [`destination`](destination.md) | 送る先を選ぶ | 3 | 1 |  |
| [`pattern`](pattern.md) | ひな形 1 つ | 3 | 8 | 8 |
| [`pattern-new`](pattern-new.md) | ひな形を作る | 0 | 1 |  |
| [`patterns`](patterns.md) | 通知のひな形 | 2 | 1 |  |
| [`preference`](preference.md) | 1 人の受け取り方 | 2 | 3 | 3 |
| [`preferences`](preferences.md) | 受け取り方 | 1 | 1 |  |
