---
title: getPx 单位转换
createTime: 2024/01/01 12:00:00
permalink: /tools/getPx.html
---

### 介绍

将数字或带单位的字符串统一转换为像素值，`rpx` 会通过 `uni.rpx2px` 换算，其余字符串取整数部分。

### 基本用法

```ts
import { getPx } from '@/uni_modules/uview-unix'

getPx(20)         // 20
getPx(20, true)   // '20px'
getPx('40rpx')    // uni.rpx2px(40) 的换算结果
getPx('40rpx', true) // 换算结果拼接 'px'
getPx('30px')     // 30
getPx('30px', true)  // '30px'
```

### getPx(value: string | number, unit?: boolean): number | string

#### 参数

| 参数 | 说明 | 类型 | 默认值 |
| --- | --- | --- | --- |
| value | 待转换的值，支持数字、`px`、`rpx` 字符串 | string \| number | - |
| unit | 是否返回带 `px` 单位的字符串 | boolean | false |

#### 返回值

`number | string`：
- 数字输入：`unit` 为 `false` 时原样返回该数字，为 `true` 时返回 `'数字px'`。
- `rpx` 输入：取数值部分经 `uni.rpx2px` 换算，按 `unit` 返回数字或 `'数值px'`。
- 其他字符串：用 `parseInt` 提取整数部分，按 `unit` 返回数字或 `'数值px'`。

### 注意事项

- 只识别以 `rpx` 结尾的字符串，`px` 及普通字符串都走 `parseInt` 分支，因此 `'1.5rem'` 返回 `1`。
- `rpx` 的实际像素值取决于运行时屏幕宽度，文档中的结果不是固定值。
