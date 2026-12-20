# Icon Button

操作状態を調整できるコンパクトなアイコンアクション。

```rust
pub fn preview(ui: &mut egui::Ui) {
    ui.horizontal(|ui| {
        let style = |ui: &egui::Ui, variant| IconButtonStyle::builder().variant(variant).build(ui);
        ui.add(IconButton::new(lucide::PLUS, "Add"));
        ui.add(IconButton::new(lucide::PENCIL, "Edit").style(style(ui, ButtonVariant::Surface)));
        ui.add(IconButton::new(lucide::SHARE, "Share").style(style(ui, ButtonVariant::Outline)));
        let delete = IconButton::new(lucide::TRASH, "Delete").style(style(ui, ButtonVariant::Ghost));
        let response = ui.add(delete);
        // The aria label is not drawn, so a tooltip names the action for sighted users.
        Tooltip::new(&response).show(|ui| ui.add(Text::new("Delete")));
    });
}
```

## サイズ

ボタンのサイズに合わせた正方形のボタン。

```rust
pub fn sizes(ui: &mut egui::Ui) {
    // One row as tall as the tallest item, so each is centered in it.
    let row = egui::Layout::left_to_right(egui::Align::Center);
    ui.allocate_ui_with_layout(egui::vec2(ui.available_width(), 36.0), row, |ui| {
        for size in [ButtonSize::Xs, ButtonSize::Sm, ButtonSize::Md, ButtonSize::Lg] {
            let style = IconButtonStyle::builder().variant(ButtonVariant::Outline).size(size).build(ui);
            ui.add(IconButton::new(lucide::SETTINGS, "Settings").style(style));
        }
    });
}
```

## API

### `IconButton`

```rust
impl<'a> IconButton<'a> {
    pub fn new(icon: impl Into<ImageSource<'a>>, aria_label: impl Into<String>) -> Self
    pub fn style(mut self, style: IconButtonStyle) -> Self
}
```

| メソッド | 説明 |
| --- | --- |
| `new` | このアイコンとスクリーンリーダー用の名前のボタン。文字がないので名前は必須。 |
| `style` | 見た目。`XStyle::builder().build(ui)` がテーマの見た目を返す。渡す前にどのフィールドも変更できる。 |

最小の例：

```rust
pub fn icon_button(ui: &mut Ui) {
    if ui.add(IconButton::new(lucide::TRASH, "Delete")).clicked() {
        // Delete.
    }
}
```

## スタイル

スタイルはただのデータ。`XStyle::builder()` はバリアント、サイズ、色などスタイルを決める選択肢を受け取り、それぞれに既定値がある。`build(ui)` は `egui_component::set_theme` で設定したテーマから、`Ui` のライトまたはダークに合わせてそれらを解決する。結果のフィールドはすべて公開されているので、構造体更新構文 `XStyle { width: 200.0, ..XStyle::builder().build(ui) }` でどれでも変更し、`.style()` に渡す。

### `IconButtonStyle`

```rust
impl IconButtonStyle {
    pub fn builder() -> IconButtonStyleBuilder
}

impl IconButtonStyleBuilder {
    pub fn variant(mut self, variant: ButtonVariant) -> Self
    pub fn size(mut self, size: ButtonSize) -> Self
    pub fn color(mut self, color: impl Into<Option<Color>>) -> Self
    pub fn build(self, ui: &Ui) -> IconButtonStyle
}
```

| メソッド | 説明 |
| --- | --- |
| `builder` | テーマのバリアント、色、サイズのアイコンボタン。色がなければ前景色。 |
| `variant` | バリアント。 |
| `size` | サイズ。設定しなければ `Md`。 |
| `color` | テーマの色スケール（`colors.red` など）。`None` で既定の色。 |
| `build` | `set_theme` で設定したテーマから、`Ui` のライトまたはダークに合わせて選択肢を解決する。 |

| フィールド | 型 | 説明 |
| --- | --- | --- |
| `palette` | `ButtonPalette` | 状態ごとの背景、文字、枠線の色。 |
| `width` | `f32` | 幅。 |
| `height` | `f32` | 高さ。 |
| `icon_size` | `f32` | アイコンのサイズ。 |
| `corner_radius` | `CornerRadius` | 角丸。 |
| `focus_ring` | `FocusRing` | キーボードフォーカスがあるときに描くリング。 |

## アクセシビリティ

- **読み上げ：** ボタン。
- **キーボード：** Tab で止まり、Space か Enter でクリックします。
- **名前の出どころ：** `new` に渡した名前。アイコンだけなので必須です。


