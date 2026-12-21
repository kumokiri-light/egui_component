# 動的スタイル

属性には定数か、コロンを付けて描画時に評価される式を書けます。

```ecml
<layout item_spacing.y="12.0">
    <!-- Constant values: a word, or a $theme path that mirrors the Rust Theme fields. -->
    <text color="$theme.colors.primary.l6" underline="true">A constant theme color with an underline</text>
    <!-- :attr takes cond ? value : value; words are quoted and conditions may use !, && and ||. -->
    <layout e-for="todo in todos" id="styled_row" main_dir="left_to_right" item_spacing.x="8.0" cross_align="center">
        <checkbox e-model="todo.done" aria_label="{{ todo.title }}" />
        <text :color="todo.done ? $theme.colors.gray.l6 : $theme.colors.fg.base"
              :strikethrough="todo.done">{{ todo.title }}</text>
        <!-- Shown while the pointer or keyboard focus is in this row; visible keeps the space. -->
        <button size="sm" variant="ghost" aria_label="Delete {{ todo.title }}"
                :visible="$contains_pointer.styled_row || $contains_focus.styled_row"
                @click="todo.remove">Delete</button>
    </layout>
    <layout main_dir="left_to_right" item_spacing.x="8.0" cross_align="center">
        <switch size="sm" e-model="enabled" />
        <button :variant="enabled ? 'solid' : 'outline'" color="$theme.colors.red">Follows the switch</button>
        <!-- Conditions chain: the first true one picks the value. -->
        <button :variant="!enabled ? 'ghost' : at_limit ? 'surface' : 'solid'"
                :size="enabled ? 'md' : 'sm'">Chained</button>
    </layout>
    <!-- Numbers are Rust literals of the egui field's type (f32 needs 8.0); a binding must
         have that type too. Rust computes indent as an i8; the template only uses it. -->
    <layout main_dir="left_to_right" item_spacing.x="8.0" cross_align="center">
        <button size="sm" variant="outline" @click="increment">Indent more</button>
        <button size="sm" variant="ghost" @click="reset">Reset</button>
        <frame :inner_margin.left="indent" inner_margin.right="8" inner_margin.top="4" inner_margin.bottom="4"
               corner_radius="4" fill="$theme.colors.gray.l1">
            <text>inner_margin.left = {{ indent }}</text>
        </frame>
    </layout>
    <!-- Style fields: any field of the component's Rust Style, by its field path, over the
         preset. A part such as corner_radius.ne wins over the whole corner_radius. -->
    <layout main_dir="left_to_right" item_spacing.x="8.0" cross_align="center">
        <button metrics.min_height="40.0" metrics.inner_margin.left="20" metrics.inner_margin.right="20" metrics.corner_radius="20" metrics.corner_radius.ne="4"
                palette.fill="$theme.colors.orange.l5"
                :palette.hover_fill="enabled ? $theme.colors.orange.l6 : $theme.colors.gray.l6"
                palette.text_color="$theme.colors.orange.foreground">Pill button</button>
        <switch e-model="enabled" width="48.0" height="24.0" on_fill="$theme.colors.green.l6" />
        <card frame.inner_margin="6" frame.fill="$theme.colors.blue.l1">
            <text size="sm">card frame.*</text>
        </card>
    </layout>
    <!-- Text attributes take quoted text in an expression; it may interpolate with {{ }}. -->
    <text_edit e-model="name" width="260.0" :disabled="!enabled"
               :hint_text="enabled ? 'Type your name' : 'Turn the switch on to type'" />
</layout>
```

## 使い方

スタイル属性には定数を書くか、コロンを付けて式を書きます。定数は `variant="ghost"` のような単語か、`color="$theme.colors.gray.l6"` のようなテーマのパスです。

`$theme` は予約語で、そのパスは Rust の `Theme` のフィールドと同じです（`$theme.colors.<スケール>.<foreground|l0..l9>`、`$theme.colors.<bg|fg>.<base|subtle|accent>`、スケール全体が必要な場合は `$theme.colors.<スケール>`）。

テンプレートのコンパイル時に検査され、リフレクションは行いません。:属性 では単語を引用符で囲み、`cond ? 値 : 値` で値を選べます。`cond` は `e-if` と同じ条件で、`true`、`false`、登録済みの `bool` を `!` で反転したり `&&` と `||` でつなげたりできます。

`:variant="a ? 'solid' : b ? 'surface' : 'ghost'"` のように条件を連ねることができ、最初に真になったものが使われます。`:strikethrough` のような `bool` 属性には条件を直接書きます。

`width`、`item_spacing.y`、`inner_margin` のような数値属性には、egui のフィールドと同じ型の Rust リテラルを書きます。

`f32` のフィールドには 8 ではなく `8.0` が必要で、余白には 4 や `4_i8` のような `i8` の整数を書き、サフィックスを付ける場合は型が一致している必要があります。コロンを付けると、型が完全に一致する binding も使えます。

たとえば `:inner_margin.left="indent"` で、`indent` は `i8` として登録します。Rust で値を計算し、テンプレートはそれを使います。負の幅のように egui が許す範囲を外れた binding の値は、範囲内に収めて報告されます。

テキスト属性（`hint_text`、`aria_label`、`password_toggle_aria_label`、フォントを持つタグの `font.family`）には引用符で囲んだテキストを書き、`text` 要素と同じように補間されます。

たとえば `:hint_text="enabled ? 'Your name' : 'Typing is off'"` です。引用符の中の ' は `\'` と書きます。算術、比較、関数呼び出しはありません。計算は Rust の `bind` getter で行ってください。

同じ要素で定数の属性と対応する :属性 を併用することはできません。条件には `$contains_pointer.<id>` も書けます。ポインターがその要素の上にあるとき `true` になり、egui の `contains_pointer()` に対応するので、中の子ボタンの上でも `true` です。

要素の前フレームの領域を読むため、前の要素が後ろの要素に従うこともでき、1 フレーム遅れます。`id` はその場所で 1 つの要素を指す必要があります。ループの外にあるか、同じ行の中にある要素です。

`$contains_focus.<id>` は、キーボードフォーカスがその要素の中のコントロールにあるとき `true` になり、CSS の `:focus-within` に相当します。

ホバー時だけ表示するコントロールには `:visible="$contains_pointer.row || $contains_focus.row"` と書くと、Tab でも届きます。行の最初のコントロールにフォーカスすると表示され、次の Tab でそこに移ります。

すべての要素は `visible` または `:visible` を受け付けます。`false` のときは場所を保ったまま描画も反応もしません。`e-if` は要素を取り除きます。ホバーによる変化でホバー中の要素を動かさないでください（`e-if` ではなく `visible` を使い、サイズを変えない）。

動かすとポインターから外れ、毎フレームちらつくことがあります。
