# checkbox

1 つのオプションをオン・オフします。ラベルも付けられます。

```ecml
<layout item_spacing.y="10.0">
    <checkbox e-model="enabled">Enabled</checkbox>
    <checkbox size="sm" e-model="enabled">Small: enabled = {{ enabled }}</checkbox>
    <layout main_dir="left_to_right" item_spacing.x="12.0" cross_align="center">
        <checkbox size="lg" e-model="enabled" />
        <text>Large, without a label</text>
    </layout>
    <checkbox disabled="true" e-model="enabled">Disabled</checkbox>
    <!-- indeterminate shows a dash; it does not change the value. -->
    <checkbox e-model="enabled" :indeterminate="!enabled" color="$theme.colors.red">Mixed until checked</checkbox>
</layout>
```

## 使い方

`checkbox` は `e-model` で `bool` の `model` を編集し、`size`（`sm`、`md`、`lg`）、`color`（カラースケール。既定は `primary`）、`disabled`、`indeterminate` を受け付け、いずれもコロンを付けても使えます。

`indeterminate` は一部だけ選択されたグループを横線で示します。HTML と同じく値は変わらず、クリックするとチェックされます。要素内のテキストはラベルになり、補間も使えます。テキストがない場合はボックスだけを描画します。

`aria_label` はラベルの代わりにスクリーンリーダー向けの名前を付けます。たとえばテキストのない行のボックスに `todo` のタイトルで名前を付けられます。[動的スタイル](dynamic-styling.md)のデモを参照してください。

`label_style.size`、`font_weight`、`color`、`underline`、`strikethrough`、`font_family` は `text` と同じ値でテキストのスタイルを設定します。

## 属性

これらのほか、要素は `id`、`visible` とディレクティブ `e-if`、`e-else-if`、`e-else`、`e-for` を受け付ける。[構文](syntax.md)を参照。特に記載がなければ、どの属性も `:size` のようなコロン式を受け付ける。

### 基本の属性

| 属性 | 値 | 既定値 | 説明 |
| --- | --- | --- | --- |
| `size` | `sm`、`md`、`lg` | `md` | サイズのプリセット。 |
| `color` | カラースケール | `primary` | チェック中のボックスの色。 |
| `disabled` | `bool` | `false` | 入力を受け付けず、薄く描く。 |
| `indeterminate` | `bool` | `false` | 一部だけチェックされたグループに横線を表示する。クリックでチェックになる。 |
| `aria_label` | 文字、補間可 | ラベルの文字 | 文字の代わりにスクリーンリーダーが読む名前。 |
| `label_style.size` | `text` と同じ文字サイズ | `md` | ラベルの文字サイズ。 |
| `label_style.font_weight` | `thin`〜`black` | サイズによる | ラベルの太さ。 |
| `label_style.color` | `$theme` の色 | 文字色 | ラベルの色。 |
| `label_style.underline` | `bool` | `false` | ラベルの下線。 |
| `label_style.strikethrough` | `bool` | `false` | ラベルの取り消し線。 |
| `label_style.font_family` | `font::set_default` と同じフォント名 | 既定のフォント | ラベルのフォント。 |

### バインディング

| 属性 | 型 | 説明 |
| --- | --- | --- |
| `e-model` | `bool` | チェックされているか。 |

### スタイルフィールド

コンポーネントの Rust スタイル構造体（`ButtonStyle` など）の各フィールドは、そのパスを名前とする属性になる。`size`、`variant`、`color` が作るプリセットの上に適用され、コロン式も使える。`corner_radius` や余白は全体を指定すると全辺に、`.nw` や `.left` のような部分を指定するとその辺だけに効く。`focus_ring` はテーマに任せる。

| フィールド | 型 |
| --- | --- |
| `icon_width` | 長さ（`f32`） |
| `corner_radius` (`.nw` `.ne` `.sw` `.se`) | 角丸（`u8`、0〜255） |
| `checked_fill` | `$theme` の色 |
| `stroke.width` | 長さ（`f32`） |
| `stroke.color` | `$theme` の色 |
| `check_color` | `$theme` の色 |
| `icon_spacing` | 長さ（`f32`） |


