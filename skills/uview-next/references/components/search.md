---
title: Search 搜索
createTime: 2025/10/31 14:37:50
permalink: /components/search.html
---

<Simulator url="/pages/components/search"></Simulator>

搜索框组件，集成了图标、清除按钮、右侧操作控件等常见能力，开箱即用。

### 基础用法

`v-model` 绑定输入内容，`placeholder` 设置占位文字：

```html
<un-search v-model="value1" placeholder="请输入关键字"></un-search>
```

```ts
import { ref } from 'vue'

const value1 = ref<string>('')
```

### 设置初始值

`v-model` 绑定的初始值会直接显示在输入框中：

```html
<un-search v-model="value2"></un-search>
```

```ts
const value2 = ref<string>('天山雪莲')
```

### 搜索框形状与内容对齐

- `shape` 支持 `round`（默认，半圆角）与 `square`（小圆角）；
- `input-align` 设置输入内容对齐方式，可选 `left` / `center` / `right`。

```html
<un-search v-model="value4" shape="square"></un-search>
<un-search v-model="value8" input-align="center"></un-search>
```

### 右侧控件

`show-action` 控制是否显示右侧控件，`action-text` 设置控件文字；`clearabled` 默认为 `true`，输入内容非空时显示清除图标：

```html
<un-search
    v-model="value5"
    :show-action="showAction"
    action-text="搜索"
    @change="handleChange"
></un-search>
```

```ts
const value5 = ref<string>('')
const showAction = ref<boolean>(false)

const handleChange = () => {
    showAction.value = value5.value.length > 0
}
```

### 自定义右侧控件

`action` 插槽可完全替换右侧控件内容：

```html
<un-search v-model="value16" :show-action="showAction2" @change="handleChange2">
    <template #action>
        <un-button type="primary" size="small" text="搜索"></un-button>
    </template>
</un-search>
```

### 禁用状态

`disabled` 为 `true` 时输入框不可编辑，点击组件会触发 `click`，可用于跳转到独立搜索页：

```html
<un-search placeholder="输入框被禁用，可监听点击事件跳转" disabled @click="handleDisabledClick"></un-search>
```

### 自定义图标与右侧插槽

`search-icon` 可改为其他图标名称或图片路径，设为 `false` 可隐藏左侧图标；`right` 插槽用于在输入框内追加内容：

```html
<un-search v-model="value15" search-icon="scan" :show-action="false"></un-search>

<un-search v-model="value15" :search-icon="false" :show-action="false">
    <template #right>
        <un-icon name="scan" size="20"></un-icon>
    </template>
</un-search>
```

### 左侧标签

`label` 设置在搜索图标左侧的文字，也可用 `label` 插槽自定义：

```html
<un-search v-model="value14" label="手机" :show-action="false"></un-search>
```

### 边框与背景

`border-color` 配置后才会出现边框，`bg-color` 设置搜索框背景色：

```html
<un-search v-model="value10" border-color="rgb(230, 230, 230)" bg-color="#ffffff"></un-search>
```

### 自定义颜色

`search-icon-color` 设置图标颜色，`placeholder-style` 设置占位文字样式，`color` 设置输入文字颜色：

```html
<un-search v-model="value11" search-icon-color="#ff0000"></un-search>
<un-search v-model="value12" placeholder-style="color: #ff0000"></un-search>
<un-search v-model="value13" color="#ff0000"></un-search>
```

### 监听事件

输入内容变化时触发 `change`（参数为当前输入值），键盘确认时触发 `search`，点击左侧图标触发 `click-icon`：

```html
<un-search v-model="value6" @click-icon="clickIcon"></un-search>
```

```ts
const clickIcon = () => {
    uni.showToast({
        title: '点击了左侧图标',
        icon: 'none'
    })
}
```

### API

### Props

| 参数 | 说明 | 类型 | 默认值 |
| :--- | :--- | :--- | :--- |
| modelValue | 双向绑定输入框内容，支持 `v-model` | String | - |
| shape | 搜索框形状：round / square | String | round |
| placeholder | 占位文字内容 | String | 请输入关键字 |
| clearabled | 是否启用清除控件 | Boolean | true |
| focus | 是否自动获得焦点 | Boolean | false |
| showAction | 是否显示右侧控件 | Boolean | true |
| actionText | 右侧控件文字 | String | - |
| actionStyle | 右侧控件样式 | String \| Object | - |
| animation | 是否开启右侧控件动画（开启后不显示控件） | Boolean | false |
| inputAlign | 输入内容对齐方式：left / center / right | String | - |
| inputStyle | 自定义输入框样式 | Object | `{}` |
| disabled | 是否禁用输入框 | Boolean | false |
| borderColor | 边框颜色，配置后才会出现边框 | String | - |
| bgColor | 搜索框背景颜色 | String | - |
| color | 输入文字颜色 | String | - |
| searchIcon | 左侧图标名称或图片路径，设为 `false` 可隐藏 | String \| Boolean | search |
| searchIconColor | 搜索图标颜色 | String | - |
| searchIconSize | 搜索图标大小 | String \| Number | 22 |
| placeholderStyle | 占位文字样式 | String \| Object | - |
| placeholderClass | 占位文字样式类 | String | un-search-placeholder |
| label | 搜索框左侧标签文字 | String \| Number | - |
| margin | 组件外边距，可写多个值如 `30rpx 20rpx` | String | - |
| round | 搜索框圆角值 | String \| Number | - |
| height | 输入框高度 | String \| Number | - |
| maxlength | 最大输入长度，-1 为不限制 | String \| Number | -1 |

### Slots

| 插槽名 | 说明 | 参数 |
| :--- | :--- | :--- |
| label | 自定义搜索框左侧内容 | - |
| right | 自定义输入框右侧内容 | - |
| action | 自定义右侧控件 | - |

### Events

| 事件名 | 说明 | 回调参数 |
| :--- | :--- | :--- |
| change | 输入内容变化时触发 | value：当前输入值 |
| search | 点击键盘确认/搜索键时触发 | value：当前输入值 |
| custom | 点击右侧控件时触发 | value：当前输入值 |
| clear | 点击清除控件时触发 | event：事件对象 |
| focus | 输入框获得焦点时触发 | event：焦点事件对象 |
| blur | 输入框失去焦点时触发 | event：失焦事件对象 |
| click | `disabled` 为 `true` 时点击搜索框触发 | event：事件对象 |
| clickIcon | 点击左侧图标时触发 | event：事件对象 |
| update:modelValue | `v-model` 同步 | 当前输入值 |
