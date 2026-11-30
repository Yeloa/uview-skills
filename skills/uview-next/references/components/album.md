---
title: Album 相册
createTime: 2025/10/31 14:37:50
permalink: /components/album.html
---

<Simulator url="/pages/components/album"></Simulator>

按网格排列图片的相册组件，单张图片时自适应尺寸，多张时按行排布，支持数量限制与全屏预览。

### 基本用法

`urls` 传入图片地址数组；只有一张图片时按原图比例展示，`single-size` 控制长边长度。

```html
<un-album :urls="urls" single-size="100px"></un-album>
```

```ts
import { ref } from 'vue'

const urls = ref<string[]>(['https://cdn.uviewui.com/uview/album/1.jpg'])
```

### 多图模式

传入多张图片形成网格，默认每行 3 张。

```html
<un-album :urls="urls"></un-album>
```

```ts
const urls = ref<string[]>([
    'https://cdn.uviewui.com/uview/album/1.jpg',
    'https://cdn.uviewui.com/uview/album/2.jpg',
    'https://cdn.uviewui.com/uview/album/3.jpg',
    'https://cdn.uviewui.com/uview/album/4.jpg',
    'https://cdn.uviewui.com/uview/album/5.jpg'
])
```

### 每行数量与最大数量

`row-count` 设置每行图片数量，`max-count` 限制展示数量，存在未展示的图片时最后一张会覆盖显示剩余数量，`show-more` 为 `false` 时隐藏该提示。

```html
<un-album :urls="urls" :row-count="2" :max-count="4"></un-album>
```

### 图片尺寸与间距

`multiple-size` 设置多图时的图片边长，`space` 设置图片水平与垂直间距。

```html
<un-album :urls="urls" :multiple-size="50" :space="6"></un-album>
```

### 裁剪模式

`single-mode` 控制单图裁剪模式（默认 `scaleToFill`），`multiple-mode` 控制多图裁剪模式（默认 `aspectFill`），取值与 `image` 组件的 `mode` 一致。

```html
<un-album :urls="urls" :row-count="2" :max-count="4" multiple-mode="scaleToFill"></un-album>
```

### 图片预览

`preview-full-image` 默认为 `true`，点击图片会调用 `uni.previewImage` 全屏预览。

```html
<un-album :urls="urls" :preview-full-image="false"></un-album>
```

### 获取相册宽度

组件通过 `albumWidth` 事件回传自身宽度，便于让相邻文字与相册等宽。

```html
<un-album :urls="urls" :multiple-size="68" @albumWidth="handleAlbumWidth"></un-album>
```

```ts
const albumWidth = ref<number>(0)

const handleAlbumWidth = (width: number) => {
    albumWidth.value = width
}
```

### API

### Props

| 参数 | 说明 | 类型 | 默认值 |
| :--- | :--- | :--- | :--- |
| urls | 图片地址列表 | Array | [] |
| singleSize | 单图时图片长边的长度 | String \| Number | 180 |
| multipleSize | 多图时图片边长 | String \| Number | 70 |
| space | 多图时图片水平和垂直的间隔 | String \| Number | 6 |
| singleMode | 单图时图片缩放裁剪的模式 | String | scaleToFill |
| multipleMode | 多图时图片缩放裁剪的模式 | String | aspectFill |
| maxCount | 最多展示的图片数量 | String \| Number | 9 |
| previewFullImage | 是否可以预览图片 | Boolean | true |
| rowCount | 每行展示的图片数量 | String \| Number | 3 |
| showMore | 超出 `maxCount` 时是否显示更多提示 | Boolean | true |

### Events

| 事件名 | 说明 | 回调参数 |
| :--- | :--- | :--- |
| albumWidth | 相册宽度变化时触发 | width：相册宽度（px） |
