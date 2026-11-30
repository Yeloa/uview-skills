---
title: debounce 防抖与节流
createTime: 2025/09/17 12:23:21
permalink: /tools/debounce.html
---

### 介绍

`debounce` 与 `throttle` 用于控制高频调用的执行频率：

- `debounce`（防抖）：连续触发时重新计时，只在最后一次调用后等待指定时间再执行，适用于搜索输入、窗口 resize 等场景。
- `throttle`（节流）：在固定时间间隔内最多执行一次，适用于滚动、连续点击等场景。

两者都返回一个保留原函数签名的新函数，并附带 `cancel`、`flush`、`pending` 三个控制方法，需要先把返回值保存下来再调用。

### 基本用法

```ts
import { debounce, throttle } from '@/uni_modules/uview-unix'

// 防抖：500ms 内继续输入会重新计时
const onSearch = debounce((keyword: string) => {
    console.log('搜索:', keyword)
}, 500)

onSearch('uview')
onSearch('unix')
console.log(onSearch.pending()) // true，仍在等待
onSearch.flush() // 立即执行，输出：搜索: unix
console.log(onSearch.pending()) // false

onSearch('vue')
onSearch.cancel() // 取消等待，回调不会执行

// 节流：200ms 内最多执行一次
const onScroll = throttle((top: number) => {
    console.log('滚动位置:', top)
}, 200)

onScroll(10) // leading 立即执行
onScroll(20) // 本周期内不再执行，进入 trailing 等待
console.log(onScroll.pending()) // true
onScroll.flush() // 立即补执行，输出：滚动位置: 20

// 关闭首次立即执行，只在周期结束时补执行
const onResize = throttle((width: number) => {
    console.log(width)
}, 300, { leading: false, trailing: true })
```

### API

#### debounce(handler: Function, wait: number = 300, immediate: boolean = false): DebouncedFunction

##### 参数

| 参数 | 说明 | 类型 | 默认值 |
| --- | --- | --- | --- |
| handler | 需要防抖处理的函数 | Function | - |
| wait | 等待时间，单位毫秒 | number | 300 |
| immediate | 是否在首次触发时立即执行，之后进入等待期 | boolean | false |

##### 返回值

`DebouncedFunction<T>` 防抖后的函数，保留原函数参数与返回值，并包含以下方法：

| 方法 | 说明 | 类型 |
| --- | --- | --- |
| cancel | 取消当前等待中的调用 | () => void |
| flush | 立即执行等待中的调用（`immediate` 为 true 时仅结束等待期） | () => void |
| pending | 是否处于等待执行状态 | () => boolean |

#### throttle(handler: Function, wait: number = 300, options: ThrottleOptions = `{}`): ThrottledFunction

##### 参数

| 参数 | 说明 | 类型 | 默认值 |
| --- | --- | --- | --- |
| handler | 需要节流处理的函数 | Function | - |
| wait | 间隔时间，单位毫秒 | number | 300 |
| options | 节流配置，`leading` 周期开始是否执行，`trailing` 周期结束是否补执行 | ThrottleOptions | `{}`（两者均为 true） |

##### 返回值

`ThrottledFunction<T>` 节流后的函数，保留原函数参数与返回值，并包含以下方法：

| 方法 | 说明 | 类型 |
| --- | --- | --- |
| cancel | 取消等待中的补执行，并重置周期计时 | () => void |
| flush | 立即执行等待中的补执行 | () => void |
| pending | 是否处于等待补执行状态 | () => boolean |

### 注意事项

- 必须保存返回的函数再调用，不能在事件回调里每次重新调用 `debounce` / `throttle`，否则控制方法失效且防抖、节流不会生效。
- `debounce` 的 `immediate` 为 true 时，首次调用立即执行，等待期内后续调用会被忽略；`flush` 只结束等待期，不重复执行。
- `throttle` 的 `leading` 与 `trailing` 默认为 true；同时关闭时首次调用不会立即执行，需等周期结束后才执行。
