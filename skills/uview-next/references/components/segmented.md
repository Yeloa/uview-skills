---
title: Segmented 分段器
createTime: 2025/10/31 14:37:50
permalink: /components/segmented.html
---

<Simulator url="/pages/components/segmented"></Simulator>

分段选择组件，用于在多个选项中选择一个，需搭配 `un-segmented-item` 使用，支持按钮、卡片、文字三种形态。

### 基础用法

`v-model` 绑定当前选中项索引，默认按钮样式，`shape="circle"` 切换为圆角：

```html
<un-segmented v-model="current">
    <un-segmented-item text="未付款"></un-segmented-item>
    <un-segmented-item text="待评价"></un-segmented-item>
    <un-segmented-item text="已付款"></un-segmented-item>
</un-segmented>

<un-segmented v-model="current" shape="circle">
    <un-segmented-item text="未付款"></un-segmented-item>
    <un-segmented-item text="待评价"></un-segmented-item>
    <un-segmented-item text="已付款"></un-segmented-item>
</un-segmented>
```

```ts
import { ref } from 'vue'

const current = ref(0)
```

### 卡片样式

`type="card"` 使用浅色底槽与滑块，同样支持 `circle` 形状：

```html
<un-segmented v-model="current" type="card">
    <un-segmented-item text="未付款"></un-segmented-item>
    <un-segmented-item text="待评价"></un-segmented-item>
    <un-segmented-item text="已付款"></un-segmented-item>
</un-segmented>

<un-segmented v-model="current" type="card" shape="circle">
    <un-segmented-item text="未付款"></un-segmented-item>
    <un-segmented-item text="待评价"></un-segmented-item>
    <un-segmented-item text="已付款"></un-segmented-item>
</un-segmented>
```

### 文字样式

`type="text"` 仅显示文字与下划线滑块：

```html
<un-segmented v-model="current" type="text">
    <un-segmented-item text="未付款"></un-segmented-item>
    <un-segmented-item text="待评价"></un-segmented-item>
    <un-segmented-item text="已付款"></un-segmented-item>
</un-segmented>
```

### 禁用

`disabled` 禁用整个组件，也可在单个 `un-segmented-item` 上设置 `disabled`：

```html
<un-segmented v-model="current" disabled>
    <un-segmented-item text="未付款"></un-segmented-item>
    <un-segmented-item text="待评价"></un-segmented-item>
    <un-segmented-item text="已付款"></un-segmented-item>
</un-segmented>

<un-segmented v-model="current" type="text">
    <un-segmented-item text="未付款"></un-segmented-item>
    <un-segmented-item text="待评价" disabled></un-segmented-item>
    <un-segmented-item text="已付款"></un-segmented-item>
</un-segmented>
```

### 自定义颜色

`bar-color` 控制滑块与边框颜色，`active-color` 控制选中文字颜色，`color` 控制未选中文字颜色，`bg-color` 设置组件背景：

```html
<un-segmented v-model="current" bar-color="#fa3534" active-color="#ffffff">
    <un-segmented-item text="未付款"></un-segmented-item>
    <un-segmented-item text="待评价"></un-segmented-item>
    <un-segmented-item text="已付款"></un-segmented-item>
</un-segmented>

<un-segmented
    v-model="current"
    type="card"
    shape="circle"
    color="#ffffff"
    active-color="#ff9900"
    bar-color="#ffffff"
    bg-color="#ff9900"
>
    <un-segmented-item text="未付款"></un-segmented-item>
    <un-segmented-item text="待评价"></un-segmented-item>
    <un-segmented-item text="已付款"></un-segmented-item>
</un-segmented>
```

### 受控切换

传入 `value` 由外部控制索引，`change` 事件返回新索引：

```html
<un-segmented :value="current" type="card" @change="onChange">
    <un-segmented-item v-for="(item, index) in options" :key="index" :text="item.name"></un-segmented-item>
</un-segmented>
```

```ts
const current = ref(0)

const options = ref([
    { name: '王者' },
    { name: '青铜' },
    { name: '白银' },
    { name: '黄金' }
])

const onChange = (index: number) => {
    current.value = index
}
```

### 自定义内容

`un-segmented-item` 的默认插槽可自定义内容，作用域参数 `index` 为该项索引：

```html
<un-segmented v-model="current" type="card">
    <un-segmented-item v-for="(item, index) in options" :key="index">
        <view class="slot-content">
            <un-avatar :src="item.avatar" size="34"></un-avatar>
            <text>{{ item.name }}</text>
        </view>
    </un-segmented-item>
</un-segmented>
```

### API

### Props

| 参数 | 说明 | 类型 | 默认值 |
| :--- | :--- | :--- | :--- |
| modelValue | 当前选中项索引，支持 `v-model` | Number | - |
| value | 当前选中项索引，用于受控模式 | Number | 0 |
| type | 类型：button / card / text | String | button |
| shape | 形状：square / circle | String | square |
| fontSize | 文字大小 | String \| Number | 12 |
| bold | 激活项是否加粗 | Boolean | true |
| color | 非激活文字颜色 | String | - |
| activeColor | 激活文字颜色 | String | - |
| barColor | 滑块颜色，button 模式下同时作为边框色 | String | - |
| bgColor | 组件背景色，button 模式下有效 | String | - |
| height | 组件高度 | String \| Number | - |
| disabled | 是否禁用 | Boolean | false |
| immediate | 是否跳过首次动画 | Boolean | true |
| customStyle | 自定义样式 | String \| Object | - |

### Slots

| 插槽名 | 说明 |
| :--- | :--- |
| default | 放置 `un-segmented-item` |

### Events

| 事件名 | 说明 | 回调参数 |
| :--- | :--- | :--- |
| change | 选项改变时触发 | index：选中项索引 |
| update:modelValue | `v-model` 同步 | index：选中项索引 |

### SegmentedItem Props

| 参数 | 说明 | 类型 | 默认值 |
| :--- | :--- | :--- | :--- |
| text | 选项文本 | String | - |
| disabled | 是否禁用 | Boolean | false |

### SegmentedItem Slots

| 插槽名 | 说明 | 参数 |
| :--- | :--- | :--- |
| default | 自定义选项内容 | index：该项索引 |
