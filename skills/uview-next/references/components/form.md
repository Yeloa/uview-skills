---
title: Form 表单
createTime: 2025/10/31 14:37:50
permalink: /components/form.html
---

<Simulator url="/pages/components/form"></Simulator>

用于表单场景，可组合 `un-input`、`un-select`、`un-radio-group`、`un-checkbox-group` 等输入组件，并进行统一的校验与重置。校验基于普通 JavaScript 对象实现，各端行为一致。

### 基础用法

- `un-form` 通过 `model` 接收表单数据，`un-form-item` 通过 `prop` 指定字段路径；
- 支持点语法取值与嵌套对象，`prop="contact.phone"` 可直接定位子字段；
- `v-model` 直接绑定 `formData.xxx` 即可。

```html
<un-form ref="formRef" :model="formData" :rules="formRules" label-width="80">
    <un-form-item label="姓名" prop="name" required>
        <un-input v-model="formData.name" border="none" placeholder="请输入姓名"></un-input>
    </un-form-item>

    <un-form-item label="电话" prop="contact.phone" required>
        <un-input v-model="formData.contact.phone" border="none" placeholder="请输入电话"></un-input>
    </un-form-item>

    <un-form-item label="性别" prop="sex">
        <un-radio-group v-model="formData.sex">
            <un-radio name="male" label="男"></un-radio>
            <un-radio name="female" label="女"></un-radio>
        </un-radio-group>
    </un-form-item>

    <un-form-item label="爱好" prop="hobby">
        <un-checkbox-group v-model="formData.hobby">
            <un-checkbox name="足球">足球</un-checkbox>
            <un-checkbox name="篮球">篮球</un-checkbox>
        </un-checkbox-group>
    </un-form-item>
</un-form>
```

```ts
import { reactive } from 'vue'

type FormContact = {
    phone: string
}

type FormData = {
    name: string
    sex: 'male' | 'female'
    hobby: string[]
    contact: FormContact
}

const formData = reactive<FormData>({
    name: '',
    sex: 'male',
    hobby: [],
    contact: { phone: '' }
})
```

### 表单校验

1. 给 `un-form` 传入 `rules`；
2. 每个 `un-form-item` 的 `prop` 与规则中的字段名保持一致（支持 `contact.phone` 这类点路径）；
3. 通过 `ref` 调用 `validate()` 获取校验结果。

`rules` 支持两种写法，效果等价：

- 字段名映射：`{ name: rule | rule[] }`；
- 数组形式：`[{ prop: 'name', rules: rule[] }]`。

```ts
import { ref } from 'vue'

const formRef = ref()

const formRules = {
    name: [
        { type: 'string', required: true, message: '请输入姓名', trigger: ['blur', 'change'] },
        { min: 2, max: 20, message: '姓名长度为 2~20 个字符', trigger: ['blur'] }
    ],
    sex: { type: 'string', required: true, message: '请选择性别', trigger: ['change'] },
    hobby: { type: 'array', required: true, message: '请选择爱好', trigger: ['change'] },
    'contact.phone': [
        { required: true, message: '请输入手机号', trigger: ['blur'] },
        { type: 'phone', message: '手机号格式不正确', trigger: ['blur'] }
    ]
}

const submit = () => {
    formRef.value?.validate().then((result: UnValidateResult) => {
        if (result.valid) {
            uni.showToast({ title: '校验通过', icon: 'success' })
        } else {
            uni.showToast({ title: result.errors[0].message, icon: 'none' })
        }
    })
}
```

### 表单重置

- `resetFields()`：把字段恢复为表单初始值，并清空校验信息；
- `setInitialValues(values)`：重新指定初始值（不改变当前数据），之后 `resetFields()` 会恢复到该快照；
- `clearValidate()`：只清空校验信息，可传字段名或字段名数组只清空指定项。

```ts
const reset = () => {
    formRef.value?.resetFields()
}

const clearError = () => {
    formRef.value?.clearValidate(['name', 'contact.phone'])
}
```

### 校验规则

| 参数名 | 说明 | 类型 | 默认值 |
| :--- | :--- | :--- | :--- |
| `trigger` | 触发时机，支持 `change` / `blur` 或数组同时监听 | String \| Array | - |
| `type` | 内置校验类型，详见下方类型表 | String | string |
| `required` | 是否必填（仅校验，不显示星号，星号由 `un-form-item` 的 `required` 控制） | Boolean | false |
| `pattern` | 自定义正则，如 `/\d+/`，不能加引号 | RegExp | - |
| `min` | 最小值：字符串/数组比较长度，数字直接比较 | Number | - |
| `max` | 最大值，规则同 `min` | Number | - |
| `len` | 精确长度，优先级高于 `min` / `max` | Number | - |
| `message` | 校验失败的提示文案 | String | - |
| `same` | 与另一个字段比对，值为目标字段名 | String | - |
| `validator` | 自定义校验函数 | Function | - |

### 内置校验类型

| 类型值 | 说明 |
| :--- | :--- |
| `string` | 字符串（默认） |
| `number` | 数字 |
| `integer` | 整数 |
| `boolean` | 布尔值 |
| `method` | 函数 |
| `regexp` | 正则表达式 |
| `array` | 数组 |
| `object` | 对象 |
| `phone` | 手机号 |
| `password` | 密码（至少 8 位，含大小写字母、数字与特殊字符） |
| `idcard` | 身份证号 |
| `ip` | IPv4 地址 |
| `url` | URL |
| `hex` | 十六进制 |
| `email` | 邮箱 |
| `any` | 任意类型 |

