# Calendar

日付または開始日・終了日を含む期間を選択します。

```rust
pub fn preview(ui: &mut egui::Ui, theme: &Theme) {
    let today = Date::from_calendar_date(2026, Month::November, 17).unwrap();
    let initial = (Selection::Single(Some(today)), State::new(YearMonth::from_date(today)));
    with_state(ui, initial, |ui, (selection, state)| {
        let options = calendar::Options {
            caption_layout: CaptionLayout::Dropdowns,
            fixed_weeks: true,
            today: Some(today),
            ..Default::default()
        };
        let id = ui.scope_id().with("calendar");
        calendar::render(ui, id, selection, state, calendar::Style::new(theme), options);
    });
}
```

## 期間

開始日と終了日を選びます。両端の日も含まれます。

```rust
pub fn range(ui: &mut egui::Ui, theme: &Theme) {
    let today = Date::from_calendar_date(2026, Month::November, 17).unwrap();
    let initial = (
        Selection::Range(RangeSelection::Empty),
        State::new(YearMonth::from_date(today)),
    );
    // Two months side by side, with weekends disabled.
    let weekend = |d: Date| matches!(d.weekday(), Weekday::Saturday | Weekday::Sunday);
    with_state(ui, initial, |ui, (selection, state)| {
        let options = calendar::Options {
            number_of_months: 2,
            is_date_disabled: Some(&weekend),
            today: Some(today),
            ..Default::default()
        };
        let id = ui.scope_id().with("range");
        calendar::render(ui, id, selection, state, calendar::Style::new(theme), options);
    });
}
```

## API

```rust
pub fn default_label(label: Label) -> String

pub fn render(
    ui: &mut Ui,
    id: Id,
    selection: &mut Selection,
    state: &mut State,
    style: Style,
    options: Options<'_>,
) -> CalendarResponse
```

| 関数 | 説明 |
| --- | --- |
| `default_label` | 各ラベルの英語の文字。アプリが翻訳しないラベルに使う。 |
| `render` | カレンダーを描く。 |

`render` の引数：

| 引数 | 型 | 説明 |
| --- | --- | --- |
| `ui` | `&mut Ui` | 描画先の `Ui`。 |
| `id` | `Id` | フレーム間で状態を保持する。兄弟の中で一意にする。 |
| `selection` | `&mut Selection` | 選んだ日付または期間。ユーザーが選ぶと書き込まれる。 |
| `state` | `&mut State` | 表示中の月。フレーム間で保持する。 |
| `style` | `Style` | 見た目。プリセットから始める。 |
| `options` | `Options<'_>` | 見た目以外の動作。既定値は `Default::default()`。 |

最小の例：

```rust
pub fn calendar(
    ui: &mut Ui,
    theme: &Theme,
    selection: &mut calendar::Selection,
    state: &mut calendar::State,
) {
    let id = ui.scope_id().with("calendar");
    let style = calendar::Style::new(theme);
    calendar::render(
        ui,
        id,
        selection,
        state,
        style,
        calendar::Options::default(),
    );
}
```

### `State`

| フィールド | 型 | 説明 |
| --- | --- | --- |
| `visible_month` | `YearMonth` | 表示中の月。 |

### `CalendarResponse`

| フィールド | 型 | 説明 |
| --- | --- | --- |
| `response` | `Response` | コンポーネント全体の `Response`。 |
| `selection_finished` | `bool` | このフレームで日付、または期間の両端が選ばれた。 |
| `month_changed` | `bool` | このフレームで表示中の月が変わった。 |

## Style

プリセット：`new`。フィールドはすべて公開されているので、渡す前にプリセットを変更できる。

| フィールド | 型 | 説明 |
| --- | --- | --- |
| `theme` | `Theme` | ドロップダウンとボタンが使うテーマ。 |
| `month_select_width` | `f32` | 月のドロップダウンの幅。 |
| `year_select_width` | `f32` | 年のドロップダウンの幅。 |
| `day_size` | `f32` | 日のセルの最小サイズ。 |
| `row_gap` | `f32` | 週と週の間隔。 |
| `month_gap` | `f32` | 横に並べた月の間隔。 |
| `header_gap` | `f32` | ヘッダーのコントロールの間隔。 |
| `padding` | `i8` | カレンダーの周りの余白。 |
| `text_size` | `f32` | 文字サイズ。 |
| `corner_radius` | `egui::CornerRadius` | 角丸。 |
| `background` | `Color32` | 背景。 |
| `text_color` | `Color32` | 日の色。 |
| `muted_text_color` | `Color32` | 曜日名の色。 |
| `outside_text_color` | `Color32` | 前後の月の日の色。 |
| `disabled_text_color` | `Color32` | 選べない日の色。 |
| `hover_bg` | `Color32` | ポインターが乗った日の背景。 |
| `selected_bg` | `Color32` | 選んだ日の背景。 |
| `selected_text_color` | `Color32` | 選んだ日の文字色。 |
| `range_bg` | `Color32` | 期間内の日の背景。 |
| `today_stroke` | `Stroke` | 今日の枠線。 |
| `border_stroke` | `Stroke` | カレンダーの枠線。 |
| `focus_ring` | `FocusRing` | キーボードフォーカス中に描くリング。 |

## Options

| フィールド | 型 | 既定値 | 説明 |
| --- | --- | --- | --- |
| `first_weekday` | `Weekday` | `Weekday::Sunday` | 週の始まりの曜日。 |
| `number_of_months` | `usize` | `1` | 横に並べる月の数。1〜12。 |
| `fixed_weeks` | `bool` | `false` | 常に 6 週を表示する。 |
| `show_outside_days` | `bool` | `true` | 前後の月の日も表示する。 |
| `caption_layout` | `CaptionLayout` | `CaptionLayout::Label` | 見出しを月の文字にするか、月と年を選ぶドロップダウンにするか。 |
| `caption_order` | `CaptionOrder` | `CaptionOrder::MonthYear` | 月と年のどちらを先にするか。 |
| `year_range` | `Option<std::ops::RangeInclusive<i32>>` | `None` | ドロップダウンの年。`None` なら表示中の年の前後 100 年。 |
| `min_date` | `Option<Date>` | `None` | 選べる最も早い日付。 |
| `max_date` | `Option<Date>` | `None` | 選べる最も遅い日付。 |
| `is_date_disabled` | `Option<&'a dyn Fn(Date) -> bool>` | `None` | 選べない日付に `true` を返す。 |
| `today` | `Option<Date>` | `None` | 今日として示す日付。`None` ならシステムの日付。 |
| `labels` | `Option<&'a dyn Fn(Label) -> String>` | `None` | ボタンとスクリーンリーダー用の文字。他の言語に使う。 |
| `disabled` | `bool` | `false` | 入力を受け付けず、薄く描く。 |

## アクセシビリティ

- **読み上げ：** 各日はボタンで、選ぶと選択済み、今日は現在の日付として示されます（`aria-selected` と `aria-current="date"` と同様）。月を切り替える矢印と年月の選択もボタンです。
- **キーボード：** Tab でフォーカス中の日に止まります。矢印キーで 1 日か 1 週間動き、Home と End で週の端へ、Page Up と Page Down で月を変え、Space か Enter でその日を選びます。
- **名前の出どころ：** 各日は完全な日付として読まれます。矢印と年月の選択は英語の名前で、`labels` がほかの文字と一緒に翻訳します。

> 例の `with_state` はギャラリーの補助関数で、フレーム間で値を保持します。実際のアプリでは、その値を自分の状態に持ちます。
