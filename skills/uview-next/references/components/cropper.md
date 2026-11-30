---
title: cropper
createTime: 2025/10/31 14:37:50
permalink: /components/cropper.html
---

<Simulator url="/pages/components/cropper"></Simulator>

全屏图片裁剪组件，支持拖拽、旋转与方形/圆形裁剪框，确认后通过画布导出裁剪结果。

### 基本使用

通过 `show` 控制显示，显示时默认自动打开图片选择（`auto-choose`），确认裁剪后触发 `confirm` 并回调结果路径：

```html
<un-button type="primary" text="选择图片裁剪" @click="openSquare"></un-button>
<image v-if="squareResult" :src="squareResult" mode="widthFix" class="preview"></image>

<un-cropper
    :show="squareVisible"
    @confirm="onConfirm"
    @close="squareVisible = false"
    @error="onError"
></un-cropper>
```

```ts
import { ref } from 'vue'

const squareVisible = ref(false)
const squareResult = ref('')

const openSquare = () => {
    squareVisible.value = true
}

const onConfirm = (path: string) => {
    squareResult.value = path
}

const onError = (message: string) => {
    uni.showToast({
        title: message,
        icon: 'none'
    })
}
```

### 自定义裁剪尺寸

`rect-width`、`rect-height` 控制裁剪框大小，`width`、`height` 控制输出图片尺寸，`file-type` 设置输出格式：

```html
<un-cropper
    :show="squareVisible"
    :rect-width="260"
    :rect-height="260"
    :width="400"
    :height="400"
    file-type="jpg"
    @confirm="onConfirm"
    @close="squareVisible = false"
></un-cropper>
```

### 圆形裁剪

`shape="circle"` 使用圆形裁剪框，输出图片同样只保留圆形区域，适合头像场景：

```html
<un-cropper
    :show="circleVisible"
    shape="circle"
    :rect-width="240"
    :rect-height="240"
    :width="240"
    :height="240"
    file-type="png"
    @confirm="onCircleConfirm"
    @close="circleVisible = false"
></un-cropper>
```

### API

### Props

| 参数 | 说明 | 类型 | 默认值 |
| :--- | :--- | :--- | :--- |
| show | 是否显示裁剪层 | Boolean | false |
| shape | 裁剪框形状：square / circle | String | square |
| cancelText | 取消按钮文字 | String | 取消 |
| confirmText | 确认按钮文字 | String | 确认 |
| autoChoose | 显示时是否自动打开图片选择 | Boolean | true |
| rectWidth | 裁剪框宽度，单位 px | String \| Number | 300 |
| rectHeight | 裁剪框高度，单位 px | String \| Number | 300 |
| width | 输出图片宽度，单位 px | String \| Number | 400 |
| height | 输出图片高度，单位 px | String \| Number | 400 |
| fileType | 输出图片格式：jpg / png | String | jpg |
| quality | 输出图片质量，0 ~ 1 | String \| Number | 0.9 |
| showGrid | 是否显示网格线 | Boolean | true |
| zIndex | 层级 | String \| Number | 100 |

### Events

| 事件名 | 说明 | 回调参数 |
| :--- | :--- | :--- |
| change | 选择图片后触发 | path：原始图片路径 |
| open | 打开裁剪时触发 | - |
| close | 关闭裁剪时触发 | - |
| confirm | 确认裁剪后触发 | result：裁剪结果 |
| error | 发生错误时触发 | message：错误信息 |

### Methods

| 方法名 | 说明 | 参数 | 返回值 |
| :--- | :--- | :--- | :--- |
| chooseImage | 打开图片选择 | - | - |
| rotateImage | 图片旋转 90 度 | - | - |
| resetImage | 重置图片状态 | - | - |
| confirm | 执行裁剪并触发 `confirm` | - | - |
| close | 关闭裁剪并触发 `close` | - | - |
