# Icon Menu Button

コンテキストメニューを開くコンパクトなアイコン。

```rust
pub fn preview(ui: &mut egui::Ui) {
    // The first icon is the main action; the others are in the menu.
    let icons = [
        IconWithTooltip::new(lucide::TEXT_ALIGN_START, "Align left"),
        IconWithTooltip::new(lucide::TEXT_ALIGN_CENTER, "Align center"),
        IconWithTooltip::new(lucide::TEXT_ALIGN_END, "Align right"),
    ];
    let clicked = IconMenuButton::new(icons).id_salt("align").show(ui).inner;
    if let Some(index) = clicked {
        Toast::new(ToastKind::Info, format!("Picked icon {}", index + 1)).show(ui.ctx());
    }
}
```

## API

### `IconMenuButton`

```rust
impl<'a> IconMenuButton<'a> {
    pub fn new(icons: impl IntoIterator<Item = IconWithTooltip<'a>>) -> Self
    pub fn id_salt(mut self, id_salt: impl egui::AsIdSalt) -> Self
    pub fn style(mut self, style: IconMenuButtonStyle) -> Self
    pub fn menu_handle_aria_label(mut self, label: impl Into<String>) -> Self
    pub fn close_behavior(mut self, close_behavior: egui::PopupCloseBehavior) -> Self
    pub fn popup_id(ui: &Ui, id_salt: impl egui::AsIdSalt) -> egui::Id
    pub fn show(self, ui: &mut Ui) -> InnerResponse<Option<usize>>
}
```

| メソッド | 説明 |
| --- | --- |
| `new` | 最初がメインのアイコン、続いてメニューのアイコン。 |
| `id_salt` | メニューに名前を付け、`popup_id` で見つけられるようにする。 |
| `style` | 見た目。`XStyle::builder().build(ui)` がテーマの見た目を返す。渡す前にどのフィールドも変更できる。 |
| `menu_handle_aria_label` | メニューハンドルをスクリーンリーダーが読む名前。 |
| `close_behavior` | ポップアップが閉じるタイミング。既定ではクリックで閉じる。 |
| `popup_id` | この `Ui` の `id_salt` を付けたボタンのメニューの id。 |
| `show` | 描く。`inner` はこのフレームでクリックされたアイコンの番号（あれば）。 |

最小の例：

```rust
pub fn icon_menu_button(ui: &mut Ui) {
    let icons = [
        IconWithTooltip::new(lucide::COPY, "Copy"),
        IconWithTooltip::new(lucide::SCISSORS, "Cut"),
    ];
    let clicked = IconMenuButton::new(icons).id_salt("edit").show(ui).inner;
    if let Some(_index) = clicked {
        // Run the action at `_index`.
    }
}
```

### `IconWithTooltip`

| フィールド | 型 | 説明 |
| --- | --- | --- |
| `icon` | `egui::ImageSource<'a>` | アイコン。 |
| `tooltip` | `String` | ポインターが乗ったときに表示する文字。スクリーンリーダー用の名前にもなる。 |

```rust
impl<'a> IconWithTooltip<'a> {
    pub fn new(icon: impl Into<egui::ImageSource<'a>>, tooltip: impl Into<String>) -> Self
}
```

| メソッド | 説明 |
| --- | --- |
| `new` | アイコンと、ポインターが乗ったときに表示する文字。 |

## スタイル

スタイルはただのデータ。`XStyle::builder()` はバリアント、サイズ、色などスタイルを決める選択肢を受け取り、それぞれに既定値がある。`build(ui)` は `egui_component::set_theme` で設定したテーマから、`Ui` のライトまたはダークに合わせてそれらを解決する。結果のフィールドはすべて公開されているので、構造体更新構文 `XStyle { width: 200.0, ..XStyle::builder().build(ui) }` でどれでも変更し、`.style()` に渡す。

### `IconMenuButtonStyle`

```rust
impl IconMenuButtonStyle {
    pub fn builder() -> IconMenuButtonStyleBuilder
}

impl IconMenuButtonStyleBuilder {
    pub fn build(self, ui: &Ui) -> IconMenuButtonStyle
}
```

| メソッド | 説明 |
| --- | --- |
| `builder` | テーマの見た目。選ぶものはない。 |
| `build` | `set_theme` で設定したテーマから、`Ui` のライトまたはダークに合わせて選択肢を解決する。 |

| フィールド | 型 | 説明 |
| --- | --- | --- |
| `button` | `icon_button::IconButtonStyle` | メインのアイコンボタンのスタイル。 |
| `menu` | `MenuStyle` | メニューのスタイル。 |
| `tooltip` | `tooltip::TooltipStyle` | ツールチップのスタイル。 |
| `item_spacing` | `f32` | ボタンとメニューハンドルの間隔。 |
| `menu_handle_width` | `f32` | メニューを開くハンドルの幅。 |
| `menu_handle_icon_size` | `f32` | ハンドルの矢印のサイズ。 |

## アクセシビリティ

- **読み上げ：** 二つのボタン：メインの操作と、メニューが開いているかを伝えるメニューハンドル。`aria-expanded` と同じです。
- **キーボード：** それぞれ Tab で止まります。ハンドルで Space、Enter、矢印キーを押すとメニューが開きます。中では上下の矢印で移動して端で折り返し、Home と End で端へ移り、Tab で閉じてハンドルにフォーカスが戻ります。
- **名前の出どころ：** メインのボタンは最初のアイコンのツールチップを、ハンドルは `menu_handle_aria_label` を使います。


