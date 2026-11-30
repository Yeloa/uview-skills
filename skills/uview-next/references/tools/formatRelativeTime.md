---
title: formatRelativeTime 相对时间
createTime: 2026/11/30 10:00:00
permalink: /tools/formatRelativeTime.html
---

### 介绍

将时间格式化为相对时间，按时间差依次输出 `刚刚` / `N 分钟前` / `N 小时前` / `昨天 HH:mm` / 完整日期，适用于列表、评论区、消息时间等场景。

### 基本用法

```ts
import { formatRelativeTime } from '@/uni_modules/uview-unix'

formatRelativeTime(Date.now()) // '刚刚'
formatRelativeTime(Date.now() - 5 * 60 * 1000) // '5 分钟前'
formatRelativeTime(Date.now() - 3 * 60 * 60 * 1000) // '3 小时前'
formatRelativeTime(Date.now() - 30 * 60 * 60 * 1000) // '昨天 09:30'
formatRelativeTime(Date.now() - 3 * 24 * 60 * 60 * 1000) // '2026-11-27 09:30'
```

### API

#### formatRelativeTime(value, now?): string

##### 参数

| 参数 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| value | `string \| number \| Date` | - | 时间值，支持毫秒时间戳、秒时间戳、时间字符串或 `Date` 对象 |
| now | `number` | `Date.now()` | 当前时间毫秒时间戳，便于固定基准时间进行测试 |

##### 返回值

`string` 相对时间字符串；时间无效时返回空字符串。

### 格式化规则

| 时间差 | 输出示例 |
| --- | --- |
| 小于 1 分钟 | `刚刚` |
| 小于 1 小时 | `5 分钟前` |
| 小于 24 小时 | `3 小时前` |
| 24 ~ 48 小时 | `昨天 09:30` |
| 超过 48 小时 | `2026-11-27 09:30` |

### 注意事项

- 纯数字小于 `1e12` 时按秒级时间戳处理，否则按毫秒级时间戳处理。
- 未来时间与当前时间的差值按 `0` 处理，输出 `刚刚`。
- 完整日期格式为 `YYYY-MM-DD HH:mm`，不含秒。
