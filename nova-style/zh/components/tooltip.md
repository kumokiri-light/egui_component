# Tooltip

在需要时显示有帮助的上下文。

```rust
pub fn preview(ui: &mut egui::Ui, theme: &Theme) {
    let response = button::render(ui, "Hover", button::Style::new_outline_md(theme), Default::default());
    tooltip::render(
        &response,
        |ui| {
            text::render(ui, "Add to library", text::Style::new(theme), Default::default());
        },
        &tooltip::Style::new(theme),
        Default::default(),
    );
}
```

## API

```rust
pub fn render(target: &Response, content: impl FnOnce(&mut Ui), style: &Style, options: Options)
```

``render`` 的参数：

| 参数 | 类型 | 说明 |
| --- | --- | --- |
| `target` | `&Response` | 为哪个 response 显示。 |
| `content` | `impl FnOnce(&mut Ui)` | 绘制提示内容。 |
| `style` | `&Style` | 外观；从预设开始。 |
| `options` | `Options` | 外观以外的行为；用 `Default::default()` 取默认值。 |

最小示例：

```rust
pub fn tooltip(ui: &mut Ui, theme: &Theme) {
    let response = button::render(
        ui,
        "Hover",
        button::Style::new_outline_md(theme),
        Default::default(),
    );
    tooltip::render(
        &response,
        |ui| {
            ui.label("Add to library");
        },
        &tooltip::Style::new(theme),
        Default::default(),
    );
}
```

## Style

预设：`new`。所有字段都是公开的，传入前可以修改预设。

## Options

| 字段 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `close_behavior` | `egui::PopupCloseBehavior` | `PopupCloseBehavior::CloseOnClick` | 弹出层何时关闭。 |


