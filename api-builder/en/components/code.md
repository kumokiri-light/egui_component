# Code

Readable, selectable code with language-aware syntax highlighting.

```rust
pub fn preview(ui: &mut egui::Ui) {
    // A `&str` draws read-only code; a `&mut String` would make it editable.
    let mut source = r#"fn main() {
    let name = "egui";
    println!("Hello, {name}!");
}"#;
    let theme = egui_component::theme::current(ui);
    egui::Frame::new()
        .fill(theme.colors.bg.subtle)
        .stroke(egui::Stroke::new(1.0, theme.colors.gray.l1))
        .corner_radius(theme.corner_radius.lg)
        .inner_margin(16)
        .show(ui, |ui| {
            ui.add(Code::new(&mut source, "rs"));
        });
}
```

## API

### `Code`

```rust
impl<'t> Code<'t> {
    pub fn new(code: &'t mut dyn TextBuffer, language: impl Into<String>) -> Self
    pub fn style(mut self, style: CodeStyle) -> Self
    pub fn selectable(mut self, selectable: bool) -> Self
    pub fn desired_rows(mut self, desired_rows: usize) -> Self
    pub fn aria_label(mut self, label: impl Into<String>) -> Self
}
```

| Method | Description |
| --- | --- |
| `new` | Shows code in a language, such as `"rust"` or `"rs"`; a `String` is edited, a `&str` only shown. |
| `style` | How it looks. `XStyle::builder().build(ui)` gives the theme's look; change any field before passing it in. |
| `selectable` | Shown code can be selected and copied; on by default. |
| `desired_rows` | Rows an editor shows at least. |
| `aria_label` | Screen reader name of the editor. |

A minimal example:

```rust
pub fn code(ui: &mut Ui, source: &mut String) {
    // A `String` is edited; pass `&mut "..."` for code that only shows.
    ui.add(Code::new(source, "rust").desired_rows(6));
}
```

## Style

A style is plain data. `XStyle::builder()` takes the choices a style is made from, such as a variant, a size and a color, each with a default, and `build(ui)` resolves them against the theme set with `egui_component::set_theme`, light or dark as the `Ui` is. Every field of the result is public, so change any with struct update syntax, `XStyle { width: 200.0, ..XStyle::builder().build(ui) }`, and pass it to `.style()`.

### `CodeStyle`

```rust
impl CodeStyle {
    pub fn builder() -> CodeStyleBuilder
}

impl CodeStyleBuilder {
    pub fn build(self, ui: &Ui) -> CodeStyle
}
```

| Method | Description |
| --- | --- |
| `builder` | The theme's code: body text size, highlighting that follows light or dark mode. |
| `build` | Resolves the choices against the theme set with `set_theme`, for the `Ui`'s light or dark mode. |

| Field | Type | Description |
| --- | --- | --- |
| `size` | `f32` | Text size. |
| `syntax_theme` | `Option<CodeTheme>` | Highlighting colors; `None` follows the theme's light or dark mode. |

## Accessibility

- **Read as:** A multiline text input, read-only when the code cannot be edited.
- **Keyboard:** A Tab stop. While editing, Tab indents instead of moving on, and Escape gives up focus.
- **Name:** `aria_label`; it has none by default.


