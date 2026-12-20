# Virtual List

只绘制视口附近的行，适合成千上万行的列表。

```rust
pub fn preview(ui: &mut egui::Ui) {
    ui.set_width(280.0);
    ScrollArea::vertical()
        .id_salt("rows")
        .style(ScrollAreaStyle::builder().framed(true).build(ui))
        .min_height(240.0)
        .max_height(240.0)
        .show(ui, |ui| {
            ui.set_width(ui.available_width());
            // Only the rows in view are laid out.
            VirtualList::new("rows").show(ui, 1..=10_000, |i| *i, |ui, i| {
                ui.label(format!("Row {i}"));
            });
        });
}
```

## API

### `VirtualList`

```rust
impl VirtualList {
    pub fn new(id_salt: impl egui::AsIdSalt) -> Self
    pub fn overscan(mut self, overscan: f32) -> Self
    pub fn estimated_height(mut self, height: f32) -> Self
    pub fn anchor(mut self, anchor: bool) -> Self
    pub fn show<T, K: egui::AsIdSalt>(self, ui: &mut Ui, rows: impl IntoIterator<Item = T>, key: impl Fn(&T) -> K, mut row: impl FnMut(&mut Ui, T)) -> egui::Response
}
```

| 方法 | 说明 |
| --- | --- |
| `new` | 一个列表；`id_salt` 在帧之间保存已测量的行。 |
| `overscan` | 视野边缘之外仍然绘制的距离。 |
| `estimated_height` | 测量前一行的高度。 |
| `anchor` | 上方的行高度变化时，保持视野里的内容不动。 |
| `show` | 绘制视野附近的行。key 用来区分行，使一行在其他行移动时保留测量的高度和状态。 |

最小示例：

```rust
pub fn virtual_list(ui: &mut Ui) {
    VirtualList::new("rows").show(
        ui,
        1..=10_000,
        |i| *i,
        |ui, i| {
            ui.label(format!("Row {i}"));
        },
    );
}
```

## 无障碍

- **读屏器读作：** 本身没有角色。只有视野附近绘制的行存在，屏幕阅读器只能到达这些行。
- **键盘：** 本身不获得焦点。
- **名称来源：** 没有。


