# Date Picker

Choose a date or range in a calendar popup.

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

## Date range

The same popup picks a range when the selection is a range.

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

| Method | Description |
| --- | --- |
| `new` | A trigger that opens a calendar; the picked date or range goes into `selection`, and `month` keeps the month shown. |
| `id_salt` | Tells date pickers in the same `Ui` apart. |
| `style` | How it looks. `XStyle::builder().build(ui)` gives the theme's look; change any field before passing it in. |
| `hint_text` | Shown while it holds nothing. |
| `format_selection` | Text the trigger shows for a selection. |
| `close_on_selection` | Closes the popup once a date or a range is picked; on by default. |
| `first_weekday` | The day each week starts on; Sunday by default. |
| `number_of_months` | Months shown side by side, from 1 to 12. |
| `fixed_weeks` | Always shows six weeks, so the height never changes. |
| `show_outside_days` | Shows the days of the months before and after; on by default. |
| `caption_layout` | A plain month label, or dropdowns to pick the month and year. |
| `caption_order` | Whether the month or the year dropdown comes first. |
| `year_range` | Years in the year dropdown; 100 years either side of the one shown by default. |
| `min_date` | Earliest date that can be picked. |
| `max_date` | Latest date that can be picked. |
| `is_date_disabled` | Returns `true` for dates that cannot be picked. |
| `today` | Date marked as today; none is marked without it. |
| `labels` | Text for the buttons and screen readers, for another language; `default_label` gives the English. |
| `is_open` | Whether the date picker with this `id_salt` in the `Ui` is open. |

### Functions

```rust
pub fn default_format(selection: &Selection) -> String
```

| Function | Description |
| --- | --- |
| `default_format` | The trigger text for a selection when `format_selection` is not set. |

A minimal example:

```rust
pub fn date_picker(ui: &mut Ui, selection: &mut Selection, month: &mut YearMonth) {
    ui.add(
        DatePicker::new(selection, month)
            .id_salt("due")
            .hint_text("Pick a date"),
    );
}
```

## Style

A style is plain data. `XStyle::builder()` takes the choices a style is made from, such as a variant, a size and a color, each with a default, and `build(ui)` resolves them against the theme set with `egui_component::set_theme`, light or dark as the `Ui` is. Every field of the result is public, so change any with struct update syntax, `XStyle { width: 200.0, ..XStyle::builder().build(ui) }`, and pass it to `.style()`.

### `DatePickerStyle`

```rust
impl DatePickerStyle {
    pub fn builder() -> DatePickerStyleBuilder
}

impl DatePickerStyleBuilder {
    pub fn build(self, ui: &Ui) -> DatePickerStyle
}
```

| Method | Description |
| --- | --- |
| `builder` | The theme's date picker. |
| `build` | Resolves the choices against the theme set with `set_theme`, for the `Ui`'s light or dark mode. |

| Field | Type | Description |
| --- | --- | --- |
| `trigger` | `select::SelectStyle` | Style of the trigger, a select. |
| `calendar` | `calendar::CalendarStyle` | Style of the calendar in the popup. |

## Accessibility

- **Read as:** The trigger is a combo box whose value is the picked date, and it says it opens a dialog, like `aria-haspopup="dialog"`. The popup is a non-modal dialog that holds a calendar.
- **Keyboard:** Space or Enter opens it; inside, the calendar's keys apply. Escape or a click outside closes it and keeps what was picked.
- **Name:** Put it in a `Field` so the field's label names it; the calendar inside names its days as `Calendar` does.

> `with_state` in these examples is the gallery's helper: it keeps a value between frames, as your app would keep it in its own state.
