---
title: toNumber 数字转换
createTime: 2024/01/01 12:00:00
permalink: /tools/toNumber.html
---

### 介绍

将字符串或数字通过 `parseFloat` 转换为数字，支持在值为空时返回指定的默认值。

### 基本用法

```ts
import { toNumber } from '@/uni_modules/uview-unix'

toNumber('123')      // 123
toNumber('12.5px')   // 12.5，parseFloat 会解析出前面的数字
toNumber(88)         // 88
toNumber('')         // 0，空字符串返回默认值
toNumber('', 10)     // 10
toNumber('abc')      // NaN，无法解析时返回 NaN
```

### toNumber(value: string | number, defaultValue?: number): number

#### 参数

| 参数 | 说明 | 类型 | 默认值 |
| --- | --- | --- | --- |
| value | 待转换的值 | string \| number | - |
| defaultValue | 值为空字符串时返回的默认值 | number | 0 |

#### 返回值

`number`：转换后的数字。`value` 为空字符串时返回 `defaultValue`，其余情况返回 `parseFloat` 的结果。

### 注意事项

- 默认值只在空字符串场景生效；`'abc'` 这类无法解析的内容会得到 `NaN`，若需要兜底请自行判断 `isNaN`。
