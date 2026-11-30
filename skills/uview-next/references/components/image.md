---
title: Image 图片
createTime: 2025/10/31 14:37:50
permalink: /components/image.html
---

<Simulator url="/pages/components/image"></Simulator>

此组件为 uni-app 的 `image` 组件的加强版，在原有功能之外，还支持加载中、加载失败提示、圆角与形状、图片预览等能力。

### 基本使用

配置 `src`、`width`、`height` 即可，数值单位默认 px。

```html
<un-image
    src="https://cdn.uviewui.com/uview/album/2.jpg"
    width="80px"
    height="80px"
    @click="click"
></un-image>
```

```ts
const click = () => {
    console.log('click')
}
```

### 图片形状

- `shape="circle"` 为圆形，默认 `square` 为方形；
- 方形时可通过 `round` 设置圆角值，数值单位默认 px。

```html
<un-image round="4" src="https://cdn.uviewui.com/uview/album/3.jpg" width="80px" height="80px"></un-image>
<un-image shape="circle" src="https://cdn.uviewui.com/uview/album/4.jpg" width="80px" height="80px"></un-image>
```

### 图片预览

传入 `previewSrcList` 后，点击图片会调用 `uni.previewImage` 打开预览；`previewIndex` 指定从第几张开始：

```html
<un-image
    v-for="(item, index) in previewSrcList"
    :key="index"
    :src="item"
    :previewSrcList="previewSrcList"
    :previewIndex="index"
    shape="circle"
    width="80px"
    height="80px"
></un-image>
```

```ts
const previewSrcList = ref<string[]>([
    'https://cdn.uviewui.com/uview/album/7.jpg',
    'https://cdn.uviewui.com/uview/album/8.jpg',
    'https://cdn.uviewui.com/uview/album/9.jpg'
])
```

说明：

- 未传 `previewIndex` 时，按当前 `src` 在列表中的位置定位，并对索引做边界校正；
- 配置了 `previewSrcList` 时，点击会打开预览而不再触发 `click` 事件。

### 裁剪模式

`mode` 与 uni-app `image` 组件的 `mode` 参数完全一致，详见 [image](https://uniapp.dcloud.io/component/image)。

```html
<un-image src="https://cdn.uviewui.com/uview/album/5.jpg" width="80px" height="80px" mode="widthFix"></un-image>
```

### 加载中提示

`showLoading` 默认为 `true`，加载过程中显示 `loadingIcon`（默认 `photo`）；通过 `loading` 插槽可以自定义提示内容。

```html
<un-image :src="imageSrc" width="80px" height="80px">
    <template #loading>
        <un-loading></un-loading>
    </template>
</un-image>
```

### 加载失败提示

`showError` 默认为 `true`，加载失败时显示 `errorIcon`（默认 `image-fail`）；通过 `error` 插槽可以自定义提示内容。`src` 变化后会重置为加载中状态并重新请求。

```html
<un-image :src="imageSrc2" width="80px" height="80px">
    <template #error>
        <text style="font-size: 12px;">加载失败</text>
    </template>
</un-image>
```

### API

### Props

| 参数 | 说明 | 类型 | 默认值 |
| :--- | :--- | :--- | :--- |
| src | 图片地址，建议使用绝对路径或网络地址 | String | - |
| mode | 裁剪模式，同 uni-app image 的 `mode` | String | aspectFill |
| width | 宽度，数值单位 px | String \| Number | 300 |
| height | 高度，数值单位 px | String \| Number | 225 |
| shape | 图片形状：circle / square | String | square |
| round | 圆角值，数值单位 px；`shape="circle"` 时固定为圆形 | String \| Number | - |
| previewSrcList | 预览图片列表，传入后点击图片打开预览 | Array\<string\> | - |
| previewIndex | 预览起始索引 | Number | 0 |
| lazyLoad | 是否懒加载（各端支持情况由 image 组件决定） | Boolean | true |
| loadingIcon | 加载中显示的图标名称或图片 | String | photo |
| errorIcon | 加载失败显示的图标名称或图片 | String | image-fail |
| showLoading | 是否显示加载中提示（含自定义插槽） | Boolean | true |
| showError | 是否显示加载失败提示（含自定义插槽） | Boolean | true |
| bgColor | 背景颜色，用于加载中 / 失败时的底色 | String | - |
| customStyle | 自定义样式，作用于组件根节点 | String \| Object | - |

### Events

| 事件名 | 说明 | 回调参数 |
| :--- | :--- | :--- |
| click | 点击图片时触发（配置了 `previewSrcList` 时不触发） | - |
| load | 图片加载成功时触发 | event：加载事件对象 |
| error | 图片加载失败时触发 | event：错误事件对象 |

### Slots

| 名称 | 说明 |
| :--- | :--- |
| loading | 自定义加载中的提示内容 |
| error | 自定义加载失败的提示内容 |
