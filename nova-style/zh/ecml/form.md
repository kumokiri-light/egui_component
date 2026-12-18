# form

一起校验、全部有效后才能提交的一组字段。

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

## 用法

`form` 使用 Rust 的 `form` 模块校验字段。

状态就是草稿：控件照常通过 `e-model` 写入状态，`<field validate="name">` 指定一个在 Rust 中用 `.validator(name, |state| ...)` 注册的校验函数，循环里用 `alias.name` 指定行的校验函数。

组件通过 `Validator` `prop` 接收校验函数，调用方写 `:rule="name"`，所以输入组件能参与调用方的表单。校验函数返回 `Err` 表示要显示的错误；它读取整个状态，所以可以比较两个字段。字段失去焦点后，或尝试提交之后，会显示错误，其中的 `text_edit` 或 `select` 也会标红。

表单里的 `@click="$submit"`（或任何处理器属性）会校验所有字段，全部通过后执行 `@submit`；在单行输入框里按 Enter 也会提交，除非 `submit_on_enter` 为 `false`。`$reset` 会清除提交尝试并执行 `@reset`，由 Rust 恢复草稿。

在表单外面，例如对话框的 `footer` 里，按钮用 `id` 指定表单：`$submit.<id>` 和 `$reset.<id>`。表单不能嵌套。

## 属性

除了下面这些，元素还接受 `id`、`visible` 以及指令 `e-if`、`e-else-if`、`e-else` 和 `e-for`，见[语法](syntax.md)。除非另有标注，每个属性也接受冒号表达式，例如 `:size`。

### 基本属性

| 属性 | 取值 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `submit_on_enter` | `bool` | `true` | 在单行输入框里按 Enter 提交。 |

### 事件

| 事件 | 触发时机 |
| --- | --- |
| `@submit` | `$submit` 之后所有字段都通过了校验。 |
| `@reset` | 执行了 `$reset`，用于恢复草稿。 |


