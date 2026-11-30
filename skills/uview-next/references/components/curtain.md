---
title: Curtain 幕帘
createTime: 2025/10/31 14:37:50
permalink: /components/curtain.html
---

<Simulator url="/pages/components/curtain"></Simulator>

居中显示的幕帘组件，基于弹层实现，常用于展示全屏图片、广告或活动信息。

### 基本使用

通过 `v-model` 控制显示与隐藏，`@close` 监听关闭：

```html
<un-curtain v-model="show" @close="show = false">
    <view class="curtain-image">
        <image src="/static/288.png" mode="aspectFill" class="curtain-image__img"></image>
    </view>
</un-curtain>

<un-button type="primary" @click="show = true">打开幕帘</un-button>
```

```ts
import { ref } from 'vue'

const show = ref(false)
```

### 自定义关闭按钮

`close` 插槽可替换默认关闭图标：

```html
<un-curtain v-model="show" @close="show = false">
    <image src="/static/288.png" mode="aspectFill"></image>
    <template #close>
        <text class="curtain-close-text">关闭</text>
    </template>
</un-curtain>
```

### 倒计时关闭

`countdown` 设置倒计时秒数，倒计时期间关闭按钮位置显示进度环与剩余秒数，结束后恢复为关闭图标；传 `0` 则直接显示关闭图标：

```html
<un-curtain v-model="show" :countdown="3" @close="show = false">
    <image src="/static/288.png" mode="aspectFill"></image>
</un-curtain>
```

### API

### Props

| 参数 | 说明 | 类型 | 默认值 |
| :--- | :--- | :--- | :--- |
| modelValue | 是否显示，支持 `v-model` | Boolean | false |
| closeable | 是否显示关闭按钮 | Boolean | true |
| closeIcon | 关闭图标名称 | String | close-circle |
| closeIconColor | 关闭图标颜色 | String | #ffffff |
| closeIconSize | 关闭图标大小 | String \| Number | 24 |
| countdown | 关闭按钮倒计时秒数，0 表示直接显示关闭图标 | String \| Number | 0 |
| closeIconPos | 关闭图标位置，支持 outset- / inset- 前缀 | String | bottom-center |
| iconOffset | 关闭图标偏移 `[水平, 垂直]` | Array | ['50%', '-60px'] |
| overlay | 是否显示遮罩 | Boolean | true |
| overlayStyle | 自定义遮罩样式 | String | - |
| closeOnClickOverlay | 点击遮罩是否关闭 | Boolean | false |
| zIndex | 层级 | String \| Number | 100 |
| safeAreaInsetBottom | 是否留出底部安全区 | Boolean | true |
| safeAreaInsetTop | 是否留出顶部安全区 | Boolean | false |
| bgColor | 弹窗背景色 | String | transparent |
| overlayOpacity | 遮罩透明度，取值 0~1 | String \| Number | 0.5 |
| width | 弹窗宽度 | String \| Number | - |
| height | 弹窗高度 | String \| Number | - |
| customStyle | 自定义样式 | String | - |

### Slots

| 插槽名 | 说明 |
| :--- | :--- |
| default | 幕帘内容 |
| close | 自定义关闭按钮 |

### Events

| 事件名 | 说明 | 回调参数 |
| :--- | :--- | :--- |
| open | 幕帘打开时触发 | - |
| close | 幕帘关闭时触发 | - |
| update:modelValue | `v-model` 同步 | 是否显示 |
