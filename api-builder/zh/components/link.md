# Link

打开 URL 的文字或按钮，读屏器读作链接。

```rust
pub fn preview(ui: &mut egui::Ui) {
    let new_tab = Some(Target::NewTab);
    ui.horizontal(|ui| {
        ui.spacing_mut().item_spacing.x = 4.0;
        ui.add(Text::new("Built with"));
        ui.add(Link::new("egui", "https://github.com/emilk/egui").open(new_tab));
    });
    let subtle = LinkStyle::builder().variant(LinkVariant::Subtle).build(ui);
    let docs = Link::new("Read the docs", "https://docs.rs/egui")
        .style(subtle)
        .icon_right(lucide::ARROW_RIGHT)
        .open(new_tab);
    ui.add(docs);
}
```

## 按钮样式

链接可以用按钮的外观，读屏器仍然读作链接。

```rust
pub fn buttons(ui: &mut egui::Ui) {
    // A link that looks like a button is still announced as a link.
    let new_tab = Some(Target::NewTab);
    ui.horizontal(|ui| {
        let solid = ButtonStyle::builder().build(ui);
        let outline = ButtonStyle::builder().variant(ButtonVariant::Outline).build(ui);
        let start = Link::new("Get started", "https://docs.rs/egui_component");
        ui.add(start.button(solid).open(new_tab));
        let github = Link::new("GitHub", "https://github.com/March-mitsuki/egui_component");
        ui.add(github.button(outline).open(new_tab));
    });
}
```

## API

### `Link`

```rust
impl<'a> Link<'a> {
    pub fn new(text: impl Into<String>, href: impl Into<String>) -> Self
    pub fn style(mut self, style: LinkStyle) -> Self
    pub fn button(mut self, style: ButtonStyle) -> Self
    pub fn icon_left(mut self, icon: impl Into<ImageSource<'a>>) -> Self
    pub fn icon_right(mut self, icon: impl Into<ImageSource<'a>>) -> Self
    pub fn open(mut self, open: Option<Target>) -> Self
    pub fn aria_label(mut self, label: impl Into<String>) -> Self
}
```

| 方法 | 说明 |
| --- | --- |
| `new` | 带这段文字、指向这个 URL 的链接。 |
| `style` | 外观。`XStyle::builder().build(ui)` 给出主题的外观；传入前可以改任意字段。 |
| `button` | 用这个样式把链接画成按钮；它仍然打开 URL，读作链接。 |
| `icon_left` | 画成按钮的链接文字前的图标；文字链接不画。 |
| `icon_right` | 文字后的图标，例如离开应用的链接用的箭头。 |
| `open` | 在哪里打开 URL；`None` 什么都不打开，用于应用内自己处理的链接。 |
| `aria_label` | 给屏幕阅读器读的名称，类似 `aria-label`；不会绘制出来。 |

最小示例：

```rust
pub fn link(ui: &mut Ui) {
    ui.add(Link::new("egui on GitHub", "https://github.com/emilk/egui"));
}
```

## 样式

样式是普通数据。`XStyle::builder()` 接收构成样式的选项，比如变体、尺寸和颜色，每项都有默认值；`build(ui)` 按 `Ui` 当前的浅色或深色模式，从 `egui_component::set_theme` 设置的主题解析出样式。结果的所有字段都是公开的，可以用结构体更新语法改任意字段，`XStyle { width: 200.0, ..XStyle::builder().build(ui) }`，再传给 `.style()`。

### `LinkStyle`

```rust
impl LinkStyle {
    pub fn builder() -> LinkStyleBuilder
}

impl LinkStyleBuilder {
    pub fn variant(mut self, variant: LinkVariant) -> Self
    pub fn font_family(mut self, font_family: impl Into<Cow<'static, str>>) -> Self
    pub fn build(self, ui: &Ui) -> LinkStyle
}
```

| 方法 | 说明 |
| --- | --- |
| `builder` | 主题在某个变体下的链接：文字颜色或较淡的颜色。 |
| `variant` | 变体。 |
| `font_family` | 用哪个字体，名字同 `font::set_default`；不设置时用默认字体。 |
| `build` | 按 `Ui` 的浅色或深色模式，从 `set_theme` 设置的主题解析这些选项。 |

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `color` | `Color32` | 文字颜色。 |
| `hover_color` | `Color32` | 指针悬停时的文字颜色。 |
| `size` | `f32` | 文字大小。 |
| `font_family` | `Option<Cow<'static, str>>` | 字体名，同 `font::set_default`；`None` 为默认字体。 |
| `font_weight` | `FontWeight` | 文字字重。 |
| `underline` | `Underline` | 什么时候给文字加下划线。 |
| `icon_spacing` | `f32` | 文字和图标之间的间距。 |
| `focus_ring` | `FocusRing` | 获得键盘焦点时绘制的焦点环。 |

## 无障碍

- **读屏器读作：** 链接。
- **键盘：** Tab 停靠点；Enter 打开它。
- **名称来源：** 它的文字，或用 `aria_label` 代替。


