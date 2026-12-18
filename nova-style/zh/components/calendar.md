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

| 函数 | 说明 |
| --- | --- |
| `default_label` | 每个标签的英文文字，用于应用没有翻译的标签。 |
| `render` | 绘制日历。 |

`render` 的参数：

| 参数 | 类型 | 说明 |
| --- | --- | --- |
| `ui` | `&mut Ui` | 绘制所在的 `Ui`。 |
| `id` | `Id` | 在帧之间保存状态；在同级之间唯一。 |
| `selection` | `&mut Selection` | 选中的日期或区间，用户选择时写入。 |
| `state` | `&mut State` | 显示的月份，在帧之间保存。 |
| `style` | `Style` | 外观；从预设开始。 |
| `options` | `Options<'_>` | 外观以外的行为；用 `Default::default()` 取默认值。 |

最小示例：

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

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `visible_month` | `YearMonth` | 显示的月份。 |

### `CalendarResponse`

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `response` | `Response` | 整个组件的 `Response`。 |
| `selection_finished` | `bool` | 这一帧选完了一个日期，或区间的两端。 |
| `month_changed` | `bool` | 这一帧显示的月份变了。 |

## Style

预设：`new`。所有字段都是公开的，传入前可以修改预设。

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `theme` | `Theme` | 下拉框和按钮使用的主题。 |
| `month_select_width` | `f32` | 月份下拉框的宽度。 |
| `year_select_width` | `f32` | 年份下拉框的宽度。 |
| `day_size` | `f32` | 日期格子的最小尺寸。 |
| `row_gap` | `f32` | 周与周之间的间距。 |
| `month_gap` | `f32` | 并排的月份之间的间距。 |
| `header_gap` | `f32` | 标题栏控件之间的间距。 |
| `padding` | `i8` | 日历四周的留白。 |
| `text_size` | `f32` | 文字大小。 |
| `corner_radius` | `egui::CornerRadius` | 圆角。 |
| `background` | `Color32` | 背景。 |
| `text_color` | `Color32` | 日期的颜色。 |
| `muted_text_color` | `Color32` | 星期名称的颜色。 |
| `outside_text_color` | `Color32` | 前后月份日期的颜色。 |
| `disabled_text_color` | `Color32` | 不能选的日期的颜色。 |
| `hover_bg` | `Color32` | 指针悬停时日期的背景。 |
| `selected_bg` | `Color32` | 选中日期的背景。 |
| `selected_text_color` | `Color32` | 选中日期的文字颜色。 |
| `range_bg` | `Color32` | 区间内日期的背景。 |
| `today_stroke` | `Stroke` | 今天的边框。 |
| `border_stroke` | `Stroke` | 日历的边框。 |
| `focus_ring` | `FocusRing` | 获得键盘焦点时画的焦点环。 |

## Options

| 字段 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `first_weekday` | `Weekday` | `Weekday::Sunday` | 每周从哪天开始。 |
| `number_of_months` | `usize` | `1` | 并排显示的月数，1 到 12。 |
| `fixed_weeks` | `bool` | `false` | 总是显示六周。 |
| `show_outside_days` | `bool` | `true` | 显示前后月份的日期。 |
| `caption_layout` | `CaptionLayout` | `CaptionLayout::Label` | 标题是普通的月份文字，还是选择月份和年份的下拉框。 |
| `caption_order` | `CaptionOrder` | `CaptionOrder::MonthYear` | 月份在前还是年份在前。 |
| `year_range` | `Option<std::ops::RangeInclusive<i32>>` | `None` | 下拉框里的年份；`None` 为当前年份前后各 100 年。 |
| `min_date` | `Option<Date>` | `None` | 能选的最早日期。 |
| `max_date` | `Option<Date>` | `None` | 能选的最晚日期。 |
| `is_date_disabled` | `Option<&'a dyn Fn(Date) -> bool>` | `None` | 对不能选的日期返回 `true`。 |
| `today` | `Option<Date>` | `None` | 标记为今天的日期；`None` 用系统日期。 |
| `labels` | `Option<&'a dyn Fn(Label) -> String>` | `None` | 按钮和屏幕阅读器用的文字，用于其他语言。 |
| `disabled` | `bool` | `false` | 不响应输入，并画成变暗的样子。 |

## 无障碍

- **读屏器读作：** 每一天是一个按钮，选中时标记为已选，今天标记为当前日期，类似 `aria-selected` 和 `aria-current="date"`。切换月份的箭头和年月选择也是按钮。
- **键盘：** Tab 停在当前焦点日期上。方向键移动一天或一周，Home 和 End 到本周两端，Page Up 和 Page Down 换月，Space 或 Enter 选中这一天。
- **名称来源：** 每一天读作完整日期。箭头和年月选择用英文名称，`labels` 会连同其他文字一起翻译它们。

> 示例里的 `with_state` 是 gallery 的辅助函数，用来在帧之间保存一个值，实际应用里这个值放在你自己的状态里。
