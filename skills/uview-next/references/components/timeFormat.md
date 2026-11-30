---
title: TimeFormat 时间格式化
createTime: 2026/11/30
permalink: /components/timeFormat.html
---

<Simulator url="/pages/components/time-format"></Simulator>

时间格式化展示组件，支持日期、时间、日期时间与相对时间；相对时间会根据 `uni.getAppBaseInfo().appLanguage` 自动匹配简体中文、繁体中文、英文、法文与拉丁文。

### 基本用法

传入毫秒级时间戳，默认输出 `YYYY-MM-DD HH:mm`：

```html
<un-time-format :timestamp="Date.now()"></un-time-format>
```

`timestamp` 同时支持秒级（10 位）与毫秒级（13 位），秒级会自动乘以 1000 换算：

```html
<un-time-format :timestamp="Math.floor(Date.now() / 1000)" format="datetime"></un-time-format>
```

### 输出格式

`format` 支持 `date`、`time`、`datetime`、`relative` 四种格式：

```html
<un-time-format :timestamp="timestamp" format="date"></un-time-format>
<un-time-format :timestamp="timestamp" format="time"></un-time-format>
<un-time-format :timestamp="timestamp" format="datetime"></un-time-format>
<un-time-format :timestamp="timestamp" format="relative"></un-time-format>
```

| format | 输出示例 | 说明 |
| :--- | :--- | :--- |
| date | 2026-11-30 | 年-月-日 |
| time | 09:05:06 | 时:分:秒 |
| datetime | 2026-11-30 09:05 | 年-月-日 时:分（默认） |
| relative | 5分钟前 | 相对时间，自动匹配系统语言 |

### 相对时间规则

相对时间按自然日判断，而不是简单按 24 小时差值计算：

- 未来时间：输出完整日期时间。
- 今天且小于 1 分钟：输出“刚刚”。
- 今天且 1 至 59 分钟：输出“N 分钟前”。
- 今天且达到 1 小时：输出“N 小时前”。
- 昨天：输出“昨天 HH:mm”。
- 更早：输出完整日期时间。

相对时间文案在组件挂载时根据 `appLanguage` 确定，时间戳或 `format` 变化时会重新计算；如果需要相对时间随时间递增，请定时更新传入的 `timestamp`。

### 语言映射

| appLanguage 前缀 | 内部语言 | 刚刚 | 分钟前 | 小时前 | 昨天 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| zh-hant / zh-tw / zh-hk / zh-mo | zh-hant | 刚刚 | N分鐘前 | N小時前 | 昨天 HH:mm |
| zh | zh-hans | 刚刚 | N分钟前 | N小时前 | 昨天 HH:mm |
| fr | fr | mnt. | -Nmin | -Nh | hier HH:mm |
| la | la | nunc | -Nm | -Nh | heri HH:mm |
| 其他 | en | now | Nm ago | Nh ago | yest HH:mm |

### 非法时间戳

无法解析的时间戳会输出空字符串：

```html
<un-time-format :timestamp="NaN" format="datetime"></un-time-format>
```

### API

#### Props

| 参数 | 说明 | 类型 | 默认值 |
| :--- | :--- | :--- | :--- |
| timestamp | 需要格式化的时间戳，支持秒级与毫秒级 | Number | - |
| format | 输出格式，可选 date、time、datetime、relative | String | datetime |
