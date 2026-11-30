---
title: addUnit 添加单位
createTime: 2024/01/01 12:00:00
permalink: /tools/addUnit.html
---

### 介绍

为数值拼接单位字符串，对已经带单位（`px`、`rpx`、`%`、`auto`）的值原样返回；当单位为 `rpx` 且传入数字时，会自动乘以 2 再拼接。

### 基本用法

```ts
import { addUnit } from '@/uni_modules/uview-unix'

addUnit(20)            // '20px'
addUnit(20, 'rpx')     // '40rpx'，rpx 下数字会 ×2
addUnit('20rpx')       // '20rpx'，已带单位原样返回
addUnit('auto')        // 'auto'
addUnit('50%')         // '50%'
addUnit(null)          // ''
addUnit('')            // ''
```

### addUnit(value?: string | number | null, unit?: string): string

#### 参数

| 参数 | 说明 | 类型 | 默认值 |
| --- | --- | --- | --- |
| value | 待处理的值，数字会拼接单位 | string \| number \| null | null |
| unit | 要拼接的单位 | string | 'px' |

#### 返回值

`string`：拼接后的字符串。`value` 为 `null`、`undefined` 或空字符串时返回空字符串 `''`；`value` 以 `px`、`rpx`、`%`、`auto` 结尾时原样返回。

### 注意事项

- 只有 `unit` 为 `'rpx'` 且 `value` 是数字时才会乘以 2，字符串 `'20rpx'` 不会被再次换算。
- 判断"已带单位"依赖正则 `/(px|rpx|%|auto)$/` 的结尾匹配，因此 `'10rem'`、`'100vh'` 会被拼成 `'10rempx'`，需自行处理。
