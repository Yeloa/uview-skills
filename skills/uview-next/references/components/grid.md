---
title: Grid 宫格布局
createTime: 2025/10/31 14:37:50
permalink: /components/grid.html
---

<Simulator url="/pages/components/grid"></Simulator>

宫格组件用于同时展示多个同类入口，可放置图标、文字或 [Badge 徽标](/components/badge.html)，也可结合 `swiper` 实现左右滑动。

### 基本使用

外层使用 `un-grid`，通过 `col` 设置列数（默认 3）；内部 `un-grid-item` 通过默认插槽放置内容。`border` 默认 `false` 不显示边框，`align` 控制整行对齐方式：

```html
<un-grid :border="false" align="center" @click="handleClick">
    <un-grid-item v-for="(item, index) in baseList" :key="index">
        <un-icon :name="item.name" :size="22"></un-icon>
        <text class="grid-text">{{ item.title }}</text>
    </un-grid-item>
</un-grid>
```

```ts
import { ref } from 'vue'

const baseList = ref([
    { name: 'photo', title: '图片' },
    { name: 'lock', title: '锁头' }
])

const handleClick = (name: string | number) => {
    uni.showToast({
        title: `点击了${name}`,
        icon: 'none'
    })
}
```

### 显示边框

`border` 为 `true` 时按行列绘制宫格边框：

```html
<un-grid :border="true">
    <un-grid-item
        v-for="(item, index) in list"
        :key="index"
        customStyle="padding-top: 10px; padding-bottom: 10px"
    >
        <un-icon :name="item.name" :size="22"></un-icon>
        <text class="grid-text">{{ item.title }}</text>
    </un-grid-item>
</un-grid>
```

### 自定义列数与点击事件

`col` 可改为其他列数；点击某一项时 `un-grid` 会触发 `click`，回调参数为该子项的 `name`，未设置 `name` 时为其索引：

```html
<un-grid :border="false" :col="4" @click="handleClick">
    <un-grid-item v-for="(item, index) in list" :key="index" :name="item.name">
        <un-icon :name="item.name" :size="22"></un-icon>
        <text class="grid-text">{{ item.title }}</text>
    </un-grid-item>
</un-grid>
```

### 左右滑动

结合 `swiper` 与 `swiper-item` 把宫格分页展示，需为 `swiper` 指定高度：

```html
<swiper :indicator-dots="true" class="swiper">
    <swiper-item>
        <un-grid :border="true">
            <un-grid-item v-for="(item, index) in swiperList" :key="index">
                <un-icon :name="item" :size="22"></un-icon>
                <text class="grid-text">{{ '宫格' + (index + 1) }}</text>
            </un-grid-item>
        </un-grid>
    </swiper-item>
</swiper>
```

### 间距

`gutter` 设置宫格间距（数值单位 px），父级取负外边距、子项左右各取一半：

```html
<un-grid :border="false" :col="3" gutter="10">
    <un-grid-item v-for="(item, index) in list" :key="index">
        <view class="grid-item-content">
            <un-icon :name="item.name" :size="22"></un-icon>
            <text class="grid-text">{{ item.title }}</text>
        </view>
    </un-grid-item>
</un-grid>
```

### API

### Grid Props

| 参数 | 说明 | 类型 | 默认值 |
| :--- | :--- | :--- | :--- |
| col | 宫格列数 | String \| Number | 3 |
| border | 是否显示宫格边框 | Boolean | false |
| align | 整行对齐方式：left / center / right | String | left |
| bgColor | 背景颜色 | String | - |
| round | 圆角值，数值单位 px | String \| Number | - |
| gutter | 宫格间距，数值单位 px | String \| Number | - |

### GridItem Props

| 参数 | 说明 | 类型 | 默认值 |
| :--- | :--- | :--- | :--- |
| name | 宫格标识，点击时作为回调参数返回 | String \| Number | - |
| bgColor | 宫格背景颜色 | String | - |
| customStyle | 自定义样式，支持字符串或对象 | String \| Object | - |

### Grid Slots

| 插槽名 | 说明 |
| :--- | :--- |
| default | 宫格子项，通常为 `un-grid-item` |

### GridItem Slots

| 插槽名 | 说明 |
| :--- | :--- |
| default | 宫格内容 |

### Grid Events

| 事件名 | 说明 | 回调参数 |
| :--- | :--- | :--- |
| click | 点击宫格子项时触发 | name：子项 `name`，未设置时为索引 |

### GridItem Events

| 事件名 | 说明 | 回调参数 |
| :--- | :--- | :--- |
| click | 点击该宫格时触发 | name：子项 `name`，未设置时为索引 |
