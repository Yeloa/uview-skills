---
title: Watermark 水印
createTime: 2025/10/31 14:37:50
permalink: /components/watermark.html
---

<Simulator url="/pages/components/watermark"></Simulator>

在插槽内容之上覆盖一层由画布绘制的平铺水印，支持文字与图片，不阻挡页面操作。

### 文字水印

`text` 设置水印文字，`gap-x`、`gap-y` 控制水印单元的水平与垂直间距：

```html
<un-watermark text="uview-unix" :gap-x="60" :gap-y="60">
    <view class="content">
        <text>水印平铺覆盖整个内容区域，且不阻挡点击操作</text>
    </view>
</un-watermark>
```

### 自定义样式

`color`、`font-size`、`opacity`、`rotate` 等属性可调整文字颜色、字号、透明度与旋转角度：

```html
<un-watermark
    text="内部资料"
    color="#fa3534"
    :font-size="16"
    :gap-x="80"
    :gap-y="60"
    :rotate="30"
    :opacity="0.4"
>
    <view class="content">
        <text>红色文字、旋转 30 度、透明度 0.4</text>
    </view>
</un-watermark>
```

### 图片水印

设置 `image` 后优先绘制图片，图片按 `width`、`height` 等比缩放后平铺：

```html
<un-watermark
    image="/static/logo.png"
    :width="40"
    :height="40"
    :gap-x="40"
    :gap-y="40"
    :rotate="0"
    :opacity="0.5"
>
    <view class="content">
        <text>图片水印按 width / height 等比缩放后平铺</text>
    </view>
</un-watermark>
```

### API

### Props

| 参数 | 说明 | 类型 | 默认值 |
| :--- | :--- | :--- | :--- |
| text | 水印文字 | String | - |
| image | 水印图片地址，设置后优先绘制图片 | String | - |
| fontSize | 字体大小，单位 px | String \| Number | 15 |
| fontWeight | 字体粗细 | String \| Number | '400' |
| fontFamily | 字体族 | String | sans-serif |
| color | 水印颜色 | String | rgba(0, 0, 0, 0.15) |
| opacity | 水印透明度，0 ~ 1 | String \| Number | 1 |
| width | 单个水印宽度，单位 px | String \| Number | 100 |
| height | 单个水印高度，单位 px | String \| Number | 100 |
| gapX | 水印水平间距，单位 px | String \| Number | 0 |
| gapY | 水印垂直间距，单位 px | String \| Number | 0 |
| rotate | 水印旋转角度，单位度 | String \| Number | -22 |
| zIndex | 水印层级 | String \| Number | 1 |
| fullScreen | 是否铺满整个窗口 | Boolean | false |

### Slots

| 插槽名 | 说明 |
| :--- | :--- |
| default | 被水印覆盖的内容 |

### Methods

| 方法名 | 说明 | 参数 | 返回值 |
| :--- | :--- | :--- | :--- |
| refresh | 重新绘制水印 | - | - |
