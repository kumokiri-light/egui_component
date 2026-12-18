# Icon Menu Button

紧凑的图标触发器，用于上下文菜单。

```rust
pub fn preview(ui: &mut egui::Ui, theme: &Theme) {
    let ctx = ui.ctx().clone();
    // The first icon is the main action; the others are in the menu.
    let icons = vec![
        IconWithTooltip { icon: lucide::TEXT_ALIGN_START, tooltip: "Align left".into() },
        IconWithTooltip { icon: lucide::TEXT_ALIGN_CENTER, tooltip: "Align center".into() },
        IconWithTooltip { icon: lucide::TEXT_ALIGN_END, tooltip: "Align right".into() },
    ];
    icon_menu_button::render(
        ui,
        ui.scope_id().with("align"),
        icons,
        |index| toast::create(&ctx, format!("Picked icon {}", index + 1), toast::ToastKind::Info),
        theme,
        icon_menu_button::Style::new(theme),
        Default::default(),
    );
}
```

## API

```rust
pub fn render<'a>(
    ui: &mut Ui,
    id: egui::Id,
    icons: Vec<IconWithTooltip<'a>>,
    mut on_click: impl FnMut(usize),
    theme: &Theme,
    style: Style,
    options: Options<'_>,
)
```

`render` 的参数：

| 参数 | 类型 | 说明 |
| --- | --- | --- |
| `ui` | `&mut Ui` | 绘制所在的 `Ui`。 |
| `id` | `egui::Id` | 在帧之间保存状态；在同级之间唯一。 |
| `icons` | `Vec<IconWithTooltip<'a>>` | 第一个是主图标，其余在菜单里。 |
| `on_click` | `impl FnMut(usize)` | 以所选图标的序号调用。 |
| `theme` | `&Theme` | 各部分取色用的主题。 |
| `style` | `Style` | 外观；从预设开始。 |
| `options` | `Options<'_>` | 外观以外的行为；用 `Default::default()` 取默认值。 |

最小示例：

```rust
pub fn icon_menu_button(ui: &mut Ui, theme: &Theme) {
    let icons = vec![
        icon_menu_button::IconWithTooltip {
            icon: lucide::COPY,
            tooltip: "Copy".into(),
        },
        icon_menu_button::IconWithTooltip {
            icon: lucide::SCISSORS,
            tooltip: "Cut".into(),
        },
    ];
    let id = ui.scope_id().with("edit");
    let style = icon_menu_button::Style::new(theme);
    icon_menu_button::render(ui, id, icons, |_index| {}, theme, style, Default::default());
}
```

### `MenuStyle`

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `align` | `egui::RectAlign` | 菜单相对按钮的打开位置。 |
| `gap` | `f32` | 按钮和菜单之间的间距。 |
| `frame` | `egui::Frame` | 菜单的框。 |

### `IconWithTooltip`

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `icon` | `egui::ImageSource<'a>` | 图标。 |
| `tooltip` | `String` | 悬停时显示的文字，也是它给屏幕阅读器读出的名称。 |

## Style

预设：`new`。所有字段都是公开的，传入前可以修改预设。

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `button` | `icon_button::Style` | 主图标按钮的样式。 |
| `menu` | `MenuStyle` | 菜单的样式。 |
| `gap` | `f32` | 按钮和菜单把手之间的间距。 |
| `menu_handle_width` | `f32` | 打开菜单的把手的宽度。 |
| `menu_handle_icon_size` | `f32` | 把手箭头的大小。 |

## Options

| 字段 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `menu_handle_aria_label` | `&'a str` | `"More options"` | 菜单把手给屏幕阅读器读出的名称。 |
| `close_behavior` | `egui::PopupCloseBehavior` | `PopupCloseBehavior::CloseOnClick` | 弹出层何时关闭。 |

## 无障碍

- **读屏器读作：** 两个按钮：主操作和菜单把手，把手会说明菜单是否打开，类似 `aria-expanded`。
- **键盘：** 两者都是 Tab 停靠点。在把手上按 Space、Enter 或方向键打开菜单。菜单里上下方向键移动并循环，Home 和 End 跳到两端，Tab 关闭菜单，焦点回到把手。
- **名称来源：** 主按钮取第一个图标的提示文字；把手取 `menu_handle_aria_label`。


