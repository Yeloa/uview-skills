---
title: Popover 气泡提示
createTime: 2025/10/31 14:37:50
permalink: /components/popover.html
---

<Simulator url="/pages/components/popover"></Simulator>

## 介绍

Popover 气泡弹出框是一个轻量级的弹出层组件，用于显示提示信息或额外内容。支持多种弹出方向和位置，具有良好的交互体验。

## 基础用法

通过 `content` 属性设置弹出框的内容，通过 `position` 属性设置弹出方向。

```vue
<template>
  <un-popover :content="text" position="top">
    <un-button type="primary">基础用法</un-button>
  </un-popover>
</template>

<script>
export default {
  data() {
    return {
      text: '我是气泡的内容'
    }
  }
}
</script>
```

## 弹出位置

支持 12 种弹出位置，通过 `position` 属性设置：

```vue
<template>
  <view>
    <!-- 顶部弹出 -->
    <un-popover position="top-left" :content="text">
      <un-button type="primary">顶部居左</un-button>
    </un-popover>
    
    <un-popover position="top" :content="text">
      <un-button type="primary">顶部居中</un-button>
    </un-popover>
    
    <un-popover position="top-right" :content="text">
      <un-button type="primary">顶部居右</un-button>
    </un-popover>

    <!-- 底部弹出 -->
    <un-popover position="bottom-left" :content="text">
      <un-button type="primary">底部居左</un-button>
    </un-popover>
    
    <un-popover position="bottom" :content="text">
      <un-button type="primary">底部居中</un-button>
    </un-popover>
    
    <un-popover position="bottom-right" :content="text">
      <un-button type="primary">底部居右</un-button>
    </un-popover>

    <!-- 左侧弹出 -->
    <un-popover position="left-top" :content="text">
      <un-button type="primary">左侧顶部</un-button>
    </un-popover>
    
    <un-popover position="left" :content="text">
      <un-button type="primary">左侧居中</un-button>
    </un-popover>
    
    <un-popover position="left-bottom" :content="text">
      <un-button type="primary">左侧底部</un-button>
    </un-popover>

    <!-- 右侧弹出 -->
    <un-popover position="right-top" :content="text">
      <un-button type="primary">右侧顶部</un-button>
    </un-popover>
    
    <un-popover position="right" :content="text">
      <un-button type="primary">右侧居中</un-button>
    </un-popover>
    
    <un-popover position="right-bottom" :content="text">
      <un-button type="primary">右侧底部</un-button>
    </un-popover>
  </view>
</template>
```

## 自动定位

设置 `position="auto"` 可以让组件自动计算最佳弹出位置：

```vue
<template>
  <un-popover position="auto" :content="text">
    <un-button type="primary">自动定位</un-button>
  </un-popover>
</template>
```

## 自定义内容

使用 `content` 插槽可以自定义弹出框的内容：

```vue
<template>
  <un-popover position="bottom" bg-color="#3c9cff" width="200px">
    <un-button type="primary">自定义内容</un-button>
    <template #content>
      <view style="padding: 10px;">
        <text style="color: white;">我是自定义内容</text>
        <text style="color: white; margin-top: 5px;">支持富文本内容</text>
      </view>
    </template>
  </un-popover>
</template>
```

## 样式自定义

```vue
<template>
  <un-popover 
    :content="text" 
    position="top" 
    bg-color="#ff6600"
  >
    <un-button type="primary">自定义颜色</un-button>
  </un-popover>
</template>
```

## 禁用状态

通过 `disabled` 属性禁用弹出框：

```vue
<template>
  <un-popover :content="text" position="top" :disabled="true">
    <un-button type="primary">禁用状态</un-button>
  </un-popover>
</template>
```
## API

### Props

| 参数 | 说明 | 类型 | 默认值 |
| :--- | :--- | :--- | :--- |
| show | 是否显示弹出层 | Boolean | false |
| content | 弹出层内容 | String | '' |
| position | 弹出方向 | <Popover title="Enum" content="top/bottom/left/right/auto/top-left/top-right/bottom-left/bottom-right/left-top/left-bottom/right-top/right-bottom" /> | 'auto' |
| showArrow | 是否显示箭头 | Boolean | true |
| arrowSize | 箭头大小 | String / Number | '12px' |
| arrowColor | 箭头颜色 | String | 跟随 bgColor |
| bgColor | 弹出层背景色 | String | '#060607' |
| color | 文字颜色 | String | '#fff' |
| fontSize | 字体大小 | String / Number | '14px' |
| padding | 内边距 | String / Number | '8px 12px' |
| round | 圆角 | String / Number | '4px' |
| width | 弹出层宽度，超出后自动换行 | String / Number | '' |
| zIndex | 层级 | String / Number | 100 |
| duration | 动画时长（毫秒） | String / Number | 300 |
| disabled | 是否禁用 | Boolean | false |

### Slots

| 名称 | 说明 | 参数 |
| :--- | :--- | :--- |
| content | 弹出层的内容 | - |

### Methods

| 方法名 | 说明 | 参数 | 返回值 |
| :--- | :--- | :--- | :--- |
| open | 显示弹出层 | - | - |
| close | 隐藏弹出层 | - | - |

### Events

| 事件名 | 说明 | 回调参数 |
| :--- | :--- | :--- |
| click | 展开气泡时触发 | - |
| update:show | 显示状态变化时触发 | show: boolean |
