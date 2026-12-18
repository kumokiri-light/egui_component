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

| Function | Description |
| --- | --- |
| `default_format` | The trigger text for a selection when `format_selection` is not set. |
| `render` | Draws the trigger and its calendar popup. |

Parameters of `render`:

| Parameter | Type | Description |
| --- | --- | --- |
| `ui` | `&mut Ui` | The `Ui` to draw in. |
| `id` | `Id` | Keeps its state between frames; unique among its siblings. |
| `selection` | `&mut Selection` | The picked date or range. |
| `state` | `&mut State` | Whether the popup is open, and its calendar's month. |
| `style` | `Style` | How it looks; start from a preset. |
| `options` | `Options<'_>` | What it does besides its look; `Default::default()` for the defaults. |

A minimal example:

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

| Field | Type | Description |
| --- | --- | --- |
| `open` | `bool` | Whether the popup is open. |
| `calendar` | `calendar::State` | The calendar's month. |

### `DatePickerResponse`

| Field | Type | Description |
| --- | --- | --- |
| `response` | `Response` | The `Response` of the whole component. |
| `selection_finished` | `bool` | A date, or both ends of a range, was picked this frame. |
| `open_changed` | `bool` | The popup opened or closed this frame. |

## Style

Presets: `new`. Every field is public, so a preset can be changed before it is passed in.

| Field | Type | Description |
| --- | --- | --- |
| `trigger` | `select::Style` | Style of the trigger, a select. |
| `calendar` | `calendar::Style` | Style of the calendar in the popup. |

## Options

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `calendar` | `calendar::Options<'a>` | `calendar::Options::default()` | Options of the calendar in the popup. |
| `placeholder` | `&'a str` | `"Select date"` | Shown while it holds nothing. |
| `format_selection` | `Option<&'a dyn Fn(&Selection) -> String>` | `None` | Text the trigger shows for a selection. |
| `close_on_selection` | `bool` | `true` | Closes the popup once a date or a range is picked. |
| `disabled` | `bool` | `false` | Ignores input and draws dimmed. |

## Accessibility

- **Read as:** The trigger is a combo box whose value is the picked date, and it says it opens a dialog, like `aria-haspopup="dialog"`. The popup is a non-modal dialog that holds a calendar.
- **Keyboard:** Space or Enter opens it; inside, the calendar's keys apply. Escape or a click outside closes it and keeps what was picked.
- **Name:** Put it in a `field` so the field's label names it; the calendar inside names its days as `calendar` does.

> `with_state` in these examples is the gallery's helper: it keeps a value between frames, as your app would keep it in its own state.
