---
title: Alert 警告提示
createTime: 2025/10/31 14:37:50
permalink: /components/alert.html
---

<Simulator url="/pages/components/alert"></Simulator>

警告提示，用于在页面中展开展示需要关注的信息，支持标题、描述、图标与关闭操作。

### 基础用法

`description` 为提示内容，`type` 提供 `warning`（默认）/ `primary` / `error` / `info` / `success` 五种主题：

```html
<un-alert description="山不在于高，有了神仙就出名" type="warning"></un-alert>
<un-alert description="水不在深，有龙则灵" type="primary"></un-alert>
<un-alert description="斯是陋室，惟吾德馨" type="error"></un-alert>
<un-alert description="谈笑有鸿儒，往来无白丁" type="info"></un-alert>
<un-alert description="可以调素琴，阅金经" type="success"></un-alert>
```

### 深浅色与镂空

`effect` 控制背景样式，默认 `light`，可选 `dark`（深色背景）、`plain`（透明背景加边框）：

```html
<un-alert description="南阳诸葛庐，西蜀子云亭" type="primary" effect="dark"></un-alert>
<un-alert description="南阳诸葛庐，西蜀子云亭" type="warning" effect="plain"></un-alert>
```

### 显示图标

`show-icon` 为 `true` 时在左侧显示与 `type` 对应的图标：

```html
<un-alert description="六王毕，四海一；蜀山兀，阿房出" type="error" :show-icon="true"></un-alert>
<un-alert description="覆压三百余里，隔离天日" type="error" effect="dark" :show-icon="true"></un-alert>
```

### 标题与描述

`title` 展示加粗标题，`description` 展示描述文字：

```html
<un-alert
    title="妃嫔媵嫱，王子皇孙，辞楼下殿"
    description="长桥卧波，未云何龙？复道行空，不霁何虹"
    type="info"
    :show-icon="true"
></un-alert>
```

### 文字居中

`center` 让标题与描述水平居中：

```html
<un-alert title="居中标题" description="标题与描述都水平居中显示" type="success" :center="true" :show-icon="true"></un-alert>
```

### 可关闭

`closable` 为 `true` 时显示右上角关闭按钮，点击后自动隐藏并触发 `close`：

```html
<un-alert
    description="五步一楼，十步一阁；廊腰缦回，檐牙高啄"
    type="primary"
    :show-icon="true"
    :closable="true"
    @close="onClose"
></un-alert>
```

```ts
const onClose = () => {
    console.log('提示已关闭')
}
```

### 自定义插槽

`icon`、`title`、`description` 三个具名插槽可替换默认内容：

```html
<un-alert effect="dark">
    <template #icon>
        <un-icon name="home" size="22" color="#ffffff"></un-icon>
    </template>
    <template #title>使用插槽定义 title</template>
    <template #description>使用插槽定义 description</template>
</un-alert>
```

### 点击事件

点击整条提示触发 `click`：

```html
<un-alert description="点击整条提示触发 click 事件" type="info" :show-icon="true" @click="onClick"></un-alert>
```

### API

### Props

| 参数 | 说明 | 类型 | 默认值 |
| :--- | :--- | :--- | :--- |
| title | 标题文字 | String | '' |
| description | 描述文字 | String | '' |
| type | 主题类型：warning / primary / error / info / success | String | warning |
| effect | 背景效果：light / dark / plain | String | light |
| showIcon | 是否显示左侧图标 | Boolean | false |
| closable | 是否显示关闭按钮 | Boolean | false |
| center | 文字是否居中 | Boolean | false |
| round | 圆角大小，数值单位 px | String \| Number | '' |
| fontSize | 文字大小，数值单位 px | String \| Number | '' |

### Slots

| 插槽名 | 说明 | 参数 |
| :--- | :--- | :--- |
| icon | 自定义左侧图标 | - |
| title | 自定义标题内容 | - |
| description | 自定义描述内容 | - |

### Events

| 事件名 | 说明 | 回调参数 |
| :--- | :--- | :--- |
| click | 点击提示时触发 | event：点击事件对象 |
| close | 点击关闭按钮时触发 | event：点击事件对象 |
