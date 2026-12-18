# Lists with e-for

Repeat an element for each row of a list that Rust registers.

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

## Usage

`e-for="todo in todos"` repeats an element once per row of a list registered with `.list` in Rust, and is allowed on any element except the root. The read accessor returns an iterator, so filtering and sorting stay in Rust. Rows are identified by a key from Rust rather than by position, so focus and edits follow a row when rows are added, removed or reordered.

Inside the loop, `todo.name` reaches only the row's own registrations, and row events are written `@click="todo.remove"`; the handler receives that row's key. Model edits inside a loop are applied when the loop finishes, so later controls in the same row show the new value on the next pass. Only the first row with each key is shown, and duplicates are reported.

Lists can also nest; see [Nested lists](nested-loops.md). Give the `e-for` element an explicit `id` so focus inside rows survives template edits.

## In Rust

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
