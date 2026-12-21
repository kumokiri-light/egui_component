# Scroll Area

为溢出内容提供精心设计的滚动视口。

```rust
pub fn preview(ui: &mut egui::Ui) {
    ui.set_width(220.0);
    let heading = TextStyle {
        font: Font::new(egui_component::theme::current(ui).text_size.md, FontWeight::Regular),
        ..TextStyle::builder().build(ui)
    };
    let framed = ScrollAreaStyle::builder().framed(true).build(ui);
    ScrollArea::vertical()
        .id_salt("tags")
        .style(framed)
        .max_height(240.0)
        .show(ui, |ui| {
            ui.set_width(ui.available_width());
            ui.add(Text::new("Tags").style(heading));
            ui.add_space(8.0);
            for index in (1..=40).rev() {
                ui.label(format!("v1.2.0-beta.{index}"));
                ui.add(Separator::new());
            }
        });
}
```

## API

### `ScrollArea`

```rust
impl ScrollArea {
    pub fn vertical() -> Self
    pub fn horizontal() -> Self
    pub fn both() -> Self
    pub fn id_salt(mut self, id_salt: impl egui::AsIdSalt) -> Self
    pub fn style(mut self, style: ScrollAreaStyle) -> Self
    pub fn max_height(mut self, height: f32) -> Self
    pub fn min_height(mut self, height: f32) -> Self
    pub fn auto_shrink(mut self, axes: [bool; 2]) -> Self
    pub fn scroll_offset(mut self, offset: egui::Vec2) -> Self
    pub fn stick_to_bottom(mut self, stick: bool) -> Self
    pub fn global_style(mut self, global_style: bool) -> Self
    pub fn id(ui: &Ui, id_salt: impl egui::AsIdSalt) -> Id
    pub fn show<R>(self, ui: &mut Ui, add_contents: impl FnOnce(&mut Ui) -> R) -> InnerResponse<R>
}
```

| 方法 | 说明 |
| --- | --- |
| `vertical` | 上下滚动的区域。 |
| `horizontal` | 左右滚动的区域。 |
| `both` | 两个方向都能滚动的区域。 |
| `id_salt` | 区分同一个 `Ui` 里的多个滚动区域，并保存滚动位置。 |
| `style` | 外观。`XStyle::builder().build(ui)` 给出主题的外观；传入前可以改任意字段。 |
| `max_height` | 最多长到这个高度；默认是剩余空间。 |
| `min_height` | 最小高度。 |
| `auto_shrink` | 每个方向上内容少时是否收缩。 |
| `scroll_offset` | 这一帧滚动到这个偏移。 |
| `stick_to_bottom` | 内容增长时停在底部，直到用户向上滚动。 |
| `global_style` | 把滚动条样式交给上下文，和 `mutate_style` 设置的一样。 |
| `id` | `Ui` 里带这个 `id_salt` 的区域的响应 id，用于 `scroll_to_bottom`。 |
| `show` | 绘制内容；响应覆盖整个区域，包括框。 |

### 函数

```rust
pub fn scroll_to_bottom(ctx: &Context, id: Id)

pub fn mutate_style(ctx: &Context)
```

| 函数 | 说明 |
| --- | --- |
| `scroll_to_bottom` | 在接下来几帧把这个 id 的区域滚到底部。 |
| `mutate_style` | 把这个库的滚动条样式应用到整个上下文。 |

最小示例：

```rust
pub fn scroll_area(ui: &mut Ui) {
    ScrollArea::vertical()
        .id_salt("log")
        .max_height(200.0)
        .show(ui, |ui| {
            for line in 1..=100 {
                ui.label(format!("Line {line}"));
            }
        });
}
```

## 样式

样式是普通数据。`XStyle::builder()` 接收构成样式的选项，比如变体、尺寸和颜色，每项都有默认值；`build(ui)` 按 `Ui` 当前的浅色或深色模式，从 `egui_component::set_theme` 设置的主题解析出样式。结果的所有字段都是公开的，可以用结构体更新语法改任意字段，`XStyle { width: 200.0, ..XStyle::builder().build(ui) }`，再传给 `.style()`。

### `ScrollAreaStyle`

```rust
impl ScrollAreaStyle {
    pub fn builder() -> ScrollAreaStyleBuilder
}

impl ScrollAreaStyleBuilder {
    pub fn framed(mut self, framed: bool) -> Self
    pub fn build(self, ui: &Ui) -> ScrollAreaStyle
}
```

| 方法 | 说明 |
| --- | --- |
| `builder` | 普通视口；`framed` 时放在主题的卡片框里。 |
| `framed` | 放进主题的卡片边框里并留一点内边距；不设置时是普通视口。 |
| `build` | 按 `Ui` 的浅色或深色模式，从 `set_theme` 设置的主题解析这些选项。 |

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `outer_frame` | `Frame` | 区域四周的边框和背景。 |
| `inner_frame` | `Frame` | 内容四周的边距，在滚动范围内。 |

## 无障碍

- **读屏器读作：** 本身没有角色；里面的内容照常读出。
- **键盘：** 本身不获得焦点；焦点移到里面的控件时会把它滚进视野。
- **名称来源：** 没有。


