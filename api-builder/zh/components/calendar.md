# Calendar

选择日期或包含起止日期的区间。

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

## 日期区间

选择起止日期，两端都包含在内。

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

| 方法 | 说明 |
| --- | --- |
| `new` | 日历：把选中的日期或范围写进 `selection`，把显示的月份存在 `month`。 |
| `id_salt` | 区分同一个 `Ui` 里的多个日历。 |
| `style` | 外观。`XStyle::builder().build(ui)` 给出主题的外观；传入前可以改任意字段。 |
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

### 函数

```rust
pub fn default_label(label: Label) -> String
```

| 函数 | 说明 |
| --- | --- |
| `default_label` | 每个标签的英文文字，用于应用不翻译的标签。 |

最小示例：

```rust
pub fn calendar(ui: &mut Ui, selection: &mut Selection, month: &mut YearMonth) {
    ui.add(Calendar::new(selection, month));
}
```

## 样式

样式是普通数据。`XStyle::builder()` 接收构成样式的选项，比如变体、尺寸和颜色，每项都有默认值；`build(ui)` 按 `Ui` 当前的浅色或深色模式，从 `egui_component::set_theme` 设置的主题解析出样式。结果的所有字段都是公开的，可以用结构体更新语法改任意字段，`XStyle { width: 200.0, ..XStyle::builder().build(ui) }`，再传给 `.style()`。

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

| 方法 | 说明 |
| --- | --- |
| `builder` | 主题的外观，没有可选项。 |
| `font_family` | 用哪个字体，名字同 `font::set_default`；不设置时用默认字体。 |
| `build` | 按 `Ui` 的浅色或深色模式，从 `set_theme` 设置的主题解析这些选项。 |

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `month_select_width` | `f32` | 月份下拉框的宽度。 |
| `year_select_width` | `f32` | 年份下拉框的宽度。 |
| `caption_select` | `select::SelectStyle` | 月份和年份下拉框的样式。 |
| `caption_text` | `text::TextStyle` | 月份标题的样式。 |
| `nav_button` | `icon_button::IconButtonStyle` | 上一月、下一月按钮的样式。 |
| `day_size` | `f32` | 日期格子的最小尺寸。 |
| `row_spacing` | `f32` | 周与周之间的间距。 |
| `month_spacing` | `f32` | 并排的月份之间的间距。 |
| `header_spacing` | `f32` | 头部控件之间的间距。 |
| `inner_margin` | `egui::Margin` | 日历四周的留白。 |
| `font` | `Font` | 文字的字体：`family`（字体名，同 `font::set_default`；`None` 为默认字体）、`size` 和 `weight`。 |
| `corner_radius` | `egui::CornerRadius` | 圆角。 |
| `fill` | `Color32` | 背景。 |
| `text_color` | `Color32` | 日期的颜色。 |
| `muted_text_color` | `Color32` | 星期名称的颜色。 |
| `outside_text_color` | `Color32` | 前后月份日期的颜色。 |
| `disabled_text_color` | `Color32` | 不能选的日期的颜色。 |
| `hover_fill` | `Color32` | 指针悬停时日期的背景。 |
| `selected_fill` | `Color32` | 选中日期的背景。 |
| `selected_text_color` | `Color32` | 选中日期的文字颜色。 |
| `range_fill` | `Color32` | 范围内日期的背景。 |
| `today_stroke` | `Stroke` | 今天的边框。 |
| `stroke` | `Stroke` | 日历的边框。 |
| `focus_ring` | `FocusRing` | 获得键盘焦点时绘制的焦点环。 |

## 无障碍

- **读屏器读作：** 每一天是一个按钮，选中时标记为已选，今天标记为当前，类似 `aria-selected` 和 `aria-current="date"`。月份箭头和月份、年份选择器也是按钮。
- **键盘：** Tab 到达当前聚焦的日期。方向键移动一天或一周，Home 和 End 跳到一周两端，Page Up 和 Page Down 换月，Space 或 Enter 选中这一天。
- **名称来源：** 日期读作完整日期。箭头和选择器的名称是英文；`labels` 会和其他文字一起翻译它们。

> 示例里的 `with_state` 是 gallery 的辅助函数，用来在帧之间保存一个值，实际应用里这个值放在你自己的状态里。
