---
title: Select 下拉列表
createTime: 2025/10/31 14:37:50
permalink: /components/select.html
---

<Simulator url="/pages/components/select"></Simulator>

基于本地数据的下拉选择器，支持单选、多选、标签折叠，下拉层会在空间不足时自动翻转方向。

### 基本用法

`v-model` 绑定选中值，`options` 传入 `{ text, value }` 数组，未选择时显示 `placeholder`：

```html
<un-select v-model="value" :options="options" placeholder="请选择城市"></un-select>
```

```ts
import { ref } from 'vue'

const value = ref<string | number>('')

const options = [
    { text: '北京', value: 'beijing' },
    { text: '上海', value: 'shanghai' },
    { text: '广州', value: 'guangzhou' }
]
```

### 多选与标签折叠

`multiple` 开启多选，`collapse-tags` 折叠超出的标签，`max-collapse-tags` 控制展示数量，`multiple-limit` 限制最多可选数量：

```html
<un-select
    v-model="multi"
    :options="options"
    multiple
    collapse-tags
    :max-collapse-tags="2"
    :multiple-limit="3"
    placeholder="最多选择 3 项"
></un-select>
```

```ts
const multi = ref<Array<string | number>>([])
```

### 边框与对齐

`border` 支持 `surround`（默认）/ `bottom` / `none`，`align` 控制文字对齐，`background-color`、`border-color`、`round` 可自定义外观：

```html
<un-select
    v-model="value"
    :options="options"
    border="bottom"
    align="right"
    placeholder="下划线 + 右对齐"
></un-select>

<un-select
    v-model="value"
    :options="options"
    background-color="#f5f7fa"
    border-color="#e4e7ed"
    :round="18"
    placeholder="自定义背景色与圆角"
></un-select>
```

### 弹出位置与高度

`placement` 为 `top` 或 `bottom`（默认），空间不足时自动翻转；`height` 控制下拉列表最大高度，超出后滚动：

```html
<un-select v-model="value" :options="options" placement="top" placeholder="优先向上展开"></un-select>

<un-select v-model="value" :options="options" height="160" placeholder="长列表可滚动"></un-select>
```

### 禁用与空数据

`disabled` 禁用选择，`options` 为空时展示 `empty-text`：

```html
<un-select v-model="value" :options="options" disabled placeholder="禁用状态"></un-select>

<un-select :options="[]" placeholder="空数据"></un-select>
```

### 事件

展开、关闭、清空与选中变化分别触发 `open`、`close`、`clear`、`change`：

```html
<un-select
    v-model="value"
    :options="options"
    @open="log = '打开'"
    @close="log = '关闭'"
    @clear="log = '清空'"
    @change="onChange"
></un-select>
```

```ts
const log = ref('')

const onChange = (value: string | number) => {
    log.value = '选择 ' + value
}
```

### API

### Props

| 参数 | 说明 | 类型 | 默认值 |
| :--- | :--- | :--- | :--- |
| modelValue | 选中值，多选时为数组，支持 `v-model` | String \| Number \| Array | - |
| options | 选项数据，格式为 `{ text, value, disabled? }` | Array | [] |
| multiple | 是否开启多选 | Boolean | false |
| multipleLimit | 多选时最多可选数量，0 表示不限制 | Number | 0 |
| clearable | 是否显示清除控件 | Boolean | true |
| emptyText | 无数据时的提示文字 | String | 暂无数据 |
| placeholder | 未选择时的提示文字 | String | '' |
| placeholderStyle | placeholder 的样式 | String \| Object | '' |
| backgroundColor | 背景颜色 | String | '' |
| round | 圆角，数值单位 px | String \| Number | '' |
| borderColor | 边框颜色 | String | '' |
| disabled | 是否禁用 | Boolean | false |
| disabledColor | 禁用状态下的背景色 | String | '' |
| placement | 优先展开方向：top / bottom | String | bottom |
| align | 选中文字对齐：left / center / right | String | left |
| showArrow | 是否显示右侧箭头 | Boolean | true |
| arrowName | 箭头图标名称 | String | arrow-down |
| arrowSize | 箭头大小 | Number | 12 |
| arrowColor | 箭头颜色 | String | '' |
| arrowBold | 箭头是否加粗 | Boolean | false |
| border | 边框类型：surround / bottom / none | String | surround |
| height | 下拉列表最大高度，超出后滚动 | String \| Number | 200 |
| block | 是否为块级元素 | Boolean | false |
| collapseTags | 多选时是否折叠标签 | Boolean | false |
| maxCollapseTags | 折叠时展示的标签数量 | Number | 1 |
| inputStyle | 输入框自定义样式 | String \| Object | '' |

### Events

| 事件名 | 说明 | 回调参数 |
| :--- | :--- | :--- |
| change | 选中值变化时触发 | value：选中值，多选时为数组 |
| update:modelValue | `v-model` 同步 | value：选中值，多选时为数组 |
| open | 下拉列表打开时触发 | - |
| close | 下拉列表关闭时触发 | - |
| clear | 点击清除按钮时触发 | - |
