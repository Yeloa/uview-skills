---
title: LineProgress 线形进度条
createTime: 2025/10/31 14:37:50
permalink: /components/lineProgress.html
---

<Simulator url="/pages/components/line-progress"></Simulator>

展示操作或任务的当前进度，比如上传文件，是一个线形的进度条。

### 基础用法

`value` 设置当前进度，取值 0 - 100，默认在进度条内显示百分比文字：

```html
<un-line-progress :value="30"></un-line-progress>
```

### 隐藏百分比

`show-text` 设为 `false` 时不显示进度条内的百分比：

```html
<un-line-progress :show-text="false" :value="40"></un-line-progress>
```

### 高度与圆角

`height` 设置进度条高度（单位 px，默认 12），`round` 设置圆角（单位 px）：

```html
<un-line-progress height="8" :show-text="false" :value="50"></un-line-progress>
<un-line-progress height="12" round="0" :value="65" active-color="#3c9cff" text-color="#ffffff"></un-line-progress>
```

### 自定义颜色

`active-color` 设置激活部分颜色，`inactive-color` 设置底色；`text-color`、`font-size` 定制百分比文字：

```html
<un-line-progress
    height="8"
    :show-text="false"
    :value="60"
    active-color="#ff6b6b"
    inactive-color="#ffe0e0"
></un-line-progress>
<un-line-progress
    height="24"
    :value="85"
    active-color="#3c9cff"
    text-color="#ffffff"
    font-size="14"
></un-line-progress>
```

### 状态色

`status` 支持 `primary` / `success` / `warning` / `error`，仅在未设置 `active-color` 时生效：

```html
<un-line-progress :value="90" status="primary" text-color="#ffffff"></un-line-progress>
<un-line-progress :value="80" status="success" text-color="#ffffff"></un-line-progress>
<un-line-progress :value="60" status="warning" text-color="#ffffff"></un-line-progress>
<un-line-progress :value="35" status="error" text-color="#ffffff"></un-line-progress>
```

### 文字显示阈值

`text-threshold` 设置显示百分比文字的最小进度值（默认 10），低于该值时隐藏文字：

```html
<un-line-progress :value="18" :text-threshold="20" active-color="#ff9900" text-color="#ffffff"></un-line-progress>
<un-line-progress :value="18" :text-threshold="10" active-color="#ff9900" text-color="#ffffff"></un-line-progress>
```

### 动画时长

`duration` 设置进度变化的过渡时长（单位 ms，默认 500）：

```html
<un-line-progress
    height="12"
    duration="1200"
    :value="durationPercentage"
    active-color="#3c9cff"
    text-color="#ffffff"
></un-line-progress>
```

```ts
import { ref } from 'vue'

const durationPercentage = ref(20)

const setDurationProgress = (value: number) => {
    durationPercentage.value = Math.min(100, Math.max(0, value))
}
```

### 自定义内容

默认插槽可替换进度条内部的显示内容，会覆盖默认的百分比文字：

```html
<un-line-progress
    height="16"
    :show-text="false"
    :value="percentage"
    active-color="#3c9cff"
    inactive-color="#f3f4f6"
>
    <text class="percentage-slot">{{ percentage }}%</text>
</un-line-progress>
```

```ts
import { ref } from 'vue'

const percentage = ref(70)
```

### 手动刷新与外部控制

通过 `ref` 调用 `refresh` 可重新测量并刷新宽度；每次测量完成会触发 `refresh` 事件。进度值本身由外部维护，可直接修改绑定的变量实现加减：

```html
<un-line-progress
    ref="progressRef"
    :value="percentage"
    active-color="#3c9cff"
    text-color="#ffffff"
    @refresh="handleRefresh"
></un-line-progress>
<un-button text="刷新宽度" size="small" type="primary" @click="refreshProgress"></un-button>
<un-button text="增加" size="small" type="primary" @click="increase"></un-button>
<un-button text="减少" size="small" @click="decrease"></un-button>
```

```ts
import { ref } from 'vue'

const progressRef = ref<any>(null)
const percentage = ref(55)

const refreshProgress = () => {
    progressRef.value?.refresh()
}

const handleRefresh = () => {
    console.log('refresh')
}

const increase = () => {
    percentage.value = Math.min(100, percentage.value + 10)
}

const decrease = () => {
    percentage.value = Math.max(0, percentage.value - 10)
}
```

### API

### Props

| 参数 | 说明 | 类型 | 默认值 |
| :--- | :--- | :--- | :--- |
| value | 进度百分比，取值 0 - 100 | String \| Number | 0 |
| activeColor | 激活部分颜色 | String | '' |
| inactiveColor | 进度条底色 | String | '' |
| showText | 是否在进度条内显示百分比 | Boolean | true |
| height | 进度条高度，单位 px | String \| Number | 12 |
| duration | 进度变化过渡时长，单位 ms | String \| Number | 500 |
| textColor | 百分比文字颜色 | String | '' |
| fontSize | 百分比文字大小，单位 px | String \| Number | '' |
| round | 圆角，单位 px | String \| Number | '' |
| textThreshold | 显示百分比文字的最小进度值 | String \| Number | 10 |
| status | 状态色：primary / success / warning / error | String | '' |

### Slots

| 插槽名 | 说明 |
| :--- | :--- |
| default | 自定义进度条内部内容，会覆盖默认的百分比文字 |

### Events

| 事件名 | 说明 | 回调参数 |
| :--- | :--- | :--- |
| refresh | 重新测量进度宽度后触发 | - |

### Methods

| 名称 | 说明 |
| :--- | :--- |
| refresh | 重新测量并刷新进度条宽度 |
