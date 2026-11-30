---
title: Input 输入框
createTime: 2025/10/31 14:37:50
permalink: /components/input.html
---

<Simulator url="/pages/components/input"></Simulator>

输入框用于接收用户输入，支持多种输入类型、边框样式、图标与前后置插槽。

### 基本用法

通过 `v-model` 绑定输入值，`placeholder` 设置占位文字，`border` 控制边框样式：

```html
<un-input v-model="value" placeholder="请输入内容" border="surround" @change="onChange"></un-input>
```

```ts
import { ref } from 'vue'

const value = ref('')

const onChange = (val: string) => {
    console.log('输入内容：', val)
}
```

### 可清空

`clearable` 为 `true` 时，输入框有内容会显示清空按钮：

```html
<un-input v-model="value" placeholder="请输入内容" border="surround" :clearable="true"></un-input>
```

### 数字键盘

`type` 设为 `number` 时弹出数字键盘：

```html
<un-input v-model="value" placeholder="请输入内容" border="surround" type="number" :clearable="true"></un-input>
```

### 密码输入

`password` 为 `true` 时内容以圆点显示，并默认展示密码切换图标（`show-password-toggle` 默认为 `true`）：

```html
<un-input v-model="value" placeholder="请输入内容" border="surround" :password="true" :clearable="true"></un-input>
```

### 边框与背景

- `border` 支持 `surround`（四周边框）/ `bottom`（底部下划线）/ `none`（无边框）；
- `background-color` 设置背景色。

```html
<un-input v-model="value" placeholder="请输入内容" background-color="#f5f5f5" border="none" :clearable="true"></un-input>

<un-input v-model="value" placeholder="请输入内容" border="bottom" :clearable="true"></un-input>
```

### 只读与禁用

`readonly` 只读但样式不变，`disabled` 禁用并置灰：

```html
<un-input placeholder="只读状态" border="surround" :readonly="true" @click="onClick"></un-input>

<un-input placeholder="禁用状态" border="surround" :disabled="true" @click="onClick"></un-input>
```

```ts
const onClick = () => {
    console.log('点击输入框')
}
```

### 圆形

`shape` 设为 `circle` 时输入框为圆形：

```html
<un-input v-model="value" placeholder="请输入内容" border="surround" shape="circle"></un-input>
```

### 前置与后置图标

`prefix-icon` / `suffix-icon` 设置图标名称，`prefix-icon-style` / `suffix-icon-style` 设置图标样式：

```html
<un-input placeholder="前置图标" prefix-icon="search" prefix-icon-style="font-size: 22px;color: #909399"></un-input>

<un-input placeholder="后置图标" suffix-icon="map-fill" suffix-icon-style="color: #909399"></un-input>
```

### 前置与后置插槽

`prefix` 插槽自定义前置内容，`suffix` 插槽自定义后置内容：

```html
<un-input placeholder="前置插槽">
    <template #prefix>
        <un-text text="http://" margin="0 3px 0 0" type="tips"></un-text>
    </template>
</un-input>

<un-input v-model="smscode" placeholder="后置插槽">
    <template #suffix>
        <un-button text="获取验证码" type="success" size="mini"></un-button>
    </template>
</un-input>
```

```ts
const smscode = ref('')
```

### 事件

输入内容变化触发 `change`，点击键盘完成按钮触发 `confirm`，点击清空按钮触发 `clear`：

```html
<un-input
    v-model="value"
    placeholder="请输入内容"
    :clearable="true"
    @change="onChange"
    @confirm="onConfirm"
    @clear="onClear"
></un-input>
```

```ts
const onChange = (val: string) => {
    console.log('change：', val)
}

const onConfirm = (val: string) => {
    console.log('confirm：', val)
}

const onClear = () => {
    console.log('已清空')
}
```

### API

### Props

