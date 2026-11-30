---
title: Gap 间隔槽
createTime: 2025/10/31 14:37:50
permalink: /components/gap.html
---

<Simulator url="/pages/components/gap"></Simulator>

用于内容块之间插入一块纯色间隔，统一页面风格，减少重复布局代码。

### 基本使用

`bgColor` 设置背景颜色，不传时使用主题默认背景色：

```html
<un-gap bgColor="#f3f4f6"></un-gap>
<un-gap bgColor="#2979ff"></un-gap>
```

### 自定义高度

`height` 设置间隔槽高度，数值单位 px，默认 20：

```html
<un-gap bgColor="#f3f4f6" height="40"></un-gap>
```

### 设置上下边距

`margin-top` 与 `margin-bottom` 控制与前、后元素的距离，数值单位 px：

```html
<un-gap bgColor="#f3f4f6" margin-top="20" margin-bottom="20"></un-gap>
```

### API

### Props

| 参数 | 说明 | 类型 | 默认值 |
| :--- | :--- | :--- | :--- |
| height | 间隔槽高度，数值单位 px | String \| Number | 20 |
| bgColor | 背景颜色，不传时使用主题默认背景色 | String | - |
| marginTop | 与前一个元素的距离，数值单位 px | String \| Number | 0 |
| marginBottom | 与后一个元素的距离，数值单位 px | String \| Number | 0 |
