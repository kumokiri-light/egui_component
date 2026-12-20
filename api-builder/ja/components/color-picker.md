# Color Picker

カラーパネルと HEX / RGB(A) 入力で色を編集します。

```rust
pub fn preview(ui: &mut egui::Ui) {
    let primary = egui_component::theme::current(ui).colors.primary.l6;
    with_state(ui, primary, |ui, color: &mut Color32| {
        ui.horizontal(|ui| {
            ui.add(ColorPicker::new(color));
            ui.add(Text::new(color.to_hex()));
        });
    });
}
```

## アルファ付き

`alpha` を有効にすると透明度も編集できます。

```rust
pub fn alpha(ui: &mut egui::Ui) {
    let initial = Color32::from_rgba_unmultiplied(107, 101, 245, 150);
    with_state(ui, initial, |ui, color: &mut Color32| {
        ui.add(ColorPicker::new(color).alpha(true));
    });
}
```

## API

### `ColorPicker`

```rust
impl<'a> ColorPicker<'a> {
    pub fn new(color: &'a mut Color32) -> Self
    pub fn id_salt(mut self, id_salt: impl egui::AsIdSalt) -> Self
    pub fn style(mut self, style: ColorPickerStyle) -> Self
    pub fn alpha(mut self, alpha: bool) -> Self
    pub fn error_message(mut self, error_message: &'a dyn Fn(&ColorInputError) -> String) -> Self
    pub fn aria_labels(mut self, aria_labels: AriaLabels) -> Self
    pub fn popup_id(ui: &Ui, id_salt: impl egui::AsIdSalt) -> Id
}
```

| メソッド | 説明 |
| --- | --- |
| `new` | ピッカーを開く色見本。ユーザーが選ぶと色を書き込む。 |
| `id_salt` | 同じ `Ui` のカラーピッカーを区別する。 |
| `style` | 見た目。`XStyle::builder().build(ui)` がテーマの見た目を返す。渡す前にどのフィールドも変更できる。 |
| `alpha` | アルファチャンネルを編集して表示する。 |
| `error_message` | 無効な入力のメッセージ。なければ赤い枠だけを表示する。 |
| `aria_labels` | ポップアップのスライダーをスクリーンリーダーが読む名前。既定は英語。 |
| `popup_id` | ポップアップの id。`egui::Popup::open_id` や `close_id` などに使う。 |

### 関数

```rust
pub fn hex_to_rgba(hex: &str) -> Result<[u8; 4], ColorInputError>

pub fn rgba_to_hex([r, g, b, a]: [u8; 4]) -> String
```

| 関数 | 説明 |
| --- | --- |
| `hex_to_rgba` | `#rgb`、`#rgba`、`#rrggbb`、`#rrggbbaa` を読む。 |
| `rgba_to_hex` | `#rrggbbaa` で書く。 |

最小の例：

```rust
pub fn color_picker(ui: &mut Ui, color: &mut Color32) {
    ui.add(ColorPicker::new(color).id_salt("brand"));
}
```

### `AriaLabels`

| フィールド | 型 | 説明 |
| --- | --- | --- |
| `plane` | `String` | 彩度と明度の平面の名前。 |
| `saturation` | `String` | 平面が彩度の値の前に読む語。 |
| `brightness` | `String` | 平面が明度の値の前に読む語。 |
| `hue` | `String` | 色相スライダーの名前。 |
| `alpha` | `String` | アルファスライダーの名前。 |

## スタイル

スタイルはただのデータ。`XStyle::builder()` はバリアント、サイズ、色などスタイルを決める選択肢を受け取り、それぞれに既定値がある。`build(ui)` は `egui_component::set_theme` で設定したテーマから、`Ui` のライトまたはダークに合わせてそれらを解決する。結果のフィールドはすべて公開されているので、構造体更新構文 `XStyle { width: 200.0, ..XStyle::builder().build(ui) }` でどれでも変更し、`.style()` に渡す。

### `ColorPickerStyle`

```rust
impl ColorPickerStyle {
    pub fn builder() -> ColorPickerStyleBuilder
}

impl ColorPickerStyleBuilder {
    pub fn build(self, ui: &Ui) -> ColorPickerStyle
}
```

| メソッド | 説明 |
| --- | --- |
| `builder` | テーマのカラーピッカー：中サイズのボタンと同じ大きさの色見本。 |
| `build` | `set_theme` で設定したテーマから、`Ui` のライトまたはダークに合わせて選択肢を解決する。 |

| フィールド | 型 | 説明 |
| --- | --- | --- |
| `width` | `f32` | 幅。 |
| `height` | `f32` | 高さ。 |
| `stroke` | `Stroke` | 色見本の枠線。 |
| `corner_radius` | `CornerRadius` | 角丸。 |
| `focus_ring` | `FocusRing` | キーボードフォーカスがあるときに描くリング。 |
| `popup_frame` | `egui::Frame` | ポップアップの枠。 |

## アクセシビリティ

- **読み上げ：** 色見本は値が 16 進の色のカラーウェル。ポップアップには色の平面、色相とアルファのスライダー（いずれもスライダー）、テキスト入力があります。
- **キーボード：** 色見本で Space か Enter を押すとポップアップが開きます。平面とスライダーでは矢印キーで 1%、Shift を押すと 10% 動きます。テキスト入力は Enter かフォーカスが外れたときに値を適用します。
- **名前の出どころ：** 色見本は 16 進の色として読まれ、スライダーの名前は `aria_labels` から取ります。

> 例の `with_state` はギャラリーの補助関数で、フレーム間で値を保持します。実際のアプリでは、その値を自分の状態に持ちます。
