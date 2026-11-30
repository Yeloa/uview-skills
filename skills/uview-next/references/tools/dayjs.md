---
title: dayjs 日期格式化
createTime: 2024/01/01 12:00:00
permalink: /tools/dayjs.html
---

### 介绍

`dayjs` 是对 dayjs 库默认导出的再导出，本库未加载任何插件，仅提供 dayjs 核心能力。调用后返回可链式操作的 Dayjs 实例，用于日期解析、格式化、增减、比较与转换。

### 基本用法

```ts
import { dayjs } from '@/uni_modules/uview-unix'

const now = dayjs()
console.log(now.format('YYYY-MM-DD HH:mm:ss'))

const target = dayjs('2024-01-15 12:30:45')
console.log(target.add(7, 'day').startOf('month').format('YYYY-MM-DD'))
```

### API

#### dayjs(date?: string | number | Date | Dayjs): Dayjs

### 参数

| 参数 | 说明 | 类型 | 默认值 |
| :--- | :--- | :--- | :--- |
| date | 待解析的日期：日期字符串、毫秒时间戳、Date 对象或 Dayjs 实例；不传时为当前时间 | string \| number \| Date \| Dayjs | 当前时间 |

### 返回值

返回 Dayjs 实例，常用方法如下：

| 方法 | 说明 | 返回值 |
| :--- | :--- | :--- |
| format(formatStr?) | 格式化，未传格式串时默认使用 `YYYY-MM-DDTHH:mm:ssZ` | string |
| add(amount, unit) | 增加时间后返回新实例 | Dayjs |
| subtract(amount, unit) | 减少时间后返回新实例 | Dayjs |
| startOf(unit) / endOf(unit) | 取指定单位的开始 / 结束时间 | Dayjs |
| diff(date, unit?, floating?) | 与指定日期的差值，unit 默认 millisecond，floating 默认 false | number |
| isBefore(date, unit?) / isAfter(date, unit?) / isSame(date, unit?) | 日期比较 | boolean |
| set(unit, value) / get(unit) | 设置 / 获取指定单位的值 | Dayjs / number |
| year / month / date / day / hour / minute / second / millisecond | 传参为设置并返回 Dayjs，不传参为获取数字 | Dayjs \| number |
| valueOf() | 毫秒时间戳 | number |
| unix() | 秒级时间戳 | number |
| toDate() | 原生 Date 对象 | Date |
| toISOString() / toJSON() / toString() | 字符串形式 | string |
| isValid() | 日期是否有效 | boolean |
| clone() | 克隆当前实例 | Dayjs |
| daysInMonth() | 当月天数 | number |
| utcOffset() | 时区偏移，单位分钟 | number |
| dayjs.unix(seconds) | 静态方法，由秒级时间戳创建实例 | Dayjs |

单位 unit 支持 year、month、week、day、date、hour、minute、second、millisecond，其中 `month` 的取值为 0-11。

### 示例

#### 格式化

```ts
import { dayjs } from '@/uni_modules/uview-unix'

const date = dayjs('2024-01-01 12:00:00')

console.log(date.format('YYYY/MM/DD HH:mm:ss'))
console.log(date.format('YYYY年MM月DD日'))
console.log(date.format('HH:mm:ss'))
```

#### 增减与取整

```ts
import { dayjs } from '@/uni_modules/uview-unix'

const date = dayjs('2024-01-15 12:30:45')

console.log(date.add(7, 'day').format('YYYY-MM-DD HH:mm:ss'))
console.log(date.subtract(1, 'month').format('YYYY-MM-DD'))
console.log(date.startOf('day').format('YYYY-MM-DD HH:mm:ss'))
console.log(date.endOf('month').format('YYYY-MM-DD HH:mm:ss'))
```

#### 比较与差值

```ts
import { dayjs } from '@/uni_modules/uview-unix'

const start = dayjs('2024-01-01')
const end = dayjs('2024-02-15')

console.log(end.diff(start, 'day')) // 45
console.log(end.diff(start, 'day', true)) // 45
console.log(start.isBefore(end)) // true
console.log(end.isAfter(start)) // true
console.log(start.isSame(end, 'year')) // true
```

#### 链式调用

```ts
import { dayjs } from '@/uni_modules/uview-unix'

const result = dayjs()
    .set('year', 2024)
    .set('month', 5)
    .set('date', 15)
    .hour(10)
    .minute(30)
    .startOf('day')
    .format('YYYY-MM-DD HH:mm:ss')

console.log(result)
```

#### 时间戳与转换

```ts
import { dayjs } from '@/uni_modules/uview-unix'

console.log(dayjs().valueOf()) // 毫秒时间戳
console.log(dayjs().unix()) // 秒级时间戳
console.log(dayjs.unix(1704096000).format('YYYY-MM-DD')) // 2024-01-01
console.log(dayjs('2024-01-01').toDate())
```

### 注意

本库只导出 dayjs 核心，`isToday`、`isBetween`、`isSameOrBefore`、`utc`、`quarter` 等来自插件的能力不可用；如需使用请自行安装并注册对应插件。
