---
title: random 随机数生成
createTime: 2024/01/01 12:00:00
permalink: /tools/random.html
---

### 介绍

提供随机整数与随机字符串生成能力：`random` 生成闭区间 `[min, max]` 内的随机整数，`randomStr` 生成由大小写字母和数字组成的随机字符串。

### 基本用法

```ts
import { random, randomStr } from '@/uni_modules/uview-unix'

console.log(random(1, 10)) // 1~10 之间的整数
console.log(random(5, 5)) // 5
console.log(random(-1, 10)) // 0，参数非法时返回 0

console.log(randomStr()) // 8 位随机字符串，如 'aB3xK9mQ'
console.log(randomStr(16)) // 16 位随机字符串
```

### API

#### random(min: number, max: number): number

##### 参数

| 参数 | 说明 | 类型 | 默认值 |
| --- | --- | --- | --- |
| min | 区间最小值（包含），须大于等于 0 | number | - |
| max | 区间最大值（包含），须大于 0 且不小于 min | number | - |

##### 返回值

`number` 闭区间 `[min, max]` 内的随机整数；当 `min >= 0`、`max > 0`、`max >= min` 不同时成立时返回 `0`。

#### randomStr(length: number = 8): string

##### 参数

| 参数 | 说明 | 类型 | 默认值 |
| --- | --- | --- | --- |
| length | 生成字符串的长度 | number | 8 |

##### 返回值

`string` 指定长度的随机字符串，字符集为 `A-Z`、`a-z`、`0-9`；长度为 0 或负数时返回空字符串。

### 注意事项

- `random` 的最小值不能为负数，否则直接返回 `0`。
- `random` 使用 `Math.random()`，结果为伪随机数，不适用于加密或安全场景。
