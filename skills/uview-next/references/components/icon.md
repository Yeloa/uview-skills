---
title: Icon 图标
permalink: /components/icon.html
createTime: 2025/10/31 21:51:53
---

<Simulator url="/pages/components/icon"></Simulator>

基于字体的图标组件，内置 `uicon` 图标集，同时支持自定义字体图标与图片图标。

### 基本使用

通过 `name` 指定图标名。默认使用正文色（`$text-color`），字号 14px。

```html
<un-icon name="home" size="24px"></un-icon>
<un-icon name="search" size="24px"></un-icon>
<un-icon name="setting" size="24px"></un-icon>
```

### 主题颜色

通过 `type` 使用预置主题色：`primary` / `success` / `info` / `warning` / `error`（默认 `default`，即不覆盖颜色）。

```html
<un-icon name="info" type="primary" size="20px"></un-icon>
<un-icon name="checkmark-circle" type="success" size="20px"></un-icon>
<un-icon name="warning" type="warning" size="20px"></un-icon>
<un-icon name="close-circle" type="error" size="20px"></un-icon>
<un-icon name="info-circle" type="info" size="20px"></un-icon>
```

### 尺寸与字重

`size` 同时作用于字号和行高，单位默认 px；`bold` 控制是否加粗。

```html
<un-icon name="heart" size="16px"></un-icon>
<un-icon name="heart" size="24px"></un-icon>
<un-icon name="heart" size="32px"></un-icon>
<un-icon name="star" size="24px" :bold="true"></un-icon>
```

### 自定义颜色

`color` 优先级高于 `type`，可传入任意 CSS 颜色值。

```html
<un-icon name="star" color="#8a2be2" size="26px"></un-icon>
<un-icon name="star" color="#00b96b" size="26px"></un-icon>
<un-icon name="star" color="#f9ae3d" size="26px"></un-icon>
```

### 图片图标

`name` 中包含 `/` 时，组件按图片路径渲染 `<image>`：

- `width` / `height` 控制尺寸，未传时回退到 `size`；
- `imgMode` 默认 `aspectFit`；
- 此时 `color`、`type`、`bold` 等字体相关属性失效。

本地图片：

```html
<un-icon name="/static/logo.png" width="40px" height="40px"></un-icon>
```

网络图片：

```html
<un-icon name="https://icon.qiantucdn.com/images/user/user-default.png" size="30px"></un-icon>
```

### 自定义图标

`prefix` 默认为 `uicon`。传入其他 `prefix` 时：

- `name` 会被当作十六进制 Unicode 码解析（如 `e606`），无需写 `\u` 前缀；
- 组件会给根节点加上该 `prefix` 作为 class，用于挂载自定义字体；
- 也可以通过默认插槽直接传入 `'\ue60b'` 这样的字符。

```html
<un-icon name="e606" prefix="custom-icon" size="24px"></un-icon>
<un-icon prefix="custom-icon" size="24px">{{ compassIcon }}</un-icon>
```

```ts
const compassIcon = '\ue60b'
```

```css title="App.vue"
@font-face {
    font-family: "custom-icon";
    src: url("https://at.alicdn.com/t/c/font_4816151_kp3yd3ef5hh.ttf") format("truetype");
}

.custom-icon {
    font-family: "custom-icon" !important;
}
```

### 点击事件

`index` 会随 `click` 事件抛出，便于在列表场景区分多个图标；`stop` 为 `true` 时阻止事件冒泡，`hoverClass` 用于触摸态样式。

```html
<un-icon name="reload" index="refresh" size="20px" type="primary" @click="onIconClick"></un-icon>
```

```ts
function onIconClick(index: string | number) {
    uni.showToast({
        title: '点击图标：' + index,
        icon: 'none'
    })
}
```

### API

### Props

| 参数 | 说明 | 类型 | 默认值 |
| :--- | :--- | :--- | :--- |
| name | 图标名称；含 `/` 时作为图片路径 | String | - |
| type | 预置颜色：primary / success / info / warning / error / default | String | `default` |
| color | 自定义颜色，优先级高于 `type` | String | - |
| size | 字号 / 行高；图片图标时作为宽高回退值，单位 px | String \| Number | - |
| bold | 是否加粗 | Boolean | `false` |
| index | 点击时通过 `click` 事件抛出的标识 | String \| Number | - |
| hoverClass | 触摸时添加的类名，用法同 view 的 `hover-class` | String | - |
| prefix | 字体图标前缀，使用自定义图标库时必填 | String | `uicon` |
| imgMode | 图片图标的裁剪缩放模式 | String | `aspectFit` |
| width | 图片图标宽度，单位 px | String \| Number | - |
| height | 图片图标高度，单位 px | String \| Number | - |
| top | 图标垂直微调距离，单位 px | String \| Number | - |
| stop | 是否阻止事件冒泡 | Boolean | `false` |

### Events

| 事件名 | 说明 | 回调参数 |
| :--- | :--- | :--- |
| click | 点击图标时触发 | index：`index` 属性的值 |

### Slots

| 插槽名 | 说明 |
| :--- | :--- |
| default | 自定义图标字符，如 `'\ue60b'`；仅在字体图标模式下生效 |
