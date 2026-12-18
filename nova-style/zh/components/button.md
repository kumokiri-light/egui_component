# Button

触发一个操作。四种变体、三种尺寸，支持禁用和加载状态，图标可以放在文字任意一侧。

```rust
pub fn preview(ui: &mut egui::Ui, theme: &Theme) {
    ui.horizontal(|ui| {
        button::render(ui, "Solid", button::Style::new_solid_md(theme), Default::default());
        button::render(ui, "Surface", button::Style::new_surface_md(theme), Default::default());
        button::render(ui, "Outline", button::Style::new_outline_md(theme), Default::default());
        button::render(ui, "Ghost", button::Style::new_ghost_md(theme), Default::default());
    });
}
```

## 尺寸

从 `xs` 到 `lg` 四种尺寸，高度与同尺寸的输入框和选择器一致。

```rust
pub fn sizes(ui: &mut egui::Ui, theme: &Theme) {
    // One row as tall as the tallest item, so each is centered in it.
    let row = egui::Layout::left_to_right(egui::Align::Center);
    ui.allocate_ui_with_layout(egui::vec2(ui.available_width(), 36.0), row, |ui| {
        button::render(ui, "Extra small", button::Style::new_outline_xs(theme), Default::default());
        button::render(ui, "Small", button::Style::new_outline_sm(theme), Default::default());
        button::render(ui, "Medium", button::Style::new_outline_md(theme), Default::default());
        button::render(ui, "Large", button::Style::new_outline_lg(theme), Default::default());
    });
}
```

## 带图标

图标可以放在文字任意一侧。

```rust
pub fn icons(ui: &mut egui::Ui, theme: &Theme) {
    ui.horizontal(|ui| {
        let style = button::Style::new_outline_md(theme).icon_left(ButtonIcon::Some(lucide::GIT_BRANCH));
        button::render(ui, "New branch", style, Default::default());
        let style = button::Style::new_solid_md(theme).icon_right(ButtonIcon::Some(lucide::ARROW_RIGHT));
        button::render(ui, "Continue", style, Default::default());
    });
}
```

## 状态

禁用和加载状态来自 `Options`，同一个 `Style` 适用于所有状态。

```rust
pub fn states(ui: &mut egui::Ui, theme: &Theme) {
    ui.horizontal(|ui| {
        let disabled = button::Options::default().state(ButtonState::Disable);
        button::render(ui, "Disabled", button::Style::new_outline_md(theme), disabled);
        let loading = button::Options::default().state(ButtonState::Loading);
        button::render(ui, "Saving", button::Style::new_solid_md(theme), loading);
        // The spinner can go at the end instead, in place of the icon there.
        let style = button::Style::new_outline_md(theme).icon_right(ButtonIcon::Some(lucide::ARROW_RIGHT));
        button::render(ui, "Sending", style, loading.spinner_side(Side::End));
    });
}
```

## 变体

每种变体都有 `xs`、`sm`、`md`、`lg` 四个尺寸的预设。默认是中性灰，带 `_color` 的预设（比如 `new_solid_md_color(theme, theme.colors.primary)`）可以使用主题中的色阶。

```rust
let solid = button::Style::new_solid_md(theme);
let outline = button::Style::new_outline_md(theme);
let quiet = button::Style::new_ghost_sm(theme);
```

> [!TIP]
> `Style` 只管外观，状态和屏幕阅读器读出的名称放在 `Options` 里。所以加载中、禁用和正常时可以共用同一个 `Style`。

## API

```rust
pub fn render(ui: &mut Ui, text: &str, style: Style, options: Options<'_>) -> egui::Response

pub fn match_button_palette(
    theme: &Theme,
    color: Option<Color>,
    variant: ButtonVariant,
) -> ButtonPalette
```

| 函数 | 说明 |
| --- | --- |
| `render` | 绘制一个按钮。 |
| `match_button_palette` | 某个变体和色阶对应的颜色。 |

`render` 的参数：

| 参数 | 类型 | 说明 |
| --- | --- | --- |
| `ui` | `&mut Ui` | 绘制所在的 `Ui`。 |
| `text` | `&str` | 按钮文字；纯图标按钮传空字符串。 |
| `style` | `Style` | 外观；从预设开始。 |
| `options` | `Options<'_>` | 外观以外的行为；用 `Default::default()` 取默认值。 |

最小示例：

```rust
pub fn button(ui: &mut Ui, theme: &Theme) {
    let style = button::Style::new_solid_md(theme);
    if button::render(ui, "Save", style, button::Options::default()).clicked() {
        // Save.
    }
}
```

## Style

预设：`new` `new_solid_xs` `new_solid_sm` `new_solid_md` `new_solid_lg` `new_surface_xs` `new_surface_sm` `new_surface_md` `new_surface_lg` `new_outline_xs` `new_outline_sm` `new_outline_md` `new_outline_lg` `new_ghost_xs` `new_ghost_sm` `new_ghost_md` `new_ghost_lg`。所有字段都是公开的，传入前可以修改预设。 多数预设还有带 `_color` 后缀的版本，例如 `new_solid_xs_color`，用主题里的色阶上色。

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `focus_ring` | `FocusRing` | 获得键盘焦点时画的焦点环。 |
| `padding_x` | `f32` | 内容左右的留白。 |
| `height` | `f32` | 高度。 |
| `corner_radius` | `CornerRadius` | 圆角。 |
| `text_size` | `f32` | 文字大小。 |
| `font_weight` | `FontWeight` | 文字字重。 |
| `icon_size` | `f32` | 图标大小。 |
| `palette` | `ButtonPalette` | 各状态下的背景、文字和边框颜色。 |
| `icon_left` | `ButtonIcon` | 文字前的图标。 |
| `icon_right` | `ButtonIcon` | 文字后的图标。 |
| `gap` | `f32` | 图标和文字之间的间距。 |
| `width` | `Option<f32>` | 固定宽度；`None` 按内容决定。 |
| `content_align` | `egui::Align` | 按钮比内容宽时，图标和文字的对齐位置。 |

## Options

| 字段 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `state` | `ButtonState` | `ButtonState::None` | `Disable` 或 `Loading`；`None` 表示可点击。 |
| `spinner_side` | `Side` | `Side::Start` | 加载转圈替换哪一侧的图标。 |
| `aria_label` | `Option<&'a str>` | `None` | 代替文字给屏幕阅读器读出的名称；只显示图标时必须设置。 |

## 无障碍

- **读屏器读作：** 按钮。
- **键盘：** Tab 停靠点；Space 或 Enter 点击它。禁用的按钮两者都不响应。
- **名称来源：** 它的文字，或用 `aria_label` 代替。只显示图标的按钮需要 `aria_label`。


