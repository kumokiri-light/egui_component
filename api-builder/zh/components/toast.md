# Toast

浮在应用上方、自动消失的简短通知。

Toast 是一套系统而不是一个组件：它存在 context 里，任何代码都能发出一条，`toast::draw` 每帧把它们全部画出来。

```rust
pub fn preview(ui: &mut egui::Ui) {
    let outline = ButtonStyle::builder().variant(ButtonVariant::Outline).build(ui);
    ui.horizontal_wrapped(|ui| {
        for (label, kind, message) in [
            ("Info", ToastKind::Info, "Event has been created"),
            ("Success", ToastKind::Success, "Changes saved"),
            ("Warning", ToastKind::Warning, "Storage is almost full"),
            ("Error", ToastKind::Error, "Something went wrong"),
        ] {
            if ui.add(Button::new(label).style(outline.clone())).clicked() {
                Toast::new(kind, message).show(ui.ctx());
            }
        }
    });
}
```

[查看详情](../docs/toast.md)
