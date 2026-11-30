---
title: NumberBox 步进器
createTime: 2025/10/31 14:37:50
permalink: /components/numberBox.html
---

<Simulator url="/pages/components/number-box"></Simulator>

步进器由减少按钮、输入框和增加按钮组成，用于在限定范围内调整数字，常见于商品数量选择等场景。

### 基本用法

`v-model` 双向绑定当前值，`change` 事件返回 `{ value, name }`：

```html
<un-number-box v-model="value" :step="1" @change="onChange"></un-number-box>
```

```ts
import { ref } from 'vue'

const value = ref(3)

const onChange = (event: any) => {
    console.log(event.value, event.name)
}
```

### 步长与范围

`step` 设置每次加减的步长，`min` / `max` 限制可取的最小值与最大值：

```html
<un-number-box v-model="value" :step="2"></un-number-box>

<un-number-box v-model="value" :min="5" :max="8"></un-number-box>
```

### 整数与小数位

`integer` 只允许输入整数；`decimal-length` 固定显示的小数位数，可配合小数步长使用：

```html
<un-number-box v-model="value" integer></un-number-box>

<un-number-box v-model="value" :step="0.2" :decimal-length="1"></un-number-box>
```

### 禁用状态

- `disabled` 禁用全部操作；
- `disabled-input` 只禁用输入框，仍可通过按钮加减；
- `disable-plus` / `disable-minus` 单独禁用增加或减少按钮；
- `long-press` 为 `false` 时长按不再连续加减。

```html
<un-number-box v-model="value" disabled></un-number-box>

<un-number-box v-model="value" :disabled-input="true"></un-number-box>

<un-number-box v-model="value" :disable-plus="true"></un-number-box>

<un-number-box v-model="value" :long-press="false"></un-number-box>
```

### 异步变更

`async-change` 为 `true` 时组件不直接修改值，需在 `change` 回调中手动赋值：

```html
<un-number-box v-model="value" :async-change="asyncChange" @change="onChange"></un-number-box>
```

```ts
const asyncChange = ref(true)

const onChange = (event: any) => {
    asyncChange.value = false
    setTimeout(() => {
        value.value = event.value
        asyncChange.value = true
    }, 1500)
}
```

### 自定义样式

`button-size`、`icon-size`、`color`、`bg-color`、`border-radius`、`input-bg-color` 控制外观：

```html
<un-number-box
    v-model="value"
    color="#ffffff"
    bg-color="#1677ff"
    :button-size="36"
    :icon-size="16"
></un-number-box>

<un-number-box
    v-model="value"
    :border-radius="100"
    input-bg-color="transparent"
    bg-color="#f0f0f0"
></un-number-box>
```

### 自定义插槽

`minus`、`input`、`plus` 插槽可替换两侧按钮与输入框的内容：

```html
<un-number-box v-model="value" :min="0" :show-minus="value > 0">
    <template #minus>
        <view class="custom-minus">
            <un-icon name="minus" :size="12"></un-icon>
        </view>
    </template>
    <template #input>
        <text class="custom-input">{{ value }}</text>
    </template>
    <template #plus>
        <view class="custom-plus">
            <un-icon name="plus" :size="12" color="#ffffff"></un-icon>
        </view>
    </template>
</un-number-box>
```

### API

### Props

| 参数 | 说明 | 类型 | 默认值 |
| :--- | :--- | :--- | :--- |
| modelValue | 当前值，支持 `v-model` | Number | 0 |
| name | 标识，`change` / `plus` / `minus` 事件会原样返回 | String \| Number | '' |
| min | 可输入的最小值 | String \| Number | 1 |
| max | 可输入的最大值 | String \| Number | Number.MAX_SAFE_INTEGER |
| step | 步长，支持小数 | String \| Number | 1 |
| integer | 是否只允许输入整数 | Boolean | false |
| decimalLength | 显示的小数位数，0 表示不限制 | String \| Number | 0 |
| disabled | 是否禁用全部操作 | Boolean | false |
| disabledInput | 是否禁用输入框 | Boolean | false |
| disablePlus | 是否单独禁用增加按钮 | Boolean | false |
| disableMinus | 是否单独禁用减少按钮 | Boolean | false |
| asyncChange | 是否开启异步变更，开启后需手动控制输入值 | Boolean | false |
| longPress | 是否允许长按连续加减 | Boolean | true |
| showMinus | 是否显示减少按钮 | Boolean | true |
| showPlus | 是否显示增加按钮 | Boolean | true |
| width | 按钮宽度，数值单位 px | String \| Number | '' |
| height | 按钮高度，数值单位 px | String \| Number | '' |
| buttonSize | 按钮尺寸，数值单位 px | String \| Number | '' |
| borderRadius | 按钮圆角，数值单位 px | String \| Number | '' |
| inputWidth | 输入框宽度，数值单位 px | String \| Number | '' |
| inputBgColor | 输入框背景色，优先级高于 `bgColor` | String | '' |
| bgColor | 按钮与输入框背景色 | String | '' |
| color | 按钮图标与输入文字颜色 | String | '' |
| iconSize | 图标字号 | String \| Number | 15 |
| disableBgColor | 禁用状态下的背景色 | String | '' |
| disableColor | 禁用状态下的文字颜色 | String | '' |
| cursorSpacing | 输入框与键盘的距离 | String \| Number | 100 |

### Slots

| 插槽名 | 说明 | 参数 |
| :--- | :--- | :--- |
| minus | 减少按钮内容 | disabled：当前是否禁用 |
| input | 输入框内容 | - |
| plus | 增加按钮内容 | disabled：当前是否禁用 |

### Events

| 事件名 | 说明 | 回调参数 |
| :--- | :--- | :--- |
| change | 值变化时触发 | `{ value, name }` |
| plus | 点击增加按钮时触发 | `{ value, name }` |
| minus | 点击减少按钮时触发 | `{ value, name }` |
| overlimit | 到达边界仍继续操作时触发 | type：plus / minus |
| focus | 输入框聚焦时触发 | event：聚焦事件对象 |
| blur | 输入框失去焦点时触发 | event：失焦事件对象 |
| update:modelValue | `v-model` 同步 | value：当前值 |
