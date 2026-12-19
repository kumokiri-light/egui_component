# Segmented Control

コンパクトなグループから一つの項目を選択します。

```rust
pub fn preview(ui: &mut egui::Ui) {
    let choices = [
        (Range::Day, "Day"),
        (Range::Week, "Week"),
        (Range::Month, "Month"),
        (Range::Year, "Year"),
    ];
    // The selected block slides to the new choice.
    with_state(ui, Range::Week, |ui, range| {
        ui.add(SegmentedControl::new(range, choices));
    });
    let mut range = Range::Month;
    ui.add_enabled(false, SegmentedControl::new(&mut range, choices));
}
```

## カラー

`SegmentedControlStyle::from_theme(ui, Some(colors.green))` はテーマの任意のカラースケールを使えます。その `selected` と `unselected` フィールドはまるごとの `ButtonStyle` で、選択肢のそれぞれの状態での見た目です。

```rust
pub fn colors(ui: &mut egui::Ui) {
    let colors = egui_component::theme::current(ui).colors;
    let choices = [(0, "List"), (1, "Board"), (2, "Calendar")];
    with_state(ui, 1, |ui, view: &mut i32| {
        let style = SegmentedControlStyle::from_theme(ui, Some(colors.gray));
        ui.add(SegmentedControl::new(view, choices).style(style));
    });
    with_state(ui, 0, |ui, view: &mut i32| {
        let style = SegmentedControlStyle::from_theme(ui, Some(colors.green));
        ui.add(SegmentedControl::new(view, choices).style(style));
    });
}
```

## アイコン

`Choice::new(value, label).icon(icon)` はテキストの前にアイコンを表示し、`Choice::icon_only(value, icon, label)` はアイコンだけの正方形を表示して、スクリーンリーダーは `label` で読み上げます。どちらもテキストの選択肢と 1 つのグループに混在でき、`(value, label)` の組もそのまま使えます。

```rust
pub fn icons(ui: &mut egui::Ui) {
    // An icon before the text, or an icon alone that screen readers name by its label.
    with_state(ui, 0, |ui, page: &mut i32| {
        let choices = [
            Choice::new(0, "Home").icon(lucide::HOUSE),
            Choice::new(1, "Profile").icon(lucide::USER),
            Choice::new(2, "Settings").icon(lucide::SETTINGS),
        ];
        ui.add(SegmentedControl::new(page, choices));
    });
    // The kinds mix in one group.
    with_state(ui, 0, |ui, view: &mut i32| {
        let choices = [
            Choice::icon_only(0, lucide::LAYOUT_GRID, "Grid"),
            Choice::icon_only(1, lucide::LIST, "List"),
            Choice::new(2, "Timeline"),
        ];
        ui.add(SegmentedControl::new(view, choices));
    });
}
```

## API

### `Choice`

```rust
impl<'a, T> Choice<'a, T> {
    pub fn new(value: T, label: impl Into<String>) -> Self
    pub fn icon_only(value: T, icon: impl Into<egui::ImageSource<'a>>, label: impl Into<String>) -> Self
    pub fn icon(mut self, icon: impl Into<egui::ImageSource<'a>>) -> Self
}
```

| メソッド | 説明 |
| --- | --- |
| `new` | このラベルを表示する選択肢。 |
| `icon_only` | アイコンだけを表示する正方形の選択肢。ラベルはスクリーンリーダー用の名前になる。 |
| `icon` | ラベルの前にアイコンを表示する。`icon_only` の選択肢ではアイコンを置き換える。 |

### `SegmentedControl`

```rust
impl<'a, T: Copy + PartialEq> SegmentedControl<'a, T> {
    pub fn new<C: Into<Choice<'a, T>>>(value: &'a mut T, choices: impl IntoIterator<Item = C>) -> Self
    pub fn style(mut self, style: SegmentedControlStyle) -> Self
}
```

| メソッド | 説明 |
| --- | --- |
| `new` | ユーザーが選ぶと選んだ値を書き込む。選択肢は `(値, ラベル)` の組か `Choice`。 |
| `style` | 見た目。`from_theme` がテーマの見た目を返す。渡す前にどのフィールドも変更できる。 |

最小の例：

```rust
pub fn segmented_control(ui: &mut Ui, view: &mut u8) {
    ui.add(SegmentedControl::new(view, [(0, "List"), (1, "Board")]));
}
```

## スタイル

スタイルはただのデータ。`from_theme` は `egui_component::set_theme` で設定したテーマから、`Ui` のライトまたはダークに合わせて作る。フィールドはすべて公開されているので、構造体更新構文 `XStyle { width: 200.0, ..XStyle::from_theme(ui, ..) }` でどれでも変更し、`.style()` に渡す。

### `SegmentedControlStyle`

```rust
impl SegmentedControlStyle {
    pub fn from_theme(ui: &Ui, color: Option<Color>) -> Self
}
```

| メソッド | 説明 |
| --- | --- |
| `from_theme` | 淡いトラックの上に選択肢を並べ、選んだものを色のピルに載せる。既定はプライマリ色。 |

| フィールド | 型 | 説明 |
| --- | --- | --- |
| `selected` | `ButtonStyle` | 選んだ選択肢のスタイル。その背景が滑るインジケーターになる。 |
| `unselected` | `ButtonStyle` | ほかの選択肢のスタイル。 |
| `track_fill` | `Color32` | 選択肢の後ろのトラックの背景。 |
| `track_stroke` | `Stroke` | トラックの枠線。 |
| `track_corner_radius` | `CornerRadius` | トラックの角丸。 |
| `track_padding` | `f32` | トラックの縁と選択肢の間の余白。 |
| `gap` | `f32` | 選択肢どうしの間隔。 |
| `animation` | `Option<Spring>` | インジケーターが新しい選択肢へ滑る様子。`None` ならすぐ移る。 |

## アクセシビリティ

- **読み上げ：** ラジオグループ。各選択肢はラジオボタンで、選ばれるとチェックされます。
- **キーボード：** グループ全体で一つの Tab の停止位置で、選ばれた選択肢に止まります。矢印キーで移動して選び、端で折り返します。
- **名前の出どころ：** 各選択肢のラベル。アイコンだけの選択肢も同じです。グループ自体には名前がないので、名前を付けるには `Field` に入れます。

> 例の `with_state` はギャラリーの補助関数で、フレーム間で値を保持します。実際のアプリでは、その値を自分の状態に持ちます。
