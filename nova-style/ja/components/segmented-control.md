# Segmented Control

コンパクトなグループから一つの項目を選択します。

```rust
pub fn preview(ui: &mut egui::Ui, theme: &Theme) {
    let choices = [
        (Range::Day, "Day"),
        (Range::Week, "Week"),
        (Range::Month, "Month"),
        (Range::Year, "Year"),
    ];
    // The selected block slides to the new choice.
    with_state(ui, Range::Week, |ui, range| {
        segmented_control::render(ui, range, &choices, segmented_control::Style::new(theme), Default::default());
    });
    let mut range = Range::Month;
    let disabled = segmented_control::Options::default().disabled(true);
    segmented_control::render(ui, &mut range, &choices, segmented_control::Style::new(theme), disabled);
}
```

## カラー

`Style::new_color` はテーマの任意のカラースケールを使えます。

```rust
pub fn colors(ui: &mut egui::Ui, theme: &Theme) {
    let choices = [(0, "List"), (1, "Board"), (2, "Calendar")];
    with_state(ui, 1, |ui, view: &mut i32| {
        let style = segmented_control::Style::new_color(theme, theme.colors.gray);
        segmented_control::render(ui, view, &choices, style, Default::default());
    });
    with_state(ui, 0, |ui, view: &mut i32| {
        let style = segmented_control::Style::new_color(theme, theme.colors.green);
        segmented_control::render(ui, view, &choices, style, Default::default());
    });
}
```

## アイコン

`Choice::new(value, label).icon(icon)` はテキストの前にアイコンを表示し、`Choice::icon_only(value, icon, label)` はアイコンだけの正方形を表示して、スクリーンリーダーは `label` で読み上げます。どちらもテキストの選択肢と 1 つのグループに混在でき、`(value, label)` の組もそのまま使えます。

```rust
pub fn icons(ui: &mut egui::Ui, theme: &Theme) {
    // An icon before the text, or an icon alone that screen readers name by its label.
    with_state(ui, 0, |ui, page: &mut i32| {
        let choices = [
            Choice::new(0, "Home").icon(lucide::HOUSE),
            Choice::new(1, "Profile").icon(lucide::USER),
            Choice::new(2, "Settings").icon(lucide::SETTINGS),
        ];
        segmented_control::render(ui, page, &choices, segmented_control::Style::new(theme), Default::default());
    });
    // The kinds mix in one group.
    with_state(ui, 0, |ui, view: &mut i32| {
        let choices = [
            Choice::icon_only(0, lucide::LAYOUT_GRID, "Grid"),
            Choice::icon_only(1, lucide::LIST, "List"),
            Choice::new(2, "Timeline"),
        ];
        segmented_control::render(ui, view, &choices, segmented_control::Style::new(theme), Default::default());
    });
}
```

## API

```rust
pub fn render<'a, T: Copy + PartialEq + 'a, C: Clone + Into<Choice<'a, T>>>(
    ui: &mut egui::Ui,
    value: &mut T,
    choices: &[C],
    style: Style,
    options: Options,
) -> egui::Response
```

`render` の引数：

| 引数 | 型 | 説明 |
| --- | --- | --- |
| `ui` | `&mut egui::Ui` | 描画先の `Ui`。 |
| `value` | `&mut T` | 選んだ値。ユーザーが選ぶと書き込まれる。 |
| `choices` | `&[C]` | 選択肢。`(value, label)` の組か `Choice`。 |
| `style` | `Style` | 見た目。プリセットから始める。 |
| `options` | `Options` | 見た目以外の動作。既定値は `Default::default()`。 |

最小の例：

```rust
pub fn segmented_control(ui: &mut Ui, theme: &Theme, view: &mut u8) {
    let choices = [(0, "List"), (1, "Board")];
    let style = segmented_control::Style::new(theme);
    segmented_control::render(ui, view, &choices, style, Default::default());
}
```

## Style

プリセット：`new`。フィールドはすべて公開されているので、渡す前にプリセットを変更できる。 多くは `new_color` のような `_color` 付きの版もあり、テーマのカラースケールで色を付ける。

| フィールド | 型 | 説明 |
| --- | --- | --- |
| `selected` | `button::Style` | 選んだ選択肢のスタイル。その背景がスライドするインジケーターになる。 |
| `unselected` | `button::Style` | 他の選択肢のスタイル。 |
| `track_fill` | `Color32` | 選択肢の後ろのトラックの背景。 |
| `track_stroke` | `Stroke` | トラックの枠線。 |
| `track_corner_radius` | `CornerRadius` | トラックの角丸。 |
| `track_padding` | `f32` | トラックの端と選択肢の間隔。 |
| `gap` | `f32` | 選択肢どうしの間隔。 |
| `animation` | `Option<Spring>` | インジケーターが新しい選択肢へ動く方法。`None` ならすぐに動く。 |

## Options

| フィールド | 型 | 既定値 | 説明 |
| --- | --- | --- | --- |
| `disabled` | `bool` | `false` | 入力を受け付けず、薄く描く。 |

## アクセシビリティ

- **読み上げ：** ラジオグループ。各選択肢はラジオボタンで、選ぶとチェック済みになります。
- **キーボード：** グループ全体で Tab は 1 つ、選択中の選択肢に止まります。矢印キーで移動して選び、端で循環します。
- **名前の出どころ：** 各選択肢のラベル。アイコンだけの選択肢も同じです。グループ自体には名前がないので、`field` に入れて名前を付けます。

> 例の `with_state` はギャラリーの補助関数で、フレーム間で値を保持します。実際のアプリでは、その値を自分の状態に持ちます。
