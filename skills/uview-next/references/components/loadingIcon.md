---
title: Loading 加载动画
createTime: 2025/10/31 14:37:50
permalink: /components/loadingIcon.html
---

<Simulator url="/pages/components/loading"></Simulator>

纯 CSS 动画实现的加载组件，常用于列表加载、页面请求等「正在加载」的场景。

### 基本案例

`mode` 支持 `spinner`（默认，12 条旋转线条）/ `circle-dots`（旋转圆点）/ `circle`（圆环）/ `semicircle`（半圆弧）：

```html
<un-loading></un-loading>
<un-loading mode="circle-dots"></un-loading>
<un-loading mode="circle"></un-loading>
<un-loading mode="semicircle"></un-loading>
```

### 主题色

`type` 支持 `primary` / `success` / `info` / `warning` / `error`，四种模式都生效；不传时使用中性灰：

```html
<un-loading mode="spinner" type="primary"></un-loading>
<un-loading mode="circle-dots" type="success"></un-loading>
<un-loading mode="circle" type="warning"></un-loading>
<un-loading mode="semicircle" type="error"></un-loading>
```

四个模式 × 五种主题可以自由组合，示例页用循环逐行展示。

### 自定义颜色

`color` 覆盖动画的活动色；`inactiveColor` 只在 `circle` 模式下生效，用于设置暗边颜色：

```html
<un-loading color="#19be6b"></un-loading>
<un-loading color="#19be6b" mode="circle-dots"></un-loading>
<un-loading color="#19be6b" inactiveColor="#acf7d2" mode="circle"></un-loading>
<un-loading color="#19be6b" mode="semicircle"></un-loading>
```

### 自定义图标

`mode="custom"` 时通过 `icon` 指定 un-icon 图标名，颜色与大小分别受 `type`、`color`、`size` 控制：

```html
<un-loading mode="custom" icon="reload" type="primary"></un-loading>
<un-loading mode="custom" icon="setting" type="success"></un-loading>
```

### 使用插槽自定义图标

默认插槽会替换内置动画，可放 `un-icon`、图片或任意内容：

```html
<un-loading mode="custom">
    <un-icon name="hourglass-half-fill" size="25" type="error"></un-icon>
</un-loading>

<un-loading>
    <un-icon name="reload" size="24" type="primary"></un-icon>
</un-loading>
```

### 自定义文字

`text` 添加加载文字，`textColor` / `textSize` 调整样式；`vertical` 让图标与文字上下排列：

```html
<un-loading text="加载中"></un-loading>
<un-loading text="加载中" vertical></un-loading>
<un-loading text="请稍候" textColor="#409eff" textSize="16"></un-loading>
```

### 大小与时长

`size` 控制图标尺寸（默认 24），`duration` 控制一圈动画时长（默认 1200ms）：

```html
<un-loading :size="16"></un-loading>
<un-loading :size="32" type="primary"></un-loading>
<un-loading :duration="2400" text="慢速"></un-loading>
```

### API

### Props

| 参数 | 说明 | 类型 | 默认值 |
| :--- | :--- | :--- | :--- |
| mode | 动画模式：spinner / circle-dots / circle / semicircle / custom | String | spinner |
| type | 主题色：primary / success / info / warning / error | String | - |
| color | 自定义动画颜色，优先级高于 `type` | String | - |
| inactiveColor | 暗边颜色，仅 `mode="circle"` 生效 | String | - |
| size | 图标尺寸，数值单位 px | String \| Number | 24 |
| duration | 单圈动画时长，单位 ms | Number | 1200 |
| timingFunction | 动画曲线，`spinner` 模式不生效 | String | ease-in-out |
| icon | 自定义图标名称，`mode="custom"` 时生效 | String | - |
| text | 加载文字 | String | - |
| textColor | 文字颜色 | String | - |
| textSize | 文字大小，数值单位 px | String \| Number | - |
| vertical | 图标与文字是否上下排列 | Boolean | false |

### Slots

| 插槽名 | 说明 |
| :--- | :--- |
| default | 自定义加载图标（替换内置动画） |
| text | 自定义加载文字 |
