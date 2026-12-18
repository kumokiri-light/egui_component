# Calendar

Select a date or an inclusive date range.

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

## Date range

Pick a start and an end; both days are included.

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

| Function | Description |
| --- | --- |
| `default_label` | The English text of each label, for labels an app does not translate. |
| `render` | Draws the calendar. |

Parameters of `render`:

| Parameter | Type | Description |
| --- | --- | --- |
| `ui` | `&mut Ui` | The `Ui` to draw in. |
| `id` | `Id` | Keeps its state between frames; unique among its siblings. |
| `selection` | `&mut Selection` | The picked date or range, written when the user picks. |
| `state` | `&mut State` | The month shown, kept between frames. |
| `style` | `Style` | How it looks; start from a preset. |
| `options` | `Options<'_>` | What it does besides its look; `Default::default()` for the defaults. |

A minimal example:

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

| Field | Type | Description |
| --- | --- | --- |
| `visible_month` | `YearMonth` | The month shown. |

### `CalendarResponse`

| Field | Type | Description |
| --- | --- | --- |
| `response` | `Response` | The `Response` of the whole component. |
| `selection_finished` | `bool` | A date, or both ends of a range, was picked this frame. |
| `month_changed` | `bool` | The visible month changed this frame. |

## Style

Presets: `new`. Every field is public, so a preset can be changed before it is passed in.

| Field | Type | Description |
| --- | --- | --- |
| `theme` | `Theme` | The theme its dropdowns and buttons use. |
| `month_select_width` | `f32` | Width of the month dropdown. |
| `year_select_width` | `f32` | Width of the year dropdown. |
| `day_size` | `f32` | Smallest size of a day cell. |
| `row_gap` | `f32` | Space between weeks. |
| `month_gap` | `f32` | Space between months shown side by side. |
| `header_gap` | `f32` | Space between the header's controls. |
| `padding` | `i8` | Space around the calendar. |
| `text_size` | `f32` | Text size. |
| `corner_radius` | `egui::CornerRadius` | Corner rounding. |
| `background` | `Color32` | Background. |
| `text_color` | `Color32` | Color of the days. |
| `muted_text_color` | `Color32` | Color of the weekday names. |
| `outside_text_color` | `Color32` | Color of days in the months before and after. |
| `disabled_text_color` | `Color32` | Color of days that cannot be picked. |
| `hover_bg` | `Color32` | Day background under the pointer. |
| `selected_bg` | `Color32` | Background of a picked day. |
| `selected_text_color` | `Color32` | Text color of a picked day. |
| `range_bg` | `Color32` | Background of the days inside a range. |
| `today_stroke` | `Stroke` | Border around today. |
| `border_stroke` | `Stroke` | Border around the calendar. |
| `focus_ring` | `FocusRing` | The ring drawn while it has keyboard focus. |

## Options

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `first_weekday` | `Weekday` | `Weekday::Sunday` | The day each week starts on. |
| `number_of_months` | `usize` | `1` | Months shown side by side, from 1 to 12. |
| `fixed_weeks` | `bool` | `false` | Always shows six weeks. |
| `show_outside_days` | `bool` | `true` | Shows the days of the months before and after. |
| `caption_layout` | `CaptionLayout` | `CaptionLayout::Label` | A plain month label, or dropdowns to pick the month and year. |
| `caption_order` | `CaptionOrder` | `CaptionOrder::MonthYear` | Whether the month or the year comes first. |
| `year_range` | `Option<std::ops::RangeInclusive<i32>>` | `None` | Years in the dropdown; `None` is 100 years either side of the one shown. |
| `min_date` | `Option<Date>` | `None` | Earliest date that can be picked. |
| `max_date` | `Option<Date>` | `None` | Latest date that can be picked. |
| `is_date_disabled` | `Option<&'a dyn Fn(Date) -> bool>` | `None` | Returns `true` for dates that cannot be picked. |
| `today` | `Option<Date>` | `None` | Date marked as today; `None` uses the system date. |
| `labels` | `Option<&'a dyn Fn(Label) -> String>` | `None` | Text for the buttons and screen readers, for another language. |
| `disabled` | `bool` | `false` | Ignores input and draws dimmed. |

## Accessibility

- **Read as:** Each day is a button, marked selected when picked and current when it is today, like `aria-selected` and `aria-current="date"`. The month arrows and the month and year pickers are buttons too.
- **Keyboard:** Tab reaches the focused day. The arrow keys move a day or a week, Home and End go to the ends of the week, Page Up and Page Down change the month, and Space or Enter picks the day.
- **Name:** A day is read as its full date. The arrows and pickers have English names; `labels` translates them along with the rest.

> `with_state` in these examples is the gallery's helper: it keeps a value between frames, as your app would keep it in its own state.
