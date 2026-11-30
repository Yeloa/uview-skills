---
title: useCountDown - 倒计时
createTime: 2025/11/06 21:19:11
permalink: /tools/useCountDown.html
---

### 介绍

`useCountDown` 是基于 Vue 组合式 API 的倒计时钩子，以结束时间戳计算剩余时长，支持毫秒级刷新、补零显示、本地存储持久化以及开始/变化/结束三个回调。

开启 `keepRunning` 后，组件挂载时会尝试从本地存储恢复进度，卸载时会自动清理定时器。

### 基本用法

```ts
import { useCountDown } from '@/uni_modules/uview-unix'

const { start, pause, resume, reset, current } = useCountDown({
    time: 60000,
    onChange: (value) => {
        console.log(value.minutes, value.seconds)
    },
    onEnd: () => {
        console.log('倒计时结束')
    }
})

start()
```

### API

#### useCountDown(options: UnCountDownOptions): UnUseCountDown

创建倒计时实例。未调用 `start` 前，`current` 为完整时长的格式化结果。

### 参数

| 参数 | 说明 | 类型 | 默认值 |
| :--- | :--- | :--- | :--- |
| time | 倒计时总时长，单位毫秒 | number | - |
| millisecond | 是否开启毫秒精度：定时器间隔由 50ms 变为 30ms，且 `onChange` 每次刷新都触发（否则最多每秒触发一次） | boolean | false |
| uniqueKey | 持久化时写入本地存储的键名 | string | 'UVIEW_COUNT_DOWN' |
| keepRunning | 是否把结束时间与暂停状态写入本地存储，实现重新打开后继续倒计时 | boolean | false |
| padZero | 是否补零：`true` 时天/时/分/秒为 2 位字符串、毫秒为 3 位字符串；`false` 时为数字 | boolean | false |
| autoStart | 从存储恢复状态后是否自动开始 | boolean | false |
| onStart | 调用 `start` 时触发 | () => void | - |
| onChange | 剩余时间变化时触发，参数为当前 `UnCurrentTime` | (value: UnCurrentTime) => void | - |
| onEnd | 倒计时归零时触发 | () => void | - |

### 返回值

返回 `UnUseCountDown` 对象：

| 方法/属性 | 说明 | 类型 |
| :--- | :--- | :--- |
| start | 开始倒计时；运行中重复调用无效，暂停后调用会从剩余时间继续 | () => void |
| pause | 暂停倒计时并清除定时器 | () => void |
| resume | 继续倒计时，仅在暂停状态下生效 | () => void |
| reset | 清除定时器并恢复为初始时长 | () => void |
| current | 剩余时间，响应式对象 | `Ref<UnCurrentTime>` |

### UnCurrentTime

| 属性 | 说明 | 类型 |
| :--- | :--- | :--- |
| total | 剩余总毫秒数 | number |
| days | 剩余天数 | number \| string |
| hours | 剩余小时数（0-23） | number \| string |
| minutes | 剩余分钟数（0-59） | number \| string |
| seconds | 剩余秒数（0-59） | number \| string |
| milliseconds | 剩余毫秒数（0-999） | number \| string |

### 示例

#### 毫秒级倒计时

```ts
import { useCountDown } from '@/uni_modules/uview-unix'

const { start, current } = useCountDown({
    time: 60000,
    millisecond: true,
    padZero: true
})

start()

console.log(current.value.minutes) // '00'
console.log(current.value.milliseconds) // '000' ~ '999'
```

#### 进度持久化

```ts
import { useCountDown } from '@/uni_modules/uview-unix'

const countDown = useCountDown({
    time: 60000,
    keepRunning: true,
    uniqueKey: 'MY_COUNT_DOWN'
})

// 再次进入页面时，挂载阶段会读取本地存储并恢复剩余时间
countDown.start()
```
