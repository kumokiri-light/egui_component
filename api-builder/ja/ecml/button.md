# button

アクションを開始します。サイズ、バリアント、色、アイコン、読み込み状態。

```ecml
<layout item_spacing.y="12.0">
    <layout main_dir="left_to_right" item_spacing.x="8.0">
        <button>Solid</button>
        <button variant="surface">Surface</button>
        <button variant="outline">Outline</button>
        <button variant="ghost">Ghost</button>
    </layout>
    <layout main_dir="left_to_right" item_spacing.x="8.0" cross_align="center">
        <button size="xs">xs</button>
        <button size="sm">sm</button>
        <button size="md">md</button>
        <button size="lg">lg</button>
        <button width="140.0">width 140</button>
    </layout>
    <layout main_dir="left_to_right" item_spacing.x="8.0">
        <button :disabled="!can_increment" @click="increment">Increment ({{ count }})</button>
        <button variant="outline" @click="reset">Reset</button>
        <button disabled="true">Disabled</button>
        <!-- Loading ignores clicks but keeps keyboard focus. -->
        <button variant="surface" :loading="enabled">Loading while enabled</button>
    </layout>
    <!-- Icons come from .bind(); an icon-only button needs aria_label. A <tooltip> shows on
         hover and keyboard focus. -->
    <layout main_dir="left_to_right" item_spacing.x="8.0" cross_align="center">
        <button variant="outline" :icon_left="enabled ? heart : heart_off">Liked: {{ enabled }}</button>
        <tooltip text="Settings">
            <button variant="ghost" :icon_left="settings" aria_label="Settings" />
        </tooltip>
    </layout>
</layout>
```

## 使い方

`button` は `size`（`xs`、`sm`、`md`、`lg`）、`variant`（`solid`、`surface`、`outline`、`ghost`）、`width`、`disabled`、`loading`、`@click` を受け付けます。`:disabled` は登録済みの `bool` を読み取り、`!` で反転できます。

リテラルの `disabled="true"` は `:disabled` と併用できません。`loading` のボタンはスピナーを表示し、クリックには反応しませんが、キーボードフォーカスは保ちます。`disabled` と両方が `true` の場合は `disabled` が優先されます。

`color` は `$theme.colors.red` のようなカラースケールを受け付けます（既定は `primary`）。`size`、`variant`、`color`、`loading` はコロンを付けても使えます。[動的スタイル](dynamic-styling.md)を参照してください。ラベルは補間に対応しています。

`:icon_left` と `:icon_right` は、`.bind` で登録したアイコン（`icon::lucide::HEART` など）か、2 つから選ぶ `cond ? a : b` を受け付けます。アイコンだけのボタンには `aria_label` が必要です。

`aria_label` はスクリーンリーダー向けの名前としてラベルを置き換え、補間も使えます。そのため、複数の Delete ボタンに行ごとの名前を付けられます。[動的スタイル](dynamic-styling.md)のデモを参照してください。ポインタが乗ったときやキーボードフォーカスがあるときにツールチップを表示するには、ボタンを [tooltip](tooltip.md) で包みます。

補間とコロンにも対応しています。

## 属性

これらのほか、要素は `id`、`visible` とディレクティブ `e-if`、`e-else-if`、`e-else`、`e-for` を受け付ける。[構文](syntax.md)を参照。特に記載がなければ、どの属性も `:size` のようなコロン式を受け付ける。

### 基本の属性

| 属性 | 値 | 既定値 | 説明 |
| --- | --- | --- | --- |
| `size` | `xs`、`sm`、`md`、`lg` | `md` | サイズのプリセット。 |
| `variant` | `solid`、`surface`、`outline`、`ghost` | `solid` | 見た目のプリセット。 |
| `color` | `$theme.colors.green` などのカラースケール | `primary` | 色を付ける。 |
| `icon_left` | `.bind` したアイコン、または `cond ? a : b` | なし | 文字の前のアイコン。 |
| `icon_right` | `.bind` したアイコン、または `cond ? a : b` | なし | 文字の後のアイコン。 |
| `width` | 長さ（`f32`） | 内容に合わせる | 固定幅。 |
| `disabled` | `bool` | `false` | 入力を受け付けず、薄く描く。 |
| `loading` | `bool` | `false` | スピナーを表示してクリックを受け付けない。フォーカスは保つ。 |
| `spinner_side` | `start`、`end` | `start` | 読み込みスピナーが置き換えるアイコンの側。 |
| `aria_label` | 文字、補間可 | ボタンの文字 | 文字の代わりにスクリーンリーダーが読む名前。アイコンだけのときは必須。 |

### イベント

| イベント | 発生するタイミング |
| --- | --- |
| `@click` | クリックされたとき、またはフォーカス中に Space か Enter が押されたとき。 |

### スタイルフィールド

コンポーネントの Rust スタイル構造体（`ButtonStyle` など）の各フィールドは、そのパスを名前とする属性になる。`size`、`variant`、`color` が作るプリセットの上に適用され、コロン式も使える。`corner_radius` や余白は全体を指定すると全辺に、`.nw` や `.left` のような部分を指定するとその辺だけに効く。`focus_ring` はテーマに任せる。

| フィールド | 型 |
| --- | --- |
| `palette.fill` | `$theme` の色 |
| `palette.hover_fill` | `$theme` の色 |
| `palette.active_fill` | `$theme` の色 |
| `palette.text_color` | `$theme` の色 |
| `palette.stroke.width` | 長さ（`f32`） |
| `palette.stroke.color` | `$theme` の色 |
| `metrics.min_height` | 長さ（`f32`） |
| `metrics.inner_margin` (`.left` `.right` `.top` `.bottom`) | 余白（`i8`、-128〜127） |
| `metrics.icon_size` | 長さ（`f32`） |
| `metrics.corner_radius` (`.nw` `.ne` `.sw` `.se`) | 角丸（`u8`、0〜255） |
| `metrics.icon_spacing` | 長さ（`f32`） |
| `font.family` | 文字。補間できる。フォント名など |
| `font.size` | 長さ（`f32`） |
| `font.weight` | `medium` などのフォントウェイト |
| `content_align` | `min`、`center`、`max` |


