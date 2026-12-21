# Calendar

日付または開始日・終了日を含む期間を選択します。

```rust
pub fn preview(ui: &mut egui::Ui) {
    let today = Date::from_calendar_date(2026, Month::November, 17).unwrap();
    let initial = (Selection::Single(Some(today)), YearMonth::from_date(today));
    with_state(ui, initial, |ui, (selection, month)| {
        let calendar = Calendar::new(selection, month)
            .caption_layout(CaptionLayout::Dropdowns)
            .fixed_weeks(true)
            .today(today);
        ui.add(calendar);
    });
}
```

## 期間

開始日と終了日を選びます。両端の日も含まれます。

```rust
pub fn range(ui: &mut egui::Ui) {
    let today = Date::from_calendar_date(2026, Month::November, 17).unwrap();
    let initial = (
        Selection::Range(RangeSelection::Empty),
        YearMonth::from_date(today),
    );
    // Two months side by side, with weekends disabled.
    let weekend = |d: Date| matches!(d.weekday(), Weekday::Saturday | Weekday::Sunday);
    with_state(ui, initial, |ui, (selection, month)| {
        let calendar = Calendar::new(selection, month)
            .number_of_months(2)
            .is_date_disabled(&weekend)
            .today(today);
        ui.add(calendar);
    });
}
```

## API

### `Calendar`

```rust
impl<'a> Calendar<'a> {
    pub fn new(selection: &'a mut Selection, month: &'a mut YearMonth) -> Self
    pub fn id_salt(mut self, id_salt: impl egui::AsIdSalt) -> Self
    pub fn style(mut self, style: CalendarStyle) -> Self
    pub fn first_weekday(mut self, first_weekday: egui_component::components::calendar::Weekday) -> Self
    pub fn number_of_months(mut self, number_of_months: usize) -> Self
    pub fn fixed_weeks(mut self, fixed_weeks: bool) -> Self
    pub fn show_outside_days(mut self, show_outside_days: bool) -> Self
    pub fn caption_layout(mut self, caption_layout: egui_component::components::calendar::CaptionLayout) -> Self
    pub fn caption_order(mut self, caption_order: egui_component::components::calendar::CaptionOrder) -> Self
    pub fn year_range(mut self, year_range: std::ops::RangeInclusive<i32>) -> Self
    pub fn min_date(mut self, min_date: egui_component::components::calendar::Date) -> Self
    pub fn max_date(mut self, max_date: egui_component::components::calendar::Date) -> Self
    pub fn is_date_disabled(mut self, is_date_disabled: &'a dyn Fn(egui_component::components::calendar::Date) -> bool) -> Self
    pub fn today(mut self, today: egui_component::components::calendar::Date) -> Self
    pub fn labels(mut self, labels: &'a dyn Fn(egui_component::components::calendar::Label) -> String) -> Self
}
```

| メソッド | 説明 |
| --- | --- |
| `new` | 選んだ日付や範囲を `selection` に書き、表示中の月を `month` に持つカレンダー。 |
| `id_salt` | 同じ `Ui` のカレンダーを区別する。 |
| `style` | 見た目。`XStyle::builder().build(ui)` がテーマの見た目を返す。渡す前にどのフィールドも変更できる。 |
| `first_weekday` | 週の始まりの曜日。既定は日曜日。 |
| `number_of_months` | 横に並べる月数。1〜12。 |
| `fixed_weeks` | 常に 6 週を表示し、高さを変えない。 |
| `show_outside_days` | 前後の月の日付を表示する。既定でオン。 |
| `caption_layout` | 月のラベルだけか、月と年を選ぶドロップダウンか。 |
| `caption_order` | 月と年のドロップダウンのどちらを先にするか。 |
| `year_range` | 年のドロップダウンに出す年。既定は表示中の年の前後 100 年。 |
| `min_date` | 選べる最も早い日付。 |
| `max_date` | 選べる最も遅い日付。 |
| `is_date_disabled` | 選べない日付に `true` を返す。 |
| `today` | 今日として示す日付。指定しなければ示さない。 |
| `labels` | ボタンとスクリーンリーダー用の文字。他の言語向け。英語は `default_label` が返す。 |

### 関数

```rust
pub fn default_label(label: Label) -> String
```

