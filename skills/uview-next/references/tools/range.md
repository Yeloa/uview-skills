---
title: range 数值范围限制
createTime: 2024/01/01 12:00:00
permalink: /tools/range.html
---

### 介绍

将数值限制在指定区间内：小于下限时返回下限，大于上限时返回上限，否则原样返回。`range` 与 `clamp` 为同义函数，行为完全一致。

### 基本用法

```ts
import { range, clamp } from '@/uni_modules/uview-unix'

console.log(range(0, 100, 150)) // 100
console.log(range(0, 100, -10)) // 0
console.log(range(0, 100, 50)) // 50

console.log(clamp(10, 20, 5)) // 10
console.log(clamp(10, 20, 25)) // 20
console.log(clamp(10, 20, 15)) // 15
```

### API

#### range(min: number = 0, max: number = 0, value: number = 0): number

##### 参数

| 参数 | 说明 | 类型 | 默认值 |
| --- | --- | --- | --- |
| min | 区间下限 | number | 0 |
| max | 区间上限 | number | 0 |
| value | 待限制的数值 | number | 0 |

##### 返回值

`number` 限制后的数值，等价于 `Math.max(min, Math.min(max, value))`。

#### clamp(min: number = 0, max: number = 0, value: number = 0): number

##### 参数

| 参数 | 说明 | 类型 | 默认值 |
| --- | --- | --- | --- |
| min | 区间下限 | number | 0 |
| max | 区间上限 | number | 0 |
| value | 待限制的数值 | number | 0 |

##### 返回值

`number` 限制后的数值，与 `range` 完全一致。

### 注意事项

- 参数顺序为 `min, max, value`，待处理的值在最后一位。
- 当 `min > max` 时，结果恒为 `min`。