### same 校验

用于「两次输入是否一致」场景，`same` 的值为被比对的字段名：

```ts
const formRules = {
    password: [
        { required: true, message: '请输入密码' },
        { type: 'password', message: '密码格式不正确' }
    ],
    confirmPassword: [
        { required: true, message: '请确认密码' },
        { same: 'password', message: '两次输入的密码不一致' }
    ]
}
```

### 自定义校验函数

`validator(rule, value, callback)`：

- **同步**：返回 `true` 通过，返回 `false` 不通过，不通过时使用该规则的 `message`；
- **异步**：调用 `callback(null)`（或 `callback()`）表示通过，`callback('错误信息')` 表示不通过。

```ts
const formRules = {
    name: [
        { type: 'string', required: true, message: '请填写姓名', trigger: ['blur', 'change'] },
        {
            // 同步校验
            validator: (_rule: any, value: string) => {
                return value.length <= 10
            },
            message: '姓名不能超过 10 个字符',
            trigger: ['blur']
        },
        {
            // 异步校验
            validator: (_rule: any, value: string, callback: (message?: string | null) => void) => {
                setTimeout(() => {
                    if (!/^[\u4e00-\u9fa5]+$/.test(value)) {
                        callback('姓名必须为中文')
                        return
                    }
                    callback(null)
                }, 200)
            },
            trigger: ['blur']
        }
    ]
}
```

### 校验错误提示方式

通过 `un-form` 的 `errorType` 控制：

- `none`（默认）：不提示；
- `message`：在输入框下方以文字提示；
- `toast`：以 toast 弹出，只提示第一个错误；
- `border-bottom`：把表单项底边变红，需开启 `borderBottom`。

```html
<un-form :model="formData" :rules="formRules" error-type="message"></un-form>
```

### API

### Form Props

| 参数 | 说明 | 类型 | 默认值 |
| :--- | :--- | :--- | :--- |
| model | 表单数据对象，支持嵌套 | Object | `{}` |
| rules | 校验规则，字段映射或数组形式 | Object \| Array | `{}` |
| errorType | 错误提示方式：none / message / toast / border-bottom | String | none |
| borderBottom | 是否显示表单项下划线 | Boolean | true |
| borderBottomColor | 下划线颜色 | String | - |
| labelPosition | 标签位置：left / top | String | left |
| labelWidth | 标签宽度，数值单位 px | String \| Number | 80 |
| labelAlign | 标签水平对齐：left / center / right | String | left |
| labelVAlign | 标签垂直对齐：top / middle / bottom | String | middle |
| asteriskPosition | 必填星号位置：left / right | String | left |
| labelStyle | 标签样式 | String \| Object | - |
| customStyle | 自定义样式，作用于表单根节点 | String \| Object | - |

### Form Methods

| 名称 | 说明 | 返回值 |
| :--- | :--- | :--- |
| validate | 校验整个表单 | `Promise<UnValidateResult>` |
| validateField | 校验指定字段（`prop` 值） | `Promise<UnValidateResult>` |
| resetFields | 恢复为初始值并清空校验信息 | void |
| clearValidate | 清空校验信息，可传字段名或数组 | void |
| setInitialValues | 重新设置 `resetFields` 使用的初始值快照 | void |

### Form-item Props

| 参数 | 说明 | 类型 | 默认值 |
| :--- | :--- | :--- | :--- |
| label | 标签文字 | String | - |
| prop | 对应 `model` 的字段路径，支持 `contact.phone` | String | - |
| rules | 该字段的校验规则，与 `un-form` 的规则合并 | Array | [] |
| borderBottom | 是否显示下边框 | Boolean | false |
| borderBottomColor | 下边框颜色 | String | - |
| labelPosition | 标签位置：left / top，默认继承 `un-form` | String | - |
| labelWidth | 标签宽度，默认继承 `un-form`（80） | String \| Number | - |
| labelAlign | 标签水平对齐，默认继承 `un-form` | String | - |
| labelVAlign | 标签垂直对齐，默认继承 `un-form` | String | - |
| labelStyle | 标签样式，默认继承 `un-form` | String \| Object | - |
| asteriskPosition | 必填星号位置，默认继承 `un-form` | String | - |
| required | 是否显示必填星号（仅展示） | Boolean | false |
| rightIcon | 右侧图标或图片地址 | String | - |
| leftIcon | 左侧图标或图片地址 | String | - |
| leftIconStyle | 左侧图标样式 | String \| Object | - |
| customStyle | 自定义样式 | String \| Object | - |

### Form-item Slots

| 名称 | 说明 |
| :--- | :--- |
| default | 表单项内容 |
| right | 右侧内容，如获取验证码按钮 |
| error | 自定义错误提示，作用域参数 `message` |

### Form-item Events

| 事件名 | 说明 | 回调参数 |
| :--- | :--- | :--- |
| click | 点击表单项时触发 | event：`UniEvent` |

### 数据类型

```ts
/** 单个字段的校验错误 */
type UnValidateError = {
    field: string
    message: string
}

/** 表单校验结果 */
type UnValidateResult = {
    valid: boolean
    errors: UnValidateError[]
}
```
