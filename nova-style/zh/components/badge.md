# Badge

小巧的圆角标签，用来显示状态、数量或版本。三种变体、一种尺寸，支持图标、加载转圈和主题色。

```rust
pub fn preview(ui: &mut egui::Ui, theme: &Theme) {
    ui.horizontal(|ui| {
        badge::render(ui, "Badge", badge::Style::new_solid(theme), Default::default());
        badge::render(ui, "Secondary", badge::Style::new_surface(theme), Default::default());
        let destructive = badge::Style::new_surface_color(theme, theme.colors.red);
        badge::render(ui, "Destructive", destructive, Default::default());
        badge::render(ui, "Outline", badge::Style::new_outline(theme), Default::default());
    });
}
```

## 带图标

图标可以放在文字任意一侧。

```rust
pub fn icons(ui: &mut egui::Ui, theme: &Theme) {
    ui.horizontal(|ui| {
        let style = badge::Style::new_surface(theme).icon_left(ButtonIcon::Some(lucide::BADGE_CHECK));
        badge::render(ui, "Verified", style, Default::default());
        let style = badge::Style::new_outline(theme).icon_right(ButtonIcon::Some(lucide::BOOKMARK));
        badge::render(ui, "Bookmark", style, Default::default());
    });
}
```

## 加载中

加载中的 badge 会用转圈替换所在一侧的图标，默认在开头；屏幕阅读器会读出忙碌状态。

```rust
pub fn loading(ui: &mut egui::Ui, theme: &Theme) {
    ui.horizontal(|ui| {
        // The spinner takes the place of the icon on its side.
        let style = badge::Style::new_surface_color(theme, theme.colors.red);
        badge::render(ui, "Deleting", style, Options::default().loading(true));
        let options = Options::default().loading(true).spinner_side(Side::End);
        badge::render(ui, "Generating", badge::Style::new_surface(theme), options);
    });
}
```

## 颜色

带 `_color` 的预设（比如 `new_surface_color(theme, theme.colors.blue)`）可以使用主题中的色阶。

```rust
pub fn colors(ui: &mut egui::Ui, theme: &Theme) {
    ui.horizontal(|ui| {
        let blue = badge::Style::new_surface_color(theme, theme.colors.blue);
        badge::render(ui, "Blue", blue, Default::default());
        let green = badge::Style::new_surface_color(theme, theme.colors.green);
        badge::render(ui, "Green", green, Default::default());
        let red = badge::Style::new_surface_color(theme, theme.colors.red);
        badge::render(ui, "Red", red, Default::default());
    });
}
```

> [!TIP]
> Badge 只有一个尺寸。需要别的尺寸时改字段即可，比如
> `badge::Style::new_outline(theme).height(24.0).text_size(14.0)`。

## API

```rust
pub fn match_badge_palette(
    theme: &Theme,
    color: Option<Color>,
    variant: BadgeVariant,
) -> BadgePalette

pub fn render(ui: &mut Ui, text: &str, style: Style, options: Options<'_>) -> egui::Response
```

| 函数 | 说明 |
| --- | --- |
| `match_badge_palette` | 某个变体和色阶对应的颜色。 |
| `render` | 绘制一个 badge。 |

`render` 的参数：

| 参数 | 类型 | 说明 |
| --- | --- | --- |
| `ui` | `&mut Ui` | 绘制所在的 `Ui`。 |
| `text` | `&str` | badge 的文字。 |
| `style` | `Style` | 外观；从预设开始。 |
| `options` | `Options<'_>` | 外观以外的行为；用 `Default::default()` 取默认值。 |

最小示例：

```rust
pub fn badge(ui: &mut Ui, theme: &Theme) {
    let style = badge::Style::new_solid_color(theme, theme.colors.green);
    badge::render(ui, "Active", style, badge::Options::default());
}
```

## Style

预设：`new` `new_solid` `new_surface` `new_outline`。所有字段都是公开的，传入前可以修改预设。 多数预设还有带 `_color` 后缀的版本，例如 `new_solid_color`，用主题里的色阶上色。

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `focus_ring` | `FocusRing` | 获得键盘焦点时画的焦点环。 |
| `height` | `f32` | 高度。 |
| `padding_x` | `f32` | 内容左右的留白。 |
| `text_size` | `f32` | 文字大小。 |
| `font_weight` | `FontWeight` | 文字字重。 |
| `icon_size` | `f32` | 图标大小。 |
| `gap` | `f32` | 图标和文字之间的间距。 |
| `corner_radius` | `CornerRadius` | 圆角。 |
| `palette` | `BadgePalette` | 各状态下的背景、文字和边框颜色。 |
| `icon_left` | `ButtonIcon` | 文字前的图标。 |
| `icon_right` | `ButtonIcon` | 文字后的图标。 |

## Options

| 字段 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `loading` | `bool` | `false` | 显示转圈代替图标。 |
| `spinner_side` | `Side` | `Side::Start` | 加载转圈替换哪一侧的图标。 |
| `sense` | `Sense` | `Sense::hover()` | `Sense::click()` 让它成为 Tab 能聚焦的按钮。 |
| `aria_label` | `Option<&'a str>` | `None` | 代替文字给屏幕阅读器读出的名称；只显示图标时必须设置。 |

## 无障碍

- **读屏器读作：** 文字；`sense` 接受点击时是按钮。加载中会标记为忙碌。
- **键盘：** 可点击的徽章是 Tab 停靠点，Space 或 Enter 点击它；否则不获得焦点。
- **名称来源：** 它的文字，或用 `aria_label` 代替。


