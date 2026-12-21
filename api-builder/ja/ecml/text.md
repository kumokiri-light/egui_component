# text

サイズ、太さ、色、埋め込み値を持つテキスト。

```ecml
<layout item_spacing.y="8.0">
    <text size="heading">A heading</text>
    <!-- Theme text sizes, a weight and a theme color. -->
    <text size="sm" font.weight="semi_bold" color="$theme.colors.fg.subtle">Small, semi-bold and subtle</text>
    <text truncate="true" selectable="false">One row only: with truncate, a line too long for the available width is cut with an ellipsis instead of wrapping onto the next row of the layout, so the rows below it never move when the text changes.</text>
    <text>Hello, {{ name }}! The count is {{ count }}.</text>
    <text>Escaped: &lt;layout&gt; &amp; &quot;quotes&quot;</text>
    <!-- Events make text clickable and not selectable. -->
    <text @double_click="increment">Double-click me: {{ count }}</text>
    <!-- Comments are allowed inside elements. -->
</layout>
```

## 使い方

`text` の `size` はテーマの文字サイズ（`xxs`、`xs`、`sm`、`md`、`lg`、`xl`。既定は `md`）または `heading`（大きく太字のプリセット）を受け付けます。

`font.weight` は `thin`、`extra_light`、`light`、`regular`、`medium`、`semi_bold`、`bold`、`extra_bold`、`black` を受け付け、プリセットの太さを上書きします。

`font.family` は `font::set_default` と同じフォント名で、読み込まれていないものは既定のフォントで描画します。二重波括弧の補間で、登録済みの `model` や binding を表示できます。前後の空白は取り除かれ、内部の空白は保持されます。

`color` は `$theme.colors.gray.l6` のようなテーマの色を受け付けます（既定はテキストの色）。`underline` と `strikethrough` はテキストの色で 1 ポイントの線を引きます。`truncate="true"` はテキストを 1 行に収め、末尾を省略記号にします。

テキストは既定で選択でき、`selectable="false"` で無効にできます。いずれも `:size` や `:truncate` のようにコロンを付けても使えます。[動的スタイル](dynamic-styling.md)を参照してください。

`@click` と `@double_click` は handler を実行し、egui の `clicked()` と `double_clicked()` に対応します。ブラウザと同じく、ダブルクリックの 2 回目のクリックでも `@double_click` より先に `@click` が発火します。

イベントのある `text` はクリックでき、テキストは決して選択できないため、`selectable` は書けません。Tab でフォーカスでき、Space や Enter で `@click` が発火します。ダブルクリックにはキーボード操作がないので、ボタンなど別の手段も用意してください。

## 属性

これらのほか、要素は `id`、`visible` とディレクティブ `e-if`、`e-else-if`、`e-else`、`e-for` を受け付ける。[構文](syntax.md)を参照。特に記載がなければ、どの属性も `:size` のようなコロン式を受け付ける。

### 基本の属性

| 属性 | 値 | 既定値 | 説明 |
| --- | --- | --- | --- |
| `size` | `xxs`、`xs`、`sm`、`md`、`lg`、`xl`、`heading` | `md` | 文字サイズ。`heading` は大きな太字のプリセット。 |
| `font.weight` | `thin`〜`black`、`medium` など | サイズによる | 文字の太さ。 |
| `color` | `$theme` の色 | 文字色 | 文字色。 |
| `underline` | `bool` | `false` | 文字の下線。 |
| `strikethrough` | `bool` | `false` | 文字の取り消し線。 |
| `truncate` | `bool` | `false` | 1 行に収め、末尾を省略記号にする。 |
| `font.family` | `font::set_default` と同じフォント名 | 既定のフォント | フォントファミリー。 |
| `selectable` | `bool` | `true` | 選択してコピーできる。イベントのある文字は選択できない。 |

### イベント

| イベント | 発生するタイミング |
| --- | --- |
| `@click` | クリックされたとき、またはフォーカス中に Space か Enter が押されたとき。 |
| `@double_click` | ダブルクリックされたとき。2 回目のクリックの `@click` の後に発生する。 |


