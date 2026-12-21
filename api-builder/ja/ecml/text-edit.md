# text_edit

String の model にバインドする 1 行または複数行の入力欄。

```ecml
<layout item_spacing.y="8.0">
    <text_edit id="name" e-model="name" hint_text="Your name" width="260.0" />
    <text_edit e-model="name" variant="subtle" size="sm" width="260.0" hint_text="Same model, subtle" />
    <text_edit e-model="name" variant="flushed" :disabled="!enabled" width="260.0" hint_text="Enabled by the switch" />
    <text_edit e-model="name" :read_only="!enabled" color="$theme.colors.green" width="260.0"
               hint_text="Read-only while the switch is off" />
    <text_edit e-model="name" password width="260.0" hint_text="Password" />
    <text_edit e-model="name" invalid width="260.0" hint_text="Invalid" />
    <!-- multiline shows at least rows lines and grows to max_rows, then scrolls. -->
    <text_edit id="notes" e-model="notes" multiline desired_rows="2" max_rows="4" width="260.0"
               hint_text="Notes" aria_label="Notes" />
    <layout main_dir="left_to_right" item_spacing.x="8.0" cross_align="center">
        <switch e-model="enabled" />
        <text>Hello, {{ name }}</text>
    </layout>
</layout>
```

## 使い方

`text_edit` は `e-model` で `String` の `model` を編集し、`size`、`variant`（`subtle`、`outline`、`flushed`）、`color`（`$theme.colors.red` のようなカラースケール）、`width`、`hint_text`、`disabled`、`read_only`、`invalid` を受け付けます。

読み取り専用の入力欄はフォーカス、選択、コピーができますが、編集はできず、イベントも発火しません。`invalid` は `select` と同じく赤い無効状態の枠線を描き、値が無効であることをスクリーンリーダーに伝えます。

`password` はテキストを隠し、表示切り替えボタンを追加します。`password_toggle_aria_label` でそのボタンのスクリーンリーダー向けの名前をローカライズできます（既定は "`Show` `password`"）。

`size`、`variant`、`color`、`disabled`、`read_only`、`invalid`、`password` はコロンを付けても使えます。`hint_text` と切り替えボタンの名前は補間に対応しています。`width` を指定しない場合は利用可能な幅を使います。

`@submit`、`@cancel`、`@blur`、`autofocus` にも対応しています。下の「イベント」を参照してください。`multiline` を付けると複数行の入力欄になります。

`desired_rows` は最低限表示する行数（既定は 4）、`max_rows` は枠内でスクロールし始めるまでに伸びる行数です（既定は 5、`none` で無制限）。`password` と `@submit` は単一行のみです。見えるラベルがない場合は、`aria_label` でスクリーンリーダー向けの名前を付けます。

`hint_text` は入力すると消えるので名前の代わりにはなりません。編集可能なコントロールには明示的な `id` を付けると、テンプレートを編集してもフォーカスとカーソルが保たれます。

## イベント

フォーカスのある `text_edit` は、フォーカスを失うたびにイベントを 1 つ発生させます。Enter では `@submit`、`Esc` では `@cancel`、それ以外（別の場所のクリックや Tab など）では `@blur` です。

専用のイベントが登録されていない場合は `@blur` が代わりに発生するため、`@submit="save"` `@blur="save"` は一度だけ保存します。handler は引数を取らず、`todo.save` のような行 handler も使えます。

描画の後に 1 フレームにつき一度だけ実行され、同じフレームで入力したテキストを読み取れます。`@submit` を持つ入力欄は Enter の後もフォーカスを保つので、続けて次の項目を入力できます。`autofocus="true"` は入力欄が現れたときにフォーカスします。

最初の表示時、`e-if` でその分岐が選ばれたとき、その行が追加されたときです。無効な入力欄はイベントを発生させません。複数行の入力欄は Enter で改行するため `@submit` を受け付けません。Escape では引き続き `@cancel` が発生します。

```ecml
<layout item_spacing.y="8.0">
    <text_edit id="event_name" e-model="name" width="300.0" hint_text="Type, then press Enter, Escape or Tab"
               @submit="submitted" @cancel="cancelled" @blur="blurred" />
    <text>{{ last_event }}</text>
    <layout main_dir="left_to_right" item_spacing.x="8.0" cross_align="center">
        <switch e-model="show_focus" />
        <text>Show a field with autofocus</text>
    </layout>
    <text_edit e-if="show_focus" id="autofocus" e-model="name" width="300.0" autofocus="true"
               hint_text="Focused as soon as it appears" />
</layout>
```

## 属性

これらのほか、要素は `id`、`visible` とディレクティブ `e-if`、`e-else-if`、`e-else`、`e-for` を受け付ける。[構文](syntax.md)を参照。特に記載がなければ、どの属性も `:size` のようなコロン式を受け付ける。

