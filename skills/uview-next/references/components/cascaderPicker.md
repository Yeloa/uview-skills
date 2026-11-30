---
title: CascaderPicker 级联选择器
createTime: 2025/10/31 14:37:50
permalink: /components/cascaderPicker.html
---

<Simulator url="/pages/components/cascader-picker"></Simulator>

级联选择器以弹层内的多列滚轮逐级选择数据，适合商品分类、省市区等多层级场景。

### 基础使用

- `show` 控制弹层显示与隐藏；
- `options` 传入树形数据，每项包含 `text`、`value`、`children`；
- `v-model` 绑定各级选中项的 `value` 数组。

```html
<un-cascader-picker
    v-model="value"
    :show="show"
    :options="options"
    title="选择商品分类"
    @close="show = false"
    @cancel="show = false"
    @confirm="onConfirm"
></un-cascader-picker>
```

```ts
import { ref } from 'vue'

const show = ref(false)
const value = ref([])
const options = ref([
    {
        text: '食品饮料',
        value: 'food',
        children: [
            {
                text: '饮料',
                value: 'drinks',
                children: [
                    { text: '碳酸饮料', value: 'soda' },
                    { text: '果汁', value: 'juice' }
                ]
            }
        ]
    }
])

const onConfirm = (event) => {
    value.value = event.value
    show.value = false
}
```

### 三级地区

`v-model` 预设各级的值后，打开时会自动定位到对应的层级：

```html
<un-cascader-picker
    v-model="areaValue"
    :show="show"
    :options="areaOptions"
    title="请选择地区"
    @close="show = false"
    @confirm="onConfirm"
></un-cascader-picker>
```

```ts
const areaValue = ref(['130000', '130100', '130105'])
```

### 输入框触发器

`show-input` 为 `true` 时组件自带输入框作为触发器，无需再放按钮；可配合 `round`、`item-height`、`visible-item-count` 调整外观：

```html
<un-cascader-picker
    v-model="value"
    :options="options"
    :show-input="true"
    :round="4"
    :item-height="38"
    :visible-item-count="3"
    title="格式化选择"
    @confirm="onConfirm"
></un-cascader-picker>
```

### 自定义触发内容

默认插槽可替代内置按钮作为触发器：

```html
<un-cascader-picker v-model="value" :options="options" @confirm="onConfirm">
    <text>打开</text>
</un-cascader-picker>
```

### 事件回调

`change` 在选择值变化时返回当前列的信息，`confirm` 在点击确认后返回完整路径：

```html
<un-cascader-picker
    v-model="value"
    :options="options"
    @change="onChange"
    @confirm="onConfirm"
></un-cascader-picker>
```

```ts
const onChange = (event) => {
    console.log(event.index, event.text, event.value)
}

const onConfirm = (event) => {
    console.log(event.value, event.text, event.items)
}
```

### API

### Props

| 参数 | 说明 | 类型 | 默认值 |
| :--- | :--- | :--- | :--- |
| show | 是否显示弹层 | Boolean | false |
| title | 弹层顶部标题 | String | - |
| options | 级联数据，树形结构 | Array | [] |
| modelValue | 各级选中值，支持 `v-model` | Array | [] |
| value | 各级选中值，兼容旧写法 | Array | [] |
| loading | 是否显示加载态 | Boolean | false |
| placeholder | 占位文字 | String | - |
| itemHeight | 单项高度，数值单位 px | String \| Number | 40 |
| confirmText | 确认按钮文字 | String | 确认 |
| cancelText | 取消按钮文字 | String | 取消 |
| confirmDisabled | 是否禁用确认按钮 | Boolean | false |
| confirmColor | 确认按钮颜色 | String | - |
| cancelColor | 取消按钮颜色 | String | - |
| closeOnClickOverlay | 是否允许点击遮罩关闭 | Boolean | true |
| showToolbar | 是否显示顶部操作栏 | Boolean | true |
| visibleItemCount | 每列可见项数量 | String \| Number | 5 |
| round | 弹层圆角 | String \| Number | 10 |
| zIndex | 弹层层级 | String \| Number | 100 |
| showInput | 是否显示输入框触发器 | Boolean | false |
| showDefaultValue | 输入框是否显示绑定值 | Boolean | false |
| inputProps | 输入框配置，参考 Input 组件 | Object | `{ readonly: true, border: 'surround', shape: 'square', suffixIcon: 'calendar', suffixIconStyle: 'color: #999999;' }` |

### Slots

| 插槽名 | 说明 | 参数 |
| :--- | :--- | :--- |
| default | 自定义触发器内容 | - |

### Events

| 事件名 | 说明 | 回调参数 |
| :--- | :--- | :--- |
| confirm | 点击确认按钮时触发 | `{ value, text, items }` |
| change | 选择值变化时触发 | `{ value, text, index, items }` |
| cancel | 点击取消按钮时触发 | - |
| close | 弹层关闭时触发 | - |
| update:modelValue | `v-model` 同步 | 选中值数组 |
