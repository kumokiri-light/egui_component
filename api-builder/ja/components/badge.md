# Badge

状態や件数、バージョンを示す小さな角丸ラベル。3 つのバリアントと 1 つのサイズで、アイコン、読み込みスピナー、テーマカラーに対応します。

```rust
pub fn preview(ui: &mut egui::Ui) {
    ui.horizontal(|ui| {
        ui.add(Badge::new("Badge"));
        let surface = BadgeStyle::builder().build(ui);
        ui.add(Badge::new("Secondary").style(surface));
        let red = egui_component::theme::current(ui).colors.red;
        let destructive = BadgeStyle::builder().color(red).build(ui);
        ui.add(Badge::new("Destructive").style(destructive));
        let outline = BadgeStyle::builder().variant(BadgeVariant::Outline).build(ui);
        ui.add(Badge::new("Outline").style(outline));
    });
}
```

## アイコン付き

アイコンはテキストのどちら側にも置けます。

```rust
pub fn icons(ui: &mut egui::Ui) {
    ui.horizontal(|ui| {
        let surface = BadgeStyle::builder().build(ui);
        ui.add(Badge::new("Verified").style(surface).icon_left(lucide::BADGE_CHECK));
        let outline = BadgeStyle::builder().variant(BadgeVariant::Outline).build(ui);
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
        let style = BadgeStyle::builder().color(red).build(ui);
        ui.add(Badge::new("Deleting").style(style).loading(true));
        let surface = BadgeStyle::builder().build(ui);
        let generating = Badge::new("Generating").style(surface).loading(true);
        ui.add(generating.spinner_side(Side::End));
    });
}
```

## カラー

`BadgeStyle::builder().color(colors.blue).build(ui)` は、テーマのカラースケールを使います。

```rust
pub fn colors(ui: &mut egui::Ui) {
    ui.horizontal(|ui| {
        let colors = egui_component::theme::current(ui).colors;
        for (name, color) in [("Blue", colors.blue), ("Green", colors.green), ("Red", colors.red)] {
            let style = BadgeStyle::builder().color(color).build(ui);
            ui.add(Badge::new(name).style(style));
        }
    });
}
```

> [!TIP]
> バッジのサイズは 1 つだけです。別のサイズにするには、`BadgeStyle` の `min_height` や
> `font.size` などのフィールドを変えます。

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
| `style` | 見た目。`XStyle::builder().build(ui)` がテーマの見た目を返す。渡す前にどのフィールドも変更できる。 |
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
    let style = BadgeStyle::builder()
        .variant(BadgeVariant::Solid)
        .color(green)
        .build(ui);
    ui.add(Badge::new("Active").style(style));
}
```

## スタイル

スタイルはただのデータ。`XStyle::builder()` はバリアント、サイズ、色などスタイルを決める選択肢を受け取り、それぞれに既定値がある。`build(ui)` は `egui_component::set_theme` で設定したテーマから、`Ui` のライトまたはダークに合わせてそれらを解決する。結果のフィールドはすべて公開されているので、構造体更新構文 `XStyle { width: 200.0, ..XStyle::builder().build(ui) }` でどれでも変更し、`.style()` に渡す。

### `BadgeStyle`

```rust
impl BadgeStyle {
    pub fn builder() -> BadgeStyleBuilder
}

impl BadgeStyleBuilder {
    pub fn variant(mut self, variant: BadgeVariant) -> Self
    pub fn color(mut self, color: impl Into<Option<Color>>) -> Self
    pub fn font_family(mut self, font_family: impl Into<std::borrow::Cow<'static, str>>) -> Self
    pub fn build(self, ui: &Ui) -> BadgeStyle
}
```

| メソッド | 説明 |
| --- | --- |
| `builder` | テーマのバリアントと色のバッジ。色がなければ前景色とグレーを使う。 |
| `variant` | バリアント。 |
| `color` | テーマの色スケール（`colors.red` など）。`None` で既定の色。 |
| `font_family` | 描くフォント。名前は `font::set_default` と同じ。設定しなければ既定のフォント。 |
| `build` | `set_theme` で設定したテーマから、`Ui` のライトまたはダークに合わせて選択肢を解決する。 |

| フィールド | 型 | 説明 |
| --- | --- | --- |
| `palette` | `BadgePalette` | 状態ごとの背景、文字、枠線の色。 |
| `min_height` | `f32` | 高さ。中身と `inner_margin` がそれ以上を必要とするときは高くなる。 |
| `inner_margin` | `egui::Margin` | 端と中身の間の余白。上下は `min_height` より高くなるときだけ効く。 |
| `font` | `Font` | 文字のフォント：`family`（`font::set_default` と同じフォント名。`None` は既定のフォント）、`size`、`weight`。 |
| `icon_size` | `f32` | アイコンのサイズ。 |
| `icon_spacing` | `f32` | アイコンと文字の間隔。 |
| `corner_radius` | `CornerRadius` | 角丸。 |
| `focus_ring` | `FocusRing` | キーボードフォーカスがあるときに描くリング。 |

## アクセシビリティ

- **読み上げ：** テキスト。`sense` がクリックを受けるとボタンになります。読み込み中はビジーと示されます。
- **キーボード：** クリックできるバッジは Tab で止まり、Space か Enter でクリックします。それ以外はフォーカスを受けません。
- **名前の出どころ：** テキスト、または代わりに `aria_label`。


