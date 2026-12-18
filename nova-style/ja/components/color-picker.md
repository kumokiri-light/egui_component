# Color Picker

カラーパネルと HEX / RGB(A) 入力で色を編集します。

```rust
pub fn preview(ui: &mut egui::Ui, theme: &Theme) {
    with_state(ui, theme.colors.primary.l6, |ui, color: &mut Color32| {
        ui.horizontal(|ui| {
            let id = ui.scope_id().with("color");
            color_picker::render(ui, id, color, color_picker::Style::new(theme), Default::default());
            text::render(ui, &color.to_hex(), text::Style::new(theme), Default::default());
        });
    });
}
```

## アルファ付き

`alpha` を有効にすると透明度も編集できます。

```rust
pub fn alpha(ui: &mut egui::Ui, theme: &Theme) {
    let initial = Color32::from_rgba_unmultiplied(107, 101, 245, 150);
    with_state(ui, initial, |ui, color: &mut Color32| {
        let options = color_picker::Options {
            alpha: true,
            ..Default::default()
        };
        let id = ui.scope_id().with("alpha");
        color_picker::render(ui, id, color, color_picker::Style::new(theme), options);
    });
}
```

## API

```rust
pub fn hex_to_rgba(hex: &str) -> Result<[u8; 4], ColorInputError>

pub fn rgba_to_hex([r, g, b, a]: [u8; 4]) -> String

pub fn render(
    ui: &mut Ui,
    id: Id,
    color: &mut Color32,
    style: Style,
    options: Options<'_>,
) -> Response
```

| 関数 | 説明 |
| --- | --- |
| `hex_to_rgba` | `#rgb`、`#rgba`、`#rrggbb`、`#rrggbbaa` を読む。 |
| `rgba_to_hex` | `#rrggbbaa` を書き出す。 |
| `render` | ピッカーを開く色見本を描く。 |

`render` の引数：

| 引数 | 型 | 説明 |
| --- | --- | --- |
| `ui` | `&mut Ui` | 描画先の `Ui`。 |
| `id` | `Id` | フレーム間で状態を保持する。兄弟の中で一意にする。 |
| `color` | `&mut Color32` | 色。ユーザーが選ぶと書き込まれる。 |
| `style` | `Style` | 見た目。プリセットから始める。 |
| `options` | `Options<'_>` | 見た目以外の動作。既定値は `Default::default()`。 |

最小の例：

```rust
pub fn color_picker(ui: &mut Ui, theme: &Theme, color: &mut Color32) {
    let id = ui.scope_id().with("brand");
    let style = color_picker::Style::new(theme);
    color_picker::render(ui, id, color, style, color_picker::Options::default());
}
```

### `AriaLabels`

| フィールド | 型 | 説明 |
| --- | --- | --- |
| `plane` | `&'a str` | 彩度と明度の平面の名前。 |
| `saturation` | `&'a str` | 平面が読み上げる彩度の値の前の言葉。 |
| `brightness` | `&'a str` | 平面が読み上げる明度の値の前の言葉。 |
| `hue` | `&'a str` | 色相スライダーの名前。 |
| `alpha` | `&'a str` | アルファスライダーの名前。 |

## Style

プリセット：`new`。フィールドはすべて公開されているので、渡す前にプリセットを変更できる。

| フィールド | 型 | 説明 |
| --- | --- | --- |
| `width` | `f32` | 幅。 |
| `height` | `f32` | 高さ。 |
| `border_stroke` | `Stroke` | 色見本の枠線。 |
| `corner_radius` | `CornerRadius` | 角丸。 |
| `theme` | `Theme` | ポップアップの各部分が使うテーマ。 |

## Options

| フィールド | 型 | 既定値 | 説明 |
| --- | --- | --- | --- |
| `alpha` | `bool` | `false` | アルファチャンネルを編集して表示する。 |
| `disabled` | `bool` | `false` | 入力を受け付けず、薄く描く。 |
| `error_message` | `Option<&'a dyn Fn(&ColorInputError) -> String>` | `None` | 入力が無効なときのメッセージ。なければ赤い枠線だけを表示する。 |
| `aria_labels` | `AriaLabels<'a>` | `AriaLabels::default()` | ポップアップのスライダーのスクリーンリーダー用の名前。 |

## アクセシビリティ

- **読み上げ：** スウォッチはカラーウェルで、値はその 16 進の色です。ポップアップには色の平面、色相と透明度のスライダー（どれもスライダー）、テキスト入力があります。
- **キーボード：** スウォッチで Space か Enter を押すとポップアップが開きます。平面とスライダーでは矢印キーで 1%、Shift と一緒で 10% 動きます。テキスト入力は Enter かフォーカスが外れたときに反映されます。
- **名前の出どころ：** スウォッチは 16 進の色として読まれ、スライダーの名前は `aria_labels` から取ります。

> 例の `with_state` はギャラリーの補助関数で、フレーム間で値を保持します。実際のアプリでは、その値を自分の状態に持ちます。
