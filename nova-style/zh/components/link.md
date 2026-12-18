# Link

打开 URL 的文字或按钮，读屏器读作链接。

```rust
pub fn preview(ui: &mut egui::Ui, theme: &Theme) {
    let new_tab = link::Options::default().open(Some(link::Target::NewTab));
    ui.horizontal(|ui| {
        ui.spacing_mut().item_spacing.x = 4.0;
        text::render(ui, "Built with", text::Style::new(theme), Default::default());
        link::render(ui, "egui", "https://github.com/emilk/egui", link::Style::new(theme), new_tab);
    });
    let style = link::Style::new_subtle(theme).icon_right(lucide::ARROW_RIGHT);
    link::render(ui, "Read the docs", "https://docs.rs/egui", style, new_tab);
}
```

## 按钮样式

链接可以用按钮的外观，读屏器仍然读作链接。

```rust
pub fn buttons(ui: &mut egui::Ui, theme: &Theme) {
    // A link that looks like a button is still announced as a link.
    let new_tab = link::Options::default().open(Some(link::Target::NewTab));
    ui.horizontal(|ui| {
        let style = link::Style::button(button::Style::new_solid_md(theme));
        link::render(ui, "Get started", "https://docs.rs/egui_component", style, new_tab);
        let style = link::Style::button(button::Style::new_outline_md(theme));
        link::render(ui, "GitHub", "https://github.com/March-mitsuki/egui_component", style, new_tab);
    });
}
```

## API

```rust
pub fn render(ui: &mut Ui, text: &str, href: &str, style: Style, options: Options<'_>) -> Response
```

`render` 的参数：

| 参数 | 类型 | 说明 |
| --- | --- | --- |
| `ui` | `&mut Ui` | 绘制所在的 `Ui`。 |
| `text` | `&str` | 链接文字。 |
| `href` | `&str` | 打开的 URL。 |
| `style` | `Style` | 外观；从预设开始。 |
| `options` | `Options<'_>` | 外观以外的行为；用 `Default::default()` 取默认值。 |

最小示例：

```rust
pub fn link(ui: &mut Ui, theme: &Theme) {
    let href = "https://github.com/emilk/egui";
    link::render(
        ui,
        "egui on GitHub",
        href,
        link::Style::new(theme),
        link::Options::default(),
    );
}
```

## Style

预设：`new` `new_subtle`。所有字段都是公开的，传入前可以修改预设。

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `color` | `Color32` | 文字颜色。 |
| `hover_color` | `Color32` | 指针悬停时的文字颜色。 |
| `size` | `f32` | 文字大小。 |
| `font_family` | `String` | 在 `FontManager` 注册的字体族。 |
| `font_weight` | `FontWeight` | 文字字重。 |
| `underline` | `Underline` | 何时给文字加下划线。 |
| `icon_right` | `Option<ImageSource<'static>>` | 文字后的图标。 |
| `gap` | `f32` | 文字和图标之间的间距。 |
| `focus_ring` | `FocusRing` | 获得键盘焦点时画的焦点环。 |
| `button` | `Option<button::Style>` | 用这个样式把链接画成按钮。 |

## Options

| 字段 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `open` | `Option<Target>` | `Some(Target::SameTab)` | URL 在哪里打开；`None` 不打开，用于由应用自己处理的链接。 |
| `aria_label` | `Option<&'a str>` | `None` | 屏幕阅读器读出的名称，相当于 `aria-label`；不会画出来。 |

## 无障碍

- **读屏器读作：** 链接。
- **键盘：** Tab 停靠点；Enter 打开链接。
- **名称来源：** 它的文字，或用 `aria_label` 代替。


