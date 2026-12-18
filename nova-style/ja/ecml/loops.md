# e-for でリストを描画

Rust が登録したリストの行ごとに要素を繰り返します。

```ecml
<layout item_spacing.y="8.0">
    <layout main_dir="left_to_right" item_spacing.x="8.0">
        <text_edit id="new_todo" e-model="new_title" placeholder="What needs doing?" width="200.0" />
        <button :disabled="!can_add" @click="add">Add</button>
    </layout>
    <layout e-for="todo in todos" id="todo_row" main_dir="left_to_right" item_spacing.x="8.0" cross_align="center">
        <checkbox e-model="todo.done" />
        <text_edit id="title" e-model="todo.title" variant="flushed" width="180.0" />
        <button size="sm" variant="ghost" @click="todo.remove">Delete</button>
    </layout>
    <layout main_dir="left_to_right" item_spacing.x="8.0" cross_align="center">
        <text>{{ remaining }} left</text>
        <switch size="sm" e-model="hide_done" />
        <text>Hide done</text>
    </layout>
</layout>
```

## 使い方

`e-for="todo in todos"` は、Rust の `.list` で登録したリストの行ごとに要素を繰り返します。ルート要素以外のどの要素にも使えます。読み取り関数はイテレータを返すので、絞り込みや並べ替えは Rust で行います。

行は位置ではなく Rust が返す key で識別されるため、行の追加・削除・並べ替えをしても、フォーカスと編集状態は行についていきます。ループ内の `todo.name` はその行の登録項目にだけアクセスでき、行イベントは `@click="todo.remove"` と書きます。

handler はその行の key を受け取ります。ループ内の `model` の編集はループの終了時に書き戻されるため、同じ行の後ろにあるコントロールには次の pass で新しい値が表示されます。同じ key の行は最初の 1 行だけが表示され、重複は報告されます。リストはネストもできます。

[ネストしたリスト](nested-loops.md)を参照してください。`e-for` の要素に明示的な `id` を付けると、テンプレートを編集しても行内のフォーカスが保たれます。

## Rust 側

```rust
// Rust decides which rows to show and in what order; rows are found by key.
.list(
    "todos",
    |s| Box::new(s.todos.iter().filter(move |t| !(s.hide_done && t.done))),
    |s, id| s.todos.iter_mut().find(|t| t.id == *id),
    |t| t.id,
    |row| {
        row.model("done", |t| t.done, |t, value| t.done = value)
            .model("title", |t| t.title.clone(), |t, value| t.title = value)
            .on("remove", |s, id| s.todos.retain(|t| t.id != *id))
    },
)
```
