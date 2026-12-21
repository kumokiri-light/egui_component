# Badge

小巧的圆角标签，用来显示状态、数量或版本。三种变体、一种尺寸，支持图标、加载转圈和主题色。

```rust
pub fn preview(ui: &mut egui::Ui) {
    ui.horizontal(|ui| {
        ui.add(Badge::new("Badge"));
        let surface = BadgeStyle::builder().build(ui);
        ui.add(Badge::new("Secondary").style(surface));
        let red = egui_component::theme::current(ui).colors.red;
        let destructive = BadgeStyle::builder().color(red).build(ui);
        ui.add(Badge::new("Destructive").style(destructive));
        let outline = BadgeStyle::builder().variant(BadgeVariant::Outline).build(ui);
        ui.add(Badge::new("Outline").style(outline));
    });
}
```

## 带图标

图标可以放在文字任意一侧。

```rust
pub fn icons(ui: &mut egui::Ui) {
    ui.horizontal(|ui| {
        let surface = BadgeStyle::builder().build(ui);
        ui.add(Badge::new("Verified").style(surface).icon_left(lucide::BADGE_CHECK));
        let outline = BadgeStyle::builder().variant(BadgeVariant::Outline).build(ui);
        ui.add(Badge::new("Bookmark").style(outline).icon_right(lucide::BOOKMARK));
    });
}
```

## 加载中

加载中的 badge 会用转圈替换所在一侧的图标，默认在开头；屏幕阅读器会读出忙碌状态。

```rust
pub fn loading(ui: &mut egui::Ui) {
    ui.horizontal(|ui| {
        // The spinner takes the place of the icon on its side.
        let red = egui_component::theme::current(ui).colors.red;
        let style = BadgeStyle::builder().color(red).build(ui);
        ui.add(Badge::new("Deleting").style(style).loading(true));
        let surface = BadgeStyle::builder().build(ui);
        let generating = Badge::new("Generating").style(surface).loading(true);
        ui.add(generating.spinner_side(Side::End));
    });
}
```

## 颜色

`BadgeStyle::builder().color(colors.blue).build(ui)` 可以使用主题中的色阶。

```rust
pub fn colors(ui: &mut egui::Ui) {
    ui.horizontal(|ui| {
        let colors = egui_component::theme::current(ui).colors;
        for (name, color) in [("Blue", colors.blue), ("Green", colors.green), ("Red", colors.red)] {
            let style = BadgeStyle::builder().color(color).build(ui);
            ui.add(Badge::new(name).style(style));
        }
    });
}
```

> [!TIP]
> Badge 只有一个尺寸。需要别的尺寸时改 `BadgeStyle` 的字段即可，比如 `min_height` 和
> `font.size`。

## API

### `Badge`

```rust
impl<'a> Badge<'a> {
    pub fn new(text: impl Into<String>) -> Self
    pub fn style(mut self, style: BadgeStyle) -> Self
    pub fn icon_left(mut self, icon: impl Into<ImageSource<'a>>) -> Self
    pub fn icon_right(mut self, icon: impl Into<ImageSource<'a>>) -> Self
    pub fn loading(mut self, loading: bool) -> Self
    pub fn spinner_side(mut self, side: Side) -> Self
    pub fn sense(mut self, sense: Sense) -> Self
    pub fn aria_label(mut self, label: impl Into<String>) -> Self
}
```

| 方法 | 说明 |
| --- | --- |
| `new` | 带这段文字的徽章。 |
| `style` | 外观。`XStyle::builder().build(ui)` 给出主题的外观；传入前可以改任意字段。 |
| `icon_left` | 文字前的图标。 |
| `icon_right` | 文字后的图标。 |
| `loading` | 用转圈代替图标。 |
| `spinner_side` | 加载时转圈替换哪一侧的图标；默认是文字前面的。 |
| `sense` | 响应哪些输入；`Sense::click()` 让它成为 Tab 能到达的按钮。 |
| `aria_label` | 代替文字给屏幕阅读器读出的名称；只显示图标时必须设置。 |

最小示例：

```rust
pub fn badge(ui: &mut Ui) {
    let green = egui_component::theme::current(ui).colors.green;
    let style = BadgeStyle::builder()
        .variant(BadgeVariant::Solid)
        .color(green)
        .build(ui);
    ui.add(Badge::new("Active").style(style));
}
```

## 样式

样式是普通数据。`XStyle::builder()` 接收构成样式的选项，比如变体、尺寸和颜色，每项都有默认值；`build(ui)` 按 `Ui` 当前的浅色或深色模式，从 `egui_component::set_theme` 设置的主题解析出样式。结果的所有字段都是公开的，可以用结构体更新语法改任意字段，`XStyle { width: 200.0, ..XStyle::builder().build(ui) }`，再传给 `.style()`。

### `BadgeStyle`

```rust
impl BadgeStyle {
    pub fn builder() -> BadgeStyleBuilder
}

impl BadgeStyleBuilder {
    pub fn variant(mut self, variant: BadgeVariant) -> Self
    pub fn color(mut self, color: impl Into<Option<Color>>) -> Self
    pub fn font_family(mut self, font_family: impl Into<std::borrow::Cow<'static, str>>) -> Self
    pub fn build(self, ui: &Ui) -> BadgeStyle
}
```

| 方法 | 说明 |
| --- | --- |
| `builder` | 主题在某个变体和颜色下的徽章；不给颜色时用前景色和灰色。 |
| `variant` | 变体。 |
| `color` | 主题里的一个色阶，比如 `colors.red`，或 `None` 用默认颜色。 |
| `font_family` | 用哪个字体，名字同 `font::set_default`；不设置时用默认字体。 |
| `build` | 按 `Ui` 的浅色或深色模式，从 `set_theme` 设置的主题解析这些选项。 |

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `palette` | `BadgePalette` | 各状态下的背景、文字和边框颜色。 |
| `min_height` | `f32` | 高度；内容加上 `inner_margin` 更高时会变高。 |
| `inner_margin` | `egui::Margin` | 边缘和内容之间的空白；上下两边只在让它高于 `min_height` 时才起作用。 |
| `font` | `Font` | 文字的字体：`family`（字体名，同 `font::set_default`；`None` 为默认字体）、`size` 和 `weight`。 |
| `icon_size` | `f32` | 图标大小。 |
| `icon_spacing` | `f32` | 图标和文字之间的间距。 |
| `corner_radius` | `CornerRadius` | 圆角。 |
| `focus_ring` | `FocusRing` | 获得键盘焦点时绘制的焦点环。 |

## 无障碍

- **读屏器读作：** 文字；`sense` 接受点击时是按钮。加载中会标记为忙碌。
- **键盘：** 可点击的徽章是 Tab 停靠点，Space 或 Enter 点击它；否则不获得焦点。
- **名称来源：** 它的文字，或用 `aria_label` 代替。


