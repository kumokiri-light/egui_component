# Date Picker

通过弹出日历选择日期或区间。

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

## 日期区间

选择值为区间时，同一个弹出框用来选择区间。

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

| 方法 | 说明 |
| --- | --- |
| `new` | 一个打开日历的触发器；选中的日期或范围写进 `selection`，`month` 保存显示的月份。 |
| `id_salt` | 区分同一个 `Ui` 里的多个日期选择器。 |
| `style` | 外观。`XStyle::builder().build(ui)` 给出主题的外观；传入前可以改任意字段。 |
| `hint_text` | 没有内容时显示。 |
| `format_selection` | 触发器为选中内容显示的文字。 |
| `close_on_selection` | 选中一个日期或一个范围后关闭弹出层；默认开启。 |
| `first_weekday` | 每周从哪一天开始；默认周日。 |
| `number_of_months` | 并排显示的月数，1 到 12。 |
| `fixed_weeks` | 总是显示六周，高度不会变。 |
| `show_outside_days` | 显示前后月份的日期；默认开启。 |
| `caption_layout` | 普通的月份标题，或选择月份和年份的下拉框。 |
| `caption_order` | 月份和年份下拉框哪个在前。 |
| `year_range` | 年份下拉框里的年份；默认是当前显示年份前后各 100 年。 |
| `min_date` | 能选的最早日期。 |
| `max_date` | 能选的最晚日期。 |
| `is_date_disabled` | 对不能选的日期返回 `true`。 |
| `today` | 标记为今天的日期；不设置则不标记。 |
| `labels` | 按钮和屏幕阅读器用的文字，用于其他语言；`default_label` 给出英文。 |
| `is_open` | `Ui` 里带这个 `id_salt` 的日期选择器是否打开。 |

### 函数

```rust
pub fn default_format(selection: &Selection) -> String
```

| 函数 | 说明 |
| --- | --- |
| `default_format` | 没设置 `format_selection` 时，触发器为选中内容显示的文字。 |

最小示例：

```rust
pub fn date_picker(ui: &mut Ui, selection: &mut Selection, month: &mut YearMonth) {
    ui.add(
        DatePicker::new(selection, month)
            .id_salt("due")
            .hint_text("Pick a date"),
    );
}
```

## 样式

样式是普通数据。`XStyle::builder()` 接收构成样式的选项，比如变体、尺寸和颜色，每项都有默认值；`build(ui)` 按 `Ui` 当前的浅色或深色模式，从 `egui_component::set_theme` 设置的主题解析出样式。结果的所有字段都是公开的，可以用结构体更新语法改任意字段，`XStyle { width: 200.0, ..XStyle::builder().build(ui) }`，再传给 `.style()`。

### `DatePickerStyle`

```rust
impl DatePickerStyle {
    pub fn builder() -> DatePickerStyleBuilder
}

impl DatePickerStyleBuilder {
    pub fn build(self, ui: &Ui) -> DatePickerStyle
}
```

| 方法 | 说明 |
| --- | --- |
| `builder` | 主题的日期选择器。 |
| `build` | 按 `Ui` 的浅色或深色模式，从 `set_theme` 设置的主题解析这些选项。 |

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `trigger` | `select::SelectStyle` | 触发器（一个下拉选择）的样式。 |
| `calendar` | `calendar::CalendarStyle` | 弹出层里日历的样式。 |

## 无障碍

- **读屏器读作：** 触发器是组合框，值是选中的日期，并说明它会打开对话框，类似 `aria-haspopup="dialog"`。弹出层是装着日历的非模态对话框。
- **键盘：** Space 或 Enter 打开；里面按日历的按键操作。Escape 或点外面关闭，并保留已选内容。
- **名称来源：** 放进 `Field`，用字段的标签给它命名；里面的日历按 `Calendar` 的方式给日期命名。

> 示例里的 `with_state` 是 gallery 的辅助函数，用来在帧之间保存一个值，实际应用里这个值放在你自己的状态里。
