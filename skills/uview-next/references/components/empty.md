---
title: Empty 内容为空
createTime: 2025/10/31 14:37:50
permalink: /components/empty.html
---

<Simulator url="/pages/components/empty"></Simulator>

空状态组件用于数据为空时给出提示，内置十余种场景插图，也可自定义图片与文案。

### 基础用法

不传参数时 `mode` 默认为 `data`，展示数据为空的插图与文案：

```html
<un-empty></un-empty>
```

### 预置场景

`mode` 切换内置插图与默认文案：

| 取值 | 说明 |
| :--- | :--- |
| car | 购物车为空 |
| page | 页面不存在 |
| search | 没有搜索结果 |
| address | 没有收货地址 |
| wifi | 没有 WiFi |
| order | 订单为空 |
| coupon | 没有优惠券 |
| favor | 暂无收藏 |
| permission | 无权限 |
| history | 无历史记录 |
| news | 无新闻列表 |
| message | 消息列表为空 |
| list | 列表为空 |
| data | 数据为空（默认） |
| comment | 暂无评论 |

```html
<un-empty mode="car"></un-empty>
<un-empty mode="search"></un-empty>
<un-empty mode="comment"></un-empty>
```

### 自定义文案与颜色

`text` 覆盖默认文案，`text-color`、`text-size` 调整文字样式：

```html
<un-empty mode="search" text="没有找到相关商品" text-color="#ff6b00" :text-size="15"></un-empty>
```

### 自定义图片与尺寸

传入 `icon` 时忽略 `mode`，使用指定图片；`width`、`height` 控制图片尺寸，`margin-top` 控制与上一个元素的距离：

```html
<un-empty
    icon="/static/fav.png"
    text="还没有收藏内容"
    :width="120"
    :height="120"
    :margin-top="10"
></un-empty>
```

### 点击事件

点击组件时触发 `click`：

```html
<un-empty mode="comment" text="暂无评论，点击重新加载" @click="handleClick"></un-empty>
```

```ts
const handleClick = () => {
    console.log('click')
}
```

### API

### Props

| 参数 | 说明 | 类型 | 默认值 |
| :--- | :--- | :--- | :--- |
| mode | 预置场景：car / page / search / address / wifi / order / coupon / favor / permission / history / news / message / list / data / comment | String | data |
| icon | 自定义图片地址，传入后优先于 `mode` | String | - |
| text | 提示文字，不传时使用 `mode` 对应的默认文案 | String | - |
| textColor | 文字颜色 | String | - |
| textSize | 文字大小，数值单位 px | String \| Number | - |
| width | 图片宽度，数值单位 px | String \| Number | 160 |
| height | 图片高度，数值单位 px | String \| Number | 160 |
| marginTop | 距离上一个元素的距离，数值单位 px | String \| Number | 0 |

### Events

| 事件名 | 说明 | 回调参数 |
| :--- | :--- | :--- |
| click | 点击组件时触发 | event：点击事件对象 |
