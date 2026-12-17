# avatar

円の中の画像、イニシャル、アイコン。

```ecml
<layout item_spacing.y="12.0">
    <!-- url loads an image; until it does, or without one, the first letter of name. -->
    <layout main_dir="left_to_right" item_spacing.x="12.0" cross_align="center">
        <avatar url="https://avatars.githubusercontent.com/u/67355676?v=4" name="March-mitsuki" size="sm" />
        <avatar url="https://avatars.githubusercontent.com/u/67355676?v=4" name="March-mitsuki" />
        <avatar url="https://avatars.githubusercontent.com/u/67355676?v=4" name="March-mitsuki" size="lg" />
        <avatar name="Ada" />
        <avatar name="Grace" bg_color="$theme.colors.green.l3" text_color="$theme.colors.green.foreground" />
    </layout>
    <!-- @click makes it a button, named by name for screen readers. -->
    <layout main_dir="left_to_right" item_spacing.x="12.0" cross_align="center">
        <avatar name="Linus" @click="increment" />
        <text>Clicked {{ count }} times</text>
    </layout>
</layout>
```

## 使い方

`avatar` は Rust の `avatar` コンポーネントで人物の丸い画像を描画します。`name` は必須で、スクリーンリーダーが読み上げる名前です。`url` の読み込みが終わるまで、または画像を読み込めない場合は、その最初の文字を描画します。

`url` は省略でき、egui のローダーが読める任意の画像 `URI` を受け付けます。たとえば `egui_extras` の `http` feature を有効にすると `https://` が使えます。

`size` は `sm`、`md`、`lg`（既定は `md`）で、`bg_color` と `text_color` はテーマカラーを受け付けます。`avatar` は通常は画像ですが、`@click` で処理するとボタンになり、Tab でフォーカスできます。

すべての属性はコロン付きでも書けるので、リストの各行にそれぞれの画像と名前を表示できます。

## スタイルフィールド

コンポーネントの Rust `Style` の各フィールドは、フィールドのパスを名前とする属性になり、`size`、`variant`、`color` が作るプリセットの上に適用されます。

`Stroke` は `.width` と `.color`、`corner_radius` と余白は全体または一部（`.nw` や `.left` など）で書き、一部の指定が全体より優先されます。色は `$theme` の色、長さは `f32`、角丸は `u8`、余白は `i8` です。どのフィールドもコロンを付けて式を書けます。

`focus_ring` はテーマに任せます。このタグが受け付けるもの:

```text
bg_color
text_color
```
