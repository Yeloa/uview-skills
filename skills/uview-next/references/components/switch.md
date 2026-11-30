---
title: Switch 开关选择器
createTime: 2025/10/31 14:37:50
permalink: /components/switch.html
---

<Simulator url="/pages/components/switch"></Simulator>

开关选择器，用于在开启与关闭两个互斥状态之间切换，支持自定义尺寸、形状、颜色、文字描述、加载与禁用状态。

### 基础用法

`v-model` 绑定布尔值，`true` 表示开启：

```html
<un-switch v-model="value"></un-switch>
```

```ts
import { ref } from 'vue'

const value = ref(false)
```

### 自定义尺寸与形状

- `size` 控制开关尺寸，数值单位为 px；
- `shape` 支持 `round`（默认）与 `square`。

```html
<un-switch v-model="value7" size="28"></un-switch>
<un-switch v-model="value8" size="20"></un-switch>
<un-switch v-model="value8" size="12"></un-switch>

<un-switch v-model="value11" shape="square"></un-switch>
<un-switch v-model="value11" size="12" shape="square"></un-switch>
```

### 描述文字

`active-text` 与 `inactive-text` 分别设置开启、关闭时的文字描述；`width` 用于固定宽度，超出部分自动省略：

```html
<un-switch v-model="value11" active-text="开启" inactive-text="关闭"></un-switch>

<un-switch
    v-model="value7"
    width="130"
    active-text="孔孟之乡，文化济宁"
    inactive-text="泉城济南，泉甲天下"
></un-switch>
```

### 自定义颜色

`active-color` 与 `inactive-color` 分别设置开启、关闭时的背景色：

```html
<un-switch v-model="value11" active-color="#f56c6c" inactive-color="rgb(230, 230, 230)"></un-switch>

<un-switch v-model="value12" active-color="#f9ae3d" inactive-color="rgb(230, 230, 230)"></un-switch>
```

### 自定义图标与文字

`icon` 与 `text` 插槽都可拿到 `checked` 参数，用于自定义圆点内的图标与文字内容：

```html
<un-switch v-model="value11">
    <template #icon="{ checked }">
        <un-icon v-if="checked" name="checkmark" size="14"></un-icon>
        <un-icon v-else name="close" size="14"></un-icon>
    </template>
</un-switch>

<un-switch v-model="value11">
    <template #text="{ checked }">
        <text v-if="checked">开</text>
        <text v-else>关</text>
    </template>
</un-switch>
```

### 加载中

`loading` 为 `true` 时圆点处展示加载图标，此时无法点击；`loading-mode` 可选 `semicircle`（默认）/ `circle` / `spinner` / `custom`，`loading-icon` 与 `loading-size` 用于自定义图标与尺寸：

```html
<un-switch v-model="value4" loading></un-switch>
<un-switch v-model="value4" loading loading-mode="spinner"></un-switch>
<un-switch v-model="value4" loading loading-mode="circle"></un-switch>
<un-switch
    v-model="value4"
    loading
    loading-mode="custom"
    loading-icon="reload"
    loading-size="14"
></un-switch>
```

### 禁用状态

`disabled` 为 `true` 时用户无法点击，组件整体降低透明度：

```html
<un-switch v-model="value5" disabled></un-switch>
<un-switch v-model="value6" disabled></un-switch>
```

### 果冻动效

`effect="jelly"` 时圆点滑行过程中横向拉长成胶囊形，落位后以弹簧曲线回弹为圆形：

```html
<un-switch v-model="value14" effect="jelly"></un-switch>
<un-switch v-model="value15" effect="jelly" size="28"></un-switch>
```

### 异步控制

开启 `async-change` 后组件不再自动更新 `v-model`，需要在 `change` 回调中自行赋值：

```html
<un-switch v-model="value13" async-change @change="asyncChange"></un-switch>
```

```ts
import { ref } from 'vue'

const value13 = ref(true)

const asyncChange = (value: boolean) => {
    uni.showModal({
        content: value ? '确定要打开吗' : '确定要关闭吗',
        success: (res) => {
            if (res.confirm) {
                value13.value = value
            }
        }
    })
}
```

### API

### Props

| 参数 | 说明 | 类型 | 默认值 |
| :--- | :--- | :--- | :--- |
| modelValue | 双向绑定值，支持 `v-model` | Boolean \| String \| Number | false |
| activeValue | 开启时发出的值 | Boolean \| String \| Number | true |
| inactiveValue | 关闭时发出的值 | Boolean \| String \| Number | false |
| loading | 是否处于加载中 | Boolean | false |
| disabled | 是否禁用 | Boolean | false |
| size | 开关尺寸，数值单位 px | String \| Number | 20 |
| shape | 形状：round / square | String | round |
| activeColor | 开启时的背景色 | String | - |
| inactiveColor | 关闭时的背景色 | String | - |
| space | 圆点与外边框的距离 | String \| Number | 3 |
| textSpace | 文字描述与圆点的间距 | String \| Number | 8 |
| width | 固定宽度，文字超出自动省略 | String \| Number | - |
| activeText | 开启时的文字描述 | String | - |
| inactiveText | 关闭时的文字描述 | String | - |
| loadingMode | 加载图标模式：semicircle / circle / spinner / custom | String | semicircle |
| loadingSize | 加载图标尺寸 | String \| Number | - |
| loadingIcon | 自定义加载图标名称 | String | - |
| effect | 切换动效：default / jelly | String | default |
| asyncChange | 是否开启异步变更，开启后需手动控制值 | Boolean | false |

### Slots

| 插槽名 | 说明 | 参数 |
| :--- | :--- | :--- |
| icon | 自定义圆点内的图标 | checked：是否开启 |
| text | 自定义文字描述内容 | checked：是否开启 |

### Events

| 事件名 | 说明 | 回调参数 |
| :--- | :--- | :--- |
| change | 开关状态变化时触发 | value：切换后的值 |
| update:modelValue | `v-model` 同步 | 切换后的值 |
