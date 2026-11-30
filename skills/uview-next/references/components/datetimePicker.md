---
title: DatetimePicker 选择器
createTime: 2025/10/31 14:37:50
permalink: /components/datetimePicker.html
---

<Simulator url="/pages/components/datetime-picker"></Simulator>

日期时间选择器以弹层内的滚轮选择年、月、日、时、分、秒，支持多种年月与时间格式。

### 基础使用

- `show` 绑定布尔变量控制弹层弹出与收起；
- `v-model` 绑定选中值，默认返回时间戳；
- `mode` 配置选择的时间格式。

```html
<un-datetime-picker
    :show="show"
    v-model="value"
    mode="datetime"
    @close="show = false"
    @confirm="onConfirm"
></un-datetime-picker>

<un-button @click="show = true">打开</un-button>
```

```ts
import { ref } from 'vue'

const show = ref(false)
const value = ref('')

const onConfirm = (event) => {
    value.value = event.value
    show.value = false
}
```

### 选择模式

`mode` 支持以下取值：

- `year`：仅年份；
- `year-month`：年月；
- `date`：年月日；
- `time`：时分秒；
- `hour-minute`：时分；
- `datetime`（默认）：年月日时分秒。

```html
<un-datetime-picker :show="showYear" v-model="value" mode="year" @close="showYear = false"></un-datetime-picker>
<un-datetime-picker :show="showMonth" v-model="value" mode="year-month" @close="showMonth = false"></un-datetime-picker>
<un-datetime-picker :show="showTime" v-model="value" mode="time" @close="showTime = false"></un-datetime-picker>
<un-datetime-picker :show="showHour" v-model="value" mode="hour-minute" @close="showHour = false"></un-datetime-picker>
```

### 过滤选项

`filter` 在生成列数据时调用，参数为当前列类型与全部可选值，返回过滤后的数组：

```html
<un-datetime-picker
    :show="show"
    v-model="value"
    mode="date"
    :filter="filterEvenYear"
    @close="show = false"
></un-datetime-picker>
```

```ts
import { toNumber } from '@/uni_modules/uview-unix/utils/index'

const filterEvenYear = (type: string, values: string[]) => {
    if (type == 'year') {
        return values.filter((value) => toNumber(value) % 2 == 0)
    }
    return values
}
```

### 格式化列文案

`formatter` 可自定义每一列的文字，参数为列类型与当前值：

```html
<un-datetime-picker
    :show="show"
    v-model="value"
    mode="date"
    :formatter="formatterDate"
    @close="show = false"
></un-datetime-picker>
```

```ts
const formatterDate = (type: string, value: string) => {
    if (type == 'year') return `${value}年`
    if (type == 'month') return `${value}月`
    if (type == 'day') return `${value}日`
    return value
}
```

### 绑定值格式

`value-format` 指定 `v-model` 的格式，`format` 指定组件内部展示的格式，均为 ISO 8601 日期格式：

```html
<un-datetime-picker
    :show="show"
    v-model="value"
    mode="datetime"
    value-format="YYYY-MM-DD HH:mm:ss"
    @close="show = false"
></un-datetime-picker>
```

```ts
const value = ref('2026-06-18 10:30:00')
```

### 限制可选范围

`min-date` 与 `max-date` 限制日期范围，传入时间戳；时分模式可用 `min-hour`、`max-hour`、`min-minute`、`max-minute`、`min-second`、`max-second` 限制可选时间：

```html
<un-datetime-picker
    :show="show"
    v-model="value"
    mode="datetime"
    :min-date="minDate"
    :max-date="maxDate"
    @close="show = false"
></un-datetime-picker>
```

```ts
const minDate = Date.parse('2025-01-01T00:00:00')
const maxDate = Date.parse('2027-12-31T23:59:59')
```

### 输入框触发器

`show-input` 为 `true` 时组件自带输入框触发器，`show-default-value` 控制输入框是否回显绑定值：

```html
<un-datetime-picker
    v-model="value"
    mode="date"
    :show-input="true"
    :show-default-value="true"
    value-format="YYYY-MM-DD"
></un-datetime-picker>
```

### API

### Props

| 参数 | 说明 | 类型 | 默认值 |
| :--- | :--- | :--- | :--- |
| show | 是否显示弹层 | Boolean | false |
| showToolbar | 是否显示顶部操作栏 | Boolean | true |
| modelValue | 绑定值，支持 `v-model` | String \| Number | - |
| title | 弹层顶部标题 | String | - |
| mode | 选择模式：year / year-month / date / time / hour-minute / datetime | String | datetime |
| maxDate | 可选的最大时间（时间戳） | String \| Number | 当前时间加 10 年 |
| minDate | 可选的最小时间（时间戳） | String \| Number | 当前时间减 10 年 |
| minHour | 最小小时，时分模式有效 | Number | 0 |
| maxHour | 最大小时，时分模式有效 | Number | 23 |
| minMinute | 最小分钟，时分模式有效 | Number | 0 |
| maxMinute | 最大分钟，时分模式有效 | Number | 59 |
| minSecond | 最小秒，时分秒模式有效 | Number | 0 |
| maxSecond | 最大秒，时分秒模式有效 | Number | 59 |
| filter | 列数据过滤函数 | Function | 返回原数组 |
| formatter | 列文字格式化函数 | Function | 返回原值 |
| loading | 是否显示加载态 | Boolean | false |
| itemHeight | 单项高度，数值单位 px | String \| Number | 50 |
| cancelText | 取消按钮文字 | String | 取消 |
| confirmText | 确认按钮文字 | String | 确认 |
| cancelColor | 取消按钮颜色 | String | - |
| confirmColor | 确认按钮颜色 | String | - |
| visibleItemCount | 每列可见项数量 | String \| Number | 5 |
| closeOnClickOverlay | 是否允许点击遮罩关闭 | Boolean | true |
| defaultIndex | 各列默认索引 | Array | [] |
| immediateChange | 滚动过程中是否立即触发 `change` | Boolean | false |
| round | 弹层圆角 | String \| Number | 10 |
| format | 组件展示的格式，ISO 8601 | String | - |
| valueFormat | 绑定值的格式，ISO 8601 | String | - |
| showInput | 是否显示输入框触发器 | Boolean | false |
| showDefaultValue | 输入框是否回显绑定值 | Boolean | false |
| inputProps | 输入框配置，参考 Input 组件 | Object | `{ readonly: true, border: 'surround', shape: 'square', suffixIcon: 'calendar', suffixIconStyle: 'color: #999999;', placeholder: '请选择' }` |
| zIndex | 弹层层级 | String \| Number | 1000 |

### Slots

| 插槽名 | 说明 | 参数 |
| :--- | :--- | :--- |
| default | 自定义触发器内容 | - |

### Events

| 事件名 | 说明 | 回调参数 |
| :--- | :--- | :--- |
| confirm | 点击确认按钮时触发 | `{ value, mode }` |
| change | 选择值变化时触发 | `{ value, mode }` |
| cancel | 点击取消按钮时触发 | - |
| close | 弹层关闭时触发 | - |
| update:modelValue | `v-model` 同步 | 选中值 |
