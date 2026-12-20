# avatar

円の中の画像、イニシャル、アイコン。

```ecml
<layout item_spacing.y="12.0">
    <!-- url loads an image; until it does, or without one, the first letter of name. -->
    <layout main_dir="left_to_right" item_spacing.x="12.0" cross_align="center">
        <avatar image="https://avatars.githubusercontent.com/u/67355676?v=4" name="March-mitsuki" size="sm" />
        <avatar image="https://avatars.githubusercontent.com/u/67355676?v=4" name="March-mitsuki" />
        <avatar image="https://avatars.githubusercontent.com/u/67355676?v=4" name="March-mitsuki" size="lg" />
        <avatar name="Ada" />
        <avatar name="Grace" fill="$theme.colors.green.l3" text_color="$theme.colors.green.foreground" />
    </layout>
    <!-- @click makes it a button, named by name for screen readers. -->
    <layout main_dir="left_to_right" item_spacing.x="12.0" cross_align="center">
        <avatar name="Linus" @click="increment" />
        <text>Clicked {{ count }} times</text>
    </layout>
</layout>
```

## 使い方

`avatar` は Rust の `avatar` コンポーネントで人物の丸い画像を描画します。`name` は必須で、スクリーンリーダーが読み上げる名前です。`image` の読み込みが終わるまで、または画像を読み込めない場合は、その最初の文字を描画します。

`image` は省略でき、egui のローダーが読める任意の画像 `URI` を受け付けます。たとえば `egui_extras` の `http` feature を有効にすると `https://` が使えます。

`size` は `sm`、`md`、`lg`（既定は `md`）で、`fill` と `text_color` はテーマカラーを受け付けます。`avatar` は通常は画像ですが、`@click` で処理するとボタンになり、Tab でフォーカスできます。

すべての属性はコロン付きでも書けるので、リストの各行にそれぞれの画像と名前を表示できます。

## 属性

これらのほか、要素は `id`、`visible` とディレクティブ `e-if`、`e-else-if`、`e-else`、`e-for` を受け付ける。[構文](syntax.md)を参照。特に記載がなければ、どの属性も `:size` のようなコロン式を受け付ける。

### 基本の属性

| 属性 | 値 | 既定値 | 説明 |
| --- | --- | --- | --- |
| `name` | 文字、補間可 | 必須 | スクリーンリーダーが読む名前。画像が読み込まれるまで頭文字を描く。 |
| `image` | 文字、補間可 | なし | egui のローダーが読む画像の URI。 |
| `size` | `sm`、`md`、`lg` | `md` | サイズのプリセット。 |

### イベント

| イベント | 発生するタイミング |
| --- | --- |
| `@click` | クリックされたとき。これがあると avatar は Tab で移動できるボタンになる。 |

### スタイルフィールド

コンポーネントの Rust スタイル構造体（`ButtonStyle` など）の各フィールドは、そのパスを名前とする属性になる。`size`、`variant`、`color` が作るプリセットの上に適用され、コロン式も使える。`corner_radius` や余白は全体を指定すると全辺に、`.nw` や `.left` のような部分を指定するとその辺だけに効く。`focus_ring` はテーマに任せる。

| フィールド | 型 |
| --- | --- |
| `fill` | `$theme` の色 |
| `text_color` | `$theme` の色 |