| 参数 | 说明 | 类型 | 默认值 |
| :--- | :--- | :--- | :--- |
| value | 输入的值 | String \| Number | - |
| modelValue | 输入的值，支持 `v-model` | String \| Number | - |
| type | 输入框类型 | String | text |
| fixed | 是否固定定位 | Boolean | false |
| disabled | 是否禁用 | Boolean | false |
| disabledColor | 禁用状态背景色 | String | - |
| clearable | 是否显示清空按钮 | Boolean | false |
| password | 是否密码类型 | Boolean | false |
| showPasswordToggle | 是否显示密码切换图标 | Boolean | true |
| maxlength | 最大输入长度，-1 不限制 | String \| Number | -1 |
| placeholder | 占位文字 | String | - |
| placeholderClass | 占位文字样式类 | String | - |
| placeholderStyle | 占位文字样式 | String \| Object | - |
| confirmType | 键盘右下角按钮文字 | String | done |
| confirmHold | 点击右下角按钮时是否保持键盘不收起 | Boolean | false |
| holdKeyboard | 聚焦时点击页面是否保持键盘 | Boolean | false |
| focus | 是否自动获取焦点 | Boolean | false |
| autoBlur | 键盘收起时是否自动失去焦点 | Boolean | false |
| disableDefaultPadding | 是否去掉默认内边距 | Boolean | false |
| alwaysEmbed | 是否强制 input 处于同层状态 | Boolean | false |
| cursor | 聚焦时光标位置 | String \| Number | -1 |
| cursorColor | 光标颜色 | String | - |
| cursorSpacing | 输入框底部与键盘的距离 | String \| Number | 30 |
| selectionStart | 光标起始位置 | String \| Number | -1 |
| selectionEnd | 光标结束位置 | String \| Number | -1 |
| adjustPosition | 键盘弹起时是否自动上推页面 | Boolean | true |
| inputAlign | 内容对齐方式：left / center / right | String | - |
| fontSize | 字体大小 | String \| Number | - |
| color | 字体颜色 | String | - |
| prefixIcon | 前置图标名称 | String | - |
| prefixIconStyle | 前置图标样式 | String \| Object | - |
| suffixIcon | 后置图标名称 | String | - |
| suffixIconStyle | 后置图标样式 | String \| Object | - |
| hairline | 是否显示细边框 | Boolean | true |
| border | 边框类型：surround / bottom / none | String | surround |
| readonly | 是否只读 | Boolean | false |
| shape | 形状：square / circle | String | square |
| formatter | 输入内容格式化函数 | Function | (value) => value |
| ignoreCompositionEvent | 是否忽略文本合成系统事件 | Boolean | false |
| clearIconColor | 清空按钮图标颜色 | String | - |
| eyeIconSize | 密码切换图标大小 | String \| Number | 20 |
| backgroundColor | 背景颜色 | String | - |
| autoFocus | 是否自动获取焦点 | Boolean | false |
| round | 圆角值 | String \| Number | - |
| borderColor | 边框颜色 | String | - |
| inputmode | 输入类型提示 | String | text |
| height | 输入框高度 | String \| Number | - |
| customStyle | 自定义样式 | String \| Object | - |

### Events

| 事件名 | 说明 | 回调参数 |
| :--- | :--- | :--- |
| change | 输入内容变化时触发 | value：格式化后的内容 |
| confirm | 点击键盘完成按钮时触发 | value：当前内容 |
| clear | 点击清空按钮时触发 | - |
| click | 点击输入框时触发 | - |
| focus | 输入框聚焦时触发 | event：聚焦事件对象 |
| blur | 输入框失焦时触发 | event：失焦事件对象 |
| keyboardheightchange | 键盘高度变化时触发 | event：键盘高度事件对象 |
| update:modelValue | `v-model` 同步 | value：当前内容 |

### Slots

| 插槽名 | 说明 | 参数 |
| :--- | :--- | :--- |
| prefix | 输入框前置内容 | - |
| suffix | 输入框后置内容 | - |
