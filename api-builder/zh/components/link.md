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
    let subtle = LinkStyle::from_theme(ui, LinkVariant::Subtle);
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
        let solid = ButtonStyle::from_theme(ui, ButtonVariant::Solid, None, ButtonSize::Md);
        let outline = ButtonStyle::from_theme(ui, ButtonVariant::Outline, None, ButtonSize::Md);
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
| `style` | 外观。`from_theme` 给出主题的外观；传入前可以改任意字段。 |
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

样式是普通数据。`from_theme` 按 `Ui` 当前的浅色或深色模式，从 `egui_component::set_theme` 设置的主题构建它；所有字段都是公开的，可以用结构体更新语法改任意字段，`XStyle { width: 200.0, ..XStyle::from_theme(ui, ..) }`，再传给 `.style()`。

### `LinkStyle`

```rust
impl LinkStyle {
    pub fn from_theme(ui: &Ui, variant: LinkVariant) -> Self
}
```

| 方法 | 说明 |
| --- | --- |
| `from_theme` | 主题在某个变体下的链接：文字颜色或较淡的颜色。 |

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `color` | `Color32` | 文字颜色。 |
| `hover_color` | `Color32` | 指针悬停时的文字颜色。 |
| `size` | `f32` | 文字大小。 |
| `font_family` | `String` | 用 `FontManager` 注册的字体族。 |
| `font_weight` | `FontWeight` | 文字字重。 |
| `underline` | `Underline` | 什么时候给文字加下划线。 |
| `gap` | `f32` | 文字和图标之间的间距。 |
| `focus_ring` | `FocusRing` | 获得键盘焦点时绘制的焦点环。 |

## 无障碍

- **读屏器读作：** 链接。
- **键盘：** Tab 停靠点；Enter 打开它。
- **名称来源：** 它的文字，或用 `aria_label` 代替。


