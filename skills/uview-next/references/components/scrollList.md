---
title: ScrollList 横向滚动列表
createTime: 2025/10/31 14:37:50
permalink: /components/scrollList.html
---

<Simulator url="/pages/components/scroll-list"></Simulator>

横向滚动列表用于并排展示多个商品、分类等内容，支持拖拽滑动与底部指示器。

### 基本用法

通过默认插槽传入内容，子项横向排列；`scroll` 默认允许滚动，`indicator` 默认显示底部指示器：

```html
<un-scroll-list>
    <view class="goods-row">
        <view class="goods-item" v-for="(item, index) in goods" :key="index">
            <view class="goods-cover" :style="{ backgroundColor: item.color }">
                <text class="goods-cover__text">{{ index + 1 }}</text>
            </view>
            <text class="goods-price">￥{{ item.price }}</text>
        </view>
    </view>
</un-scroll-list>
```

```ts
const goods = [
    { price: '230.5', color: '#e8f1ff' },
    { price: '74.1', color: '#e7f9ef' },
    { price: '8457', color: '#fff3e0' },
    { price: '1442', color: '#ffeaea' }
]
```

### 隐藏指示器

`indicator` 设为 `false` 时不显示底部指示器：

```html
<un-scroll-list :indicator="false">
    <view class="goods-row">
        <view class="goods-item" v-for="(item, index) in goods" :key="index">
            <view class="goods-cover" :style="{ backgroundColor: item.color }">
                <text class="goods-cover__text">{{ index + 1 }}</text>
            </view>
            <text class="goods-price">￥{{ item.price }}</text>
        </view>
    </view>
</un-scroll-list>
```

### 自定义指示器

- `indicator-width`：指示器整体宽度；
- `indicator-bar-width`：滑块宽度；
- `indicator-color`：指示器轨道颜色；
- `indicator-active-color`：滑块颜色；
- `indicator-style`：指示器位置与样式。

```html
<un-scroll-list
    :indicator-width="100"
    :indicator-bar-width="30"
    indicator-color="#ffe0e0"
    indicator-active-color="#f56c6c"
    :indicator-style="indicatorStyle"
>
    <view class="goods-row">
        <view class="goods-item" v-for="(item, index) in goods" :key="index">
            <view class="goods-cover" :style="{ backgroundColor: item.color }">
                <text class="goods-cover__text">{{ index + 1 }}</text>
            </view>
            <text class="goods-price">￥{{ item.price }}</text>
        </view>
    </view>
</un-scroll-list>
```

```ts
const indicatorStyle = {
    marginTop: '8px'
}
```

### 禁止滚动

`scroll` 设为 `false` 后不可横向滑动，超出部分被裁剪：

```html
<un-scroll-list :scroll="false" :indicator="false">
    <view class="goods-row">
        <view class="goods-item" v-for="(item, index) in goods" :key="index">
            <view class="goods-cover" :style="{ backgroundColor: item.color }">
                <text class="goods-cover__text">{{ index + 1 }}</text>
            </view>
            <text class="goods-price">￥{{ item.price }}</text>
        </view>
    </view>
</un-scroll-list>
```

### 两端事件

滑动到最左端触发 `left`，滑动到最右端触发 `right`，可用于加载更多或展示提示：

```html
<un-scroll-list :indicator="false" @left="onLeft" @right="onRight">
    <view class="goods-row">
        <view class="goods-item" v-for="(item, index) in goods" :key="index">
            <view class="goods-cover" :style="{ backgroundColor: item.color }">
                <text class="goods-cover__text">{{ index + 1 }}</text>
            </view>
            <text class="goods-price">￥{{ item.price }}</text>
        </view>
    </view>
</un-scroll-list>
```

```ts
const onLeft = () => {
    console.log('已滑动到最左边')
}

const onRight = () => {
    console.log('已滑动到最右边')
}
```

### API

### Props

| 参数 | 说明 | 类型 | 默认值 |
| :--- | :--- | :--- | :--- |
| indicatorWidth | 指示器整体宽度 | String \| Number | 50 |
| indicatorBarWidth | 指示器滑块宽度 | String \| Number | 20 |
| scroll | 是否允许滚动 | Boolean | true |
| indicator | 是否显示指示器 | Boolean | true |
| indicatorColor | 指示器非激活颜色 | String | - |
| indicatorActiveColor | 指示器滑块颜色 | String | - |
| indicatorStyle | 指示器样式，可通过 bottom / left / right 定位 | String \| Object | - |

### Events

| 事件名 | 说明 | 回调参数 |
| :--- | :--- | :--- |
| left | 滑动到最左边时触发 | - |
| right | 滑动到最右边时触发 | - |

### Slots

| 插槽名 | 说明 | 参数 |
| :--- | :--- | :--- |
| default | 横向排列的内容 | - |
