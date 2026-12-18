# Color Picker

通过色板和 HEX / RGB(A) 输入编辑颜色。

```rust
pub fn preview(ui: &mut egui::Ui, theme: &Theme) {
    with_state(ui, theme.colors.primary.l6, |ui, color: &mut Color32| {
        ui.horizontal(|ui| {
            let id = ui.scope_id().with("color");
            color_picker::render(ui, id, color, color_picker::Style::new(theme), Default::default());
            text::render(ui, &color.to_hex(), text::Style::new(theme), Default::default());
        });
    });
}
```

## 透明度

开启 `alpha` 后可以同时编辑透明度。

```rust
pub fn alpha(ui: &mut egui::Ui, theme: &Theme) {
    let initial = Color32::from_rgba_unmultiplied(107, 101, 245, 150);
    with_state(ui, initial, |ui, color: &mut Color32| {
        let options = color_picker::Options {
            alpha: true,
            ..Default::default()
        };
        let id = ui.scope_id().with("alpha");
        color_picker::render(ui, id, color, color_picker::Style::new(theme), options);
    });
}
```

## API

```rust
pub fn hex_to_rgba(hex: &str) -> Result<[u8; 4], ColorInputError>

pub fn rgba_to_hex([r, g, b, a]: [u8; 4]) -> String

pub fn render(
    ui: &mut Ui,
    id: Id,
    color: &mut Color32,
    style: Style,
    options: Options<'_>,
) -> Response
```

| 函数 | 说明 |
| --- | --- |
| `hex_to_rgba` | 解析 `#rgb`、`#rgba`、`#rrggbb` 或 `#rrggbbaa`。 |
| `rgba_to_hex` | 输出 `#rrggbbaa`。 |
| `render` | 绘制打开取色器的色块。 |

`render` 的参数：

| 参数 | 类型 | 说明 |
| --- | --- | --- |
| `ui` | `&mut Ui` | 绘制所在的 `Ui`。 |
| `id` | `Id` | 在帧之间保存状态；在同级之间唯一。 |
| `color` | `&mut Color32` | 颜色，用户选择时写入。 |
| `style` | `Style` | 外观；从预设开始。 |
| `options` | `Options<'_>` | 外观以外的行为；用 `Default::default()` 取默认值。 |

最小示例：

```rust
pub fn color_picker(ui: &mut Ui, theme: &Theme, color: &mut Color32) {
    let id = ui.scope_id().with("brand");
    let style = color_picker::Style::new(theme);
    color_picker::render(ui, id, color, style, color_picker::Options::default());
}
```

### `AriaLabels`

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `plane` | `&'a str` | 饱和度和亮度平面的名称。 |
| `saturation` | `&'a str` | 平面读出饱和度数值前的词。 |
| `brightness` | `&'a str` | 平面读出亮度数值前的词。 |
| `hue` | `&'a str` | 色相滑块的名称。 |
| `alpha` | `&'a str` | 透明度滑块的名称。 |

## Style

预设：`new`。所有字段都是公开的，传入前可以修改预设。

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `width` | `f32` | 宽度。 |
| `height` | `f32` | 高度。 |
| `border_stroke` | `Stroke` | 色块的边框。 |
| `corner_radius` | `CornerRadius` | 圆角。 |
| `theme` | `Theme` | 弹出层各部分使用的主题。 |

## Options

| 字段 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `alpha` | `bool` | `false` | 编辑并显示透明度通道。 |
| `disabled` | `bool` | `false` | 不响应输入，并画成变暗的样子。 |
| `error_message` | `Option<&'a dyn Fn(&ColorInputError) -> String>` | `None` | 输入无效时的提示；不设置时只显示红色边框。 |
| `aria_labels` | `AriaLabels<'a>` | `AriaLabels::default()` | 弹出层里滑块给屏幕阅读器读出的名称。 |

## 无障碍

- **读屏器读作：** 色块是颜色井，值是它的十六进制颜色。弹层里有颜色平面、色相和透明度滑块（都是滑块）以及文本输入。
- **键盘：** 在色块上按 Space 或 Enter 打开弹层。在平面和滑块上，方向键每次移动 1%，按住 Shift 为 10%。文本输入在按 Enter 或失去焦点时生效。
- **名称来源：** 色块读作它的十六进制颜色；滑块的名称来自 `aria_labels`。

> 示例里的 `with_state` 是 gallery 的辅助函数，用来在帧之间保存一个值，实际应用里这个值放在你自己的状态里。
