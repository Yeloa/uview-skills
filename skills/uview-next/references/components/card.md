---
title: Card 卡片
createTime: 2025/10/31 14:37:50
permalink: /components/card.html
---

<Simulator url="/pages/components/card"></Simulator>

用于承载风格统一的内容块，头部信息由属性配置，主体与底部内容通过插槽传入。

### 基本用法

`title` 设置标题，主体内容使用默认插槽；`header-border-bottom` 显示头部的下边框。

```html
<un-card title="我是标题" header-border-bottom>
    <text class="card-text">这是一个基础卡片示例，展示了卡片的基本结构和样式。</text>
</un-card>
```

### 副标题与额外内容

- `sub-title` 显示在标题下方；
- `extra` 显示在头部右侧。

```html
<un-card title="我是标题" sub-title="我是副标题" extra="额外内容" header-border-bottom>
    <text class="card-text">这是一个基础卡片示例，展示了卡片的基本结构和样式。</text>
</un-card>
```

### 无头部内容

未设置 `title`、`sub-title`、`extra`、`thumb`，且不使用 `header` 插槽时，头部整块隐藏。

```html
<un-card>
    <text class="card-text">我只有内容，没有标题</text>
</un-card>
```

### 缩略图

`thumb` 的图片显示在标题左侧，`thumb-width` 同时设置宽高，`thumb-circle` 显示为圆形，也可用 `thumb-radius` 单独设置圆角。

```html
<un-card
    title="基础卡片"
    sub-title="我是副标题"
    thumb="https://cdn.uviewui.com/uview/album/1.jpg"
    :thumb-width="44"
    :thumb-circle="true"
    header-border-bottom
>
    <text class="card-text">这是一个基础卡片示例，展示了卡片的基本结构和样式。</text>
</un-card>
```

### 阴影、边框与圆角

- `shadow` 为 `true` 时显示阴影；
- `border` 为 `true` 时显示 1px 边框；
- `round` 设置卡片圆角，`bg-color` 设置卡片背景色。

```html
<un-card title="我是标题" :shadow="true" :border="true" :round="8" bg-color="#ffffff">
    <text class="card-text">这是一个基础卡片示例，展示了卡片的基本结构和样式。</text>
</un-card>
```

### 内边距

`padding` 同时作用于头部、主体和底部，可传数值或带单位的字符串。

```html
<un-card title="我是标题" padding="0"></un-card>
```

### 自定义头部与底部

- `header` 插槽可完全自定义头部；
- `footer` 插槽用于放置底部操作区，`footer-border-top` 显示底部的上边框。

```html
<un-card title="订单号：202412110001" extra="已完成" header-border-bottom footer-border-top>
    <text class="card-text">这是一个基础卡片示例，展示了卡片的基本结构和样式。</text>
    <template #footer>
        <view class="card-footer">
            <un-button text="分享" shape="circle" size="small" type="primary" plain></un-button>
            <un-button text="查看详情" shape="circle" size="small" type="primary"></un-button>
        </view>
    </template>
</un-card>
```

### 点击事件

`click`、`header-click`、`body-click`、`footer-click` 分别在整个卡片及各区域被点击时触发，回调参数为 `index`。

```html
<un-card :index="1" @click="onClick" @header-click="onClick" @body-click="onClick" @footer-click="onClick">
    <text class="card-text">点击查看回调参数</text>
</un-card>
```

```ts
const onClick = (index: string | number) => {
    console.log('当前卡片索引：', index)
}
```

### 商品卡片

传入 `padding="0"` 去掉内置内边距，再用自己的结构组合图片、标题与按钮。

```html
<un-card padding="0" class="product-card">
    <image class="product-image" mode="aspectFill" :src="cover"></image>
    <view class="product-info">
        <text class="product-title">苹果 iPhone 15 Pro Max 256GB 原色钛金属</text>
        <view class="product-footer">
            <text class="product-price">¥9999</text>
            <un-button text="立即购买" type="primary" size="small" shape="circle"></un-button>
        </view>
    </view>
</un-card>
```

```ts
const cover = ref('https://cdn.uviewui.com/uview/album/1.jpg')
```

### API

### Props

| 参数 | 说明 | 类型 | 默认值 |
| :--- | :--- | :--- | :--- |
| title | 头部左侧的标题 | String | - |
| titleColor | 标题颜色 | String | - |
| titleSize | 标题字体大小，数值单位 px | String \| Number | - |
| subTitle | 标题下方的副标题 | String | - |
| subTitleColor | 副标题颜色 | String | - |
| subTitleSize | 副标题字体大小，数值单位 px | String \| Number | - |
| extra | 头部右侧的额外内容 | String | - |
| extraColor | 额外内容的颜色 | String | - |
| extraSize | 额外内容的字体大小，数值单位 px | String \| Number | - |
| bgColor | 卡片背景色 | String | - |
| border | 是否显示边框 | Boolean | false |
| index | 卡片标识，点击事件中回传 | String \| Number | - |
| round | 卡片圆角，数值单位 px | String \| Number | - |
| shadow | 是否显示阴影 | Boolean | false |
| headerStyle | 头部自定义样式 | String \| Object | - |
| bodyStyle | 主体自定义样式 | String \| Object | - |
| footerStyle | 底部自定义样式 | String \| Object | - |
| headerBorderBottom | 是否显示头部的下边框 | Boolean | false |
| footerBorderTop | 是否显示底部的上边框 | Boolean | false |
| thumb | 缩略图路径，显示在标题左侧 | String | - |
| thumbWidth | 缩略图的宽度，高度与宽度相同，数值单位 px | String \| Number | - |
| thumbCircle | 缩略图是否显示为圆形 | Boolean | false |
| thumbRadius | 缩略图圆角，数值单位 px | String \| Number | - |
| padding | 头部、主体、底部的内边距 | String \| Number | - |

### Slots

| 插槽名 | 说明 | 参数 |
| :--- | :--- | :--- |
| default | 卡片主体内容 | - |
| header | 自定义卡片头部内容 | - |
| footer | 自定义卡片底部内容 | - |

### Events

| 事件名 | 说明 | 回调参数 |
| :--- | :--- | :--- |
| click | 卡片任意位置被点击时触发 | index：卡片标识 |
| headerClick | 卡片头部被点击时触发 | index：卡片标识 |
| bodyClick | 卡片主体被点击时触发 | index：卡片标识 |
| footerClick | 卡片底部被点击时触发 | index：卡片标识 |
