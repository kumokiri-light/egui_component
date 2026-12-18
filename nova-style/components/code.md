# Code

Readable, selectable code with language-aware syntax highlighting.

```rust
pub fn preview(ui: &mut egui::Ui, theme: &Theme) {
    // A `&str` draws read-only code; a `&mut String` would make it editable.
    let mut source = r#"fn main() {
    let name = "egui";
    println!("Hello, {name}!");
}"#;
    egui::Frame::new()
        .fill(theme.colors.bg.subtle)
        .stroke(egui::Stroke::new(1.0, theme.colors.gray.l1))
        .corner_radius(theme.corner_radius.lg)
        .inner_margin(16)
        .show(ui, |ui| {
            code::render(ui, &mut source, "rs", code::Style::new(theme), Default::default());
        });
}
```

## API

```rust
pub fn render(
    ui: &mut Ui,
    code: &mut dyn TextBuffer,
    language: &str,
    style: Style,
    options: Options<'_>,
) -> Response
```

Parameters of `render`:

| Parameter | Type | Description |
| --- | --- | --- |
| `ui` | `&mut Ui` | The `Ui` to draw in. |
| `code` | `&mut dyn TextBuffer` | The code; a `String` is edited, a `&str` only shown. |
| `language` | `&str` | Language to highlight, such as `"rust"`. |
| `style` | `Style` | How it looks; start from a preset. |
| `options` | `Options<'_>` | What it does besides its look; `Default::default()` for the defaults. |

A minimal example:

```rust
pub fn code(ui: &mut Ui, theme: &Theme, source: &mut String) {
    // A `String` is edited; pass `&mut "..."` for code that only shows.
    let options = code::Options::default().rows(6);
    code::render(ui, source, "rust", code::Style::new(theme), options);
}
```

## Style

Presets: `new`. Every field is public, so a preset can be changed before it is passed in.

| Field | Type | Description |
| --- | --- | --- |
| `size` | `f32` | Text size. |
| `syntax_theme` | `Option<CodeTheme>` | Highlighting colors; `None` follows the theme's light or dark mode. |

## Options

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `selectable` | `bool` | `true` | Shown code can be selected and copied. |
| `rows` | `usize` | `1` | Rows an editor shows at least. |
| `aria_label` | `Option<&'a str>` | `None` | Screen reader name of the editor. |

## Accessibility

- **Read as:** A multiline text input, read-only when the code cannot be edited.
- **Keyboard:** A Tab stop. While editing, Tab indents instead of moving on, and Escape gives up focus.
- **Name:** `aria_label`; it has none by default.


