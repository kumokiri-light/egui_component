# Card

将相关内容和控件组合在柔和的容器中。

```rust
pub fn preview(ui: &mut egui::Ui) {
    Card::new().show(ui, |ui| {
        ui.set_width(320.0);
        let theme = egui_component::theme::current(ui);
        let body = TextStyle::builder().build(ui);
        let title = TextStyle {
            size: theme.text_size.lg,
            font_weight: FontWeight::Medium,
            ..body.clone()
        };
        ui.add(Text::new("Create a project").style(title));
        let muted = TextStyle {
            color: theme.colors.gray.l6,
            ..body
        };
        ui.add(Text::new("Deploy a new project in one click.").style(muted));
        ui.add_space(12.0);
        let vertical = FieldStyle {
            direction: FieldDirection::Vertical,
            ..FieldStyle::builder().build(ui)
        };
        with_state(ui, String::new(), |ui, name: &mut String| {
            Field::new("Name").style(vertical).show(ui, |ui| {
                ui.add(TextEdit::singleline(name).hint_text("My project"))
            });
        });
        ui.add_space(12.0);
        ui.horizontal(|ui| {
            let outline = ButtonStyle::builder().variant(ButtonVariant::Outline).build(ui);
            ui.add(Button::new("Cancel").style(outline));
            ui.add(Button::new("Deploy"));
        });
    });
}
```

## 尺寸

`sm`、`md`、`lg` 改变内边距和圆角。

```rust
pub fn sizes(ui: &mut egui::Ui) {
    ui.horizontal_top(|ui| {
        for (label, size) in [
            ("Small", CardSize::Sm),
            ("Medium", CardSize::Md),
            ("Large", CardSize::Lg),
        ] {
            let style = CardStyle::builder().size(size).build(ui);
            Card::new().style(style).show(ui, |ui| ui.label(label));
        }
    });
}
```

## API

### `Card`

```rust
impl Card {
    pub fn new() -> Self
    pub fn style(mut self, style: CardStyle) -> Self
    pub fn show<R>(self, ui: &mut Ui, add_contents: impl FnOnce(&mut Ui) -> R) -> InnerResponse<R>
}
```

| 方法 | 说明 |
| --- | --- |
| `new` | 一张卡片。 |
| `style` | 外观。`XStyle::builder().build(ui)` 给出主题的外观；传入前可以改任意字段。 |
| `show` | 在卡片的框里绘制内容；返回闭包的值和整张卡片的响应。 |

最小示例：

```rust
pub fn card(ui: &mut Ui) {
    Card::new()
        .style(CardStyle::builder().build(ui))
        .show(ui, |ui| ui.label("Inside a card"));
}
```

## 样式

样式是普通数据。`XStyle::builder()` 接收构成样式的选项，比如变体、尺寸和颜色，每项都有默认值；`build(ui)` 按 `Ui` 当前的浅色或深色模式，从 `egui_component::set_theme` 设置的主题解析出样式。结果的所有字段都是公开的，可以用结构体更新语法改任意字段，`XStyle { width: 200.0, ..XStyle::builder().build(ui) }`，再传给 `.style()`。

### `CardStyle`

```rust
impl CardStyle {
    pub fn builder() -> CardStyleBuilder
}

impl CardStyleBuilder {
    pub fn size(mut self, size: CardSize) -> Self
    pub fn build(self, ui: &Ui) -> CardStyle
}
```

| 方法 | 说明 |
| --- | --- |
| `builder` | 主题在某个尺寸下的卡片；留白和圆角随尺寸变大。 |
| `size` | 尺寸；不设置时为 `Md`。 |
| `build` | 按 `Ui` 的浅色或深色模式，从 `set_theme` 设置的主题解析这些选项。 |

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `frame` | `egui::Frame` | 卡片的框：留白、填充、边框和圆角。 |

## 无障碍

- **读屏器读作：** 本身没有角色；里面的内容照常读出。
- **键盘：** 不获得焦点。
- **名称来源：** 没有；需要时在里面放一个标题。

> 示例里的 `with_state` 是 gallery 的辅助函数，用来在帧之间保存一个值，实际应用里这个值放在你自己的状态里。