| 関数 | 説明 |
| --- | --- |
| `default_label` | 各ラベルの英語の文字。アプリが翻訳しないラベル用。 |

最小の例：

```rust
pub fn calendar(ui: &mut Ui, selection: &mut Selection, month: &mut YearMonth) {
    ui.add(Calendar::new(selection, month));
}
```

## スタイル

スタイルはただのデータ。`XStyle::builder()` はバリアント、サイズ、色などスタイルを決める選択肢を受け取り、それぞれに既定値がある。`build(ui)` は `egui_component::set_theme` で設定したテーマから、`Ui` のライトまたはダークに合わせてそれらを解決する。結果のフィールドはすべて公開されているので、構造体更新構文 `XStyle { width: 200.0, ..XStyle::builder().build(ui) }` でどれでも変更し、`.style()` に渡す。

### `CalendarStyle`

```rust
impl CalendarStyle {
    pub fn builder() -> CalendarStyleBuilder
}

impl CalendarStyleBuilder {
    pub fn font_family(mut self, font_family: impl Into<std::borrow::Cow<'static, str>>) -> Self
    pub fn build(self, ui: &Ui) -> CalendarStyle
}
```

| メソッド | 説明 |
| --- | --- |
| `builder` | テーマの見た目。選ぶものはない。 |
| `font_family` | 描くフォント。名前は `font::set_default` と同じ。設定しなければ既定のフォント。 |
| `build` | `set_theme` で設定したテーマから、`Ui` のライトまたはダークに合わせて選択肢を解決する。 |

| フィールド | 型 | 説明 |
| --- | --- | --- |
| `month_select_width` | `f32` | 月のドロップダウンの幅。 |
| `year_select_width` | `f32` | 年のドロップダウンの幅。 |
| `caption_select` | `select::SelectStyle` | 月と年のドロップダウンのスタイル。 |
| `caption_text` | `text::TextStyle` | 月のラベルのスタイル。 |
| `nav_button` | `icon_button::IconButtonStyle` | 前月と翌月のボタンのスタイル。 |
| `day_size` | `f32` | 日付のセルの最小サイズ。 |
| `row_spacing` | `f32` | 週と週の間隔。 |
| `month_spacing` | `f32` | 横に並べた月の間隔。 |
| `header_spacing` | `f32` | ヘッダーのコントロールの間隔。 |
| `inner_margin` | `egui::Margin` | カレンダーの周りの余白。 |
| `font` | `Font` | 文字のフォント：`family`（`font::set_default` と同じフォント名。`None` は既定のフォント）、`size`、`weight`。 |
| `corner_radius` | `egui::CornerRadius` | 角丸。 |
| `fill` | `Color32` | 背景。 |
| `text_color` | `Color32` | 日付の色。 |
| `muted_text_color` | `Color32` | 曜日名の色。 |
| `outside_text_color` | `Color32` | 前後の月の日付の色。 |
| `disabled_text_color` | `Color32` | 選べない日付の色。 |
| `hover_fill` | `Color32` | ポインターが乗った日付の背景。 |
| `selected_fill` | `Color32` | 選んだ日付の背景。 |
| `selected_text_color` | `Color32` | 選んだ日付の文字色。 |
| `range_fill` | `Color32` | 範囲内の日付の背景。 |
| `today_stroke` | `Stroke` | 今日の枠線。 |
| `stroke` | `Stroke` | カレンダーの枠線。 |
| `focus_ring` | `FocusRing` | キーボードフォーカスがあるときに描くリング。 |

## アクセシビリティ

- **読み上げ：** 各日付はボタンで、選ぶと選択済み、今日なら現在と示されます。`aria-selected` と `aria-current="date"` と同じです。月の矢印と月・年の選択もボタンです。
- **キーボード：** Tab でフォーカス中の日付に止まります。矢印キーで 1 日か 1 週移動し、Home と End で週の端へ、Page Up と Page Down で月を変え、Space か Enter でその日を選びます。
- **名前の出どころ：** 日付は完全な日付として読まれます。矢印と選択の名前は英語で、`labels` がほかの文字と一緒に翻訳します。

> 例の `with_state` はギャラリーの補助関数で、フレーム間で値を保持します。実際のアプリでは、その値を自分の状態に持ちます。
