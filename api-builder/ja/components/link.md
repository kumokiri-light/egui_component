# Link

URL を開くテキストまたはボタン。スクリーンリーダーにはリンクとして読まれます。

```rust
pub fn preview(ui: &mut egui::Ui) {
    let new_tab = Some(Target::NewTab);
    ui.horizontal(|ui| {
        ui.spacing_mut().item_spacing.x = 4.0;
        ui.add(Text::new("Built with"));
        ui.add(Link::new("egui", "https://github.com/emilk/egui").open(new_tab));
    });
    let subtle = LinkStyle::from_theme(ui, LinkVariant::Subtle);
    let docs = Link::new("Read the docs", "https://docs.rs/egui")
        .style(subtle)
        .icon_right(lucide::ARROW_RIGHT)
        .open(new_tab);
    ui.add(docs);
}
```

## ボタン風

ボタンの見た目でも、リンクとして読み上げられます。

```rust
pub fn buttons(ui: &mut egui::Ui) {
    // A link that looks like a button is still announced as a link.
    let new_tab = Some(Target::NewTab);
    ui.horizontal(|ui| {
        let solid = ButtonStyle::from_theme(ui, ButtonVariant::Solid, None, ButtonSize::Md);
        let outline = ButtonStyle::from_theme(ui, ButtonVariant::Outline, None, ButtonSize::Md);
        let start = Link::new("Get started", "https://docs.rs/egui_component");
        ui.add(start.button(solid).open(new_tab));
        let github = Link::new("GitHub", "https://github.com/March-mitsuki/egui_component");
        ui.add(github.button(outline).open(new_tab));
    });
}
```

## API

### `Link`

```rust
impl<'a> Link<'a> {
    pub fn new(text: impl Into<String>, href: impl Into<String>) -> Self
    pub fn style(mut self, style: LinkStyle) -> Self
    pub fn button(mut self, style: ButtonStyle) -> Self
    pub fn icon_left(mut self, icon: impl Into<ImageSource<'a>>) -> Self
    pub fn icon_right(mut self, icon: impl Into<ImageSource<'a>>) -> Self
    pub fn open(mut self, open: Option<Target>) -> Self
    pub fn aria_label(mut self, label: impl Into<String>) -> Self
}
```

| メソッド | 説明 |
| --- | --- |
| `new` | この文字でこの URL へのリンク。 |
| `style` | 見た目。`from_theme` がテーマの見た目を返す。渡す前にどのフィールドも変更できる。 |
| `button` | このスタイルのボタンとしてリンクを描く。URL を開き、リンクとして読まれるのは同じ。 |
| `icon_left` | ボタンとして描くリンクの文字の前のアイコン。文字リンクには描かない。 |
| `icon_right` | 文字の後のアイコン。アプリの外へ出るリンクの矢印など。 |
| `open` | URL を開く場所。`None` なら何も開かず、アプリ内で扱うリンクになる。 |
| `aria_label` | スクリーンリーダーが読む名前。`aria-label` と同じで、描画されない。 |

最小の例：

```rust
pub fn link(ui: &mut Ui) {
    ui.add(Link::new("egui on GitHub", "https://github.com/emilk/egui"));
}
```

## スタイル

スタイルはただのデータ。`from_theme` は `egui_component::set_theme` で設定したテーマから、`Ui` のライトまたはダークに合わせて作る。フィールドはすべて公開されているので、構造体更新構文 `XStyle { width: 200.0, ..XStyle::from_theme(ui, ..) }` でどれでも変更し、`.style()` に渡す。

### `LinkStyle`

```rust
impl LinkStyle {
    pub fn from_theme(ui: &Ui, variant: LinkVariant) -> Self
}
```

| メソッド | 説明 |
| --- | --- |
| `from_theme` | テーマのバリアント別のリンク：文字色か控えめな色。 |

| フィールド | 型 | 説明 |
| --- | --- | --- |
| `color` | `Color32` | 文字色。 |
| `hover_color` | `Color32` | ポインターが乗ったときの文字色。 |
| `size` | `f32` | 文字サイズ。 |
| `font_family` | `String` | `FontManager` に登録したフォントファミリー。 |
| `font_weight` | `FontWeight` | 文字の太さ。 |
| `underline` | `Underline` | 文字に下線を引くタイミング。 |
| `gap` | `f32` | 文字とアイコンの間隔。 |
| `focus_ring` | `FocusRing` | キーボードフォーカスがあるときに描くリング。 |

## アクセシビリティ

- **読み上げ：** リンク。
- **キーボード：** Tab で止まり、Enter で開きます。
- **名前の出どころ：** テキスト、または代わりに `aria_label`。


