---
title: CountDown 倒计时
createTime: 2025/10/31 14:37:50
permalink: /components/countDown.html
---

<Simulator url="/pages/components/count-down"></Simulator>

用于活动截止时间等场景，通过数字变化给用户明确的时间感受；支持自定义格式、毫秒级渲染与手动控制。

### 基本用法

`time` 设置倒计时时长（单位 ms），`format` 指定展示格式，倒计时结束时触发 `finish`：

```html
<un-count-down :time="2 * 60 * 60 * 1000" format="HH:mm:ss" @finish="finish"></un-count-down>
```

```ts
const finish = () => {
    console.log('finish')
}
```

### 自定义格式

`format` 支持 `DD`（日）、`HH`（时）、`mm`（分）、`ss`（秒）、`SSS`（毫秒），配合默认插槽可自由排版；`change` 在倒计时变化时触发：

```html
<un-count-down :time="2 * 60 * 60 * 1000" format="DD:HH:mm:ss" @change="onChange">
    <template #default="{ days, hours, minutes, seconds, milliseconds }">
        <text class="time__item">{{ days }}天</text>
        <text class="time__item">{{ hours }}时</text>
        <text class="time__item">{{ minutes }}分</text>
        <text class="time__item">{{ seconds }}秒</text>
        <text class="time__item">{{ milliseconds }}毫秒</text>
    </template>
</un-count-down>
```

```ts
const onChange = (value: any) => {
    console.log('change', value)
}
```

`format` 中不包含 `DD` 时，插槽的 `hours` 会包含天数换算后的小时数（`days * 24 + hours`）。

### 毫秒级渲染

`millisecond` 为 `true` 时开启毫秒级倒计时，`format` 中可用 `SSS` 展示毫秒：

```html
<un-count-down :time="30 * 60 * 1000" format="HH:mm:ss:SSS" millisecond></un-count-down>
```

### 自定义样式

通过插槽按需拼装数字与分隔符，实现完全自定义的倒计时样式：

```html
<un-count-down :time="2 * 60 * 60 * 1000" format="HH:mm:ss">
    <template #default="{ hours, minutes, seconds }">
        <view class="time">
            <view class="time__custom"><text class="time__custom__item">{{ hours }}</text></view>
            <text class="time__doc">:</text>
            <view class="time__custom"><text class="time__custom__item">{{ minutes }}</text></view>
            <text class="time__doc">:</text>
            <view class="time__custom"><text class="time__custom__item">{{ seconds }}</text></view>
        </view>
    </template>
</un-count-down>
```

### 手动控制

`auto-start` 设为 `false` 后，可通过组件 `ref` 调用 `start`、`pause`、`resume`、`reset`：

```html
<un-count-down
    ref="countDownRef"
    :time="10 * 1000"
    format="ss:SSS"
    :auto-start="false"
    millisecond
></un-count-down>
<un-button text="开始" size="small" type="primary" @click="start"></un-button>
<un-button text="暂停" size="small" @click="pause"></un-button>
<un-button text="继续" size="small" @click="resume"></un-button>
<un-button text="重置" size="small" @click="reset"></un-button>
```

```ts
import { ref } from 'vue'

const countDownRef = ref<any>(null)

const start = () => countDownRef.value?.start()
const pause = () => countDownRef.value?.pause()
const resume = () => countDownRef.value?.resume()
const reset = () => countDownRef.value?.reset()
```

### API

### Props

| 参数 | 说明 | 类型 | 默认值 |
| :--- | :--- | :--- | :--- |
| time | 倒计时时长，单位 ms | String \| Number | 0 |
| format | 时间格式，DD 日、HH 时、mm 分、ss 秒、SSS 毫秒 | String | HH:mm:ss |
| keepRunning | 是否在组件销毁后继续倒计时 | Boolean | false |
| uniqueKey | `keepRunning` 时用于持久化状态的键值 | String | UVIEW_COUNT_DOWN |
| autoStart | 是否自动开始倒计时 | Boolean | true |
| millisecond | 是否展示毫秒倒计时 | Boolean | false |
| padZero | 是否在日、时、分、秒前补零 | Boolean | true |

### Slots

| 插槽名 | 说明 | 参数 |
| :--- | :--- | :--- |
| default | 自定义展示内容 | days：天数；hours：小时；minutes：分钟；seconds：秒；milliseconds：毫秒 |

### Events

| 事件名 | 说明 | 回调参数 |
| :--- | :--- | :--- |
| change | 倒计时变化时触发 | value：当前时间对象，含 total、days、hours、minutes、seconds、milliseconds |
| finish | 倒计时结束时触发 | - |

### Methods

| 名称 | 说明 |
| :--- | :--- |
| start | 开始倒计时 |
| pause | 暂停倒计时 |
| resume | 从暂停处继续倒计时 |
| reset | 重置为初始时长 |
