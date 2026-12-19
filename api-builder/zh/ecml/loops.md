# 用 e-for 渲染列表

按 Rust 注册的列表逐行重复一个元素。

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

## 用法

`e-for="todo in todos"` 会按 Rust 中用 `.list` 注册的列表逐行重复所在元素，可以用在除根元素以外的任何元素上。读取函数返回迭代器，所以筛选和排序都在 Rust 中完成。每一行由 Rust 提供的 key 标识，而不是按位置，因此增删或重排行时，焦点和编辑状态会跟着行走。

循环内的 `todo.name` 只能访问该行自己的注册项，行事件写作 `@click="todo.remove"`，handler 会收到这一行的 key。循环内的 `model` 编辑在循环结束时才写回，所以同一行里后面的控件要到下一个 pass 才显示新值。相同 key 只显示第一行，重复的会被报告。

列表也可以嵌套，见[嵌套列表](nested-loops.md)。给 `e-for` 元素加上显式 `id`，这样修改模板后行内的焦点也能保留。

## Rust 侧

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
