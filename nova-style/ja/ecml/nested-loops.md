# ネストしたリスト

行が自分のリストを登録すると、リストの中にリストを作れます。

```ecml
<layout item_spacing.y="14.0">
    <layout e-for="project in projects" id="project" item_spacing.y="6.0">
        <layout main_dir="left_to_right" item_spacing.x="8.0" cross_align="center">
            <text size="heading">{{ project.name }}</text>
            <text>{{ project.open }} open</text>
            <button size="sm" variant="outline" @click="project.add">Add task</button>
        </layout>
        <layout e-for="task in project.tasks" id="task" main_dir="left_to_right" item_spacing.x="8.0" cross_align="center">
            <checkbox e-model="task.done" />
            <text_edit id="title" e-model="task.title" variant="flushed" width="160.0" />
            <button size="sm" variant="ghost" @click="task.remove">Delete</button>
        </layout>
    </layout>
</layout>
```

## 使い方

リストはリフレクションなしでネストできます。行 `builder` の `.list` で子リストを登録すると、`e-for="task in project.tasks"` の `project.tasks` はその登録に解決されます。`project.name` が行バインディングに解決されるのと同じ仕組みです。

子リストの読み取り関数は親の行を受け取り、検索関数は変更可能な親の行の中を探すので、書き戻しは階層ごとに位置を特定します。子の行の handler はキーパス、ここでは (プロジェクト名, タスク `id`) を受け取ります。

内側のループからも外側のエイリアスを使えますが、内側のエイリアスは外側と別の名前にする必要があります。最も外側のループ内での書き戻しは、そのループの終了時に反映され、重複キーは同じ親の行の中でだけ確認されます。

## Rust 側

```rust
rs
```
