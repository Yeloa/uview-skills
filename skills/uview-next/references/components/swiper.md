---
title: Swiper 轮播图
createTime: 2025/10/31 14:37:50
permalink: /components/swiper.html
---

<Simulator url="/pages/components/swiper"></Simulator>

轮播图用于广告位、活动页等场景，支持图片与视频、标题、指示器以及多种切换动效。

### 基础用法

`list` 传入轮播项数组，每项的 `url` 为图片地址；`change` 与 `click` 均回调当前索引：

```html
<un-swiper :list="list" @change="onChange" @click="onClick"></un-swiper>
<text>当前索引：{{ currentIndex }}</text>
```

```ts
import { ref } from 'vue'

const list = ref([
    { url: 'https://uview.d3u.cn/web/static/uview/album/1.jpg' },
    { url: 'https://uview.d3u.cn/web/static/uview/album/2.jpg' },
    { url: 'https://uview.d3u.cn/web/static/uview/album/3.jpg' }
])

const currentIndex = ref(0)

const onChange = (index: number) => {
    currentIndex.value = index
}

const onClick = (index: number) => {
    uni.showToast({
        title: `点击第 ${index + 1} 项`,
        icon: 'none'
    })
}
```

### 显示标题

`show-title` 为 `true` 时在轮播项底部展示 `title`；此时内置指示器不渲染：

```html
<un-swiper :list="list" :show-title="true" :autoplay="false" :circular="true"></un-swiper>
```

```ts
const list = ref([
    { url: 'https://uview.d3u.cn/web/static/uview/album/2.jpg', title: '昨夜星辰昨夜风，画楼西畔桂堂东' },
    { url: 'https://uview.d3u.cn/web/static/uview/album/1.jpg', title: '身无彩凤双飞翼，心有灵犀一点通' },
    { url: 'https://uview.d3u.cn/web/static/uview/album/3.jpg', title: '谁念西风独自凉，萧萧黄叶闭疏窗，沉思往事立残阳' }
])
```

### 指示器

`indicator` 控制是否显示指示器，`indicator-mode` 支持 `line` / `dot` / `number`，`indicator-style` 可调整指示器位置：

```html
<un-swiper :list="list" :indicator="true" indicator-mode="line" :circular="true"></un-swiper>

<un-swiper :list="list" :indicator="true" indicator-mode="dot" :circular="true"></un-swiper>

<un-swiper
    :list="list"
    :indicator="true"
    indicator-mode="number"
    :circular="true"
    indicator-style="right: 10px"
></un-swiper>
```

### 加载态

`loading` 为 `true` 时展示加载占位，不渲染轮播内容：

```html
<un-swiper :list="list" :loading="true"></un-swiper>
```

### 嵌入视频

当项地址为视频时自动按视频渲染，`poster` 指定视频封面；切换或播放时会暂停其他视频：

```html
<un-swiper :list="videoList" :autoplay="false"></un-swiper>
```

```ts
const videoList = ref([
    {
        url: 'https://www.w3schools.com/html/mov_bbb.mp4',
        title: '视频轮播项',
        poster: 'https://uview.d3u.cn/web/static/uview/album/1.jpg'
    },
    { url: 'https://uview.d3u.cn/web/static/uview/album/2.jpg', title: '图片轮播项' },
    { url: 'https://uview.d3u.cn/web/static/uview/album/3.jpg', title: '图片轮播项' }
])
```

### 轮播模式

`mode` 支持 `card` / `chain` / `coverflow` / `fade`，配合 `radius`、`bg-color` 可实现卡片效果；`card` 模式下 `scale` 控制非当前项缩放比例：

```html
<un-swiper :list="list" mode="card" :circular="true" radius="5" bg-color="transparent"></un-swiper>

<un-swiper :list="list" mode="chain" :autoplay="false" radius="5" bg-color="transparent"></un-swiper>

<un-swiper :list="list" mode="coverflow" :circular="true" :autoplay="false" radius="5" bg-color="transparent"></un-swiper>

<un-swiper :list="list" mode="fade" :autoplay="false" radius="5" bg-color="transparent"></un-swiper>
```

### 播放控制

- `autoplay`：是否自动播放，默认 `true`；
- `interval`：自动播放间隔，单位 ms；
- `duration`：切换动画时长，单位 ms；
- `circular`：是否从最后一张无缝回到第一张。

```html
<un-swiper
    :list="list"
    :autoplay="true"
    :interval="3000"
    :duration="300"
    :circular="true"
></un-swiper>
```

### API

### Props

| 参数 | 说明 | 类型 | 默认值 |
| :--- | :--- | :--- | :--- |
| list | 轮播项数据 | Array | [] |
| mode | 轮播模式：card / chain / coverflow / fade | String | - |
| indicator | 是否显示指示器 | Boolean | false |
| indicatorActiveColor | 指示器激活颜色 | String | - |
| indicatorInactiveColor | 指示器非激活颜色 | String | - |
| indicatorStyle | 指示器位置与样式 | String \| Object | - |
| indicatorMode | 指示器模式：line / dot / number | String | line |
| autoplay | 是否自动播放 | Boolean | true |
| current | 当前轮播索引 | String \| Number | 0 |
| currentItemId | 当前轮播项 id | String | - |
| interval | 自动播放间隔，单位 ms | String \| Number | 3000 |
| duration | 切换动画时长，单位 ms | String \| Number | 300 |
| circular | 是否无缝循环 | Boolean | false |
| previousMargin | 前边距 | String | - |
| nextMargin | 后边距 | String | - |
| acceleration | 是否开启加速度 | Boolean | false |
| displayMultipleItems | 同时显示的轮播项数量 | Number | 1 |
| easingFunction | 缓动函数 | String | default |
| imgMode | 图片裁剪模式 | String | aspectFill |
| scale | card 模式下非当前项的缩放比例 | String \| Number | - |
| height | 轮播高度，数值单位 px | String \| Number | 130 |
| bgColor | 背景颜色 | String | - |
| radius | 圆角，数值单位 px | String \| Number | 4 |
| loading | 是否显示加载态 | Boolean | false |
| showTitle | 是否显示标题 | Boolean | false |

### Events

| 事件名 | 说明 | 回调参数 |
| :--- | :--- | :--- |
| change | 轮播项切换时触发（自动或手动） | index：切换后的索引 |
| click | 点击轮播项时触发 | index：被点击项的索引 |

### Slots

| 插槽名 | 说明 | 参数 |
| :--- | :--- | :--- |
| default | 自定义轮播项内容 | item：当前轮播项，index：当前索引 |
| indicator | 自定义指示器 | current：当前索引，length：轮播项数量 |

### SwiperIndicator Props

| 参数 | 说明 | 类型 | 默认值 |
| :--- | :--- | :--- | :--- |
| length | 轮播项数量 | Number | 0 |
| current | 当前索引 | Number | 0 |
| size | 指示器尺寸，line 模式下为单项宽度 | String \| Number | 22 |
| activeColor | 激活颜色 | String | - |
| inactiveColor | 非激活颜色 | String | - |
| mode | 指示器模式：line / dot / number | String | line |
| customStyle | 自定义样式 | String \| Object | - |
