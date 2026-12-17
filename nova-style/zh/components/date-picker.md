# Date Picker

通过弹出日历选择日期或区间。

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

## 日期区间

选择值为区间时，同一个弹出框用来选择区间。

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

> 示例里的 `with_state` 是 gallery 的辅助函数，用来在帧之间保存一个值，实际应用里这个值放在你自己的状态里。
