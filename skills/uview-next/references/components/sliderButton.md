---
title: SliderButton 滑动按钮
createTime: 2025/10/31 14:37:50
permalink: /components/sliderButton.html
---

<Simulator url="/pages/components/slider-button"></Simulator>

滑动验证按钮，按住滑块拖动到阈值位置即可完成验证，常用于提交、支付等操作前的安全校验。

### 基础用法

`text` 设置按钮文字，拖动超过阈值后触发 `success`，未达阈值松手则触发 `reset`；`threshold` 为成功阈值，取值为按钮宽度的比例（默认 0.5）：

```html
<un-slider-button text="滑动解锁" @success="onSuccess" @reset="onReset"></un-slider-button>
```

```ts
const onSuccess = () => {
    uni.showToast({
        title: '滑动验证成功',
        icon: 'success'
    })
}

const onReset = () => {
    console.log('滑动按钮已重置')
}
```

### 自定义样式

可通过 `bg-color`、`rail-color`、`text-color`、`font-size`、`text-bold`、`round`、`height` 等属性调整外观，`rail-index` 控制滑道层级：

```html
<un-slider-button
    :text="custom.text"
    :success-text="custom.successText"
    :bg-color="custom.bgColor"
    :rail-color="custom.railColor"
    :round="8"
    :height="50"
    text-color="#ffffff"
    :text-bold="true"
    :font-size="16"
    rail-index="10"
    :threshold="0.5"
    @success="onCustomSuccess"
></un-slider-button>
```

```ts
import { ref } from 'vue'

const custom = ref({
    text: '开始出发',
    successText: '接到乘客',
    bgColor: 'rgb(230, 27, 47)',
    railColor: 'rgba(230, 27, 47, 0.85)'
})
```

### 禁用状态

`disabled` 为 `true` 时无法拖动滑块：

```html
<un-slider-button text="已禁用" :width="300" :height="50" disabled></un-slider-button>
```

### 自动重置与手动重置

`auto-reset` 默认为 `true`，验证成功后按 `reset-delay`（默认 300 毫秒）自动回弹；设为 `false` 后可通过组件实例的 `reset()` 手动重置：

```html
<un-slider-button ref="sliderRef" text="确认支付" :auto-reset="false" @success="onPaySuccess"></un-slider-button>
```

```ts
import { ref } from 'vue'

const sliderRef = ref<any>(null)

const onPaySuccess = () => {
    console.log('验证成功，手动重置后再次可用')
}

const manualReset = () => {
    sliderRef.value.reset()
}
```

### 自定义文字与滑块

`default` 插槽替换按钮文字，`thumb` 插槽替换滑块内容：

```html
<un-slider-button rail-color="#07c160" @success="onSuccess">
    <template #default>
        <text class="custom-text">向右滑动提交订单</text>
    </template>
    <template #thumb>
        <view class="custom-thumb">
            <un-icon name="arrow-right" size="18" color="#07c160"></un-icon>
        </view>
    </template>
</un-slider-button>
```

### API

### Props

| 参数 | 说明 | 类型 | 默认值 |
| :--- | :--- | :--- | :--- |
| text | 按钮文字 | String | 滑动解锁 |
| width | 按钮宽度，数值单位 px | String \| Number | - |
| height | 按钮高度 | String \| Number | 45 |
| round | 按钮圆角 | String \| Number | 100 |
| bgColor | 按钮背景色 | String | - |
| activeBgColor | 验证成功后的按钮背景色 | String | #e0e0e0 |
| railColor | 滑道背景色 | String | - |
| railIndex | 滑道层级 | String \| Number | - |
| railRadius | 滑道圆角 | String \| Number | 100 |
| textColor | 文字颜色 | String | #c2c2c2 |
| activeTextColor | 验证成功后的文字颜色 | String | #ffffff |
| fontSize | 文字大小 | String \| Number | 16 |
| textBold | 文字是否加粗 | Boolean | false |
| disabled | 是否禁用 | Boolean | false |
| successText | 验证成功后的文字 | String | 验证成功 |
| autoReset | 验证成功后是否自动重置 | Boolean | true |
| resetDelay | 自动重置延迟时间，单位毫秒 | Number | 300 |
| threshold | 成功阈值，为按钮宽度的比例 | Number | 0.5 |

### Slots

| 插槽名 | 说明 | 参数 |
| :--- | :--- | :--- |
| default | 自定义按钮文字内容 | - |
| thumb | 自定义滑块内容 | - |

### Events

| 事件名 | 说明 | 回调参数 |
| :--- | :--- | :--- |
| change | 滑动过程中触发 | percent：滑动进度，0 ~ 1 |
| success | 滑动验证成功时触发 | - |
| reset | 滑动重置时触发 | - |

### Methods

| 方法名 | 说明 | 参数 | 返回值 |
| :--- | :--- | :--- | :--- |
| reset | 重置滑动按钮 | - | - |
