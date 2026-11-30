---
title: CodeInput 验证码输入
createTime: 2025/10/31 14:37:50
permalink: /components/codeInput.html
---

<Simulator url="/pages/components/code-input"></Simulator>

用于短信验证码等场景，按位数分格展示输入内容，也可与键盘组件配合实现自定义输入。

### 基本使用

`maxlength` 控制输入位数，`v-model` 绑定输入值；输入内容改变触发 `change`，位数输满触发 `finish`。

```html
<un-code-input v-model="value" :maxlength="4" @change="onChange" @finish="onFinish"></un-code-input>
```

```ts
import { ref } from 'vue'

const value = ref('')

const onChange = (val: string) => {
    console.log('change', val)
}

const onFinish = (val: string) => {
    console.log('finish', val)
}
```

### 横线模式

`mode` 默认为 `box`（方框），设为 `line` 时底部显示横线；`bold` 让文字与横线加粗。

```html
<un-code-input v-model="value" mode="line" :maxlength="4" :bold="true"></un-code-input>
```

### 字符间距与细边框

`space` 控制字符间距，设为 `0` 时各方框合并为一个整体；`hairline` 使用细边框。

```html
<un-code-input v-model="value" mode="box" :space="0" :maxlength="4" :hairline="true"></un-code-input>
```

### 颜色与背景

`color` 设置文字与光标颜色，`border-color` 设置边框与横线颜色，`bg-color` 设置背景色，`size` 与 `round` 控制单格尺寸和圆角。

```html
<un-code-input
    v-model="value"
    mode="box"
    :space="0"
    :maxlength="4"
    :hairline="true"
    color="#f56c6c"
    border-color="#f56c6c"
></un-code-input>

<un-code-input
    v-model="value"
    :size="40"
    :maxlength="4"
    :round="5"
    bg-color="#f3f3f3"
    border-color="none"
></un-code-input>

<un-code-input
    v-model="value"
    mode="line"
    :size="30"
    :maxlength="4"
    :hairline="true"
    color="#3c9cff"
    border-color="#3c9cff"
></un-code-input>
```

### 圆点模式

`dot` 为 `true` 时输入内容以圆点代替显示，事件中仍返回真实值。

```html
<un-code-input v-model="value" mode="box" :dot="true" :space="0" :maxlength="4" :hairline="true"></un-code-input>
```

### 预置内容

通过 `v-model` 传入初始值可预填内容，`font-size` 调整文字大小。

```html
<un-code-input v-model="value" mode="box" :space="0" :maxlength="4" :hairline="true" :font-size="17"></un-code-input>
```

```ts
const value = ref('123')
```

### API

### Props

| 参数 | 说明 | 类型 | 默认值 |
| :--- | :--- | :--- | :--- |
| modelValue | 绑定值，支持 `v-model` | String \| Number | - |
| type | 输入框类型：text / number | String | number |
| confirmType | 键盘右下角按钮文字：send / search / next / go / done | String | done |
| confirmHold | 点击右下角按钮时是否保持键盘不收起 | Boolean | false |
| adjustPosition | 键盘弹起时是否自动上推页面 | Boolean | true |
| maxlength | 输入位数 | String \| Number | 6 |
| dot | 是否用圆点替代输入内容 | Boolean | false |
| mode | 展示模式：box / line | String | box |
| hairline | 是否细边框 | Boolean | false |
| space | 字符间距 | String \| Number | 10 |
| focus | 是否自动获取焦点 | Boolean | true |
| bold | 文字与横线是否加粗 | Boolean | false |
| color | 文字与光标颜色 | String | - |
| fontSize | 文字大小，单位 px | String \| Number | 18 |
| size | 单个输入框宽高，宽等于高 | String \| Number | 35 |
| disabledKeyboard | 是否禁止点击输入框唤起系统键盘 | Boolean | false |
| disabledDot | 是否禁止输入 “.” 符号 | Boolean | true |
| borderColor | 边框与横线颜色，`none` 表示不显示 | String | - |
| bgColor | 输入框背景色 | String | - |
| round | 圆角 | String \| Number | 4 |

### Events

| 事件名 | 说明 | 回调参数 |
| :--- | :--- | :--- |
| change | 输入内容改变时触发 | value：当前输入值 |
| finish | 输入位数达到 `maxlength` 时触发 | value：当前输入值 |
| update:modelValue | `v-model` 同步 | value：当前输入值 |
