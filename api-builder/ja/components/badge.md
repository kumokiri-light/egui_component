# Badge

状態や件数、バージョンを示す小さな角丸ラベル。3 つのバリアントと 1 つのサイズで、アイコン、読み込みスピナー、テーマカラーに対応します。

```rust
pub fn preview(ui: &mut egui::Ui) {
    ui.horizontal(|ui| {
        ui.add(Badge::new("Badge"));
        let surface = BadgeStyle::from_theme(ui, BadgeVariant::Surface, None);
        ui.add(Badge::new("Secondary").style(surface));
        let red = egui_component::theme::current(ui).colors.red;
        let destructive = BadgeStyle::from_theme(ui, BadgeVariant::Surface, Some(red));
        ui.add(Badge::new("Destructive").style(destructive));
        let outline = BadgeStyle::from_theme(ui, BadgeVariant::Outline, None);
        ui.add(Badge::new("Outline").style(outline));
    });
}
```

## アイコン付き

アイコンはテキストのどちら側にも置けます。

```rust
pub fn icons(ui: &mut egui::Ui) {
    ui.horizontal(|ui| {
        let surface = BadgeStyle::from_theme(ui, BadgeVariant::Surface, None);
        ui.add(Badge::new("Verified").style(surface).icon_left(lucide::BADGE_CHECK));
        let outline = BadgeStyle::from_theme(ui, BadgeVariant::Outline, None);
        ui.add(Badge::new("Bookmark").style(outline).icon_right(lucide::BOOKMARK));
    });
}
```

## 読み込み中

読み込み中の badge は、その側のアイコンの代わりにスピナーを表示します（既定は先頭）。スクリーンリーダーにはビジー状態として伝わります。

```rust
pub fn loading(ui: &mut egui::Ui) {
    ui.horizontal(|ui| {
        // The spinner takes the place of the icon on its side.
        let red = egui_component::theme::current(ui).colors.red;
        let style = BadgeStyle::from_theme(ui, BadgeVariant::Surface, Some(red));
        ui.add(Badge::new("Deleting").style(style).loading(true));
        let surface = BadgeStyle::from_theme(ui, BadgeVariant::Surface, None);
        let generating = Badge::new("Generating").style(surface).loading(true);
        ui.add(generating.spinner_side(Side::End));
    });
}
```

## カラー

`BadgeStyle::from_theme(ui, BadgeVariant::Surface, Some(colors.blue))` は、テーマのカラースケールを使います。

```rust
pub fn colors(ui: &mut egui::Ui) {
    ui.horizontal(|ui| {
        let colors = egui_component::theme::current(ui).colors;
        for (name, color) in [("Blue", colors.blue), ("Green", colors.green), ("Red", colors.red)] {
            let style = BadgeStyle::from_theme(ui, BadgeVariant::Surface, Some(color));
            ui.add(Badge::new(name).style(style));
        }
    });
}
```

> [!TIP]
> バッジのサイズは 1 つだけです。別のサイズにするには、`BadgeStyle` の `height` や
> `text_size` などのフィールドを変えます。

## API

### `Badge`

```rust
impl<'a> Badge<'a> {
    pub fn new(text: impl Into<String>) -> Self
    pub fn style(mut self, style: BadgeStyle) -> Self
    pub fn icon_left(mut self, icon: impl Into<ImageSource<'a>>) -> Self
    pub fn icon_right(mut self, icon: impl Into<ImageSource<'a>>) -> Self
    pub fn loading(mut self, loading: bool) -> Self
    pub fn spinner_side(mut self, side: Side) -> Self
    pub fn sense(mut self, sense: Sense) -> Self
    pub fn aria_label(mut self, label: impl Into<String>) -> Self
}
```

| メソッド | 説明 |
| --- | --- |
| `new` | この文字のバッジ。 |
| `style` | 見た目。`from_theme` がテーマの見た目を返す。渡す前にどのフィールドも変更できる。 |
| `icon_left` | 文字の前のアイコン。 |
| `icon_right` | 文字の後のアイコン。 |
| `loading` | アイコンの代わりにスピナーを表示する。 |
| `spinner_side` | 読み込み中のスピナーが置き換えるアイコン。既定では文字の前のもの。 |
| `sense` | 反応する入力。`Sense::click()` で Tab が届くボタンになる。 |
| `aria_label` | 文字の代わりにスクリーンリーダーが読む名前。アイコンだけのときは必須。 |

最小の例：

```rust
pub fn badge(ui: &mut Ui) {
    let green = egui_component::theme::current(ui).colors.green;
    let style = BadgeStyle::from_theme(ui, BadgeVariant::Solid, Some(green));
    ui.add(Badge::new("Active").style(style));
}
```

## スタイル

スタイルはただのデータ。`from_theme` は `egui_component::set_theme` で設定したテーマから、`Ui` のライトまたはダークに合わせて作る。フィールドはすべて公開されているので、構造体更新構文 `XStyle { width: 200.0, ..XStyle::from_theme(ui, ..) }` でどれでも変更し、`.style()` に渡す。

### `BadgeStyle`

```rust
impl BadgeStyle {
    pub fn from_theme(ui: &Ui, variant: BadgeVariant, color: Option<Color>) -> Self
}
```

| メソッド | 説明 |
| --- | --- |
| `from_theme` | テーマのバリアントと色のバッジ。色がなければ前景色とグレーを使う。 |

| フィールド | 型 | 説明 |
| --- | --- | --- |
| `palette` | `BadgePalette` | 状態ごとの背景、文字、枠線の色。 |
| `height` | `f32` | 高さ。 |
| `padding_x` | `f32` | 内容の左右の余白。 |
| `text_size` | `f32` | 文字サイズ。 |
| `font_weight` | `FontWeight` | 文字の太さ。 |
| `icon_size` | `f32` | アイコンのサイズ。 |
| `gap` | `f32` | アイコンと文字の間隔。 |
| `corner_radius` | `CornerRadius` | 角丸。 |
| `focus_ring` | `FocusRing` | キーボードフォーカスがあるときに描くリング。 |

## アクセシビリティ

- **読み上げ：** テキスト。`sense` がクリックを受けるとボタンになります。読み込み中はビジーと示されます。
- **キーボード：** クリックできるバッジは Tab で止まり、Space か Enter でクリックします。それ以外はフォーカスを受けません。
- **名前の出どころ：** テキスト、または代わりに `aria_label`。


