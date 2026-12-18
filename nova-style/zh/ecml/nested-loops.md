# 嵌套列表

每一行也可以注册自己的列表，实现列表套列表。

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

## 用法

列表可以嵌套，不需要反射。行 `builder` 用 `.list` 注册子列表，`e-for="task in project.tasks"` 中的 `project.tasks` 会解析到这个注册项，就像 `project.name` 解析到行绑定一样。

子列表的读取函数拿到父行，查找函数在可变的父行里查找，所以写回会逐层定位。子行的 handler 收到 key 路径，这里是 (项目名, 任务 `id`)。内层循环仍然可以使用外层别名，内层别名不能与外层重名。最外层循环内任何位置的写回都在它结束时才写入，重复 key 只在同一个父行内检查。

## Rust 侧

```rust
// A row registers a child list: read gets the parent row, find searches it.
.list("projects", |s| Box::new(s.projects.iter()),
      |s, name| s.projects.iter_mut().find(|p| p.name == *name), |p| p.name.clone(),
      |project| project
          .bind("name", |_, p| p.name.clone())
          .list("tasks",
                |_, p| Box::new(p.tasks.iter()),
                |p, id| p.tasks.iter_mut().find(|t| t.id == *id),
                |t| t.id,
                |task| task
                    .model("done", |t| t.done, |t, value| t.done = value)
                    // Handlers receive the key path (project name, task id).
                    .on("remove", |s, (name, id)| { /* ... */ })))
```
