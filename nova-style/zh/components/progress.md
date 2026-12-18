# Progress

显示确定进度或未知总量的任务进度。

```rust
pub fn preview(ui: &mut egui::Ui, theme: &Theme) {
    ui.set_width(320.0);
    ui.spacing_mut().item_spacing.y = 16.0;
    for value in [0.25, 0.6, 1.0] {
        progress::render(ui, Some(value), progress::Style::new(theme), Default::default());
    }
}
```

## 不确定进度

总量未知时传入 `None`。

```rust
pub fn indeterminate(ui: &mut egui::Ui, theme: &Theme) {
    ui.set_width(320.0);
    // `None` when the total is unknown.
    let options = progress::Options::default().aria_label("Loading");
    progress::render(ui, None, progress::Style::new(theme), options);
}
```

## API

```rust
pub fn render(ui: &mut Ui, value: Option<f32>, style: Style, options: Options<'_>) -> Response
```

`render` 的参数：

| 参数 | 类型 | 说明 |
| --- | --- | --- |
| `ui` | `&mut Ui` | 绘制所在的 `Ui`。 |
| `value` | `Option<f32>` | `0.0` 到 `1.0`；`None` 以动画表示未知进度。 |
| `style` | `Style` | 外观；从预设开始。 |
| `options` | `Options<'_>` | 外观以外的行为；用 `Default::default()` 取默认值。 |

最小示例：

```rust
pub fn progress(ui: &mut Ui, theme: &Theme) {
    let options = progress::Options::default().aria_label("Upload");
    progress::render(ui, Some(0.4), progress::Style::new(theme), options);
}
```

## Style

预设：`new`。所有字段都是公开的，传入前可以修改预设。

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `width` | `f32` | 宽度；不超过可用空间。 |
| `height` | `f32` | 粗细。 |
| `track_color` | `Color32` | 空轨道的颜色。 |
| `fill_color` | `Color32` | 已填充部分的颜色。 |

## Options

| 字段 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `aria_label` | `Option<&'a str>` | `None` | 屏幕阅读器读出的名称，相当于 `aria-label`；不会画出来。 |

## 无障碍

- **读屏器读作：** 进度指示器，值是完成的百分比；不确定进度时没有值。
- **键盘：** 不获得焦点。
- **名称来源：** `aria_label`。


