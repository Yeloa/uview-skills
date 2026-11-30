---
title: Picker 选择器
createTime: 2025/10/31 14:37:50
permalink: /components/picker.html
---

<Simulator url="/pages/components/picker"></Simulator>

弹层形式的选择器，支持单列、多列与列联动选择，也可在页面中直接使用输入框或自定义触发器。

### 基本用法

`show` 控制弹窗显示，`columns` 传入选项数组，`v-model` 绑定选中值；`close`、`cancel`、`confirm` 用于收起弹窗。

```html
<un-button type="primary" text="打开" @click="show = true"></un-button>

<un-picker
    v-model="value"
    :show="show"
    :columns="columns"
    title="选择城市"
    @close="show = false"
    @cancel="show = false"
    @confirm="show = false"
></un-picker>
```

```ts
import { ref } from 'vue'

const columns = ref([
    { text: '北京', value: 1 },
    { text: '上海', value: 2 },
    { text: '广州', value: 3 },
    { text: '深圳', value: 4 }
])

const value = ref(2)
const show = ref(false)
```

### 默认选中项

`default-index` 设置初始选中索引，单列为数字。

```html
<un-picker
    v-model="value"
    :show="show"
    :columns="columns"
    :default-index="2"
    title="默认第三项"
    @close="show = false"
    @confirm="show = false"
></un-picker>
```

### 多列选择

`columns` 传入二维数组即为多列，`v-model` 与 `default-index` 使用数组。

```html
<un-picker
    v-model="value"
    :show="show"
    :columns="columns"
    :default-index="[1, 2]"
    title="选择套餐"
    @close="show = false"
    @confirm="show = false"
></un-picker>
```

```ts
const columns = ref([
    [
        { text: '早餐', value: 1 },
        { text: '午餐', value: 2 },
        { text: '晚餐', value: 3 }
    ],
    [
        { text: '米饭', value: 1 },
        { text: '面条', value: 2 },
        { text: '面包', value: 3 },
        { text: '沙拉', value: 4 }
    ]
])

const value = ref([2, 3])
```

### 加载态

`loading` 为 `true` 时展示加载占位，可在数据返回后再赋值 `columns`。

```html
<un-picker
    v-model="value"
    :show="show"
    :columns="columns"
    :loading="loading"
    title="远程数据"
    @close="show = false"
></un-picker>
```

```ts
const columns = ref(null)
const loading = ref(false)
const value = ref(1)
const show = ref(false)

const loadRemote = () => {
    columns.value = null
    loading.value = true
    show.value = true
    setTimeout(() => {
        columns.value = [
            { text: '城市1', value: 1 },
            { text: '城市2', value: 2 },
            { text: '城市3', value: 3 }
        ]
        loading.value = false
    }, 1200)
}
```

### 使用触发器

`show-input` 会在页面中渲染一个输入框作为触发器，`input-props` 与 `formatter` 分别配置输入框样式和显示文本。

```html
<un-picker
    v-model="value"
    :columns="columns"
    :default-index="[1, 2]"
    :formatter="formatInput"
    :input-props="customInputProps"
    :show-input="true"
    title="格式化选择"
></un-picker>
```

```ts
const customInputProps = {
    readonly: true,
    border: 'bottom',
    borderColor: '#1677ff',
    backgroundColor: '#f5f5f5',
    suffixIcon: 'arrow-down',
    suffixIconStyle: 'color: #1677ff;',
    height: 40
}

const formatInput = (items: Array<{ text: string }>): string => {
    return items.map((item) => item.text).join(' + ')
}
```

默认插槽同样可以作为触发器：

```html
<un-picker v-model="value" :columns="columns" title="选择城市">
    <view style="display: flex; flex-direction: row; align-items: center; justify-content: space-between;">
        <text>请选择城市</text>
        <un-icon name="arrow-right" size="14" color="#c6c7cb"></un-icon>
    </view>
</un-picker>
```

### 列联动

在 `change` 事件中通过 `indexs`、`columnIndex` 判断变化列，再通过组件实例的 `setColumnValues` 更新后续列。

```html
<un-picker
    ref="pickerRef"
    v-model="linkedValue"
    :show="show"
    :columns="linkedColumns"
    title="选择省市"
    @change="onChange"
    @close="show = false"
></un-picker>
```

```ts
const pickerRef = ref<any>(null)

const provinceColumns = [
    { text: '北京', value: 1 },
    { text: '上海', value: 2 }
]
const cityMap: Record<number, Array<{ text: string; value: number }>> = {
    1: [
        { text: '东城区', value: 11 },
        { text: '朝阳区', value: 13 }
    ],
    2: [
        { text: '黄浦区', value: 21 },
        { text: '徐汇区', value: 22 }
    ]
}

const linkedColumns = ref([provinceColumns, cityMap[1]])
const linkedValue = ref([1, 11])

const onChange = (event: any) => {
    if (event.columnIndex !== 0) return
    const province = linkedColumns.value[0][event.indexs[0]]
    const cities = cityMap[province.value] ?? []
    pickerRef.value?.setColumnValues(1, cities)
    linkedValue.value = [province.value, cities[0]?.value ?? 0]
}
```

### API

### Props

| 参数 | 说明 | 类型 | 默认值 |
| :--- | :--- | :--- | :--- |
| modelValue | 当前选中值，多列时为数组，支持 `v-model` | String \| Number \| Array | - |
| show | 是否显示选择器弹窗 | Boolean | false |
| showToolbar | 是否显示顶部工具条 | Boolean | true |
| title | 工具条标题 | String | - |
| columns | 列数据，单列为一维数组、多列为二维数组 | Array | - |
| loading | 是否显示加载态 | Boolean | false |
| itemHeight | 单项高度，单位 px | String \| Number | 50 |
| cancelText | 取消按钮文字 | String | 取消 |
| confirmText | 确认按钮文字 | String | 确定 |
| cancelColor | 取消按钮颜色 | String | - |
| confirmColor | 确认按钮颜色 | String | - |
| visibleItemCount | 每列可见项数量 | String \| Number | 5 |
| closeOnClickOverlay | 是否允许点击遮罩关闭 | Boolean | true |
| defaultIndex | 默认索引，单列为数字、多列为数组 | Number \| Array | 0 |
| immediateChange | 滚动过程中是否立即触发 `change` | Boolean | false |
| round | 弹窗圆角 | String \| Number | 10 |
| zIndex | 弹窗层级 | String \| Number | 100 |
| showInput | 是否显示输入框触发器 | Boolean | false |
| showDefaultValue | 是否显示默认值 | Boolean | false |
| inputProps | 输入框触发器的属性配置 | Object | `{ readonly: true, border: 'surround', shape: 'square', ... }` |
| formatter | 输入框触发器的文本格式化函数 | Function | (items) => items.map((item) => item.text).join('-') |

### Slots

| 插槽名 | 说明 |
| :--- | :--- |
| default | 自定义触发器 |

### Events

| 事件名 | 说明 | 回调参数 |
| :--- | :--- | :--- |
| change | 选中值变化时触发 | event：`{ index, indexs, columnIndex, value, values }` |
| confirm | 点击确认按钮时触发 | event：`{ indexs, value, values }` |
| cancel | 点击取消按钮时触发 | - |
| close | 选择器关闭时触发 | - |
| open | 选择器打开时触发 | - |
| update:modelValue | `v-model` 同步 | 当前选中值 |
