# Link

Text or a button that opens a URL, announced as a link.

```rust
pub fn preview(ui: &mut egui::Ui, theme: &Theme) {
    let new_tab = link::Options::default().open(Some(link::Target::NewTab));
    ui.horizontal(|ui| {
        ui.spacing_mut().item_spacing.x = 4.0;
        text::render(ui, "Built with", text::Style::new(theme), Default::default());
        link::render(ui, "egui", "https://github.com/emilk/egui", link::Style::new(theme), new_tab);
    });
    let style = link::Style::new_subtle(theme).icon_right(lucide::ARROW_RIGHT);
    link::render(ui, "Read the docs", "https://docs.rs/egui", style, new_tab);
}
```

## As a button

A link can look like a button and still be announced as a link.

```rust
pub fn buttons(ui: &mut egui::Ui, theme: &Theme) {
    // A link that looks like a button is still announced as a link.
    let new_tab = link::Options::default().open(Some(link::Target::NewTab));
    ui.horizontal(|ui| {
        let style = link::Style::button(button::Style::new_solid_md(theme));
        link::render(ui, "Get started", "https://docs.rs/egui_component", style, new_tab);
        let style = link::Style::button(button::Style::new_outline_md(theme));
        link::render(ui, "GitHub", "https://github.com/March-mitsuki/egui_component", style, new_tab);
    });
}
```

## API

```rust
pub fn render(ui: &mut Ui, text: &str, href: &str, style: Style, options: Options<'_>) -> Response
```

Parameters of `render`:

| Parameter | Type | Description |
| --- | --- | --- |
| `ui` | `&mut Ui` | The `Ui` to draw in. |
| `text` | `&str` | The link's text. |
| `href` | `&str` | The URL it opens. |
| `style` | `Style` | How it looks; start from a preset. |
| `options` | `Options<'_>` | What it does besides its look; `Default::default()` for the defaults. |

A minimal example:

```rust
pub fn link(ui: &mut Ui, theme: &Theme) {
    let href = "https://github.com/emilk/egui";
    link::render(
        ui,
        "egui on GitHub",
        href,
        link::Style::new(theme),
        link::Options::default(),
    );
}
```

## Style

Presets: `new` `new_subtle`. Every field is public, so a preset can be changed before it is passed in.

| Field | Type | Description |
| --- | --- | --- |
| `color` | `Color32` | Text color. |
| `hover_color` | `Color32` | Text color under the pointer. |
| `size` | `f32` | Text size. |
| `font_family` | `String` | Font family registered with `FontManager`. |
| `font_weight` | `FontWeight` | Weight of the text. |
| `underline` | `Underline` | When to underline the text. |
| `icon_right` | `Option<ImageSource<'static>>` | Icon after the text. |
| `gap` | `f32` | Space between the text and the icon. |
| `focus_ring` | `FocusRing` | The ring drawn while it has keyboard focus. |
| `button` | `Option<button::Style>` | Draws the link as a button with this style. |

## Options

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `open` | `Option<Target>` | `Some(Target::SameTab)` | Where the URL opens; `None` opens nothing, for a link handled in the app. |
| `aria_label` | `Option<&'a str>` | `None` | Screen reader name, like `aria-label`; never drawn. |

## Accessibility

- **Read as:** A link.
- **Keyboard:** A Tab stop; Enter follows it.
- **Name:** Its text, or `aria_label` in its place.


