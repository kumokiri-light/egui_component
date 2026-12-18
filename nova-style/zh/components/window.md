# Window

可拖动的浮动面板，带标题栏和关闭按钮。

```rust
pub fn preview(ui: &mut egui::Ui, theme: &Theme) {
    with_state(ui, false, |ui, open: &mut bool| {
        if button::render(ui, "Open window", button::Style::new_outline_md(theme), Default::default()).clicked() {
            *open = true;
        }
        if *open {
            let id = ui.scope_id().with("window");
            window::render(
                ui.ctx(),
                id,
                Some(open),
                |ui, _| {
                    ui.label("Inspector");
                },
                |ui, _| {
                    // The body has no padding of its own, so give it some.
                    egui::Frame::NONE
                        .inner_margin(egui::Margin {
                            left: 12,
                            right: 12,
                            top: 4,
                            bottom: 12,
                        })
                        .show(ui, |ui| {
                            ui.label("Drag the header to move the window.");
                        });
                },
                window::Style::new(theme),
                window::Options {
                    init_pos: ui.min_rect().left_top() + egui::vec2(0.0, 48.0),
                    ..Default::default()
                },
            );
        }
    });
}
```

## API

```rust
pub fn render(
    ctx: &Context,
    id: egui::Id,
    mut open: Option<&mut bool>,
    title: impl FnOnce(&mut Ui, &mut WindowState),
    content: impl FnOnce(&mut Ui, &mut WindowState),
    style: Style,
    options: Options<'_>,
)
```

`render` 的参数：

| 参数 | 类型 | 说明 |
| --- | --- | --- |
| `ctx` | `&Context` | `egui::Context`；它画在自己的图层里。 |
| `id` | `egui::Id` | 在帧之间保存位置和尺寸。 |
| `open` | `Option<&mut bool>` | 是否打开；关闭按钮把它设为 `false`。`None` 时没有关闭按钮。 |
| `title` | `impl FnOnce(&mut Ui, &mut WindowState)` | 绘制标题栏的标题。 |
| `content` | `impl FnOnce(&mut Ui, &mut WindowState)` | 绘制内容。 |
| `style` | `Style` | 外观；从预设开始。 |
| `options` | `Options<'_>` | 外观以外的行为；用 `Default::default()` 取默认值。 |

最小示例：

```rust
pub fn window(ctx: &egui::Context, theme: &Theme, open: &mut bool) {
    window::render(
        ctx,
        egui::Id::unique("inspector"),
        Some(open),
        |ui, _| {
            ui.label("Inspector");
        },
        |ui, _| {
            ui.label("Window content");
        },
        window::Style::new(theme),
        window::Options::default(),
    );
}
```

### `WindowState`

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `pos` | `egui::Pos2` | 当前位置。 |
| `is_collapsed` | `bool` | 是否折叠。 |
| `is_open` | `bool` | 是否打开。 |
| `min_size` | `egui::Vec2` | 能缩放到的最小尺寸。 |
| `header_title_width` | `f32` | 标题的宽度。 |

## Style

预设：`new`。所有字段都是公开的，传入前可以修改预设。

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `frame` | `egui::Frame` | 填充、边框、边距和阴影。 |
| `header_frame` | `egui::Frame` | 标题栏的框。 |
| `min_width` | `Option<f32>` | 能缩放到的最小宽度；`None` 为标题栏宽度。 |
| `min_height` | `Option<f32>` | 能缩放到的最小高度；`None` 为标题栏加内容的高度。 |
| `width` | `Option<f32>` | 固定宽度，不能缩放；`None` 可以缩放。 |
| `height` | `Option<f32>` | 固定高度，不能缩放；`None` 可以缩放。 |
| `header_height` | `f32` | 标题栏高度。 |
| `close_button_style` | `icon_button::Style` | 关闭按钮的样式。 |

## Options

| 字段 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `init_pos` | `egui::Pos2` | `pos2(150.0, 150.0)` | 第一次显示的位置。 |
| `collapsible` | `bool` | `true` | 能否折叠。 |
| `close_aria_label` | `&'a str` | `"Close"` | 关闭按钮给屏幕阅读器读出的名称。 |
| `collapse_aria_label` | `&'a str` | `"Collapse"` | 折叠按钮给屏幕阅读器读出的名称。 |

## 无障碍

- **读屏器读作：** 标题栏里有一个折叠开关（展开按钮，标记是否展开）和一个关闭按钮。
- **键盘：** 标题栏的按钮都是 Tab 停靠点；Space 或 Enter 按下。
- **名称来源：** 折叠开关取 `collapse_aria_label`，关闭按钮取 `close_aria_label`；标题是你自己画的内容。

> 示例里的 `with_state` 是 gallery 的辅助函数，用来在帧之间保存一个值，实际应用里这个值放在你自己的状态里。
