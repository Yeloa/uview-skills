---
title: Layout 布局
createTime: 2025/10/31 14:37:50
permalink: /components/layout.html
---

<Simulator url="/pages/components/layout"></Simulator>

通过基础的 12 分栏，迅速简便地创建布局。`un-row` 表示一行，`un-col` 表示一列，`un-col` 通过 `span` 占据 12 份中的若干份。

### 基本使用

```html
<un-row class="row-gap">
    <un-col :span="6">
        <view class="demo-layout bg-purple-light"></view>
    </un-col>
    <un-col :span="6">
        <view class="demo-layout bg-purple"></view>
    </un-col>
</un-row>

<un-row class="row-gap">
    <un-col :span="4">
        <view class="demo-layout bg-purple"></view>
    </un-col>
    <un-col :span="4">
        <view class="demo-layout bg-purple-light"></view>
    </un-col>
    <un-col :span="4">
        <view class="demo-layout bg-purple-dark"></view>
    </un-col>
</un-row>

<un-row justify="between">
    <un-col :span="3">
        <view class="demo-layout bg-purple"></view>
    </un-col>
    <un-col :span="3">
        <view class="demo-layout bg-purple-light"></view>
    </un-col>
    <un-col :span="3">
        <view class="demo-layout bg-purple"></view>
    </un-col>
    <un-col :span="3">
        <view class="demo-layout bg-purple-light"></view>
    </un-col>
</un-row>
```

```scss
/* 以下示例共用 */
.row-gap {
    margin-bottom: 10px;
}

.demo-layout {
    width: 100%;
    height: 25px;
    border-radius: 4px;
}

.bg-purple {
    background-color: $un-color-primary-light;
}

.bg-purple-light {
    background-color: $un-color-primary-lighter;
}

.bg-purple-dark {
    background-color: $un-color-primary;
}
```

### 分栏间隔

`un-row` 的 `gutter` 指定栏与栏之间的间隔（px）：行两侧各负 `gutter/2`，每列左右各加 `gutter/2` 的 padding，因此整体宽度保持不变。

```html
<un-row justify="between" gutter="10">
    <un-col :span="3">
        <view class="demo-layout bg-purple"></view>
    </un-col>
    <un-col :span="3">
        <view class="demo-layout bg-purple-light"></view>
    </un-col>
    <un-col :span="3">
        <view class="demo-layout bg-purple"></view>
    </un-col>
    <un-col :span="3">
        <view class="demo-layout bg-purple-light"></view>
    </un-col>
</un-row>
```

### 混合布局

不同 `span` 组合即可得到不同比例：

```html
<un-row justify="between" gutter="10">
    <un-col :span="2">
        <view class="demo-layout bg-purple-light"></view>
    </un-col>
    <un-col :span="4">
        <view class="demo-layout bg-purple"></view>
    </un-col>
    <un-col :span="6">
        <view class="demo-layout bg-purple-dark"></view>
    </un-col>
</un-row>
```

### 分栏偏移

`un-col` 的 `offset` 指定左侧偏移的栏数，计算方式与 `span` 相同：

```html
<un-row justify="between" class="row-gap">
    <un-col :span="3" :offset="3">
        <view class="demo-layout bg-purple-light"></view>
    </un-col>
    <un-col :span="3" :offset="3">
        <view class="demo-layout bg-purple"></view>
    </un-col>
</un-row>

<un-row>
    <un-col :span="3">
        <view class="demo-layout bg-purple-light"></view>
    </un-col>
    <un-col :span="3" :offset="3">
        <view class="demo-layout bg-purple"></view>
    </un-col>
</un-row>
```

### 对齐方式

`un-row` 的 `justify` 控制水平排列、`align` 控制垂直排列；不设置 `justify` 时按默认 `start` 从左依次排列，设置 `justify="between"` 后两端对齐：

```html
<un-row justify="between" class="row-gap">
    <un-col :span="3">
        <view class="demo-layout bg-purple-light"></view>
    </un-col>
    <un-col :span="3">
        <view class="demo-layout bg-purple"></view>
    </un-col>
</un-row>

<un-row>
    <un-col :span="3">
        <view class="demo-layout bg-purple-light"></view>
    </un-col>
    <un-col :span="3">
        <view class="demo-layout bg-purple"></view>
    </un-col>
</un-row>
```

### API

### Row Props

| 参数 | 说明 | 类型 | 默认值 |
| :--- | :--- | :--- | :--- |
| gutter | 栅格间隔，单位 px；行左右各负 `gutter/2`，列左右各加 `gutter/2` | String \| Number | - |
| justify | 水平排列：start / end / center / around / between（也支持 flex-start、space-between 等原生值） | String | start |
| align | 垂直排列：top / center / bottom / stretch | String | center |
| wrap | 是否换行 | Boolean | false |

### Col Props

| 参数 | 说明 | 类型 | 默认值 |
| :--- | :--- | :--- | :--- |
| span | 占据的列数，总 12 等分（0~12） | String \| Number | 12 |
| offset | 左侧偏移的列数，计算方式与 `span` 相同 | String \| Number | - |
| justify | 列内水平排列方式 | String | start |
| align | 列内垂直对齐：top / center / bottom / stretch | String | center |
| textAlign | 文字水平对齐：left / center / right | String | left |

### Row Events

| 事件名 | 说明 | 回调参数 |
| :--- | :--- | :--- |
| click | 点击该行时触发 | event：原生事件对象 |

### Col Events

| 事件名 | 说明 | 回调参数 |
| :--- | :--- | :--- |
| click | 点击该列时触发，内部已阻止冒泡到 `un-row` | event：原生事件对象 |
