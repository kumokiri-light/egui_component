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

| 函数 | 说明 |
| --- | --- |
| `default_format` | 没有设置 `format_selection` 时，触发器显示的选中文字。 |
| `render` | 绘制触发器和日历弹出层。 |

`render` 的参数：

| 参数 | 类型 | 说明 |
| --- | --- | --- |
| `ui` | `&mut Ui` | 绘制所在的 `Ui`。 |
| `id` | `Id` | 在帧之间保存状态；在同级之间唯一。 |
| `selection` | `&mut Selection` | 选中的日期或区间。 |
| `state` | `&mut State` | 弹出层是否打开，以及其中日历的月份。 |
| `style` | `Style` | 外观；从预设开始。 |
| `options` | `Options<'_>` | 外观以外的行为；用 `Default::default()` 取默认值。 |

最小示例：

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

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `open` | `bool` | 弹出层是否打开。 |
| `calendar` | `calendar::State` | 日历的月份。 |

### `DatePickerResponse`

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `response` | `Response` | 整个组件的 `Response`。 |
| `selection_finished` | `bool` | 这一帧选完了一个日期，或区间的两端。 |
| `open_changed` | `bool` | 这一帧弹出层打开或关闭了。 |

## Style

预设：`new`。所有字段都是公开的，传入前可以修改预设。

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `trigger` | `select::Style` | 触发器（一个 select）的样式。 |
| `calendar` | `calendar::Style` | 弹出层里日历的样式。 |

## Options

| 字段 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `calendar` | `calendar::Options<'a>` | `calendar::Options::default()` | 弹出层里日历的选项。 |
| `placeholder` | `&'a str` | `"Select date"` | 没有内容时显示的文字。 |
| `format_selection` | `Option<&'a dyn Fn(&Selection) -> String>` | `None` | 触发器为选中值显示的文字。 |
| `close_on_selection` | `bool` | `true` | 选好日期或区间后关闭弹出层。 |
| `disabled` | `bool` | `false` | 不响应输入，并画成变暗的样子。 |

## 无障碍

- **读屏器读作：** 触发器是组合框，值是已选日期，并说明会打开对话框，类似 `aria-haspopup="dialog"`。弹层是非模态对话框，里面是日历。
- **键盘：** Space 或 Enter 打开；里面沿用日历的按键。Escape 或点击外面关闭，已选的保留。
- **名称来源：** 放在 `field` 里，由字段标签命名；里面的日期名称与 `calendar` 相同。

> 示例里的 `with_state` 是 gallery 的辅助函数，用来在帧之间保存一个值，实际应用里这个值放在你自己的状态里。
