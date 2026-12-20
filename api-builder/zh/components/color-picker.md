# Color Picker

通过色板和 HEX / RGB(A) 输入编辑颜色。

```rust
pub fn preview(ui: &mut egui::Ui) {
    let primary = egui_component::theme::current(ui).colors.primary.l6;
    with_state(ui, primary, |ui, color: &mut Color32| {
        ui.horizontal(|ui| {
            ui.add(ColorPicker::new(color));
            ui.add(Text::new(color.to_hex()));
        });
    });
}
```

## 透明度

开启 `alpha` 后可以同时编辑透明度。

```rust
pub fn alpha(ui: &mut egui::Ui) {
    let initial = Color32::from_rgba_unmultiplied(107, 101, 245, 150);
    with_state(ui, initial, |ui, color: &mut Color32| {
        ui.add(ColorPicker::new(color).alpha(true));
    });
}
```

## API

### `ColorPicker`

```rust
impl<'a> ColorPicker<'a> {
    pub fn new(color: &'a mut Color32) -> Self
    pub fn id_salt(mut self, id_salt: impl egui::AsIdSalt) -> Self
    pub fn style(mut self, style: ColorPickerStyle) -> Self
    pub fn alpha(mut self, alpha: bool) -> Self
    pub fn error_message(mut self, error_message: &'a dyn Fn(&ColorInputError) -> String) -> Self
    pub fn aria_labels(mut self, aria_labels: AriaLabels) -> Self
    pub fn popup_id(ui: &Ui, id_salt: impl egui::AsIdSalt) -> Id
}
```

| 方法 | 说明 |
| --- | --- |
| `new` | 一个色块，点开取色器，用户选色时写入颜色。 |
| `id_salt` | 区分同一个 `Ui` 里的多个取色器。 |
| `style` | 外观。`XStyle::builder().build(ui)` 给出主题的外观；传入前可以改任意字段。 |
| `alpha` | 编辑并显示透明度通道。 |
| `error_message` | 输入无效时的提示；不设置时只显示红色轮廓。 |
| `aria_labels` | 弹出层里滑块给屏幕阅读器读的名称；默认英文。 |
| `popup_id` | 弹出层的 id，用于 `egui::Popup::open_id`、`close_id` 等。 |

### 函数

```rust
pub fn hex_to_rgba(hex: &str) -> Result<[u8; 4], ColorInputError>

pub fn rgba_to_hex([r, g, b, a]: [u8; 4]) -> String
```

| 函数 | 说明 |
| --- | --- |
| `hex_to_rgba` | 读取 `#rgb`、`#rgba`、`#rrggbb` 或 `#rrggbbaa`。 |
| `rgba_to_hex` | 写成 `#rrggbbaa`。 |

最小示例：

```rust
pub fn color_picker(ui: &mut Ui, color: &mut Color32) {
    ui.add(ColorPicker::new(color).id_salt("brand"));
}
```

### `AriaLabels`

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `plane` | `String` | 饱和度和亮度平面的名称。 |
| `saturation` | `String` | 平面读出饱和度值前的词。 |
| `brightness` | `String` | 平面读出亮度值前的词。 |
| `hue` | `String` | 色相滑块的名称。 |
| `alpha` | `String` | 透明度滑块的名称。 |

## 样式

样式是普通数据。`XStyle::builder()` 接收构成样式的选项，比如变体、尺寸和颜色，每项都有默认值；`build(ui)` 按 `Ui` 当前的浅色或深色模式，从 `egui_component::set_theme` 设置的主题解析出样式。结果的所有字段都是公开的，可以用结构体更新语法改任意字段，`XStyle { width: 200.0, ..XStyle::builder().build(ui) }`，再传给 `.style()`。

### `ColorPickerStyle`

```rust
impl ColorPickerStyle {
    pub fn builder() -> ColorPickerStyleBuilder
}

impl ColorPickerStyleBuilder {
    pub fn build(self, ui: &Ui) -> ColorPickerStyle
}
```

| 方法 | 说明 |
| --- | --- |
| `builder` | 主题的取色器：和中号按钮一样大的色块。 |
| `build` | 按 `Ui` 的浅色或深色模式，从 `set_theme` 设置的主题解析这些选项。 |

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `width` | `f32` | 宽度。 |
| `height` | `f32` | 高度。 |
| `stroke` | `Stroke` | 色块的边框。 |
| `corner_radius` | `CornerRadius` | 圆角。 |
| `focus_ring` | `FocusRing` | 获得键盘焦点时绘制的焦点环。 |
| `popup_frame` | `egui::Frame` | 弹出层的框。 |

## 无障碍

- **读屏器读作：** 色块是一个颜色控件，值是它的十六进制颜色。弹出层里有颜色平面、色相和透明度滑块（都是滑块）以及文本输入框。
- **键盘：** 在色块上按 Space 或 Enter 打开弹出层。在平面和滑块上，方向键移动 1%，按住 Shift 时 10%。文本输入框在 Enter 或失去焦点时应用值。
- **名称来源：** 色块读作它的十六进制颜色；滑块的名称取自 `aria_labels`。

> 示例里的 `with_state` 是 gallery 的辅助函数，用来在帧之间保存一个值，实际应用里这个值放在你自己的状态里。
