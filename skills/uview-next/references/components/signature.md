---
title: Signature 签名组件
createTime: 2025/10/31 14:37:50
permalink: /components/signature.html
---

<Simulator url="/pages/components/signature"></Simulator>

该组件基于 canvas 实现手写签名板，支持画笔颜色与粗细、笔锋、背景水印、撤销清空以及签名图片导出，适用于电子签名、签署确认等场景。

### 基础使用

直接放置组件，组件高度由外层容器决定；点击「完成」后通过 `confirm` 事件拿到图片地址，签名板为空时触发 `error`：

```html
<un-signature
    @confirm="onConfirm"
    @close="onClose"
    @error="onError"
></un-signature>
```

```ts
import { ref } from 'vue'

const result = ref('')

const onConfirm = (path: string) => {
    result.value = path
}

const onClose = () => {
    uni.showToast({
        title: '已关闭',
        icon: 'none'
    })
}

const onError = (message: string) => {
    uni.showToast({
        title: message,
        icon: 'none'
    })
}
```

### 画笔与文案配置

`pen-color-list` 设置可选颜色，`pen-size` 设置画笔粗细，`background-color` 设置画布背景色，`confirm-text` 与 `clear-text` 可替换工具栏按钮文字：

```html
<un-signature
    :pen-color-list="['#1A9BFF', '#1AAD19', '#FF1E10', '#8B5CF6']"
    :pen-size="3"
    background-color="#ffffff"
    confirm-text="保存"
    clear-text="重签"
></un-signature>
```

### 水印

`show-watermark` 开启水印，`watermark` 传入水印配置对象；`single` 为 `true` 时只绘制单个居中水印，否则按 `spacing` 平铺：

```html
<un-signature :show-watermark="true" :watermark="watermark"></un-signature>
```

```ts
const watermark = {
    text: '仅用于演示',
    fontSize: 14,
    color: 'rgba(0, 0, 0, 0.12)',
    rotate: -30,
    spacing: 120,
    showOnSave: true
}
```

### 笔锋与禁用书写

`open-smooth` 开启后按书写速度动态改变线宽，线宽范围由 `min-line-width` 与 `max-line-width` 控制；`disabled` 为 `true` 时画布只读：

```html
<un-signature :open-smooth="true" :disabled="disabled"></un-signature>
```

```ts
import { ref } from 'vue'

const disabled = ref(false)
```

### 横屏布局

`landscape` 为 `true` 时标题与工具栏分列左右两侧，适合横屏设备或平板签署场景：

```html
<un-signature :landscape="true"></un-signature>
```

### API

### Props

| 参数 | 说明 | 类型 | 默认值 |
| :--- | :--- | :--- | :--- |
| title | 标题文字 | String | 请签名 |
| showTitle | 是否显示标题 | Boolean | true |
| showToolbar | 是否显示工具栏 | Boolean | true |
| buttonShape | 工具栏按钮形状 | String | circle |
| showColorList | 是否显示颜色列表 | Boolean | true |
| penColorList | 可选画笔颜色 | Array | ['#000000', '#FF1E10', '#FFBE00', '#1A9BFF', '#1AAD19'] |
| penSize | 画笔粗细 | String \| Number | 2 |
| penColor | 默认画笔颜色 | String | #000000 |
| backgroundColor | 画布背景色，为空时透明 | String | - |
| confirmText | 完成按钮文字 | String | 完成 |
| showUndo | 是否显示撤销按钮 | Boolean | true |
| undoText | 撤销按钮文字 | String | 撤销 |
| showClear | 是否显示清空按钮 | Boolean | true |
| clearText | 清空按钮文字 | String | 清空 |
| showClose | 是否显示关闭按钮 | Boolean | true |
| closeText | 关闭按钮文字 | String | 关闭 |
| showWatermark | 是否绘制水印 | Boolean | false |
| watermark | 水印配置对象 | Object | `{}` |
| openSmooth | 是否开启笔锋 | Boolean | false |
| velocityFilterWeight | 笔锋速度平滑权重 | String \| Number | 0.7 |
| minVelocity | 笔锋最小速度 | String \| Number | 0.25 |
| minLineWidth | 笔锋最小线宽 | String \| Number | 2 |
| maxLineWidth | 笔锋最大线宽 | String \| Number | 6 |
| maxHistoryLength | 最多保留的笔画数 | String \| Number | 20 |
| disabled | 是否禁用书写 | Boolean | false |
| landscape | 是否横屏布局 | Boolean | false |
| fixed | 标题与工具栏是否吸顶/吸底 | Boolean | false |
| toolbarStyle | 工具栏自定义样式 | String \| Object | - |

### Slots

| 插槽名 | 说明 |
| :--- | :--- |
| title | 自定义标题内容 |
| toolbar | 自定义工具栏内容 |

### Events

| 事件名 | 说明 | 回调参数 |
| :--- | :--- | :--- |
| confirm | 点击完成后触发 | 图片地址 |
| close | 点击关闭后触发 | - |
| clear | 清空画布后触发 | - |
| undo | 撤销后触发 | - |
| error | 导出失败时触发 | 错误信息 |

### Methods

| 方法名 | 说明 | 参数 |
| :--- | :--- | :--- |
| clear | 清空签名板 | - |
| undo | 撤销一笔 | - |
| getImage | 导出签名图片 | - |
