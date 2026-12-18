# Switch

直接控制开启或关闭的设置。

```rust
pub fn preview(ui: &mut egui::Ui, theme: &Theme) {
    with_state(ui, true, |ui, on: &mut bool| {
        field::render(
            ui,
            "Airplane mode",
            |ui| switch::render(ui, on, switch::Style::new(theme), Default::default()),
            field::Style::new(theme),
        );
    });
}
```

## 尺寸与颜色

三种尺寸，可用任意色阶，并支持禁用状态。

```rust
pub fn sizes(ui: &mut egui::Ui, theme: &Theme) {
    // One row as tall as the tallest item, so each is centered in it.
    let row = egui::Layout::left_to_right(egui::Align::Center);
    ui.allocate_ui_with_layout(egui::vec2(ui.available_width(), 22.0), row, |ui| {
        ui.spacing_mut().item_spacing.x = 16.0;
        for style in [
            switch::Style::new_sm(theme),
            switch::Style::new_md(theme),
            switch::Style::new_lg(theme),
            switch::Style::new_md_color(theme, theme.colors.green),
        ] {
            with_state(ui, true, |ui, on: &mut bool| {
                switch::render(ui, on, style, switch::Options::default().aria_label("Wi-Fi"));
            });
        }
        let mut off = false;
        let disabled = switch::Options::default().disabled(true).aria_label("Disabled");
        switch::render(ui, &mut off, switch::Style::new(theme), disabled);
    });
}
```

## API

```rust
pub fn render(ui: &mut Ui, on: &mut bool, style: Style, options: Options<'_>) -> Response
```

`render` 的参数：

| 参数 | 类型 | 说明 |
| --- | --- | --- |
| `ui` | `&mut Ui` | 绘制所在的 `Ui`。 |
| `on` | `&mut bool` | 值，点击时翻转。 |
| `style` | `Style` | 外观；从预设开始。 |
| `options` | `Options<'_>` | 外观以外的行为；用 `Default::default()` 取默认值。 |

最小示例：

```rust
pub fn switch(ui: &mut Ui, theme: &Theme, dark_mode: &mut bool) {
    let options = switch::Options::default().aria_label("Dark mode");
    switch::render(ui, dark_mode, switch::Style::new_md(theme), options);
}
```

## Style

预设：`new` `new_sm` `new_md` `new_lg`。所有字段都是公开的，传入前可以修改预设。 多数预设还有带 `_color` 后缀的版本，例如 `new_sm_color`，用主题里的色阶上色。

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `focus_ring` | `FocusRing` | 获得键盘焦点时画的焦点环。 |
| `height` | `f32` | 轨道高度。 |
| `width` | `f32` | 轨道宽度。 |
| `on_bg` | `Color32` | 打开时轨道的颜色。 |
| `off_bg` | `Color32` | 关闭时轨道的颜色。 |
| `knob_color` | `Color32` | 圆钮的颜色。 |

## Options

| 字段 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `disabled` | `bool` | `false` | 不响应输入，并画成变暗的样子。 |
| `aria_label` | `Option<&'a str>` | `None` | 屏幕阅读器读出的名称，相当于 `aria-label`；不会画出来。 |

## 无障碍

- **读屏器读作：** 开关，读出开或关。
- **键盘：** Tab 停靠点；Space 切换。Enter 不切换，留给表单提交。
- **名称来源：** `aria_label`，或外层 `field` 的标签。

> 示例里的 `with_state` 是 gallery 的辅助函数，用来在帧之间保存一个值，实际应用里这个值放在你自己的状态里。
