# Date Picker

ポップアップカレンダーで日付や期間を選択します。

```rust
pub fn preview(ui: &mut egui::Ui, theme: &Theme) {
    let today = Date::from_calendar_date(2026, Month::November, 17).unwrap();
    let initial = (Selection::Single(None), State::new(YearMonth::from_date(today)));
    with_state(ui, initial, |ui, (selection, state)| {
        let options = date_picker::Options {
            placeholder: "Pick a date",
            calendar: calendar::Options {
                caption_layout: CaptionLayout::Dropdowns,
                today: Some(today),
                ..Default::default()
            },
            ..Default::default()
        };
        let id = ui.scope_id().with("date");
        date_picker::render(ui, id, selection, state, date_picker::Style::new(theme), options);
    });
}
```

## 期間

選択値が期間のとき、同じポップアップで期間を選べます。

```rust
pub fn range(ui: &mut egui::Ui, theme: &Theme) {
    let today = Date::from_calendar_date(2026, Month::November, 17).unwrap();
    let initial = (
        Selection::Range(RangeSelection::Empty),
        State::new(YearMonth::from_date(today)),
    );
    let format = |selection: &Selection| match selection {
        Selection::Range(RangeSelection::Start(start)) => format!("{start} – …"),
        Selection::Range(RangeSelection::Complete { start, end }) => format!("{start} – {end}"),
        _ => String::new(),
    };
    with_state(ui, initial, |ui, (selection, state)| {
        let mut style = date_picker::Style::new(theme);
        style.trigger.width = Some(320.0);
        let options = date_picker::Options {
            placeholder: "Pick a range",
            format_selection: Some(&format),
            calendar: calendar::Options {
                number_of_months: 2,
                today: Some(today),
                ..Default::default()
            },
            ..Default::default()
        };
        let id = ui.scope_id().with("range");
        date_picker::render(ui, id, selection, state, style, options);
    });
}
```

## API

```rust
pub fn default_format(selection: &Selection) -> String

pub fn render(
    ui: &mut Ui,
    id: Id,
    selection: &mut Selection,
    state: &mut State,
    style: Style,
    options: Options<'_>,
) -> DatePickerResponse
```

| 関数 | 説明 |
| --- | --- |
| `default_format` | `format_selection` がないときにトリガーが表示する選択の文字。 |
| `render` | トリガーとカレンダーのポップアップを描く。 |

`render` の引数：

| 引数 | 型 | 説明 |
| --- | --- | --- |
| `ui` | `&mut Ui` | 描画先の `Ui`。 |
| `id` | `Id` | フレーム間で状態を保持する。兄弟の中で一意にする。 |
| `selection` | `&mut Selection` | 選んだ日付または期間。 |
| `state` | `&mut State` | ポップアップが開いているかと、そのカレンダーの月。 |
| `style` | `Style` | 見た目。プリセットから始める。 |
| `options` | `Options<'_>` | 見た目以外の動作。既定値は `Default::default()`。 |

最小の例：

```rust
pub fn date_picker(
    ui: &mut Ui,
    theme: &Theme,
    selection: &mut calendar::Selection,
    state: &mut date_picker::State,
) {
    let id = ui.scope_id().with("due");
    let options = date_picker::Options::default().placeholder("Pick a date");
    date_picker::render(
        ui,
        id,
        selection,
        state,
        date_picker::Style::new(theme),
        options,
    );
}
```

### `State`

| フィールド | 型 | 説明 |
| --- | --- | --- |
| `open` | `bool` | ポップアップが開いているか。 |
| `calendar` | `calendar::State` | カレンダーの月。 |

### `DatePickerResponse`

| フィールド | 型 | 説明 |
| --- | --- | --- |
| `response` | `Response` | コンポーネント全体の `Response`。 |
| `selection_finished` | `bool` | このフレームで日付、または期間の両端が選ばれた。 |
| `open_changed` | `bool` | このフレームでポップアップが開いたか閉じた。 |

## Style

プリセット：`new`。フィールドはすべて公開されているので、渡す前にプリセットを変更できる。

| フィールド | 型 | 説明 |
| --- | --- | --- |
| `trigger` | `select::Style` | トリガー（select）のスタイル。 |
| `calendar` | `calendar::Style` | ポップアップ内のカレンダーのスタイル。 |

## Options

| フィールド | 型 | 既定値 | 説明 |
| --- | --- | --- | --- |
| `calendar` | `calendar::Options<'a>` | `calendar::Options::default()` | ポップアップ内のカレンダーのオプション。 |
| `placeholder` | `&'a str` | `"Select date"` | 何も入っていないときに表示する文字。 |
| `format_selection` | `Option<&'a dyn Fn(&Selection) -> String>` | `None` | トリガーが選択に対して表示する文字。 |
| `close_on_selection` | `bool` | `true` | 日付または期間を選ぶとポップアップを閉じる。 |
| `disabled` | `bool` | `false` | 入力を受け付けず、薄く描く。 |

## アクセシビリティ

- **読み上げ：** トリガーはコンボボックスで、値は選んだ日付です。ダイアログを開くことも伝えます（`aria-haspopup="dialog"` と同様）。ポップアップはカレンダーを入れた非モーダルのダイアログです。
- **キーボード：** Space か Enter で開き、中ではカレンダーのキーがそのまま使えます。Escape か外側のクリックで閉じ、選んだものは残ります。
- **名前の出どころ：** `field` に入れて、フィールドのラベルを名前にします。中の日付の名前は `calendar` と同じです。

> 例の `with_state` はギャラリーの補助関数で、フレーム間で値を保持します。実際のアプリでは、その値を自分の状態に持ちます。
