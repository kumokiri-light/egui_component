# Virtual List

只绘制视口附近的行，适合成千上万行的列表。

```rust
pub fn preview(ui: &mut egui::Ui, theme: &Theme) {
    ui.set_width(280.0);
    scroll_area::render(
        ui,
        "rows",
        scroll_area::ScrollAxes::Vertical,
        |ui| {
            ui.set_width(ui.available_width());
            // Only the rows in view are laid out.
            virtual_list::render(ui, "rows", virtual_list::Options::default(), 1..=10_000, |i| *i, |ui, i| {
                ui.label(format!("Row {i}"));
            });
        },
        scroll_area::Style::new_with_frame(theme).min_height(240.0).max_height(240.0),
        Default::default(),
    );
}
```

## API

```rust
pub fn render<T, K: egui::AsIdSalt>(
    ui: &mut Ui,
    id_salt: impl egui::AsIdSalt,
    options: Options,
    rows: impl IntoIterator<Item = T>,
    key: impl Fn(&T) -> K,
    mut row: impl FnMut(&mut Ui, T),
) -> egui::Response
```

`render` 的参数：

| 参数 | 类型 | 说明 |
| --- | --- | --- |
| `ui` | `&mut Ui` | 绘制所在的 `Ui`。 |
| `id_salt` | `impl egui::AsIdSalt` | 在帧之间保存已测量的行。 |
| `options` | `Options` | 外观以外的行为；用 `Default::default()` 取默认值。 |
| `rows` | `impl IntoIterator<Item = T>` | 各行数据。 |
| `key` | `impl Fn(&T) -> K` | 区分各行，让行在其他行移动时保留测得的高度。 |
| `row` | `impl FnMut(&mut Ui, T)` | 绘制一行。 |

最小示例：

```rust
pub fn virtual_list(ui: &mut Ui) {
    let options = virtual_list::Options::default();
    virtual_list::render(
        ui,
        "rows",
        options,
        1..=10_000,
        |i| *i,
        |ui, i| {
            ui.label(format!("Row {i}"));
        },
    );
}
```

## Options

| 字段 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `overscan` | `f32` | `120.0` | 视口每侧之外仍绘制多远的行。 |
| `estimated_height` | `f32` | `24.0` | 行在测量前的高度。 |
| `anchor` | `bool` | `true` | 上方的行高度变化时，保持视口内的内容不动。 |

## 无障碍

- **读屏器读作：** 没有自己的角色。只有视口附近画出来的行存在，读屏器也只能读到这些行。
- **键盘：** 自己不获得焦点。
- **名称来源：** 无。


