# Calendar

选择日期或包含起止日期的区间。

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

## 日期区间

选择起止日期，两端都包含在内。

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

> 示例里的 `with_state` 是 gallery 的辅助函数，用来在帧之间保存一个值，实际应用里这个值放在你自己的状态里。
