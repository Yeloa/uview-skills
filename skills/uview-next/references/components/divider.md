---
title: Divider 分割线
createTime: 2025/10/31 14:37:50
permalink: /components/divider.html
---

<Simulator url="/pages/components/divider"></Simulator>

区隔内容的分割线，通常用于区块之间或页面底部「没有更多」的提示。

### 基本使用

`text` 设置中间文字，`position` 控制文字位置，可选 `left` / `center`（默认）/ `right`：

```html
<un-divider text="分割线"></un-divider>
<un-divider text="分割线" position="left"></un-divider>
<un-divider text="分割线" position="right"></un-divider>
```

### 线条样式

`dashed` 为 `true` 时显示虚线；`hairline` 默认 `true`，线条呈现为 0.5px 细线：

```html
<un-divider text="分割线" :dashed="true"></un-divider>
<un-divider text="分割线" :hairline="true"></un-divider>
```

### 文本与线条样式

`bold` 文字加粗，`size` 设置字号（数值单位 px），`color` 设置文字颜色，`line-color` 设置线条颜色：

```html
<un-divider text="分割线" :bold="true"></un-divider>
<un-divider
    text="分割线"
    :size="16"
    color="#2979ff"
    line-color="#2979ff"
></un-divider>
```

### 点替代文字

`dot` 为 `true` 时以圆点替代文字，优先于 `text`：

```html
<un-divider text="分割线" :dot="true"></un-divider>
```

### 自定义内容

默认插槽可放置任意内容，此时不传 `text` 即可：

```html
<un-divider>
    <text class="slot-text">分割线</text>
</un-divider>
```

### API

### Props

| 参数 | 说明 | 类型 | 默认值 |
| :--- | :--- | :--- | :--- |
| dashed | 是否虚线 | Boolean | false |
| hairline | 是否显示 0.5px 细线 | Boolean | true |
| dot | 是否以点替代文字，优先于 `text` | Boolean | false |
| position | 文字位置：left / center / right | String | center |
| text | 文本内容 | String \| Number | - |
| bold | 文字是否加粗 | Boolean | false |
| size | 文字大小，数值单位 px | String \| Number | - |
| color | 文字颜色 | String | - |
| lineColor | 线条颜色 | String | - |

### Slots

| 插槽名 | 说明 |
| :--- | :--- |
| default | 自定义中间内容 |

### Events

| 事件名 | 说明 | 回调参数 |
| :--- | :--- | :--- |
| click | 点击分割线时触发 | - |
