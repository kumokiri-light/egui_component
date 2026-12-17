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

## Options

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `loading` | `bool` | 显示转圈 |
| `spinner_side` | `Side` | `Start`（默认）或 `End`：转圈替换哪一侧的图标 |
| `sense` | `Sense` | 默认 `Sense::hover()`；`Sense::click()` 让它成为按钮 |
| `aria_label` | `Option<&str>` | 屏幕阅读器读出的名称，默认用 badge 的文字 |
