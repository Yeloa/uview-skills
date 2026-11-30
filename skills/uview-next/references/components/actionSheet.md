---
title: ActionSheet 操作菜单
createTime: 2025/10/31 14:37:50
permalink: /components/actionSheet.html
---

<Simulator url="/pages/components/action-sheet"></Simulator>

从底部弹出的操作菜单，供用户选择并返回结果，支持标题、描述、取消按钮、状态项与超出滚动。

### 基本用法

通过 `v-model` 控制显示，`actions` 传入菜单项数组，每项可配置 `name`、`subname`、`color`、`fontSize`、`disabled`、`loading`：

```html
<un-action-sheet
    v-model="show"
    :actions="actions"
    @select="select"
    @close="close"
></un-action-sheet>

<un-button type="primary" @click="show = true">打开操作菜单</un-button>
```

```ts
import { ref } from 'vue'

const show = ref(false)
const actions = [
    { name: '选项1' },
    { name: '选项2' },
    { name: '选项3', subname: '描述文本' }
]

const select = (event: any) => {
    console.log('选中索引：', event.index, event.item)
}

const close = () => {
    show.value = false
}
```

### 标题与描述

`title` 显示菜单标题，`description` 在选项上方显示描述文字：

```html
<un-action-sheet
    v-model="show"
    :actions="actions"
    title="这里是标题"
    description="这是一段描述文本，字号偏小，颜色偏淡"
    @close="close"
></un-action-sheet>
```

### 取消按钮

`cancel-text` 默认为「取消」，传入空字符串则不显示取消按钮：

```html
<un-action-sheet
    v-model="show"
    :actions="actions"
    cancel-text="取消"
    @close="close"
></un-action-sheet>
```

### 禁用与加载状态

`disabled` 的选项不响应点击，`loading` 的选项显示加载动画：

```html
<un-action-sheet v-model="show" :actions="statusActions" @select="select"></un-action-sheet>
```

```ts
const statusActions = [
    { name: '选项1' },
    { name: '加载中...', loading: true },
    { name: '选项被禁用', disabled: true, color: '#c8c9cc' }
]
```

### 超出滚动

`height` 设置菜单内容区高度，选项超出后自动滚动：

```html
<un-action-sheet
    v-model="show"
    :actions="actions"
    title="超出滚动"
    :closeable="true"
    :height="300"
    @close="close"
></un-action-sheet>
```

### iOS 风格

`mode="ios"` 切换为分组式菜单样式，可通过 `open` 方法传入配置：

```html
<un-action-sheet ref="actionSheetRef" @select="select" @close="close"></un-action-sheet>

<un-button type="primary" @click="openIos">打开 iOS 风格菜单</un-button>
```

```ts
import { ref } from 'vue'

const actionSheetRef = ref<any>(null)

const openIos = () => {
    actionSheetRef.value?.open({
        mode: 'ios',
        cancelText: '取消',
        actions: [
            { name: '微信', subname: '发送给微信好友' },
            { name: '朋友圈', subname: '分享到朋友圈' },
            { name: '复制链接', subname: '复制当前页面链接' }
        ]
    })
}
```

### 通过方法打开

`open(options)` 可动态传入配置，配置项与 Props 一致，另支持 `success`、`cancel` 回调；`close()` 关闭菜单：

```html
<un-action-sheet ref="actionSheetRef" @select="select" @close="close"></un-action-sheet>

<un-button type="primary" @click="openByJs">使用 JS 打开</un-button>
```

```ts
import { ref } from 'vue'

const actionSheetRef = ref<any>(null)

const openByJs = () => {
    actionSheetRef.value?.open({
        actions: [
            { name: '选项1' },
            { name: '选项2' },
            { name: '选项3', subname: '描述文本' }
        ],
        title: 'JS 打开',
        cancelText: '关闭',
        closeOnClickOverlay: true
    })
}
```

### API

### Props

| 参数 | 说明 | 类型 | 默认值 |
| :--- | :--- | :--- | :--- |
| modelValue | 是否展示，支持 `v-model` | Boolean | false |
| title | 菜单标题 | String | - |
| titleStyle | 标题自定义样式 | String \| Object | - |
| description | 选项上方的描述信息 | String | - |
| actions | 菜单项数组 | Array | [] |
| cancelText | 取消按钮文字，为空时不显示 | String | 取消 |
| closeable | 是否显示关闭图标 | Boolean | false |
| closeOnClickAction | 点击菜单项后是否关闭 | Boolean | true |
| safeAreaInsetBottom | 是否处理底部安全区 | Boolean | true |
| closeOnClickOverlay | 点击遮罩是否关闭 | Boolean | true |
| round | 弹层圆角值 | String \| Number | 10 |
| height | 菜单内容区高度，超出后滚动 | String \| Number | - |
| mode | 样式模式：default / ios | String | default |

### Slots

| 插槽名 | 说明 |
| :--- | :--- |
| default | 自定义菜单内容，设置后替换内置的选项列表 |

### Events

| 事件名 | 说明 | 回调参数 |
| :--- | :--- | :--- |
| select | 点击菜单项时触发 | event：`{ index, item }` |
| close | 点击取消按钮或关闭菜单时触发 | - |
| update:modelValue | `v-model` 同步 | 是否展示 |

### Methods

| 方法名 | 说明 | 参数 |
| :--- | :--- | :--- |
| open | 打开菜单并合并传入的配置 | options：同 Props，另支持 success / cancel 回调 |
| close | 关闭菜单 | - |