### 基本の属性

| 属性 | 値 | 既定値 | 説明 |
| --- | --- | --- | --- |
| `size` | `xs`、`sm`、`md`、`lg` | `md` | サイズのプリセット。 |
| `variant` | `subtle`、`outline`、`flushed` | `outline` | 見た目のプリセット。 |
| `color` | `$theme.colors.green` などのカラースケール | `primary` | 色を付ける。 |
| `width` | 長さ（`f32`） | 使える幅 | 固定幅。 |
| `hint_text` | 文字、補間可 | なし | 何も入っていないときに表示する。 |
| `disabled` | `bool` | `false` | 入力を受け付けず、薄く描く。 |
| `read_only` | `bool` | `false` | フォーカス、選択、コピーはできるが編集はできない。イベントは発生しない。 |
| `invalid` | `bool` | `false` | 無効な値の枠線を描き、スクリーンリーダーに値が無効だと伝える。 |
| `password` | `bool` | `false` | 文字を隠し、表示ボタンを付ける。1 行のみ。 |
| `password_toggle_aria_label` | 文字、補間可 | `Show password` | 表示ボタンのスクリーンリーダー用の名前。 |
| `aria_label` | 文字、補間可 | なし | スクリーンリーダー用の名前。描画はされない。 |
| `multiline` | 属性名だけ、または `true`、`false` | `false` | 複数行。Enter で改行する。 `:` 形式は使えない。 |
| `desired_rows` | 1 以上の整数 | `4` | 複数行の入力欄が最低限表示する行数。 |
| `max_rows` | 整数、または `none` | `5` | 複数行の入力欄がスクロールし始めるまでに伸びる行数。 |
| `autofocus` | `true`、`false` | `false` | 表示されたときにフォーカスを取る。 `:` 形式は使えない。 |

### バインディング

| 属性 | 型 | 説明 |
| --- | --- | --- |
| `e-model` | `String` | 文字。その場で編集される。 |

### イベント

| イベント | 発生するタイミング |
| --- | --- |
| `@submit` | Enter が押されたとき。入力欄はフォーカスを保つ。1 行のみ。 |
| `@cancel` | Escape が押されたとき。 |
| `@blur` | それ以外の方法でフォーカスを失ったとき、または押されたキーのハンドラーがないとき。 |

### スタイルフィールド

コンポーネントの Rust スタイル構造体（`ButtonStyle` など）の各フィールドは、そのパスを名前とする属性になる。`size`、`variant`、`color` が作るプリセットの上に適用され、コロン式も使える。`corner_radius` や余白は全体を指定すると全辺に、`.nw` や `.left` のような部分を指定するとその辺だけに効く。`focus_ring` はテーマに任せる。

| フィールド | 型 |
| --- | --- |
| `inner_margin` (`.left` `.right` `.top` `.bottom`) | 余白（`i8`、-128〜127） |
| `min_height` | 長さ（`f32`） |
| `corner_radius` (`.nw` `.ne` `.sw` `.se`) | 角丸（`u8`、0〜255） |
| `font.family` | 文字。補間できる。フォント名など |
| `font.size` | 長さ（`f32`） |
| `font.weight` | `medium` などのフォントウェイト |
| `palette.fill` | `$theme` の色 |
| `palette.hover_fill` | `$theme` の色 |
| `palette.focus_fill` | `$theme` の色 |
| `palette.text_color` | `$theme` の色 |
| `palette.hint_text_color` | `$theme` の色 |
| `palette.stroke.width` | 長さ（`f32`） |
| `palette.stroke.color` | `$theme` の色 |
| `palette.hover_stroke.width` | 長さ（`f32`） |
| `palette.hover_stroke.color` | `$theme` の色 |
| `palette.focus_stroke.width` | 長さ（`f32`） |
| `palette.focus_stroke.color` | `$theme` の色 |
| `palette.invalid_stroke.width` | 長さ（`f32`） |
| `palette.invalid_stroke.color` | `$theme` の色 |
| `password_toggle_style.width` | 長さ（`f32`） |
| `password_toggle_style.height` | 長さ（`f32`） |
| `password_toggle_style.icon_size` | 長さ（`f32`） |
| `password_toggle_style.corner_radius` (`.nw` `.ne` `.sw` `.se`) | 角丸（`u8`、0〜255） |
| `password_toggle_style.palette.fill` | `$theme` の色 |
| `password_toggle_style.palette.hover_fill` | `$theme` の色 |
| `password_toggle_style.palette.active_fill` | `$theme` の色 |
| `password_toggle_style.palette.text_color` | `$theme` の色 |
| `password_toggle_style.palette.stroke.width` | 長さ（`f32`） |
| `password_toggle_style.palette.stroke.color` | `$theme` の色 |


