---
title: Skeleton 骨架屏
createTime: 2025/10/31 14:37:50
permalink: /components/skeleton.html
---

<Simulator url="/pages/components/skeleton"></Simulator>

页面数据尚未加载完成时，用灰色占位块预展示页面结构，减少内容跳变，提升加载体验。

### 基础用法

`loading` 默认为 `true`，展示骨架占位；`rows` 控制段落行数，`title` 控制是否展示标题占位：

```html
<un-skeleton rows="3" title></un-skeleton>
<un-skeleton :rows="5" title></un-skeleton>
```

### 自定义段落宽高

`rows-width` 与 `rows-height` 支持字符串、数值或数组，数组按行依次生效：

```html
<un-skeleton :rows="3" title :rows-width="['100%', '80%', '50%']"></un-skeleton>
<un-skeleton :rows="3" title :rows-height="['18px', '18px', '60px']"></un-skeleton>
```

### 禁用动画

`animate` 默认为 `true`，设为 `false` 可关闭脉冲动画：

```html
<un-skeleton :animate="false" rows="3" title></un-skeleton>
```

### 头像占位

`avatar` 开启头像占位，`avatar-size` 设置尺寸，`avatar-shape` 可选 `circle`（默认）/ `square`：

```html
<un-skeleton rows="3" title avatar></un-skeleton>
<un-skeleton rows="2" title avatar avatar-shape="square" :avatar-size="48"></un-skeleton>
```

### 加载完成展示内容

`loading` 为 `false` 时渲染默认插槽内容：

```html
<un-switch v-model="loading"></un-switch>

<un-skeleton :loading="loading" rows="2" title avatar :avatar-size="40">
    <view class="content">
        <text class="content__title">利剑出鞘，一统江湖</text>
        <text class="content__desc">众多组件覆盖开发过程的各个需求，开箱即用</text>
    </view>
</un-skeleton>
```

```ts
import { ref } from 'vue'

const loading = ref(true)
```

### API

### Props

| 参数 | 说明 | 类型 | 默认值 |
| :--- | :--- | :--- | :--- |
| loading | 是否展示骨架，`false` 时展示插槽内容 | Boolean | true |
| animate | 是否开启脉冲动画 | Boolean | true |
| rows | 段落占位行数 | String \| Number | 0 |
| rowsWidth | 段落宽度，支持数组按行设置 | String \| Number \| Array | '100%' |
| rowsHeight | 段落高度，支持数组按行设置 | String \| Number \| Array | 18 |
| title | 是否展示标题占位 | Boolean | true |
| titleWidth | 标题占位宽度 | String \| Number | '50%' |
| titleHeight | 标题占位高度 | String \| Number | 18 |
| avatar | 是否展示头像占位 | Boolean | false |
| avatarSize | 头像占位尺寸 | String \| Number | 32 |
| avatarShape | 头像形状：circle / square | String | circle |

### Slots

| 插槽名 | 说明 | 参数 |
| :--- | :--- | :--- |
| default | `loading` 为 `false` 时展示的内容 | - |
