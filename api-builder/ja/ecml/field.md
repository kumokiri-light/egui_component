# field

ラベル、コントロール、ヘルプまたはエラーのテキスト。

```ecml
<layout item_spacing.y="8.0">
    <!-- The label names its one control for screen readers; clicking it focuses or toggles the control. -->
    <field label="Name"><text_edit id="field_name" e-model="name" hint_text="Your name" width="220.0" /></field>
    <field label="Enabled"><switch e-model="enabled" /></field>
    <!-- A field names a segmented_control's group too. -->
    <field label="Show">
        <segmented_control e-model="filter">
            <choice value="all">All</choice>
            <choice value="active">Active</choice>
            <choice value="completed">Completed</choice>
        </segmented_control>
    </field>
    <!-- vertical puts the label above; label_style.* takes text's styling attributes. -->
    <field label="Volume: {{ volume_percent }}%" direction="vertical"
           label_style.size="sm" label_style.color="$theme.colors.fg.subtle">
        <slider e-model="volume" min="0.0" max="1.0" width="220.0" />
    </field>
</layout>
```

## 使い方

`field` は Rust の `field` コンポーネントで、ラベルと 1 つのコントロールを描画します。コントロールは `text_edit`、`select`、`slider`、`switch`、`checkbox`、`segmented_control`、または Rust ウィジェットです。

ラベルは HTML の `label` と同じくスクリーンリーダー向けにコントロールの名前になり、クリックするとコントロールにフォーカスするか、`switch` や `checkbox` を切り替えます。`field` の中の `segmented_control` はグループにも名前が付きます。

`label` は必須で、補間に対応します。`direction` は `horizontal`（既定、ラベルが左）か `vertical`（ラベルが上）です。`label_width` は横向きのラベルの幅です（既定 `120.0`）。

`label_style.size`、`font_weight`、`color`、`underline`、`strikethrough`、`truncate`、`font_family` は `text` と同じ値でラベルのスタイルを設定します。`checkbox` も `label_style`.* で自分のテキストを設定できます。

コントロールは常に描画されるので、`e-if` はコントロールではなく `field` に書きます。ECML に `class` はありません。スタイル付きの `field` を再利用するには、コンポーネントにまとめます。

## 属性

これらのほか、要素は `id`、`visible` とディレクティブ `e-if`、`e-else-if`、`e-else`、`e-for` を受け付ける。[構文](syntax.md)を参照。特に記載がなければ、どの属性も `:size` のようなコロン式を受け付ける。

### 基本の属性

| 属性 | 値 | 既定値 | 説明 |
| --- | --- | --- | --- |
| `validate` | バリデーター名。ループ内では `alias.name` | なし | Rust で登録したバリデーター。そのエラーをフィールドに表示する。 `:` 形式は使えない。 |
| `label` | 文字、補間可 | 必須 | コントロールの名前。クリックするとコントロールにフォーカスする。 |
| `direction` | `horizontal`、`vertical` | `horizontal` | ラベルを左に置くか上に置くか。 |
| `label_width` | 長さ（`f32`） | `120.0` | 左に置くラベルの幅。 |
| `label_style.size` | `text` と同じ文字サイズ | `md` | ラベルの文字サイズ。 |
| `label_style.font_weight` | `thin`〜`black` | サイズによる | ラベルの太さ。 |
| `label_style.color` | `$theme` の色 | 文字色 | ラベルの色。 |
| `label_style.underline` | `bool` | `false` | ラベルの下線。 |
| `label_style.strikethrough` | `bool` | `false` | ラベルの取り消し線。 |
| `label_style.truncate` | `bool` | `false` | 長いラベルの末尾を省略記号にする。 |
| `label_style.font_family` | `font::set_default` と同じフォント名 | 既定のフォント | ラベルのフォント。 |

### スタイルフィールド

コンポーネントの Rust スタイル構造体（`ButtonStyle` など）の各フィールドは、そのパスを名前とする属性になる。`size`、`variant`、`color` が作るプリセットの上に適用され、コロン式も使える。`corner_radius` や余白は全体を指定すると全辺に、`.nw` や `.left` のような部分を指定するとその辺だけに効く。`focus_ring` はテーマに任せる。

| フィールド | 型 |
| --- | --- |
| `frame.inner_margin` (`.left` `.right` `.top` `.bottom`) | 余白（`i8`、-128〜127） |
| `frame.outer_margin` (`.left` `.right` `.top` `.bottom`) | 余白（`i8`、-128〜127） |
| `frame.fill` | `$theme` の色 |
| `frame.stroke.width` | 長さ（`f32`） |
| `frame.stroke.color` | `$theme` の色 |
| `frame.corner_radius` (`.nw` `.ne` `.sw` `.se`) | 角丸（`u8`、0〜255） |


