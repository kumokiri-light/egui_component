# Card

将相关内容和控件组合在柔和的容器中。

```rust
pub fn preview(ui: &mut egui::Ui, theme: &Theme) {
    card::render(
        ui,
        |ui| {
            ui.set_width(320.0);
            let title = text::Style::new(theme)
                .size(theme.text_size.lg)
                .font_weight(FontWeight::Medium);
            text::render(ui, "Create a project", title, Default::default());
            let muted = text::Style::new(theme).color(theme.colors.gray.l6);
            text::render(ui, "Deploy a new project in one click.", muted, Default::default());
            ui.add_space(12.0);
            let vertical = field::Style::new(theme).direction(field::FieldDirection::Vertical);
            with_state(ui, String::new(), |ui, name: &mut String| {
                field::render(
                    ui,
                    "Name",
                    |ui| {
                        let style = text_edit::Style::new_outline_md(theme).width(Some(ui.available_width()));
                        let options = text_edit::Options::default().placeholder("My project");
                        text_edit::render(ui, name, style, options)
                    },
                    vertical,
                );
            });
            ui.add_space(12.0);
            ui.horizontal(|ui| {
                button::render(ui, "Cancel", button::Style::new_outline_md(theme), Default::default());
                button::render(ui, "Deploy", button::Style::new_solid_md(theme), Default::default());
            });
        },
        card::Style::new_md(theme),
    );
}
```

## 尺寸

`sm`、`md`、`lg` 改变内边距和圆角。

```rust
pub fn sizes(ui: &mut egui::Ui, theme: &Theme) {
    ui.horizontal_top(|ui| {
        for (label, style) in [
            ("Small", card::Style::new_sm(theme)),
            ("Medium", card::Style::new_md(theme)),
            ("Large", card::Style::new_lg(theme)),
        ] {
            card::render(ui, |ui| ui.label(label), style);
        }
    });
}
```

## API

```rust
pub fn render<R>(
    ui: &mut Ui,
    renderer: impl FnOnce(&mut Ui) -> R,
    style: Style,
) -> egui::InnerResponse<R>
```

`render` 的参数：

| 参数 | 类型 | 说明 |
| --- | --- | --- |
| `ui` | `&mut Ui` | 绘制所在的 `Ui`。 |
| `renderer` | `impl FnOnce(&mut Ui) -> R` | 绘制卡片内容。 |
| `style` | `Style` | 外观；从预设开始。 |

最小示例：

```rust
pub fn card(ui: &mut Ui, theme: &Theme) {
    card::render(
        ui,
        |ui| ui.label("Inside a card"),
        card::Style::new(theme, CardSize::Md),
    );
}
```

## Style

预设：`new` `new_sm` `new_md` `new_lg`。所有字段都是公开的，传入前可以修改预设。

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `frame` | `egui::Frame` | 卡片的框：内边距、填充、边框和圆角。 |

## 无障碍

- **读屏器读作：** 没有自己的角色，里面的内容照常读出。
- **键盘：** 不获得焦点。
- **名称来源：** 无；需要名称时在里面放一个标题。

> 示例里的 `with_state` 是 gallery 的辅助函数，用来在帧之间保存一个值，实际应用里这个值放在你自己的状态里。
