---
title: Navbar 自定义导航栏
createTime: 2025/10/31 14:37:50
permalink: /components/navbar.html
---

<Simulator url="/pages/components/navbar"></Simulator>

用于在需要自定义导航栏的场景下替换原生导航栏，支持标题、左右文本与图标、自定义插槽和背景色。

### 基础用法

`title` 设置标题，左侧区域默认显示返回图标，点击左右区域会分别触发 `left-click` 与 `right-click`：

```html
<un-navbar
    title="个人中心"
    :safe-area-inset-top="false"
    @left-click="onLeftClick"
    @right-click="onRightClick"
></un-navbar>
```

```ts
const onLeftClick = () => {
    console.log('leftClick')
}

const onRightClick = () => {
    console.log('rightClick')
}
```

### 左右文本与图标

`left-text` 在返回图标后追加文字，`right-icon` 在右侧显示图标：

```html
<un-navbar
    title="个人中心"
    left-text="返回"
    right-icon="map"
    :safe-area-inset-top="false"
></un-navbar>
```

### 自定义插槽

`left`、`center`、`right` 三个插槽可完全自定义对应区域，`default` 插槽存在时会替换整个内容区：

```html
<un-navbar title="个人中心" left-text="返回" :safe-area-inset-top="false">
    <template #left>
        <un-icon name="arrow-left" size="19"></un-icon>
        <un-line direction="col" :hairline="false" length="16" margin="0 8px"></un-line>
        <un-icon name="home" size="20"></un-icon>
    </template>
</un-navbar>
```

### 自定义背景

`bg-color` 设置背景色，`left-icon-color` 与 `title-style` 分别控制左侧图标和标题颜色：

```html
<un-navbar
    title="个人中心"
    bg-color="#007aff"
    left-icon-color="#ffffff"
    title-style="color: #ffffff;"
    :safe-area-inset-top="false"
></un-navbar>
```

### API

### Props

| 参数 | 说明 | 类型 | 默认值 |
| :--- | :--- | :--- | :--- |
| title | 导航栏标题 | String \| Number | - |
| leftText | 左侧提示文字 | String | - |
| leftIcon | 左侧图标名称 | String | arrow-left |
| leftIconSize | 左侧图标大小 | String \| Number | 20 |
| leftIconColor | 左侧图标颜色 | String | #303133 |
| leftIconBold | 左侧图标是否加粗 | Boolean | false |
| rightText | 右侧提示文字 | String | - |
| rightIcon | 右侧图标名称 | String | - |
| rightIconSize | 右侧图标大小 | String \| Number | 20 |
| rightIconColor | 右侧图标颜色 | String | #303133 |
| bgColor | 导航栏背景色 | String | - |
| titleWidth | 标题最大宽度 | String \| Number | 200px |
| titleStyle | 标题样式 | String \| Object | - |
| height | 导航栏高度，不含状态栏 | String \| Number | 44 |
| fixed | 是否固定在顶部 | Boolean | false |
| placeholder | 固定顶部时是否生成等高占位元素 | Boolean | false |
| border | 底部是否显示下边框 | Boolean | false |
| safeAreaInsetTop | 是否开启顶部安全区适配 | Boolean | true |
| autoBack | 点击左侧时是否自动返回上一页 | Boolean | true |

### Slots

| 插槽名 | 说明 |
| :--- | :--- |
| default | 替换整个内容区 |
| left | 自定义左侧区域 |
| center | 自定义标题区域 |
| right | 自定义右侧区域 |

### Events

| 事件名 | 说明 | 回调参数 |
| :--- | :--- | :--- |
| leftClick | 点击左侧区域时触发 | - |
| rightClick | 点击右侧区域时触发 | - |
