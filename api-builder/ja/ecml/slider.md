# slider

ドラッグして範囲から数値を選びます。

```ecml
<layout item_spacing.y="12.0">
    <!-- min and max are f32, so write 0.0 rather than 0. step is the arrow-key increment. -->
    <layout main_dir="left_to_right" item_spacing.x="8.0" cross_align="center">
        <slider id="volume" e-model="volume" min="0.0" max="1.0" step="0.05" width="200.0" aria_label="Volume" />
        <text>Volume: {{ volume_percent }}%</text>
    </layout>
    <!-- The same model; the switch disables this one. -->
    <layout main_dir="left_to_right" item_spacing.x="8.0" cross_align="center">
        <slider e-model="volume" min="0.0" max="1.0" :disabled="!enabled" aria_label="Volume, second slider" />
        <switch size="sm" e-model="enabled" aria_label="Enabled" />
    </layout>
</layout>
```

## 使い方

`slider` は Rust の `slider` コンポーネントで、`e-model` の `f32` の `model` を編集します。`min` と `max` は必須で、egui の `Slider::new` と同じく範囲になります。`f32` なので 0 ではなく `0.0` と書きます。

`step` は矢印キー 1 回の増分（ドラッグはこれに揃いません）、`width` は幅で、`disabled` と `aria_label` は他のコントロールと同じです。`slider` はイベントを発生させません。`switch` と同じく `model` に書き込むだけなので、値はテキスト補間で表示します。

定数の `max` が `min` より大きくない場合は読み込み時のエラーになります。binding の範囲がそうなった場合は描画時に報告され、スライダーは反応しなくなります。

## 属性

これらのほか、要素は `id`、`visible` とディレクティブ `e-if`、`e-else-if`、`e-else`、`e-for` を受け付ける。[構文](syntax.md)を参照。特に記載がなければ、どの属性も `:size` のようなコロン式を受け付ける。

### 基本の属性

| 属性 | 値 | 既定値 | 説明 |
| --- | --- | --- | --- |
| `min` | `f32` | 必須 | 最小値。 |
| `max` | `f32` | 必須 | 最大値。`min` より大きくする。 |
| `step` | 0 より大きい `f32` | なし | 矢印キー 1 回で動く量。ドラッグはステップに揃えない。 |
| `width` | 長さ（`f32`） | `160.0` | 幅。 |
| `disabled` | `bool` | `false` | 入力を受け付けず、薄く描く。 |
| `aria_label` | 文字、補間可 | なし | スクリーンリーダー用の名前。描画はされない。 |

### バインディング

| 属性 | 型 | 説明 |
| --- | --- | --- |
| `e-model` | `f32` | 値。ユーザーがドラッグすると書き込まれる。 |

### スタイルフィールド

コンポーネントの Rust スタイル構造体（`ButtonStyle` など）の各フィールドは、そのパスを名前とする属性になる。`size`、`variant`、`color` が作るプリセットの上に適用され、コロン式も使える。`corner_radius` や余白は全体を指定すると全辺に、`.nw` や `.left` のような部分を指定するとその辺だけに効く。`focus_ring` はテーマに任せる。

| フィールド | 型 |
| --- | --- |
| `height` | 長さ（`f32`） |
| `track_height` | 長さ（`f32`） |
| `thumb_radius` | 長さ（`f32`） |
| `track_fill` | `$theme` の色 |
| `fill` | `$theme` の色 |
| `thumb_fill` | `$theme` の色 |
| `thumb_stroke.width` | 長さ（`f32`） |
| `thumb_stroke.color` | `$theme` の色 |


