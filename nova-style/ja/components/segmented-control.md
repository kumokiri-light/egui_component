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

> 例の `with_state` はギャラリーの補助関数で、フレーム間で値を保持します。実際のアプリでは、その値を自分の状態に持ちます。
