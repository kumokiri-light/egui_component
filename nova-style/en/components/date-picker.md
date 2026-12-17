# Date Picker

Choose a date or range in a calendar popup.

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

## Date range

The same popup picks a range when the selection is a range.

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

> `with_state` in these examples is the gallery's helper: it keeps a value between frames, as your app would keep it in its own state.
