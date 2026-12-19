# switch

設定をその場でオン・オフします。

```ecml
<layout main_dir="left_to_right" item_spacing.x="12.0" cross_align="center">
    <switch size="sm" e-model="enabled" />
    <switch e-model="enabled" />
    <switch size="lg" e-model="enabled" />
    <switch color="$theme.colors.green" e-model="enabled" />
    <switch disabled="true" e-model="enabled" />
    <text>enabled = {{ enabled }}</text>
</layout>
```

## 使い方

`switch` は `e-model` で `bool` の `model` を編集し、`size`（`sm`、`md`、`lg`）、`color`（`$theme.colors.green` のようなカラースケール。既定は `primary`）、`disabled` を受け付け、いずれもコロンを付けても使えます。

`switch` はテキストを描画しないので、`aria_label` でスクリーンリーダー向けの名前を付けてください。補間も使えます。

## 属性

これらのほか、要素は `id`、`visible` とディレクティブ `e-if`、`e-else-if`、`e-else`、`e-for` を受け付ける。[構文](syntax.md)を参照。特に記載がなければ、どの属性も `:size` のようなコロン式を受け付ける。

### 基本の属性

| 属性 | 値 | 既定値 | 説明 |
| --- | --- | --- | --- |
| `size` | `sm`、`md`、`lg` | `md` | サイズのプリセット。 |
| `color` | `$theme.colors.green` などのカラースケール | `primary` | オンのときのトラックの色。 |
| `disabled` | `bool` | `false` | 入力を受け付けず、薄く描く。 |
| `aria_label` | 文字、補間可 | なし | スクリーンリーダー用の名前。switch は文字を描かないので指定する。 |

### バインディング

| 属性 | 型 | 説明 |
| --- | --- | --- |
| `e-model` | `bool` | オンかどうか。 |

### スタイルフィールド

コンポーネントの Rust スタイル構造体（`ButtonStyle` など）の各フィールドは、そのパスを名前とする属性になる。`size`、`variant`、`color` が作るプリセットの上に適用され、コロン式も使える。`corner_radius` や余白は全体を指定すると全辺に、`.nw` や `.left` のような部分を指定するとその辺だけに効く。`focus_ring` はテーマに任せる。

| フィールド | 型 |
| --- | --- |
| `height` | 長さ（`f32`） |
| `width` | 長さ（`f32`） |
| `on_fill` | `$theme` の色 |
| `off_fill` | `$theme` の色 |
| `knob_color` | `$theme` の色 |


