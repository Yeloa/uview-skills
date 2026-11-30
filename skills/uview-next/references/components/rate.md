---
title: Rate 评分
createTime: 2025/10/31 14:37:50
permalink: /components/rate.html
---

<Simulator url="/pages/components/rate"></Simulator>

评分组件，常用于满意度调查、打分等场景，支持自定义星数、尺寸、图标、配色，以及半星、只读与禁用状态。

### 基础用法

`v-model` 绑定当前分数，`count` 设置星星总数：

```html
<un-rate v-model="baseValue" size="26"></un-rate>
```

```ts
import { ref } from 'vue'

const baseValue = ref<number>(4)
```

### 半星精度

`allow-half` 为 `true` 时支持半星，点击或触摸星星左半边即可打半颗星：

```html
<un-rate v-model="halfValue" size="24" allow-half></un-rate>
```

```ts
const halfValue = ref<number>(3.5)
```

### 自定义尺寸

`size` 设置星星大小，数值单位为 px；`gutter` 设置星星间距，左右各占其一半：

```html
<un-rate v-model="sizeValue" size="16"></un-rate>
<un-rate v-model="sizeValue" size="22"></un-rate>
<un-rate v-model="sizeValue" size="30"></un-rate>
```

### 自定义图标

`active-icon` 与 `inactive-icon` 分别设置选中、未选中时的图标名称：

```html
<un-rate v-model="iconValue" size="22"></un-rate>
<un-rate v-model="heartValue" size="22" active-icon="heart-fill" inactive-icon="heart"></un-rate>
```

### 自定义颜色

`active-color` 与 `inactive-color` 分别设置选中、未选中颜色，`disabled-color` 用于禁用状态：

```html
<un-rate v-model="colorValue" size="22" active-color="#2979ff"></un-rate>
<un-rate v-model="colorValue" size="22" active-color="#ff9900" inactive-color="#ffe0b2"></un-rate>
<un-rate v-model="colorValue" size="22" active-color="#19be6b" inactive-color="#d4f5e3"></un-rate>
```

### 只读与禁用

- `readonly` 保留原有配色，仅禁止操作；
- `disabled` 统一使用 `disabled-color` 展示。

```html
<un-rate v-model="readonlyValue" size="22" readonly></un-rate>
<un-rate v-model="disabledValue" size="22" disabled></un-rate>
```

### 关闭滑动选择

`touchable` 默认为 `true`，设为 `false` 后滑动不会改变分数，仅响应点击：

```html
<un-rate v-model="touchValue" size="22" :touchable="false"></un-rate>
```

### 自定义星数

`count` 可设置任意星数，`min-count` 用于限制最少选中数量：

```html
<un-rate v-model="tenValue" size="18" :count="10"></un-rate>
```

### API

### Props

| 参数 | 说明 | 类型 | 默认值 |
| :--- | :--- | :--- | :--- |
| modelValue | 当前选中的星星数量，支持 `v-model` | String \| Number | 1 |
| count | 最多可选的星星数量 | String \| Number | 5 |
| disabled | 是否禁用 | Boolean | false |
| readonly | 是否只读 | Boolean | false |
| size | 星星大小，数值单位 px | String \| Number | 24 |
| inactiveColor | 未选中星星的颜色 | String | #b2b2b2 |
| activeColor | 选中星星的颜色 | String | #FA3534 |
| disabledColor | 禁用状态下星星的颜色 | String | #c8c9cc |
| gutter | 星星之间的距离 | String \| Number | 4 |
| minCount | 最少选中的星星数量 | String \| Number | 1 |
| allowHalf | 是否允许半星 | Boolean | false |
| activeIcon | 选中时的图标名称 | String | star-fill |
| inactiveIcon | 未选中时的图标名称 | String | star |
| touchable | 是否允许滑动选择评分 | Boolean | true |

### Events

| 事件名 | 说明 | 回调参数 |
| :--- | :--- | :--- |
| change | 选中的星星发生变化时触发 | value：当前分数 |
| update:modelValue | `v-model` 同步 | 当前分数 |
