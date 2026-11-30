---
title: Amount 金融数字
createTime: 2025/10/31 14:37:50
permalink: /components/amount.html
---

<Simulator url="/pages/components/amount"></Simulator>

用于展示金额、价格等金融数字，支持精度取舍、分隔符、金融符号、中文大写以及数值变化动画。

### 基础用法

`value` 绑定金额，默认保留两位小数并显示 `￥` 符号：

```html
<un-amount :value="value"></un-amount>
```

```ts
import { ref } from 'vue'

const value = ref(1234.125)
```

### 数值变化动画

`transition` 开启数值变化动画，`duration` 控制动画时长（单位 ms，默认 1000）：

```html
<un-amount :value="animationValue" :transition="true"></un-amount>
<un-button text="开始动画" size="small" type="primary" @click="startAnimation"></un-button>
```

```ts
import { ref } from 'vue'

const animationValue = ref(0)

const startAnimation = () => {
    animationValue.value = Math.floor(Math.random() * 1000000)
}
```

### 分隔符

开启 `show-separator` 后按 `separator-digits` 分组，`4` 为万分位、`3` 为千分位，分隔符由 `separator` 指定（默认 `,`）：

```html
<un-amount :value="123456.123" :show-separator="true"></un-amount>
<un-amount :value="123456.123" :show-separator="true" :separator-digits="3"></un-amount>
```

### 精度与小数

`precision` 控制小数位数，`round-up` 为 `false` 时直接舍去多余位数，`show-decimal` 可整体隐藏小数部分：

```html
<un-amount :value="123456.789" :precision="1"></un-amount>
<un-amount :value="123456.123" :precision="3"></un-amount>
<un-amount :value="123456.789" :show-decimal="false"></un-amount>
```

### 金融符号与样式

`symbol` 设置符号内容，`reverse` 把符号移到金额之后，`show-symbol` 控制是否显示；`symbol-size`、`symbol-color`、`decimal-size`、`color` 分别定制对应部分：

```html
<un-amount :value="123456.123" symbol="￥"></un-amount>
<un-amount :value="123456.123" symbol="￥" :reverse="true"></un-amount>
<un-amount :value="123456.123" :show-symbol="false"></un-amount>
<un-amount :value="123456.123" :symbol-size="15" symbol-color="red" :decimal-size="20"></un-amount>
```

### 中文大写

`capital` 为 `true` 时把金额转换为中文大写，此时符号与小数部分不再单独渲染：

```html
<un-amount :value="11.123" :capital="true"></un-amount>
```

### 自定义内容

`default` 插槽可完全自定义渲染，插槽参数 `integer`、`decimal`、`capital` 分别为整数部分、小数部分与中文大写：

```html
<un-amount :value="12345.125" :show-separator="true">
    <template #default="{ integer, decimal }">
        <text>{{ integer }}.{{ decimal }}</text>
    </template>
</un-amount>
```

### API

### Props

| 参数 | 说明 | 类型 | 默认值 |
| :--- | :--- | :--- | :--- |
| value | 金额数值 | String \| Number | 0 |
| modelValue | 金额数值，存在时优先于 `value` | String \| Number | null |
| symbol | 金融符号 | String | ￥ |
| reverse | 是否将符号置于金额之后 | Boolean | false |
| precision | 保留的小数位数 | Number | 2 |
| roundUp | 精度取舍是否四舍五入，`false` 为直接舍去 | Boolean | true |
| transition | 数值变化是否使用动画 | Boolean | false |
| duration | 数值变化动画时长，单位 ms | Number | 1000 |
| separatorDigits | 分隔符间隔位数，3 为千分位、4 为万分位 | Number | 4 |
| separator | 分隔符 | String | , |
| showSymbol | 是否显示金融符号 | Boolean | true |
| showDecimal | 是否显示小数部分 | Boolean | true |
| showSeparator | 是否显示分隔符 | Boolean | false |
| capital | 是否转换为中文大写 | Boolean | false |
| size | 整数字号 | String \| Number | '' |
| symbolSize | 金融符号字号 | String \| Number | '' |
| decimalSize | 小数部分字号 | String \| Number | '' |
| color | 通用颜色，作用于整数、符号与小数 | String | '' |
| symbolColor | 金融符号颜色 | String | '' |
| decimalColor | 小数部分颜色 | String | '' |

### Slots

| 插槽名 | 说明 | 参数 |
| :--- | :--- | :--- |
| default | 自定义内容 | integer：整数部分；decimal：小数部分；capital：中文大写 |
