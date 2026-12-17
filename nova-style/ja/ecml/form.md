# form

まとめて検証され、有効になってから送信されるフィールド。

```ecml
<layout item_spacing.y="8.0">
    <!-- The state is the draft: fields write it as usual, and Rust validators read it. -->
    <form id="signup" @submit="sign_up" @reset="clear_signup">
        <layout item_spacing.y="8.0">
            <field label="Email" validate="email_valid">
                <text_edit e-model="email" placeholder="you@example.com" width="220.0" />
            </field>
            <field label="Password" validate="password_long">
                <text_edit e-model="password" input_type="password" width="220.0" />
            </field>
            <!-- A validator reads the whole state, so it can compare two fields. -->
            <field label="Again" validate="passwords_match">
                <text_edit e-model="password_again" input_type="password" width="220.0" />
            </field>
            <layout main_dir="left_to_right" item_spacing.x="8.0">
                <!-- $submit validates every field; @submit runs once all of them pass. -->
                <button @click="$submit">Sign up</button>
                <button variant="ghost" @click="$reset">Reset</button>
            </layout>
        </layout>
    </form>
    <text>{{ form_result }}</text>
    <button variant="outline" @click="open_rename">Rename…</button>
    <dialog e-model="rename_open" title="Rename" width="340.0">
        <form id="rename" @submit="rename">
            <field label="Name" validate="name_required">
                <text_edit e-model="name" width="180.0" />
            </field>
        </form>
        <template #footer>
            <layout main_dir="right_to_left" item_spacing.x="8.0">
                <!-- Outside its form, a button names the form by id. -->
                <button @click="$submit.rename">Save</button>
                <button variant="ghost" @click="$close">Cancel</button>
            </layout>
        </template>
    </dialog>
</layout>
```

## 使い方

`form` は Rust の `form` モジュールでフィールドを検証します。状態がそのまま下書きです。

コントロールはいつもどおり `e-model` で状態に書き込み、`<field validate="name">` は Rust で `.validator(name, |state| ...)` として登録した検証関数を指定します。ループの中では `alias.name` で行の検証関数を指定します。

コンポーネントは `Validator` `prop` で検証関数を受け取り、呼び出し側は `:rule="name"` と書くので、入力コンポーネントも呼び出し側のフォームに参加できます。検証関数は表示するメッセージを `Err` で返します。状態全体を読めるので、2 つのフィールドを比較することもできます。

フィールドはフォーカスを失った後、または送信を試みた後にエラーを表示し、その `text_edit` や `select` も無効の状態で描画されます。フォームの中の `@click="$submit"`（または任意のハンドラー属性）はすべてのフィールドを検証し、すべて通ると `@submit` を実行します。

1 行の入力欄で Enter を押しても送信されます（`submit_on_enter` が `false` の場合を除く）。`$reset` は送信の試みを忘れて `@reset` を実行し、下書きは Rust が元に戻します。

フォームの外、たとえばダイアログの `footer` では、ボタンが `id` でフォームを指定します：`$submit.<id>` と `$reset.<id>`。フォームは入れ子にできません。
