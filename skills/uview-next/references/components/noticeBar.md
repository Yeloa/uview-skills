---
title: NoticeBar 滚动通知
createTime: 2025/10/31 14:37:50
permalink: /components/noticeBar.html
---

<Simulator url="/pages/components/notice-bar"></Simulator>

用于循环滚动展示通告内容，支持横向跑马灯、步进滚动、纵向轮播，以及关闭和跳转。

### 基本使用

`text` 传入字符串数组，数组内容会依次展示：

```html
<un-notice-bar :text="text"></un-notice-bar>
```

```ts
import { ref } from 'vue'

const text = ref([
    'uView Next众多组件覆盖开发过程的各个需求，组件功能丰富，多端兼容。让您快速集成，开箱即用',
    '寒雨连江夜入吴',
    '平明送客楚山孤'
])
```

### 可关闭与跳转

`mode="closable"` 在右侧显示关闭图标；`mode="link"` 显示右箭头并跳转 `url`，`link-type` 控制跳转方式：

```html
<un-notice-bar :text="text" mode="closable"></un-notice-bar>

<un-notice-bar :text="text" mode="link" url="/pages/components/tag/tag"></un-notice-bar>
```

### 滚动速度与步进

`speed` 控制横向跑马灯速度，数值越大滚动越快；`step` 为 `true` 时切换为步进式滚动，`duration` 设置步进或纵向滚动时的切换间隔：

```html
<un-notice-bar :text="text" :speed="100" mode="closable"></un-notice-bar>

<un-notice-bar :text="text" :step="true" @click="onClick"></un-notice-bar>
```

```ts
const onClick = (index: number) => {
    console.log('点击索引：', index)
}
```

### 纵向滚动

`direction="column"` 时按数组项纵向轮播，`font-weight` 可将文字加粗：

```html
<un-notice-bar :text="text" direction="column" :font-weight="true" @click="onClick"></un-notice-bar>
```

### 自定义颜色

`color` 同时作用于文字和图标，`bg-color` 设置背景，`round` 设置圆角：

```html
<un-notice-bar :text="text" color="#ffffff" bg-color="#f56c6c"></un-notice-bar>
```

### API

### Props

| 参数 | 说明 | 类型 | 默认值 |
| :--- | :--- | :--- | :--- |
| text | 显示的内容 | Array | [] |
| direction | 滚动方向：row / column | String | row |
| step | 横向是否使用步进形式滚动 | Boolean | false |
| icon | 左侧图标名称 | String | volume |
| mode | 通告模式：link / closable | String | - |
| color | 文字颜色，图标也使用该颜色 | String | #f9ae3d |
| bgColor | 背景颜色 | String | #fdf6ec |
| round | 圆角值 | String \| Number | - |
| speed | 横向跑马灯的滚动速度 | String \| Number | 50 |
| fontSize | 字体大小 | String \| Number | 14 |
| fontWeight | 是否加粗 | Boolean | false |
| disableTouch | 是否禁用触摸事件 | Boolean | false |
| duration | 滚动一个周期的时间，单位 ms | String \| Number | 2000 |
| customStyle | 自定义样式 | String \| Object | - |
| url | 跳转的页面路径 | String | - |
| linkType | 页面跳转方式：navigateTo / redirectTo / reLaunch / switchTab | String | navigateTo |

### Slots

| 插槽名 | 说明 |
| :--- | :--- |
| noticebarIcon | 自定义左侧图标 |

### Events

| 事件名 | 说明 | 回调参数 |
| :--- | :--- | :--- |
| click | 点击通告文字时触发 | index：当前项索引 |
| close | 点击右侧关闭图标时触发 | - |
