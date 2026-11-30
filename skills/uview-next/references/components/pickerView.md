---
title: PickerView 滚动选择
createTime: 2025/10/31 14:37:50
permalink: /components/pickerView.html
---

<Simulator url="/pages/components/picker-view"></Simulator>

纯滚动选择视图，不含弹层与工具条，适合内嵌在页面中使用；需要弹层形态请使用 [Picker 选择器](/components/picker.html)。

### 基本用法

`columns` 传入一维数组为单列，`v-model` 绑定选中值：

```html
<un-picker-view :columns="columns" v-model="value"></un-picker-view>
```

```ts
import { ref } from 'vue'

const columns = ['深圳', '广州', '上海', '北京', '成都']
const value = ref('深圳')
```

### 多列选择

`columns` 传入二维数组即为多列，`v-model` 绑定数组：

```html
<un-picker-view :columns="regions" v-model="region"></un-picker-view>
```

```ts
const regions = [
    ['广东省', '浙江省', '江苏省'],
    ['深圳市', '广州市', '珠海市']
]

const region = ref(['广东省', '深圳市'])
```

### 自定义项高与可见数量

`item-height` 控制单项高度，`visible-item-count` 控制可视区域内的项数（奇数体验更好）：

```html
<un-picker-view
    :columns="columns"
    v-model="value"
    :item-height="50"
    :visible-item-count="7"
></un-picker-view>
```

### 默认索引与滚动即触发

- `default-index` 设置初始索引，单列传数字，多列传数组；
- `immediate-change` 为 `true` 时滚动停下前也会持续触发 `change`。

```html
<un-picker-view
    :columns="columns"
    v-model="value"
    :default-index="2"
    :immediate-change="true"
    @change="onChange"
></un-picker-view>
```

```ts
const onChange = (event: any) => {
    console.log('当前值：', event)
}
```

### 加载态

`loading` 为 `true` 时展示加载占位：

```html
<un-picker-view :columns="columns" v-model="value" :loading="true"></un-picker-view>
```

### API

### Props

| 参数 | 说明 | 类型 | 默认值 |
| :--- | :--- | :--- | :--- |
| modelValue | 选中值，多列时为数组，支持 `v-model` | String \| Number \| Array | - |
| value | 选中值，兼容旧写法 | String \| Number \| Array | - |
| columns | 列数据，一维单列、二维多列 | Array | [] |
| loading | 是否显示加载态 | Boolean | false |
| itemHeight | 单项高度，数值单位 px | String \| Number | 44 |
| visibleItemCount | 可见项数量 | String \| Number | 5 |
| defaultIndex | 默认索引，多列时为数组 | Number \| Array | 0 |
| immediateChange | 滚动过程中是否立即触发 `change` | Boolean | false |

### Events

| 事件名 | 说明 | 回调参数 |
| :--- | :--- | :--- |
| change | 选中值变化时触发 | event：当前值 |
| update:modelValue | `v-model` 同步 | 当前值 |
