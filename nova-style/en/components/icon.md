# Icon

Small, expressive symbols that bring clarity to your interface.

```rust
pub fn preview(ui: &mut egui::Ui, theme: &Theme) {
    ui.horizontal(|ui| {
        ui.spacing_mut().item_spacing.x = 16.0;
        for image in [lucide::HOUSE, lucide::INBOX, lucide::CALENDAR, lucide::SEARCH, lucide::SETTINGS] {
            icon::render(ui, image, icon::Style::new(theme), Default::default());
        }
        // A named icon is announced by screen readers; the others are decorative.
        let style = icon::Style::new(theme).icon_size(20.0).box_size(20.0).color(theme.colors.red.l6);
        icon::render(ui, lucide::HEART, style, icon::Options::default().aria_label("Favorite"));
    });
}
```
