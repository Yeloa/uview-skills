---
title: CircleProgress 圆形进度条
createTime: 2025/10/31 14:37:50
permalink: /components/circleProgress.html
---

<Simulator url="/pages/components/circle-progress"></Simulator>

展示操作或任务的当前进度，比如上传文件，是一个圆形的进度环，支持动态增减进度。

### 基础用法

`value` 设置当前进度值，插槽内容居中显示在圆环内部：

```html
<un-circle-progress :value="60">
    <text>60%</text>
</un-circle-progress>
```

### 尺寸与边框

`size` 设置组件宽高（单位 px，默认 200），`stroke-width` 设置圆环宽度（单位 px）：

```html
<un-circle-progress :value="100" :size="80" :stroke-width="6" active-color="#19be6b"></un-circle-progress>
```

### 自定义颜色与背景

`active-color` 设置进度颜色，`inactive-color` 设置圆环底色，`bg-color` 设置圆环内部的填充色：

```html
<un-circle-progress
    :value="75"
    :size="100"
    :stroke-width="14"
    active-color="#ff9900"
    bg-color="#fff7e6"
></un-circle-progress>
```

### 逆时针绘制

`clockwise` 设为 `false` 时逆时针绘制：

```html
<un-circle-progress :value="40" :size="120" :stroke-width="20" active-color="#fa3534" :clockwise="false"></un-circle-progress>
```

### 最大值与起始角度

`max` 设置进度最大值（默认 100），`start-angle` 设置起始角度（单位弧度，默认 `-Math.PI / 2`，即 12 点方向）：

```html
<un-circle-progress :value="120" :max="200" :stroke-width="12" active-color="#2979ff">
    <text>120 / 200</text>
</un-circle-progress>
<un-circle-progress :value="50" :size="100" :start-angle="startAngle" active-color="#19be6b">
    <text>50%</text>
</un-circle-progress>
```

```ts
const startAngle = Math.PI
```

### 动态进度

进度值变化时会按 `duration` 平滑过渡，可结合外部状态实现动态增减：

```html
<un-circle-progress :value="dynamicValue" active-color="#2979ff" :stroke-width="10">
    <text>{{ dynamicValue }}%</text>
</un-circle-progress>
<un-button type="primary" text="增加 10%" @click="increase"></un-button>
<un-button type="error" text="重置" @click="reset"></un-button>
```

```ts
import { ref } from 'vue'

const dynamicValue = ref(30)

const increase = () => {
    dynamicValue.value = dynamicValue.value >= 100 ? 0 : dynamicValue.value + 10
}

const reset = () => {
    dynamicValue.value = 0
}
```

### API

### Props

| 参数 | 说明 | 类型 | 默认值 |
| :--- | :--- | :--- | :--- |
| value | 当前进度值，范围 0 - `max` | String \| Number | 0 |
| max | 进度最大值 | String \| Number | 100 |
| inactiveColor | 圆环底色 | String | #ececec |
| activeColor | 进度颜色 | String | #19be6b |
| strokeWidth | 圆环宽度，单位 px | String \| Number | 14 |
| size | 组件宽高，单位 px | String \| Number | 200 |
| clockwise | 是否顺时针绘制 | Boolean | true |
| duration | 进度变化动画时长，单位 ms | String \| Number | 500 |
| startAngle | 起始角度，单位弧度 | Number | -Math.PI / 2 |
| bgColor | 圆环内部填充色 | String | '' |

### Slots

| 插槽名 | 说明 |
| :--- | :--- |
| default | 圆环内部内容，居中显示 |

### Methods

| 名称 | 说明 |
| :--- | :--- |
| refresh | 按当前进度重新绘制圆环 |
