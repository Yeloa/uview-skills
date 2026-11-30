---
title: sleep 延迟函数
createTime: 2024/01/01 12:00:00
permalink: /tools/sleep.html
---

### 介绍

创建一个在指定毫秒后 resolve 的 Promise，用于异步流程中的等待与延时。

### 基本用法

```ts
import { sleep } from '@/uni_modules/uview-unix'

const run = async () => {
    console.log('开始')
    await sleep(1000) // 等待 1 秒
    console.log('1 秒后执行')

    await sleep() // 等待默认的 30ms
    console.log('完成')
}

run()
```

### API

#### sleep(timer: number = 30): Promise&lt;void&gt;

##### 参数

| 参数 | 说明 | 类型 | 默认值 |
| --- | --- | --- | --- |
| timer | 延迟时间，单位毫秒 | number | 30 |

##### 返回值

`Promise<void>` 在指定时长后 resolve，不返回任何数据。

### 注意事项

- 必须在 `async` 函数中使用 `await`，或通过 `then` 接收完成回调。
- 延迟使用 `setTimeout` 实现，计时结束后才会继续后续代码。
