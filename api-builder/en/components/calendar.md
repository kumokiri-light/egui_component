# Calendar

Select a date or an inclusive date range.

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

## Date range

Pick a start and an end; both days are included.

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

| Method | Description |
| --- | --- |
| `new` | A calendar that writes the picked date or range into `selection` and keeps the month shown in `month`. |
| `id_salt` | Tells calendars in the same `Ui` apart. |
| `style` | How it looks. `XStyle::builder().build(ui)` gives the theme's look; change any field before passing it in. |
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

### Functions

```rust
pub fn default_label(label: Label) -> String
```

| Function | Description |
| --- | --- |
| `default_label` | The English text of each label, for labels an app does not translate. |

A minimal example:

```rust
pub fn calendar(ui: &mut Ui, selection: &mut Selection, month: &mut YearMonth) {
    ui.add(Calendar::new(selection, month));
}
```

## Style

A style is plain data. `XStyle::builder()` takes the choices a style is made from, such as a variant, a size and a color, each with a default, and `build(ui)` resolves them against the theme set with `egui_component::set_theme`, light or dark as the `Ui` is. Every field of the result is public, so change any with struct update syntax, `XStyle { width: 200.0, ..XStyle::builder().build(ui) }`, and pass it to `.style()`.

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

| Method | Description |
| --- | --- |
| `builder` | The theme's look, with no choices to make. |
| `font_family` | The font to draw with, as `font::set_default` names one; the default fonts unless set. |
| `build` | Resolves the choices against the theme set with `set_theme`, for the `Ui`'s light or dark mode. |

| Field | Type | Description |
| --- | --- | --- |
| `month_select_width` | `f32` | Width of the month dropdown. |
| `year_select_width` | `f32` | Width of the year dropdown. |
| `caption_select` | `select::SelectStyle` | Style of the month and year dropdowns. |
| `caption_text` | `text::TextStyle` | Style of the month label. |
| `nav_button` | `icon_button::IconButtonStyle` | Style of the previous and next month buttons. |
| `day_size` | `f32` | Smallest size of a day cell. |
| `row_spacing` | `f32` | Space between weeks. |
| `month_spacing` | `f32` | Space between months shown side by side. |
| `header_spacing` | `f32` | Space between the header's controls. |
| `inner_margin` | `egui::Margin` | Space around the calendar. |
| `font` | `Font` | The text's font: `family` (a font name as `font::set_default` takes, `None` for the default fonts), `size` and `weight`. |
| `corner_radius` | `egui::CornerRadius` | Corner rounding. |
| `fill` | `Color32` | Background. |
| `text_color` | `Color32` | Color of the days. |
| `muted_text_color` | `Color32` | Color of the weekday names. |
| `outside_text_color` | `Color32` | Color of days in the months before and after. |
| `disabled_text_color` | `Color32` | Color of days that cannot be picked. |
| `hover_fill` | `Color32` | Day background under the pointer. |
| `selected_fill` | `Color32` | Background of a picked day. |
| `selected_text_color` | `Color32` | Text color of a picked day. |
| `range_fill` | `Color32` | Background of the days inside a range. |
| `today_stroke` | `Stroke` | Border around today. |
| `stroke` | `Stroke` | Border around the calendar. |
| `focus_ring` | `FocusRing` | The ring drawn while it has keyboard focus. |

## Accessibility

- **Read as:** Each day is a button, marked selected when picked and current when it is today, like `aria-selected` and `aria-current="date"`. The month arrows and the month and year pickers are buttons too.
- **Keyboard:** Tab reaches the focused day. The arrow keys move a day or a week, Home and End go to the ends of the week, Page Up and Page Down change the month, and Space or Enter picks the day.
- **Name:** A day is read as its full date. The arrows and pickers have English names; `labels` translates them along with the rest.

> `with_state` in these examples is the gallery's helper: it keeps a value between frames, as your app would keep it in its own state.
