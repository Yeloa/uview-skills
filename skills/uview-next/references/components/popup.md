---
title: Popup 弹出层
createTime: 2025/10/31 14:37:50
permalink: /components/popup.html
---

<Simulator url="/pages/components/popup"></Simulator>

弹出层容器，支持从上、下、左、右和中部弹出，只提供容器与遮罩，内部内容由插槽自定义。

### 基本用法

`v-model` 控制显示，`title` 设置标题，`position` 设置弹出方向（默认 `bottom`）：

```html
<un-popup v-model="show" title="Page-Container" position="bottom">
    <view class="popup-content">
        <text>这是一个 un-popup 弹窗</text>
        <un-button text="关闭容器" type="primary" @click="show = false"></un-button>
    </view>
</un-popup>
```

```ts
import { ref } from 'vue'

const show = ref(false)
```

### 弹出位置

`position` 支持 `top` / `bottom` / `right` / `left` / `center`；居中时可配合 `width`、`height`、`radius` 固定尺寸：

```html
<un-popup v-model="show" position="top" title="Position: top">
    <text>从顶部弹出</text>
</un-popup>

<un-popup v-model="show" position="center" title="居中" width="300px" height="300px" :radius="10">
    <text>居中弹出</text>
</un-popup>
```

### 遮罩

`overlay` 控制是否显示遮罩，`overlay-style` 自定义遮罩样式，`close-on-click-overlay` 控制点击遮罩是否关闭：

```html
<un-popup v-model="show" :overlay="false" title="不显示遮罩">
    <text>无遮罩弹层</text>
</un-popup>

<un-popup v-model="show" overlay-style="background-color: rgba(0, 0, 0, 0);" title="透明遮罩">
    <text>遮罩透明但仍可点击关闭</text>
</un-popup>

<un-popup v-model="show" :close-on-click-overlay="false" title="遮罩穿透">
    <text>点击遮罩不会关闭</text>
</un-popup>
```

### 关闭按钮

`closeable` 显示关闭按钮，`close-icon` 设置图标，`close-icon-pos` 设置位置，`close-offset` 微调偏移：

```html
<un-popup
    v-model="show"
    closeable
    close-icon="close-circle"
    close-icon-pos="top-center"
    :close-offset="['50%', -50]"
    title="关闭按钮位置：top-center"
>
    <text>内容</text>
</un-popup>
```

### 宽高、圆角与背景色

`width`、`height`、`radius`、`bg-color` 控制容器尺寸与外观：

```html
<un-popup v-model="show" width="300px" height="300px" :radius="12" bg-color="#ffffff" title="居中" position="center">
    <text>自定义尺寸</text>
</un-popup>
```

### 自动关闭

`auto-close-delay` 大于 0 时，打开后按毫秒自动关闭：

```html
<un-popup v-model="show" :auto-close-delay="2000" title="Page-Container">
    <text>容器会在 2 秒后自动关闭</text>
</un-popup>
```

### 滑动关闭

`close-on-slide-down` 为 `true` 时支持滑动关闭，方向由 `position` 决定：

```html
<un-popup v-model="show" :close-on-slide-down="true" position="bottom" title="下滑关闭">
    <text>下滑可关闭容器</text>
</un-popup>
```

### 自定义标题与关闭按钮

`header` 插槽替换标题，`close` 插槽替换关闭图标：

```html
<un-popup v-model="show" closeable>
    <template #header>
        <text>自定义标题</text>
    </template>
    <template #close>
        <un-icon name="close-circle" size="20" color="#909399"></un-icon>
    </template>
    <text>内容</text>
</un-popup>
```

### 事件

`open`、`opened`、`close`、`closed` 分别在动画开始与结束时触发，`clickoverlay` 在点击遮罩时触发：

```html
<un-popup
    v-model="show"
    @open="onOpen"
    @opened="onOpened"
    @close="onClose"
    @closed="onClosed"
    @clickoverlay="onClickOverlay"
>
    <text>内容</text>
</un-popup>
```

### API

### Props

| 参数 | 说明 | 类型 | 默认值 |
| :--- | :--- | :--- | :--- |
| modelValue | 是否显示，支持 `v-model` | Boolean | false |
| title | 标题 | String | '' |
| titleStyle | 标题样式 | String \| Object | '' |
| position | 弹出位置：top / bottom / left / right / center | String | bottom |
| duration | 动画时长，单位 ms | Number | 300 |
| autoCloseDelay | 自动关闭等待时长，单位 ms，0 表示不自动关闭 | Number | 0 |
| zIndex | 层级 | Number | 100 |
| overlay | 是否显示遮罩 | Boolean | true |
| closeable | 是否显示关闭图标 | Boolean | false |
| closeIcon | 关闭图标名称 | String | close |
| closeIconPos | 关闭图标位置：top-left / top-right / top-center / bottom-left / bottom-right / bottom-center | String | top-right |
| closeIconColor | 关闭图标颜色 | String | #909399 |
| closeIconSize | 关闭图标大小 | String \| Number | 18 |
| closeOffset | 关闭图标偏移，`[横向, 纵向]` | Array | [] |
| radius | 圆角，数值单位 px | String \| Number | '' |
| width | 容器宽度 | String \| Number | '' |
| height | 容器高度 | String \| Number | '' |
| bgColor | 容器背景色 | String | #ffffff |
| closeOnSlideDown | 是否支持滑动关闭 | Boolean | false |
| closeOnClickOverlay | 点击遮罩是否关闭 | Boolean | true |
| overlayStyle | 自定义遮罩样式 | String | '' |
| popupStyle | 自定义容器样式 | String \| Object | '' |

### Slots

| 插槽名 | 说明 | 参数 |
| :--- | :--- | :--- |
| default | 容器内容 | - |
| header | 自定义标题 | - |
| close | 自定义关闭按钮 | - |

### Events

| 事件名 | 说明 | 回调参数 |
| :--- | :--- | :--- |
| update:modelValue | `v-model` 同步 | 是否显示 |
| before-open | 进入动画开始前触发 | - |
| open | 进入动画开始时触发 | - |
| opened | 进入动画结束后触发 | - |
| before-close | 离开动画开始前触发 | - |
| close | 离开动画开始时触发 | - |
| closed | 离开动画结束后触发 | - |
| clickoverlay | 点击遮罩时触发 | event：点击事件对象 |
| click | 点击容器内容时触发 | event：点击事件对象 |
