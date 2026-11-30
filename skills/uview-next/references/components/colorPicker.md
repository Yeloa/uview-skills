---
title: ColorPicker 颜色选择器
createTime: 2025/10/31 14:37:50
permalink: /components/colorPicker.html
---

<Simulator url="/pages/components/color-picker"></Simulator>

颜色选择器支持拖动取色、色相与透明度调节，并提供 HEX、RGB、HSL 三种格式与预设颜色。

### 内联选择面板

`un-color-picker-view` 直接嵌入页面展示取色面板，`v-model` 绑定颜色值：

```html
<un-color-picker-view
    v-model="color"
    @change="onChange"
    @format-change="onFormatChange"
></un-color-picker-view>
```

```ts
import { ref } from 'vue'

const color = ref('#1677FF')
const format = ref('HEX')

const onChange = (event) => {
    color.value = event.value
}

const onFormatChange = (value: string) => {
    format.value = value
}
```

### 弹窗选择器

`un-color-picker` 为底部弹窗形态，`show` 控制显示，`value` 设置当前颜色，确认时通过 `confirm` 返回颜色信息：

```html
<un-color-picker
    :show="show"
    :value="pickerColor"
    title="选择主题色"
    @close="show = false"
    @confirm="onConfirm"
></un-color-picker>

<un-button type="primary" text="选择颜色" @click="show = true"></un-button>
```

```ts
const show = ref(false)
const pickerColor = ref('#2979FF')

const onConfirm = (event) => {
    pickerColor.value = event.value
    show.value = false
}
```

### 隐藏功能模块

`show-alpha-slider`、`show-hue-slider`、`show-presets` 分别控制透明度滑块、色相滑块与预设颜色的显示：

```html
<un-color-picker-view
    v-model="color"
    :show-alpha-slider="false"
    :show-hue-slider="false"
    :show-presets="false"
></un-color-picker-view>
```

### 自定义预设

`presets` 传入预设颜色分组，每项包含 `label` 与 `colors`：

```html
<un-color-picker-view
    v-model="color"
    :show-presets="true"
    :presets="presets"
    @change="onChange"
></un-color-picker-view>
```

```ts
const presets = [
    {
        label: '品牌色',
        colors: ['#2979FF', '#19BE6B', '#FF9900', '#FA3534', '#8B5CF6']
    },
    {
        label: '中性色',
        colors: ['#000000', '#4A4A4A', '#909399', '#C0C4CC', '#F2F3F5']
    }
]
```

### 自定义底部

`footer` 插槽可替换弹窗底部的确认区域：

```html
<un-color-picker :show="show" @close="show = false">
    <template #footer>
        <view class="custom-footer">
            <un-button text="取消" @click="show = false"></un-button>
            <un-button type="primary" text="应用" @click="onApply"></un-button>
        </view>
    </template>
</un-color-picker>
```

### API

### Props

| 参数 | 说明 | 类型 | 默认值 |
| :--- | :--- | :--- | :--- |
| show | 是否显示弹窗 | Boolean | false |
| value | 当前颜色值 | String | - |
| defaultValue | 默认颜色值 | String | - |
| title | 弹窗标题 | String | 请选择颜色 |
| closeable | 是否显示关闭按钮 | Boolean | true |
| closeOnClickOverlay | 是否允许点击遮罩关闭 | Boolean | true |
| showAlphaSlider | 是否显示透明度滑块 | Boolean | true |
| showHueSlider | 是否显示色相滑块 | Boolean | true |
| disabled | 是否禁用取色 | Boolean | false |
| showPresets | 是否显示预设颜色 | Boolean | true |
| presets | 预设颜色分组 | Array | null |
| showConfirm | 是否显示确认按钮 | Boolean | true |
| confirmText | 确认按钮文字 | String | 确认 |
| confirmShape | 确认按钮形状 | String | circle |
| round | 弹窗圆角 | String \| Number | 10 |
| zIndex | 弹层层级 | Number | 100 |

### Events

| 事件名 | 说明 | 回调参数 |
| :--- | :--- | :--- |
| change | 颜色变化时触发 | `{ color, format, value }` |
| formatChange | 颜色格式切换时触发 | format：颜色格式 |
| confirm | 点击确认按钮时触发 | `{ color, format, value }` |
| close | 弹窗关闭时触发 | - |
| open | 弹窗打开时触发 | - |

### Slots

| 插槽名 | 说明 | 参数 |
| :--- | :--- | :--- |
| footer | 自定义底部按钮区域 | - |

### ColorPickerView Props

| 参数 | 说明 | 类型 | 默认值 |
| :--- | :--- | :--- | :--- |
| modelValue | 当前颜色值，支持 `v-model` | String | #1677FF |
| showAlphaSlider | 是否显示透明度滑块 | Boolean | true |
| showHueSlider | 是否显示色相滑块 | Boolean | true |
| disabled | 是否禁用取色 | Boolean | false |
| showPresets | 是否显示预设颜色 | Boolean | true |
| presets | 预设颜色分组，为空时使用内置推荐色 | Array | null |
| customStyle | 自定义样式 | String \| Object | - |

### ColorPickerView Events

| 事件名 | 说明 | 回调参数 |
| :--- | :--- | :--- |
| change | 颜色变化时触发 | `{ color, format, value }` |
| formatChange | 颜色格式切换时触发 | format：颜色格式 |
| update:modelValue | `v-model` 同步 | 颜色字符串 |
