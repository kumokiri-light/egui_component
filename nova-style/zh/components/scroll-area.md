# Scroll Area

为溢出内容提供精心设计的滚动视口。

```rust
pub fn preview(ui: &mut egui::Ui, theme: &Theme) {
    ui.set_width(220.0);
    scroll_area::render(
        ui,
        "tags",
        scroll_area::ScrollAxes::Vertical,
        |ui| {
            ui.set_width(ui.available_width());
            text::render(ui, "Tags", text::Style::new(theme).size(theme.text_size.md), Default::default());
            ui.add_space(8.0);
            for index in (1..=40).rev() {
                ui.label(format!("v1.2.0-beta.{index}"));
                separator::render(ui, 1.0);
            }
        },
        scroll_area::Style::new_with_frame(theme).max_height(240.0),
        Default::default(),
    );
}
```

## API

```rust
pub fn scroll_to_bottom(ctx: &Context, id: Id)

pub fn render(
    ui: &mut Ui,
    id_salt: impl egui::AsIdSalt,
    scroll_axes: ScrollAxes,
    renderer: impl FnOnce(&mut Ui),
    style: Style,
    options: Options,
) -> Response

pub fn mutate_style(ctx: &Context)
```

| 函数 | 说明 |
| --- | --- |
| `scroll_to_bottom` | 在接下来的几帧把这个 id 的区域滚到底部。 |
| `render` | 绘制滚动区域。 |
| `mutate_style` | 把本库的滚动条样式应用到整个 context。 |

`render` 的参数：

| 参数 | 类型 | 说明 |
| --- | --- | --- |
| `ui` | `&mut Ui` | 绘制所在的 `Ui`。 |
| `id_salt` | `impl egui::AsIdSalt` | 在帧之间保存滚动位置。 |
| `scroll_axes` | `ScrollAxes` | 纵向、横向或两者。 |
| `renderer` | `impl FnOnce(&mut Ui)` | 绘制内容。 |
| `style` | `Style` | 外观；从预设开始。 |
| `options` | `Options` | 外观以外的行为；用 `Default::default()` 取默认值。 |

最小示例：

```rust
pub fn scroll_area(ui: &mut Ui, theme: &Theme) {
    scroll_area::render(
        ui,
        "log",
        scroll_area::ScrollAxes::Vertical,
        |ui| {
            for line in 1..=100 {
                ui.label(format!("Line {line}"));
            }
        },
        scroll_area::Style::new_with_frame(theme).max_height(200.0),
        scroll_area::Options::default(),
    );
}
```

## Style

预设：`new` `new_with_frame`。所有字段都是公开的，传入前可以修改预设。

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `outer_frame` | `Frame` | 区域外的边框和背景。 |
| `inner_frame` | `Frame` | 内容四周、在滚动范围之内的边距。 |
| `max_height` | `Option<f32>` | 最多长到这个高度；`None` 为剩余空间。 |
| `min_height` | `Option<f32>` | 最小高度。 |
| `auto_shrink` | `[bool; 2]` | 每个方向在内容较少时是否收缩。 |

## Options

| 字段 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `scroll_offset` | `Option<egui::Vec2>` | `None` | 滚动到这个偏移。 |
| `stick_to_bottom` | `bool` | `false` | 内容增加时保持在底部，直到用户向上滚动。 |
| `global_style` | `bool` | `false` | 滚动条样式交给 context，由 `mutate_style` 设置。 |

## 无障碍

- **读屏器读作：** 没有自己的角色，里面的内容照常读出。
- **键盘：** 自己不获得焦点；焦点移到里面的控件时会滚动到可见处。
- **名称来源：** 无。


