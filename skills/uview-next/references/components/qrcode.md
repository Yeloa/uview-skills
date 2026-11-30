---
title: Qrcode 二维码
createTime: 2025/10/31 14:37:50
permalink: /components/qrcode.html
---

<Simulator url="/pages/components/qrcode"></Simulator>

基于画布绘制的二维码组件，支持中心图标、前景与定位角配色、容错级别、状态遮罩以及长按获取图片。

### 基本使用

`value` 为二维码内容，`size` 控制宽高（默认 140），长按时触发 `longpress` 并返回图片地址：

```html
<un-qrcode value="https://uview.d3u.cn" :size="200" @longpress="onLongpress"></un-qrcode>
```

```ts
const onLongpress = (path: string) => {
    console.log('二维码图片地址：', path)
}
```

### 中心图标

`icon` 设置中心图标，`icon-size` 控制图标尺寸，建议不超过二维码尺寸的四分之一：

```html
<un-qrcode
    value="https://uview.d3u.cn"
    :size="200"
    icon="/static/logo.png"
    :icon-size="44"
></un-qrcode>
```

### 自定义颜色

`foreground` 控制码点颜色，`pdground` 控制三个定位角颜色，`background` 控制背景色：

```html
<un-qrcode
    value="https://uview.d3u.cn/qrcode"
    :size="200"
    foreground="#1a9bff"
    pdground="#fa3534"
    background="#ffffff"
></un-qrcode>
```

### 容错级别

`level` 支持 `L` / `M` / `Q` / `H`，分别可恢复约 7% / 15% / 25% / 30% 的数据，默认为 `H`：

```html
<un-qrcode value="https://uview.d3u.cn" :size="110" level="L"></un-qrcode>
<un-qrcode value="https://uview.d3u.cn" :size="110" level="M"></un-qrcode>
<un-qrcode value="https://uview.d3u.cn" :size="110" level="Q"></un-qrcode>
```

### 状态遮罩

`status` 支持 `loading` / `expired` / `scanned`，`expired` 状态下点击刷新按钮会触发 `refresh`；`expired-text`、`scanned-text`、`refresh-text` 可自定义提示文案：

```html
<un-qrcode
    :value="dynamicValue"
    :size="180"
    :status="status"
    @refresh="onRefresh"
></un-qrcode>
```

```ts
import { ref } from 'vue'

const status = ref('')
const dynamicValue = ref('https://uview.d3u.cn?t=1')

const onRefresh = () => {
    dynamicValue.value = `https://uview.d3u.cn?t=${Date.now()}`
    status.value = ''
}
```

### image 模式

`mode="image"` 时把画布结果导出为图片节点，便于长按保存：

```html
<un-qrcode value="https://uview.d3u.cn" :size="180" mode="image"></un-qrcode>
```

### API

### Props

| 参数 | 说明 | 类型 | 默认值 |
| :--- | :--- | :--- | :--- |
| value | 二维码内容 | String | - |
| size | 二维码尺寸，数字单位 px | String \| Number | 140 |
| background | 背景色 | String | #ffffff |
| foreground | 前景色（码点颜色） | String | #000000 |
| pdground | 定位角颜色 | String | #000000 |
| level | 容错级别：L / M / Q / H | String | H |
| icon | 中心图标地址 | String | - |
| iconSize | 中心图标尺寸 | String \| Number | 30 |
| mode | 显示模式：canvas / image | String | canvas |
| status | 状态遮罩：loading / expired / scanned | String | - |
| expiredText | 过期提示文字 | String | 二维码已过期 |
| scannedText | 已扫描提示文字 | String | 二维码已扫描 |
| refreshText | 刷新按钮文字 | String | 刷新 |

### Slots

| 插槽名 | 说明 |
| :--- | :--- |
| loading | 自定义加载状态 |
| expired | 自定义过期状态 |
| scanned | 自定义已扫描状态 |

### Events

| 事件名 | 说明 | 回调参数 |
| :--- | :--- | :--- |
| change | 二维码重绘完成后触发 | - |
| refresh | 点击过期遮罩上的刷新按钮时触发 | - |
| longpress | 长按二维码时触发 | path：图片地址 |
| error | 生成或导出失败时触发 | message：错误信息 |

### Methods

| 方法名 | 说明 | 参数 | 返回值 |
| :--- | :--- | :--- | :--- |
| make | 重新绘制二维码并触发 `change` | - | - |
| toTempFilePath | 导出二维码图片 | options | Promise\<String\> |
