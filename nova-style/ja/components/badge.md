# Badge

状態や件数、バージョンを示す小さな角丸ラベル。3 つのバリアントと 1 つのサイズで、アイコン、読み込みスピナー、テーマカラーに対応します。

```rust
pub fn preview(ui: &mut egui::Ui, theme: &Theme) {
    ui.horizontal(|ui| {
        badge::render(ui, "Badge", badge::Style::new_solid(theme), Default::default());
        badge::render(ui, "Secondary", badge::Style::new_surface(theme), Default::default());
        let destructive = badge::Style::new_surface_color(theme, theme.colors.red);
        badge::render(ui, "Destructive", destructive, Default::default());
        badge::render(ui, "Outline", badge::Style::new_outline(theme), Default::default());
    });
}
```

## アイコン付き

アイコンはテキストのどちら側にも置けます。

```rust
pub fn icons(ui: &mut egui::Ui, theme: &Theme) {
    ui.horizontal(|ui| {
        let style = badge::Style::new_surface(theme).icon_left(ButtonIcon::Some(lucide::BADGE_CHECK));
        badge::render(ui, "Verified", style, Default::default());
        let style = badge::Style::new_outline(theme).icon_right(ButtonIcon::Some(lucide::BOOKMARK));
        badge::render(ui, "Bookmark", style, Default::default());
    });
}
```

## 読み込み中

読み込み中の badge は、その側のアイコンの代わりにスピナーを表示します（既定は先頭）。スクリーンリーダーにはビジー状態として伝わります。

```rust
pub fn loading(ui: &mut egui::Ui, theme: &Theme) {
    ui.horizontal(|ui| {
        // The spinner takes the place of the icon on its side.
        let style = badge::Style::new_surface_color(theme, theme.colors.red);
        badge::render(ui, "Deleting", style, Options::default().loading(true));
        let options = Options::default().loading(true).spinner_side(Side::End);
        badge::render(ui, "Generating", badge::Style::new_surface(theme), options);
    });
}
```

## カラー

`_color` 付きのプリセット（`new_surface_color(theme, theme.colors.blue)` など）は、テーマのカラースケールを使います。

```rust
pub fn colors(ui: &mut egui::Ui, theme: &Theme) {
    ui.horizontal(|ui| {
        let blue = badge::Style::new_surface_color(theme, theme.colors.blue);
        badge::render(ui, "Blue", blue, Default::default());
        let green = badge::Style::new_surface_color(theme, theme.colors.green);
        badge::render(ui, "Green", green, Default::default());
        let red = badge::Style::new_surface_color(theme, theme.colors.red);
        badge::render(ui, "Red", red, Default::default());
    });
}
```

> [!TIP]
> Badge のサイズは 1 つだけです。別のサイズが必要なときはフィールドを変えます。例：
> `badge::Style::new_outline(theme).height(24.0).text_size(14.0)`。

## API

```rust
pub fn match_badge_palette(
    theme: &Theme,
    color: Option<Color>,
    variant: BadgeVariant,
) -> BadgePalette

pub fn render(ui: &mut Ui, text: &str, style: Style, options: Options<'_>) -> egui::Response
```

| 関数 | 説明 |
| --- | --- |
| `match_badge_palette` | バリアントとカラースケールに対応する色。 |
| `render` | badge を描く。 |

`render` の引数：

| 引数 | 型 | 説明 |
| --- | --- | --- |
| `ui` | `&mut Ui` | 描画先の `Ui`。 |
| `text` | `&str` | badge の文字。 |
| `style` | `Style` | 見た目。プリセットから始める。 |
| `options` | `Options<'_>` | 見た目以外の動作。既定値は `Default::default()`。 |

最小の例：

```rust
pub fn badge(ui: &mut Ui, theme: &Theme) {
    let style = badge::Style::new_solid_color(theme, theme.colors.green);
    badge::render(ui, "Active", style, badge::Options::default());
}
```

## Style

プリセット：`new` `new_solid` `new_surface` `new_outline`。フィールドはすべて公開されているので、渡す前にプリセットを変更できる。 多くは `new_solid_color` のような `_color` 付きの版もあり、テーマのカラースケールで色を付ける。

| フィールド | 型 | 説明 |
| --- | --- | --- |
| `focus_ring` | `FocusRing` | キーボードフォーカス中に描くリング。 |
| `height` | `f32` | 高さ。 |
| `padding_x` | `f32` | 内容の左右の余白。 |
| `text_size` | `f32` | 文字サイズ。 |
| `font_weight` | `FontWeight` | 文字の太さ。 |
| `icon_size` | `f32` | アイコンのサイズ。 |
| `gap` | `f32` | アイコンと文字の間隔。 |
| `corner_radius` | `CornerRadius` | 角丸。 |
| `palette` | `BadgePalette` | 状態ごとの背景、文字、枠線の色。 |
| `icon_left` | `ButtonIcon` | 文字の前のアイコン。 |
| `icon_right` | `ButtonIcon` | 文字の後のアイコン。 |

## Options

| フィールド | 型 | 既定値 | 説明 |
| --- | --- | --- | --- |
| `loading` | `bool` | `false` | アイコンの代わりにスピナーを表示する。 |
| `spinner_side` | `Side` | `Side::Start` | 読み込みスピナーが置き換えるアイコンの側。 |
| `sense` | `Sense` | `Sense::hover()` | `Sense::click()` で Tab で移動できるボタンになる。 |
| `aria_label` | `Option<&'a str>` | `None` | 文字の代わりにスクリーンリーダーが読む名前。アイコンだけのときは必須。 |

## アクセシビリティ

- **読み上げ：** テキスト。`sense` がクリックを受けるときはボタンです。読み込み中は busy になります。
- **キーボード：** クリックできるバッジは Tab で止まり、Space か Enter でクリックします。それ以外はフォーカスを受けません。
- **名前の出どころ：** テキスト、または代わりに `aria_label`。


