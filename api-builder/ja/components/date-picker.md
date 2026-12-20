# Date Picker

ポップアップカレンダーで日付や期間を選択します。

```rust
pub fn preview(ui: &mut egui::Ui) {
    let today = Date::from_calendar_date(2026, Month::November, 17).unwrap();
    let initial = (Selection::Single(None), YearMonth::from_date(today));
    with_state(ui, initial, |ui, (selection, month)| {
        let picker = DatePicker::new(selection, month)
            .id_salt("date")
            .hint_text("Pick a date")
            .caption_layout(CaptionLayout::Dropdowns)
            .today(today);
        ui.add(picker);
    });
}
```

## 期間

選択値が期間のとき、同じポップアップで期間を選べます。

```rust
pub fn range(ui: &mut egui::Ui) {
    let today = Date::from_calendar_date(2026, Month::November, 17).unwrap();
    let initial = (
        Selection::Range(RangeSelection::Empty),
        YearMonth::from_date(today),
    );
    let format = |selection: &Selection| match selection {
        Selection::Range(RangeSelection::Start(start)) => format!("{start} – …"),
        Selection::Range(RangeSelection::Complete { start, end }) => format!("{start} – {end}"),
        _ => String::new(),
    };
    with_state(ui, initial, |ui, (selection, month)| {
        let mut style = DatePickerStyle::builder().build(ui);
        style.trigger.width = Some(320.0);
        let picker = DatePicker::new(selection, month)
            .id_salt("range")
            .style(style)
            .hint_text("Pick a range")
            .format_selection(&format)
            .number_of_months(2)
            .today(today);
        ui.add(picker);
    });
}
```

## API

### `DatePicker`

```rust
impl<'a> DatePicker<'a> {
    pub fn new(selection: &'a mut Selection, month: &'a mut YearMonth) -> Self
    pub fn id_salt(mut self, id_salt: impl egui::AsIdSalt) -> Self
    pub fn style(mut self, style: DatePickerStyle) -> Self
    pub fn hint_text(mut self, hint_text: impl Into<String>) -> Self
    pub fn format_selection(mut self, format_selection: &'a dyn Fn(&Selection) -> String) -> Self
    pub fn close_on_selection(mut self, close_on_selection: bool) -> Self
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
    pub fn is_open(ui: &Ui, id_salt: impl egui::AsIdSalt) -> bool
}
```

| メソッド | 説明 |
| --- | --- |
| `new` | カレンダーを開くトリガー。選んだ日付や範囲を `selection` に書き、`month` が表示中の月を持つ。 |
| `id_salt` | 同じ `Ui` のデートピッカーを区別する。 |
| `style` | 見た目。`XStyle::builder().build(ui)` がテーマの見た目を返す。渡す前にどのフィールドも変更できる。 |
| `hint_text` | 何もないときに表示する。 |
| `format_selection` | トリガーが選択に表示する文字。 |
| `close_on_selection` | 日付か範囲を選んだらポップアップを閉じる。既定でオン。 |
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
| `is_open` | `Ui` の中でこの `id_salt` のデートピッカーが開いているか。 |

### 関数

```rust
pub fn default_format(selection: &Selection) -> String
```

| 関数 | 説明 |
| --- | --- |
| `default_format` | `format_selection` がないとき、トリガーが選択に表示する文字。 |

最小の例：

```rust
pub fn date_picker(ui: &mut Ui, selection: &mut Selection, month: &mut YearMonth) {
    ui.add(
        DatePicker::new(selection, month)
            .id_salt("due")
            .hint_text("Pick a date"),
    );
}
```

## スタイル

スタイルはただのデータ。`XStyle::builder()` はバリアント、サイズ、色などスタイルを決める選択肢を受け取り、それぞれに既定値がある。`build(ui)` は `egui_component::set_theme` で設定したテーマから、`Ui` のライトまたはダークに合わせてそれらを解決する。結果のフィールドはすべて公開されているので、構造体更新構文 `XStyle { width: 200.0, ..XStyle::builder().build(ui) }` でどれでも変更し、`.style()` に渡す。

### `DatePickerStyle`

```rust
impl DatePickerStyle {
    pub fn builder() -> DatePickerStyleBuilder
}

impl DatePickerStyleBuilder {
    pub fn build(self, ui: &Ui) -> DatePickerStyle
}
```

| メソッド | 説明 |
| --- | --- |
| `builder` | テーマのデートピッカー。 |
| `build` | `set_theme` で設定したテーマから、`Ui` のライトまたはダークに合わせて選択肢を解決する。 |

| フィールド | 型 | 説明 |
| --- | --- | --- |
| `trigger` | `select::SelectStyle` | トリガー（セレクト）のスタイル。 |
| `calendar` | `calendar::CalendarStyle` | ポップアップのカレンダーのスタイル。 |

## アクセシビリティ

- **読み上げ：** トリガーは値が選んだ日付のコンボボックスで、ダイアログを開くことを伝えます。`aria-haspopup="dialog"` と同じです。ポップアップはカレンダーを入れた非モーダルのダイアログです。
- **キーボード：** Space か Enter で開き、中ではカレンダーのキーが使えます。Escape か外側のクリックで閉じ、選んだものは残ります。
- **名前の出どころ：** `Field` に入れるとフィールドのラベルが名前になります。中のカレンダーは `Calendar` と同じように日付に名前を付けます。

> 例の `with_state` はギャラリーの補助関数で、フレーム間で値を保持します。実際のアプリでは、その値を自分の状態に持ちます。
