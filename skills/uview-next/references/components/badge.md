---
title: Badge 徽标数
createTime: 2025/10/31 14:37:50
permalink: /components/badge.html
---

<Simulator url="/pages/components/badge"></Simulator>

该组件一般用于图标右上角显示未读消息数量，有「圆点」和「圆包含文字」两种形式，既可以包裹其他元素，也可以独立使用。

### 基础用法

默认在内容右上角显示；`shape="horn"` 让左下角变为直角；`isDot` 只显示一个圆点。

```html
<un-badge value="12">
    <view class="mock-box"></view>
</un-badge>

<un-badge value="3">
    <view class="mock-box"></view>
</un-badge>

<un-badge :isDot="true">
    <view class="mock-box"></view>
</un-badge>

<un-badge value="12" shape="horn">
    <view class="mock-box"></view>
</un-badge>
```

### 数字显示方式

`numberType` 控制超出 `max`（默认 999）时的展示方式：

- `overflow`（默认）：显示 `${max}+`，如 `99+`；
- `ellipsis`：显示 `…`；
- `limit`：小于 1000 原样显示，1000~9998 显示为 `x.xxk`，10000 及以上显示为 `x.xxw`，最多保留两位小数（向下取整）。

```html
<un-badge :value="110" max="99" numberType="overflow">
    <view class="mock-box"></view>
</un-badge>

<un-badge :value="5132" numberType="ellipsis">
    <view class="mock-box"></view>
</un-badge>

<un-badge :value="1500" numberType="limit">
    <view class="mock-box"></view>
</un-badge>

<un-badge :value="45187" numberType="limit">
    <view class="mock-box"></view>
</un-badge>
```

### 主题颜色

`type` 支持 `error`（默认）/ `warning` / `success` / `primary` / `info`：

```html
<un-badge value="9" type="error">
    <view class="mock-box"></view>
</un-badge>

<un-badge value="9" type="warning">
    <view class="mock-box"></view>
</un-badge>

<un-badge value="9" type="success">
    <view class="mock-box"></view>
</un-badge>

<un-badge value="9" type="primary">
    <view class="mock-box"></view>
</un-badge>

<un-badge value="9" type="info">
    <view class="mock-box"></view>
</un-badge>
```

### 徽标位置

`position` 支持 `top-left` / `top-right`（默认）/ `bottom-left` / `bottom-right`：

```html
<un-badge value="9" type="warning" position="top-left">
    <view class="mock-box"></view>
</un-badge>

<un-badge value="9" type="success" position="bottom-right">
    <view class="mock-box"></view>
</un-badge>
```

### 反转色

`inverted` 让背景透明、文字使用主题色，适合浅色场景：

```html
<un-badge value="9" type="error" :inverted="true">
    <view class="mock-box"></view>
</un-badge>

<un-badge value="12" type="success" :inverted="true">
    <view class="mock-box"></view>
</un-badge>
```

### 自定义内容

`content` 插槽可完全自定义徽标内容，插槽参数 `value` 为当前数值（`value` 属性转 number 后的结果）：

```html
<un-badge :value="5132" numberType="ellipsis">
    <view class="mock-box"></view>
    <template #content>
        <text class="badge-content">new</text>
    </template>
</un-badge>

<un-badge value="99" shape="horn">
    <view class="mock-box"></view>
    <template #content="{ value }">
        <un-icon name="chat" size="12px" color="#ffffff"></un-icon>
        <text class="badge-content">{{ value }}</text>
    </template>
</un-badge>
```

### 独立使用

不包裹任何元素时，徽标直接展示在文档流中：

```html
<un-badge value="12" shape="horn"></un-badge>
<un-badge value="3"></un-badge>
<un-badge :isDot="true"></un-badge>
```

### API

### Props

| 参数 | 说明 | 类型 | 默认值 |
| :--- | :--- | :--- | :--- |
| value | 展示的数字；为 0 且 `showZero` 为 `false` 时不显示 | String \| Number | - |
| isDot | 只显示圆点，不展示数字 | Boolean | false |
| max | 最大值，超出后按 `numberType` 处理 | String \| Number | 999 |
| numberType | 数字显示方式：overflow / ellipsis / limit | String | overflow |
| type | 主题类型：error / warning / success / primary / info | String | error |
| showZero | 数值为 0 时是否显示 | Boolean | false |
| bgColor | 背景颜色，优先级高于 `type`（`inverted` 时不生效） | String | - |
| color | 文字颜色，优先级高于内置的白色 | String | - |
| size | 徽标尺寸（宽高相同），数值单位 px | String \| Number | - |
| shape | 形状：circle（四角圆角）/ horn（左下角直角） | String | circle |
| position | 位置：top-left / top-right / bottom-left / bottom-right | String | top-right |
| offset | 位置偏移，`[x]` 或 `[x, y]`，数值单位 px | Array | - |
| inverted | 是否反转背景和文字颜色（背景透明、文字主题色） | Boolean | false |
| absolute | 是否把徽标直接定位在包裹内容上（`position` 类挂到根节点） | Boolean | false |
| customStyle | 自定义样式，作用于徽标内容 | String \| Object | - |

### Slots

| 插槽名 | 说明 | 参数 |
| :--- | :--- | :--- |
| default | 被包裹的内容 | - |
| content | 自定义徽标内容 | value：当前数值 |

### Events

| 事件名 | 说明 | 回调参数 |
| :--- | :--- | :--- |
| click | 点击徽标时触发 | - |
