# Field

ラベル、操作、検証を一貫したレイアウトに。

```rust
pub fn preview(ui: &mut egui::Ui) {
    ui.set_width(320.0);
    let vertical = FieldStyle {
        direction: FieldDirection::Vertical,
        ..FieldStyle::builder().build(ui)
    };
    with_state(ui, String::new(), |ui, email: &mut String| {
        Field::new("Email").style(vertical).show(ui, |ui| {
            let style = TextEditStyle {
                width: Some(ui.available_width()),
                ..TextEditStyle::builder().build(ui)
            };
            ui.add(TextEdit::singleline(email).style(style).hint_text("you@example.com"))
        });
    });
}
```

## 横並び

ラベルを操作の横に置きます。設定一覧に向いています。

```rust
pub fn horizontal(ui: &mut egui::Ui) {
    ui.set_width(360.0);
    // Clicking a label focuses its control, and toggles a switch.
    with_state(ui, true, |ui, on: &mut bool| {
        Field::new("Notifications").show(ui, |ui| ui.add(Switch::new(on)));
    });
    with_state(ui, String::from("Ada"), |ui, name: &mut String| {
        Field::new("Display name").show(ui, |ui| ui.add(TextEdit::singleline(name)));
    });
}
```

## API

### `Field`

```rust
impl Field {
    pub fn new(label: impl Into<String>) -> Self
    pub fn style(mut self, style: FieldStyle) -> Self
    pub fn show(self, ui: &mut Ui, add_control: impl FnOnce(&mut Ui) -> Response) -> InnerResponse<Response>
}
```

| メソッド | 説明 |
| --- | --- |
| `new` | このラベルのフィールド。ラベルはスクリーンリーダー用のコントロールの名前にもなる。 |
| `style` | 見た目。`XStyle::builder().build(ui)` がテーマの見た目を返す。渡す前にどのフィールドも変更できる。 |
| `show` | ラベルとコントロールを描く。クロージャはコントロールの `Response` を返す。 |

最小の例：

```rust
pub fn field(ui: &mut Ui, name: &mut String) {
    Field::new("Name").show(ui, |ui| ui.add(TextEdit::singleline(name)));
}
```

## スタイル

スタイルはただのデータ。`XStyle::builder()` はバリアント、サイズ、色などスタイルを決める選択肢を受け取り、それぞれに既定値がある。`build(ui)` は `egui_component::set_theme` で設定したテーマから、`Ui` のライトまたはダークに合わせてそれらを解決する。結果のフィールドはすべて公開されているので、構造体更新構文 `XStyle { width: 200.0, ..XStyle::builder().build(ui) }` でどれでも変更し、`.style()` に渡す。

### `FieldStyle`

```rust
impl FieldStyle {
    pub fn builder() -> FieldStyleBuilder
}

impl FieldStyleBuilder {
    pub fn build(self, ui: &Ui) -> FieldStyle
}
```

| メソッド | 説明 |
| --- | --- |
| `builder` | テーマのフィールド：コントロールの横にラベルの列。 |
| `build` | `set_theme` で設定したテーマから、`Ui` のライトまたはダークに合わせて選択肢を解決する。 |

| フィールド | 型 | 説明 |
| --- | --- | --- |
| `direction` | `FieldDirection` | ラベルを左に置くか上に置くか。 |
| `label_width` | `f32` | 左に置いたラベルの幅。 |
| `label_style` | `text::TextStyle` | ラベル文字のスタイル。 |
| `frame` | `Frame` | 塗り、枠線、余白、影。 |

## アクセシビリティ

- **読み上げ：** 独自のロールはありません。`<label for>` のようにラベルをコントロールに結び付けます。
- **キーボード：** ラベルは Tab で止まりません。クリックするとコントロールにフォーカスが移り、チェックボックスやスイッチなら切り替わります。
- **名前の出どころ：** ラベルの文字が中のコントロールの名前になります。

> 例の `with_state` はギャラリーの補助関数で、フレーム間で値を保持します。実際のアプリでは、その値を自分の状態に持ちます。
