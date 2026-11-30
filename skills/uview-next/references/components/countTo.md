---
title: CountTo 数字滚动
createTime: 2025/10/31 14:37:50
permalink: /components/countTo.html
---

<Simulator url="/pages/components/count-to"></Simulator>

用于把数字滚动到目标值的场景，支持递增、递减、小数位、千分位分隔符与缓动效果。

### 基本用法

`start-val` 为起始值，`end-val` 为目标值，滚动到目标值后触发 `end`：

```html
<un-count-to :end-val="value" @end="handleEnd"></un-count-to>
```

```ts
import { ref } from 'vue'

const value = ref(3000)

const handleEnd = () => {
    console.log('count-to end')
}
```

`start-val` 大于 `end-val` 时即为倒计数：

```html
<un-count-to :start-val="startVal"></un-count-to>
```

```ts
const startVal = ref(300)
```

### 小数位

`decimals` 控制显示的小数位数；若起止值带小数，应把 `decimals` 设为对应位数：

```html
<un-count-to :start-val="100.0" :end-val="10.55" :decimals="2"></un-count-to>
```

### 千分位分隔符

`separator` 设置千分位分隔符，默认不添加：

```html
<un-count-to :start-val="2000" :end-val="1542" separator="," :decimals="2"></un-count-to>
```

### 手动控制

`autoplay` 设为 `false` 后，可通过组件 `ref` 调用 `start`、`stop`、`resume`、`reStart`、`reset`：

```html
<un-count-to ref="countToRef" :end-val="3000" :autoplay="false"></un-count-to>
<un-button text="开始" size="small" type="primary" @click="handleStart"></un-button>
<un-button text="暂停" size="small" @click="handleStop"></un-button>
<un-button text="继续" size="small" @click="handleResume"></un-button>
<un-button text="切换" size="small" @click="handleRestart"></un-button>
<un-button text="重置" size="small" @click="handleReset"></un-button>
```

```ts
import { ref } from 'vue'

const countToRef = ref<any>(null)

const handleStart = () => countToRef.value?.start()
const handleStop = () => countToRef.value?.stop()
const handleResume = () => countToRef.value?.resume()
const handleRestart = () => countToRef.value?.reStart()
const handleReset = () => countToRef.value?.reset()
```

### 自定义样式

`color` 设置字体颜色，`font-size` 设置字号（单位 px），`bold` 控制是否加粗：

```html
<un-count-to :end-val="3000" color="#909399" :font-size="40" :bold="true"></un-count-to>
```

### API

### Props

| 参数 | 说明 | 类型 | 默认值 |
| :--- | :--- | :--- | :--- |
| startVal | 起始值 | String \| Number | 0 |
| endVal | 目标值 | String \| Number | 0 |
| duration | 滚动过程时长，单位 ms | String \| Number | 2000 |
| autoplay | 设置数值后是否自动开始滚动 | Boolean | true |
| decimals | 显示的小数位数 | String \| Number | 0 |
| useEasing | 滚动结束时是否缓动 | Boolean | true |
| decimal | 小数点字符 | String | . |
| color | 字体颜色 | String | '' |
| fontSize | 字体大小，单位 px | String \| Number | '' |
| bold | 字体是否加粗 | Boolean | false |
| separator | 千分位分隔符 | String | '' |

### Events

| 事件名 | 说明 | 回调参数 |
| :--- | :--- | :--- |
| end | 数值滚动到目标值时触发 | - |

### Methods

| 名称 | 说明 |
| :--- | :--- |
| start | 从起始值开始滚动 |
| stop | 暂停滚动 |
| resume | 从暂停处继续滚动 |
| reStart | 滚动中则暂停，暂停中则继续 |
| reset | 停止并回到起始值 |
