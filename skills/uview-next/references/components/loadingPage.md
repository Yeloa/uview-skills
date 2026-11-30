---
title: LoadingPage 加载页
createTime: 2025/10/31 14:37:50
permalink: /components/loadingPage.html
---

<Simulator url="/pages/componentsA/loading-page/loading-page"></Simulator>

### 基本使用

```html
<template>
	<view>
		<un-loading-page></un-loading-page>
	</view>
</template>
```

### 显示或隐藏

`loading`可以指定是否显示加载页

```html
<un-loading-page :loading="true"></un-loading-page>
```

### 文字内容

`loading-text`可以指定提示内容

```html
<un-loading-page loading-text="loading..."></un-loading-page>
```

### 动画模式

`loading-mode`可以指定加载动画的模式, 默认为`circle`

```html
<un-loading-page loading-mode="spinner"></un-loading-page>
<un-loading-page loading-mode="semicircle"></un-loading-page>
```

### 动画图片

`image`可以指定文字上方用于替换loading动画的图片

```html
<un-loading-page image="/static/logo.png"></un-loading-page>
```

### 文字颜色

`color`可以指定文字颜色

```html
<un-loading-page color="#666"></un-loading-page>
```

### 文字大小

`font-size`可以指定文字大小

```html
<un-loading-page font-size="24"></un-loading-page>
```

### 图标大小

`icon-size`可以指定图标大小

```html
<un-loading-page icon-size="36"></un-loading-page>
```

### 背景颜色

`bg-color`可以指定背景颜色

```html
<un-loading-page bg-color="#e8e8e8"></un-loading-page>
```

### 图标颜色

`loading-color`可以指定加载中图标的颜色

```html
<un-loading-page loading-color="#000000"></un-loading-page>
```

### API

### Props

| 参数 | 说明 | 类型 | 默认值 |
| :- | :- | :- | :- |
| loadingText | 提示内容 | String &#124; Number | 正在加载 |
| image | 文字上方用于替换loading动画的图片 | String | - |
| loadingMode | 加载动画的模式 | <Popover title="Enum" content="spinner/semicircle" /> | circle |
| loading | 是否加载中 | boolean | false |
| bgColor | 背景颜色 | String | #ffffff |
| color | 文字颜色 | String | #C8C8C8 |
| fontSize | 文字大小 | String &#124; Number | 19 |
| iconSize | 图标大小 | String &#124; Number | 28 |
| loadingColor | 加载中图标的颜色 | String | #C8C8C8 |

