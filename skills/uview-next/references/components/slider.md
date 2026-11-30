---
title: Slider 滑动选择器
createTime: 2025/10/31 14:37:50
permalink: /components/slider.html
---

<Simulator url="/pages/components/slider"></Simulator>

滑动选择器，用于在给定范围内选择单个数值或区间范围，支持横向/纵向、反向、禁用、双滑块、禁止交叉与数值提示。

### 基本用法

`v-model` 绑定当前值，`change` 在点击轨道或拖拽结束时触发：

```html
<un-slider v-model="value1" @change="onChange"></un-slider>
```

```ts
import { ref } from 'vue'

const value1 = ref(50)

const onChange = (value: number | number[]) => {
    console.log('slider changed:', value)
}
```

### 自定义范围与步长

- `min` / `max` 设置数值范围；
- `step` 设置每次滑动的步长，小于等于 0 时按 1 处理。

```html
<un-slider v-model="value2" :min="0" :max="50" @change="onChange"></un-slider>
<un-slider v-model="value3" :step="5" @change="onChange"></un-slider>
```

### 双滑块模式

`range` 为 `true` 时启用双滑块，`v-model` 绑定 `[start, end]` 数组：

```html
<un-slider v-model="rangeValue" :max="200" :range="true" :show-value="true" @change="onChange"></un-slider>
```

```ts
const rangeValue = ref<number[]>([20, 80])
```

### 禁止交叉

双滑块模式下设置 `no-cross` 为 `true`，起始滑块不会超过结束滑块：

```html
<un-slider v-model="rangeValue2" :range="true" :no-cross="true" @change="onChange"></un-slider>
```

```ts
const rangeValue2 = ref<number[]>([30, 70])
```

### 显示数值

`show-value` 为 `true` 时在滑块上方展示当前值，双滑块模式分别展示起止值：

```html
<un-slider v-model="value5" :show-value="true" @change="onChange"></un-slider>
```

### 自定义样式与滑块插槽

通过 `rail-size`、`rail-radius` 等属性调整轨道外观，也可以用 `startThumb` / `endThumb` 插槽替换滑块内容：

```html
<un-slider v-model="value6" rail-size="20px" rail-radius="100px" @change="onChange"></un-slider>

<un-slider v-model="value7" @change="onChange">
    <template #startThumb>
        <view class="custom-thumb">{{ value7 }}</view>
    </template>
</un-slider>
```

### 反向与禁用

- `reverse` 为 `true` 时数值方向反转；
- `disabled` 为 `true` 时不可点击与拖拽；
- `readonly` 为 `true` 时同样禁止操作，但适用于只读展示场景。

```html
<un-slider v-model="value8" :reverse="true" @change="onChange"></un-slider>
<un-slider v-model="value9" :disabled="true"></un-slider>
```

### 垂直方向

`vertical` 为 `true` 时竖直展示，需要为外层容器指定高度；双滑块模式同样支持：

```html
<view class="vertical-wrap">
    <un-slider v-model="value10" :vertical="true" :show-value="true" @change="onChange"></un-slider>
    <un-slider v-model="rangeValue3" :range="true" :vertical="true" @change="onChange"></un-slider>
</view>
```

### API

### Props

| 参数 | 说明 | 类型 | 默认值 |
| :--- | :--- | :--- | :--- |
| modelValue | 当前值，`range` 模式下为 `[start, end]`，支持 `v-model` | String \| Number \| Array | 0 |
| min | 最小值 | String \| Number | 0 |
| max | 最大值 | String \| Number | 100 |
| step | 步长，小于等于 0 时按 1 处理 | Number | 1 |
| range | 是否启用双滑块模式 | Boolean | false |
| disabled | 是否禁用 | Boolean | false |
| readonly | 是否只读 | Boolean | false |
| reverse | 是否反向 | Boolean | false |
| noCross | 双滑块是否禁止交叉 | Boolean | false |
| vertical | 是否垂直展示 | Boolean | false |
| size | 组件高度（水平）/ 宽度（垂直），数值单位 px | String \| Number | 36 |
| thumbSize | 滑块尺寸 | String \| Number | 22 |
| thumbColor | 滑块背景色 | String | #ffffff |
| thumbBorder | 滑块边框颜色 | String | - |
| thumbRadius | 滑块圆角 | String \| Number | 50 |
| railColor | 轨道颜色 | String | - |
| railRadius | 轨道圆角 | String \| Number | - |
| railSize | 轨道粗细 | String \| Number | 4 |
| trackColor | 已选中轨道颜色 | String | - |
| showValue | 是否显示数值提示 | Boolean | false |

### Slots

| 插槽名 | 说明 | 参数 |
| :--- | :--- | :--- |
| startThumb | 起始滑块内容 | - |
| endThumb | 结束滑块内容，`range` 模式生效 | - |

### Events

| 事件名 | 说明 | 回调参数 |
| :--- | :--- | :--- |
| change | 点击轨道或结束拖拽时触发 | value：当前值，区间模式为数组 |
| dragStart | 开始拖拽时触发 | value：当前值 |
| dragEnd | 结束拖拽时触发 | value：当前值 |
| update:modelValue | `v-model` 同步 | 当前值 |
