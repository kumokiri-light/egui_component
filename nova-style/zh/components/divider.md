# Divider

在内容之间建立结构与留白。

```rust
pub fn preview(ui: &mut egui::Ui, theme: &Theme) {
    ui.set_width(320.0);
    ui.label("Sign in with your email.");
    let muted = text::Style::new(theme).size(theme.text_size.sm).color(theme.colors.gray.l6);
    divider::render(
        ui,
        |ui| text::render(ui, "OR CONTINUE WITH", muted, Default::default()),
        divider::Style::new(),
    );
    ui.label("Sign in with a passkey.");
}
```

## API

```rust
pub fn render(ui: &mut Ui, content: impl FnOnce(&mut Ui) -> egui::Response, style: Style)
```

`render` 的参数：

| 参数 | 类型 | 说明 |
| --- | --- | --- |
| `ui` | `&mut Ui` | 绘制所在的 `Ui`。 |
| `content` | `impl FnOnce(&mut Ui) -> egui::Response` | 绘制线条中间的内容，例如一个标签。 |
| `style` | `Style` | 外观；从预设开始。 |

最小示例：

```rust
pub fn divider(ui: &mut Ui) {
    divider::render(ui, |ui| ui.label("or"), divider::Style::new());
}
```

## Style

预设：`new`。所有字段都是公开的，传入前可以修改预设。

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `ratio` | `f32` | 线条长度占宽度的比例。 |
| `content_padding` | `f32` | 内容两侧的留白。 |

## 无障碍

- **读屏器读作：** 没有自己的角色，里面的内容照常读出。
- **键盘：** 不获得焦点。
- **名称来源：** 无。


