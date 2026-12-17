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

## Options

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `state` | `ButtonState` | `None`、`Disable` 或 `Loading` |
| `spinner_side` | `Side` | `Start`（默认）或 `End`：加载转圈替换哪一侧的图标 |
| `aria_label` | `Option<&str>` | 屏幕阅读器读出的名称，默认用按钮文字 |
