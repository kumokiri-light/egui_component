# Divider

在内容之间建立结构与留白。

```rust
pub fn preview(ui: &mut egui::Ui) {
    ui.set_width(320.0);
    ui.label("Sign in with your email.");
    let theme = egui_component::theme::current(ui);
    let muted = TextStyle {
        font: Font::new(theme.text_size.sm, FontWeight::Regular),
        color: theme.colors.gray.l6,
        ..TextStyle::builder().build(ui)
    };
    Divider::new().show(ui, |ui| ui.add(Text::new("OR CONTINUE WITH").style(muted)));
    ui.label("Sign in with a passkey.");
}
```

## API

### `Divider`

```rust
impl Divider {
    pub fn new() -> Self
    pub fn ratio(mut self, ratio: f32) -> Self
    pub fn item_spacing(mut self, spacing: f32) -> Self
    pub fn show(self, ui: &mut Ui, content: impl FnOnce(&mut Ui) -> Response) -> Response
}
```

| 方法 | 说明 |
| --- | --- |
| `new` | 一条分隔线。 |
| `ratio` | 线的长度，占宽度的比例。 |
| `item_spacing` | 内容两侧的间距。 |
| `show` | 绘制内容，两侧各一条线；返回内容的响应。 |

最小示例：

```rust
pub fn divider(ui: &mut Ui) {
    Divider::new().show(ui, |ui| ui.label("or"));
}
```

## 无障碍

- **读屏器读作：** 本身没有角色；里面的内容照常读出。
- **键盘：** 不获得焦点。
- **名称来源：** 没有。


