---
title: Line 线条
createTime: 2025/10/31 14:37:50
permalink: /components/line.html
---

<Simulator url="/pages/components/line"></Simulator>

用于分隔内容块的一根线条，支持横向与竖向、0.5px 细线、虚线与间距设置。

### 基本使用

`color` 设置线条颜色；`length` 可带单位（如 `50%`、`200rpx`）或直接传数值，横向时为宽度，竖向时为高度：

```html
<un-line></un-line>
<un-line color="#2979ff"></un-line>
<un-line length="200"></un-line>
```

### 竖向线条

`direction` 为 `col` 时线条竖向显示，此时 `length` 表示高度：

```html
<un-line length="30" color="#2979ff" direction="col"></un-line>
```

### 细线与间距

- `hairline` 默认 `true`，线条通过缩放呈现 0.5px 细线，设为 `false` 显示 1px；
- `margin` 设置线条与四周元素的间距，数值单位 px。

```html
<un-line :hairline="false"></un-line>
<un-line margin="20"></un-line>
```

### 虚线

`dashed` 为 `true` 时显示虚线：

```html
<un-line color="#2979ff" :dashed="true"></un-line>
```

### API

### Props

| 参数 | 说明 | 类型 | 默认值 |
| :--- | :--- | :--- | :--- |
| color | 线条颜色 | String | - |
| length | 长度，横向为宽度、竖向为高度，可带单位 | String \| Number | 100% |
| direction | 线条方向：row 横向 / col 竖向 | String | row |
| hairline | 是否显示 0.5px 细线 | Boolean | true |
| margin | 线条与四周元素的间距，数值单位 px | String \| Number | - |
| dashed | 是否虚线 | Boolean | false |
