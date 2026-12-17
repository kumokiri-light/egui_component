# Nested lists

A row can register a list of its own, for lists inside lists.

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

## Usage

Lists can nest without reflection. A row registers a child list with `.list` on its row builder, and `e-for="task in project.tasks"` resolves `project.tasks` to that registration, just as `project.name` resolves to a row binding. The child read accessor receives the parent row, and its lookup searches the mutable parent row, so writes are located level by level.

Row handlers of child rows receive the key path, here (project name, task `id`). Inner loops can still use outer aliases, and an inner alias must differ from outer ones. Writes anywhere inside the outermost loop are applied when it finishes, and duplicate keys are checked within one parent row.

## In Rust

```rust
rs
```
