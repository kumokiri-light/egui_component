# Dialog

为需要关注的决定提供专注空间。

```rust
pub fn preview(ui: &mut egui::Ui, theme: &Theme) {
    with_state(ui, false, |ui, open: &mut bool| {
        if button::render(ui, "Edit profile", button::Style::new_outline_md(theme), Default::default())
            .clicked()
        {
            *open = true;
        }
        let response = dialog::render(
            ui.ctx(),
            ui.scope_id().with("dialog"),
            *open,
            |slots| {
                slots.header(|ui| {
                    modal::render_header(ui, theme, "Edit profile", Default::default());
                });
                slots.body(|ui| {
                    let muted = text::Style::new(theme).color(theme.colors.gray.l6);
                    let body = "Make changes to your profile here. Save when you're done.";
                    text::render(ui, body, muted, Default::default());
                });
                slots.footer(|ui| {
                    ui.with_layout(egui::Layout::right_to_left(egui::Align::Center), |ui| {
                        // `ui.close()` asks the dialog to close, like the close button.
                        if button::render(ui, "Save", button::Style::new_solid_md(theme), Default::default())
                            .clicked()
                        {
                            ui.close();
                        }
                        if button::render(ui, "Cancel", button::Style::new_outline_md(theme), Default::default())
                            .clicked()
                        {
                            ui.close();
                        }
                    });
                });
            },
            dialog::Style::new(theme),
            Default::default(),
        );
        if response.should_close() {
            *open = false;
        }
    });
}
```

## API

```rust
pub fn render<'a, R>(
    ctx: &Context,
    id: impl std::hash::Hash + std::fmt::Debug,
    open: bool,
    renderer: impl FnOnce(&mut Slots<'a>) -> R,
    style: Style,
    options: Options<'_>,
) -> DialogResponse<R>
```

`render` 的参数：

| 参数 | 类型 | 说明 |
| --- | --- | --- |
| `ctx` | `&Context` | `egui::Context`；它画在自己的图层里。 |
| `id` | `impl std::hash::Hash + std::fmt::Debug` | 在帧之间保存焦点和尺寸。 |
| `open` | `bool` | 是否显示；`should_close()` 时设为 `false`。 |
| `renderer` | `impl FnOnce(&mut Slots<'a>) -> R` | 通过 `Slots` 填充标题、内容和底部。 |
| `style` | `Style` | 外观；从预设开始。 |
| `options` | `Options<'_>` | 外观以外的行为；用 `Default::default()` 取默认值。 |

最小示例：

```rust
pub fn dialog(ui: &mut Ui, theme: &Theme, open: &mut bool) {
    let response = dialog::render(
        ui.ctx(),
        "confirm",
        *open,
        |slots| {
            slots.header(|ui| {
                modal::render_header(ui, theme, "Delete file?", Default::default());
            });
            slots.body(|ui| {
                ui.label("This cannot be undone.");
            });
        },
        dialog::Style::new(theme),
        dialog::Options::default(),
    );
    if response.should_close() {
        *open = false;
    }
}
```

### `DialogResponse`

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `inner` | `Option<R>` | 内容闭包的返回值，仅在绘制时有。 |
| `response` | `Option<egui::Response>` | 对话框区域的 `Response`，仅在绘制时有。 |

## Style

预设：`new`。所有字段都是公开的，传入前可以修改预设。

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `frame` | `egui::Frame` | 填充、边框、边距和阴影。 |
| `size` | `(f32, f32)` | 宽度和高度；高度为 `0.0` 时按内容决定。 |
| `backdrop_color` | `egui::Color32` | 盖在后方页面上的颜色。 |

## Options

| 字段 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `aria_label` | `Option<&'a str>` | `None` | 屏幕阅读器读出的名称，相当于 `aria-label`；不会画出来。 |
| `close_on_escape` | `bool` | `true` | 按 Escape 请求关闭。 |
| `close_on_backdrop` | `bool` | `true` | 点击遮罩请求关闭。 |

## 无障碍

- **读屏器读作：** 模态对话框。
- **键盘：** 打开时焦点移进去，Tab 和 Shift+Tab 只在里面循环，关闭时焦点回到打开它的控件。Escape 请求关闭，除非关掉了 `close_on_escape`。
- **名称来源：** 标题用 `modal::render_header` 时取它的标题；否则取 `aria_label`。

> 示例里的 `with_state` 是 gallery 的辅助函数，用来在帧之间保存一个值，实际应用里这个值放在你自己的状态里。
