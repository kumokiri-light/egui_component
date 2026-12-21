# Toast

Short notices that float over the app and leave on their own.

Toasts are a system rather than a widget: they live in the context, so any code can queue one, and `toast::draw` shows them all each frame.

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

[View details](../docs/toast.md)
