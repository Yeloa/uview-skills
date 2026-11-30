---
title: LoadMore 加载更多
createTime: 2025/10/31 14:37:50
permalink: /components/loadMore.html
---

<Simulator url="/pages/components/loadmore"></Simulator>

用于标识页面底部的数据加载状态，包含加载前、加载中和没有更多三种状态。

### 基本用法

`status` 取 `loadmore` 时显示「加载更多」，`loading` 时显示加载动画，`nomore` 时显示「没有更多了」：

```html
<un-loadmore status="loadmore"></un-loadmore>

<un-loadmore status="loading"></un-loadmore>

<un-loadmore status="nomore"></un-loadmore>
```

### 手动触发加载

`status` 为 `loadmore` 时，点击组件会触发 `loadmore` 事件，适合数据不满一页、无法触发上拉加载的场景：

```html
<un-loadmore :line="true" status="loadmore" @loadmore="loadmore"></un-loadmore>
```

```ts
const loadmore = () => {
    console.log('加载更多')
}
```

### 自定义提示语

`loadmore-text`、`loading-text`、`nomore-text` 分别设置三种状态的提示文字：

```html
<un-loadmore
    status="loading"
    loading-text="努力加载中,先喝杯茶"
    color="#909399"
></un-loadmore>
```

### 圆点与分割线

`is-dot` 为 `true` 时，`nomore` 状态显示为「●」；`line` 显示两侧分割线，`dashed` 切换为虚线，`line-color` 设置线条颜色：

```html
<un-loadmore :line="true" status="nomore" :is-dot="true" color="#909399"></un-loadmore>

<un-loadmore
    loadmore-text="看,我和别人不一样"
    color="#1CD29B"
    line-color="#1CD29B"
    :dashed="true"
    :line="true"
></un-loadmore>
```

### 加载动画

`icon-mode` 支持 `circle` / `spinner` / `semicircle` / `custom`；`icon-name` 在 `custom` 模式下指定 un-icon 图标名；`icon-size`、`icon-color` 调整图标，`:icon="false"` 关闭图标：

```html
<un-loadmore status="loading" icon-mode="circle"></un-loadmore>

<un-loadmore status="loading" icon-mode="spinner"></un-loadmore>

<un-loadmore status="loading" icon-mode="semicircle"></un-loadmore>

<un-loadmore status="loading" icon-mode="custom" icon-name="refresh"></un-loadmore>
```

### API

### Props

| 参数 | 说明 | 类型 | 默认值 |
| :--- | :--- | :--- | :--- |
| status | 组件状态：loadmore / loading / nomore | String | loadmore |
| bgColor | 组件背景颜色 | String | - |
| icon | 加载中时是否显示图标 | Boolean | true |
| fontSize | 字体大小 | String \| Number | - |
| iconSize | 图标大小 | String \| Number | 17 |
| color | 字体颜色 | String | - |
| iconMode | 加载动画类型：circle / spinner / semicircle / custom | String | spinner |
| iconName | 自定义图标名称，`iconMode` 为 custom 时有效 | String | - |
| loadmoreText | 加载前的提示语 | String | 加载更多 |
| loadingText | 加载中的提示语 | String | 正在加载... |
| nomoreText | 没有更多的提示语 | String | 没有更多了 |
| isDot | `status` 为 nomore 时是否显示为「●」 | Boolean | false |
| iconColor | 加载动画的颜色 | String | - |
| marginTop | 与前一个元素的距离 | String \| Number | - |
| marginBottom | 与后一个元素的距离 | String \| Number | - |
| height | 高度 | String \| Number | - |
| line | 是否显示两侧分割线 | Boolean | false |
| lineColor | 线条颜色 | String | #E6E8EB |
| dashed | 是否使用虚线 | Boolean | false |

### Events

| 事件名 | 说明 | 回调参数 |
| :--- | :--- | :--- |
| loadmore | `status` 为 loadmore 时点击组件触发 | - |
