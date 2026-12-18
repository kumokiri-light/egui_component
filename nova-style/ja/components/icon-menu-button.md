# Icon Menu Button

コンテキストメニューを開くコンパクトなアイコン。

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

`render` の引数：

| 引数 | 型 | 説明 |
| --- | --- | --- |
| `ui` | `&mut Ui` | 描画先の `Ui`。 |
| `id` | `egui::Id` | フレーム間で状態を保持する。兄弟の中で一意にする。 |
| `icons` | `Vec<IconWithTooltip<'a>>` | 最初がメインのアイコン、残りがメニューのアイコン。 |
| `on_click` | `impl FnMut(usize)` | 選んだアイコンの番号で呼ばれる。 |
| `theme` | `&Theme` | 各部分の色を取るテーマ。 |
| `style` | `Style` | 見た目。プリセットから始める。 |
| `options` | `Options<'_>` | 見た目以外の動作。既定値は `Default::default()`。 |

最小の例：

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

| フィールド | 型 | 説明 |
| --- | --- | --- |
| `align` | `egui::RectAlign` | ボタンに対してメニューを開く位置。 |
| `gap` | `f32` | ボタンとメニューの間隔。 |
| `frame` | `egui::Frame` | メニューの枠。 |

### `IconWithTooltip`

| フィールド | 型 | 説明 |
| --- | --- | --- |
| `icon` | `egui::ImageSource<'a>` | アイコン。 |
| `tooltip` | `String` | ホバー中に表示する文字。スクリーンリーダー用の名前にもなる。 |

## Style

プリセット：`new`。フィールドはすべて公開されているので、渡す前にプリセットを変更できる。

| フィールド | 型 | 説明 |
| --- | --- | --- |
| `button` | `icon_button::Style` | メインのアイコンボタンのスタイル。 |
| `menu` | `MenuStyle` | メニューのスタイル。 |
| `gap` | `f32` | ボタンとメニューハンドルの間隔。 |
| `menu_handle_width` | `f32` | メニューを開くハンドルの幅。 |
| `menu_handle_icon_size` | `f32` | ハンドルの矢印のサイズ。 |

## Options

| フィールド | 型 | 既定値 | 説明 |
| --- | --- | --- | --- |
| `menu_handle_aria_label` | `&'a str` | `"More options"` | メニューハンドルのスクリーンリーダー用の名前。 |
| `close_behavior` | `egui::PopupCloseBehavior` | `PopupCloseBehavior::CloseOnClick` | ポップアップを閉じるタイミング。 |

## アクセシビリティ

- **読み上げ：** 2 つのボタン：メインの操作と、メニューが開いているかを伝えるメニューハンドル（`aria-expanded` と同様）。
- **キーボード：** どちらも Tab で止まります。ハンドルで Space、Enter か矢印キーを押すとメニューが開きます。中では上下の矢印で移動して循環し、Home と End で端へ、Tab で閉じてハンドルに戻ります。
- **名前の出どころ：** メインのボタンは最初のアイコンのツールチップ、ハンドルは `menu_handle_aria_label`。


