# コンポーネントのスタイル

コンポーネントのスタイルをテーマから作り、高さから配色まで、どのフィールドも変えられます。

## テーマから作る

どのコンポーネントにも `ButtonStyle` のようなスタイルの構造体があり、`from_theme` でテーマから作ります。スタイルを設定しなければコンポーネントは既定の見た目になります。たとえばボタンはソリッドの中サイズです。`from_theme` はバリアント、サイズ、省略できるカラースケールなど見た目を決める引数を取り、テーマとカラーモードは `ui` から読みます：

```rust
use egui_component::components::button::{Button, ButtonStyle};
use egui_component::theme::{ButtonSize, ButtonVariant};

let ghost = ButtonStyle::from_theme(ui, ButtonVariant::Ghost, None, ButtonSize::Sm);
ui.add(Button::new("Cancel").style(ghost));
```

```rust
pub fn sizes(ui: &mut egui::Ui) {
    // One row as tall as the tallest item, so each is centered in it.
    let row = egui::Layout::left_to_right(egui::Align::Center);
    ui.allocate_ui_with_layout(egui::vec2(ui.available_width(), 36.0), row, |ui| {
        for (text, size) in [
            ("Extra small", ButtonSize::Xs),
            ("Small", ButtonSize::Sm),
            ("Medium", ButtonSize::Md),
            ("Large", ButtonSize::Lg),
        ] {
            let style = ButtonStyle::from_theme(ui, ButtonVariant::Outline, None, size);
            ui.add(Button::new(text).style(style));
        }
    });
}
```

## 1 つのフィールドだけ変える

スタイルは公開フィールドを持つただのデータです。目的に一番近いスタイルから始めて、違うフィールドだけを変えます：

```rust
pub fn custom(ui: &mut egui::Ui) {
    ui.horizontal(|ui| {
        // A style from the theme, then the fields this button changes.
        let mut pill = ButtonStyle::from_theme(ui, ButtonVariant::Solid, None, ButtonSize::Md);
        pill.metrics.corner_radius = egui::CornerRadius::same(255);
        pill.metrics.padding_x = 20.0;
        ui.add(Button::new("Rounded").style(pill));
        // The same variant in another of the theme's color scales.
        let colors = egui_component::theme::current(ui).colors;
        let danger =
            ButtonStyle::from_theme(ui, ButtonVariant::Surface, Some(colors.red), ButtonSize::Md);
        ui.add(Button::new("Delete").style(danger));
        // A palette from a scale, set on any style.
        let done = ButtonStyle {
            palette: colors.green.to_button_palette(ButtonVariant::Outline),
            ..ButtonStyle::from_theme(ui, ButtonVariant::Ghost, None, ButtonSize::Md)
        };
        ui.add(Button::new("Done").style(done));
    });
}
```

ボタンの色は `palette` に、サイズは `metrics` に入っているので、どちらかを丸ごと差し替えることもできます：

```rust
let mut style = ButtonStyle::from_theme(ui, ButtonVariant::Outline, None, ButtonSize::Md);
style.metrics.height = 40.0;
style.font_weight = FontWeight::SemiBold;
```

## 自分のスタイルにする

同じスタイルをあちこちで使うなら、アプリの中で名前を付けます。ふつうの関数です：

```rust
fn toolbar_button(ui: &egui::Ui) -> ButtonStyle {
    ButtonStyle {
        font_weight: FontWeight::Regular,
        ..ButtonStyle::from_theme(ui, ButtonVariant::Ghost, None, ButtonSize::Sm)
    }
}
```

## スタイルと振る舞い

スタイルが決めるのは見た目だけです。コンポーネントが何をするかはビルダーで設定します：文字とアイコン、読み込み中かどうか、スクリーンリーダーでの名前。無効なコンポーネントは egui の `ui.add_enabled` で追加するので、1 つのスタイルをどの状態でも使えます：

```rust
ui.add_enabled(false, Button::new("Save").style(style));
ui.add(Button::new("Saving").style(style).loading(true));
```

> [!TIP]
> すべてのコンポーネントの見た目を変えたいときは[テーマ](theming.md)を変えます。スタイルは 1 つのコンポーネント、またはアプリの中の 1 種類のコンポーネントのためのものです。
