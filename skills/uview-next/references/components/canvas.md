---
title: Canvas 画布
createTime: 2025/10/31 14:37:50
permalink: /components/canvas.html
---

<Simulator url="/pages/components/canvas"></Simulator>

对内置 canvas 的跨端封装，自动获取 2D 上下文、按设备像素比处理高清屏，并统一各端的图片导出方式。

### 基本使用

`width` 默认铺满父容器，`height` 默认 150；画布初始化完成后触发 `ready`，回调参数包含 `canvas`、`context`、`renderingContext` 与 `pixelRatio`，`getSize` 返回画布的宽高与像素比：

```html
<un-canvas ref="canvasRef" :height="200" @ready="onReady"></un-canvas>
```

```ts
import { ref } from 'vue'

const canvasRef = ref()

const onReady = (event: any) => {
    const ctx = event.renderingContext
    const size = canvasRef.value.getSize()

    ctx.fillStyle = '#2979ff'
    ctx.fillRect(20, 20, 80, 80)

    ctx.beginPath()
    ctx.fillStyle = '#19be6b'
    ctx.arc(160, 60, 40, 0, Math.PI * 2)
    ctx.fill()

    ctx.fillStyle = '#303133'
    ctx.font = '16px sans-serif'
    ctx.fillText('Hello uni-app x', 20, 140)

    ctx.beginPath()
    ctx.strokeStyle = '#ff9900'
    ctx.lineWidth = 4
    ctx.moveTo(20, 170)
    ctx.lineTo(size.width - 20, 170)
    ctx.stroke()
}
```

### 导出图片

`toTempFilePath` 导出图片文件路径，`toDataURL` 返回画布的 DataURL：

```html
<un-canvas ref="canvasRef" :height="200" @ready="onReady"></un-canvas>
<un-button type="primary" text="导出临时文件" @click="onExportFile"></un-button>
<un-button type="success" text="导出 Base64" @click="onExportBase64"></un-button>
```

```ts
const onExportFile = async () => {
    try {
        const path = await canvasRef.value.toTempFilePath()
        console.log('导出成功：', path)
    } catch (error) {
        console.log('导出失败：', error)
    }
}

const onExportBase64 = () => {
    const base64 = canvasRef.value.toDataURL()
}
```

### 触摸事件

`disable-scroll` 为 `true` 时在画布内滑动不会带动页面滚动，触摸事件会原样转发：

```html
<un-canvas
    ref="touchCanvasRef"
    :height="160"
    :disable-scroll="true"
    @ready="onTouchReady"
    @touchstart="onTouchStart"
    @touchmove="onTouchMove"
    @touchend="onTouchEnd"
></un-canvas>
```

```ts
const onTouchStart = (event: any) => {
    const touch = event?.touches?.[0]
    console.log('触摸开始：', touch?.clientX, touch?.clientY)
}

const onTouchMove = (event: any) => {
    console.log('触摸移动', event)
}

const onTouchEnd = () => {
    console.log('触摸结束')
}
```

### API

### Props

| 参数 | 说明 | 类型 | 默认值 |
| :--- | :--- | :--- | :--- |
| width | 画布宽度，数字单位 px | String \| Number | 100% |
| height | 画布高度，数字单位 px | String \| Number | 150 |
| disableScroll | 在画布中移动时是否禁止页面滚动 | Boolean | false |

### Events

| 事件名 | 说明 | 回调参数 |
| :--- | :--- | :--- |
| ready | 画布初始化完成 | `{ canvas, context, renderingContext, pixelRatio }` |
| error | 画布发生错误 | `{ errMsg }` |
| touchstart | 手指触摸开始 | event |
| touchmove | 手指触摸后移动 | event |
| touchend | 手指触摸结束 | event |
| touchcancel | 触摸动作被打断 | event |

### Methods

| 方法名 | 说明 | 参数 | 返回值 |
| :--- | :--- | :--- | :--- |
| getCanvas | 获取画布元素 | - | canvas |
| getContext | 获取 2D 渲染上下文 | - | renderingContext |
| getCanvasContext | 获取异步创建画布时返回的上下文对象 | - | canvasContext |
| getSize | 获取画布宽高与像素比 | - | `{ width, height, pixelRatio }` |
| toDataURL | 导出画布 DataURL | - | String |
| toTempFilePath | 导出画布为图片路径 | options（预留） | Promise\<String\> |
| clear | 清空画布 | - | - |
| refresh | 重新测量尺寸并应用像素比 | - | Promise\<void\> |
