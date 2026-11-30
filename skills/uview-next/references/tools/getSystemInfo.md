---
title: getSystemInfo 系统信息获取
createTime: 2024/01/01 12:00:00
permalink: /tools/getSystemInfo.html
---

### 介绍

对 uni-app 系统信息 API 的同步封装，提供系统信息、窗口信息和当前平台 OS 名称的获取方法。

### 基本用法

```ts
import { getSystemInfo, getWindowInfo, getOsName } from '@/uni_modules/uview-unix'

const info = getSystemInfo()
console.log(info.platform, info.screenWidth, info.screenHeight)

const win = getWindowInfo()
console.log(win.width, win.height)

const os = getOsName() // 'ios' / 'android' / 'weixin' 等小写字符串
```

### getSystemInfo(): object

返回 `uni.getSystemInfoSync()` 的结果。

#### 返回值

`object`：系统信息对象，包含设备型号、系统版本、屏幕宽高、平台等字段（字段随宿主平台而定）。

### getWindowInfo(): object

优先调用 `uni.getWindowInfo()` 获取窗口信息。

#### 返回值

`object`：窗口信息对象，包含 `width`、`height`、`top`、`bottom` 等字段。在微信小程序、App、H5 以外的平台会退化为 `getSystemInfo()` 的返回值。

### getOsName(): string

获取当前运行平台的系统名称。

#### 返回值

`string`：小写的系统名称。
- 微信小程序端取 `uni.getDeviceInfo()` 的 `osName`，为空时回退为 `system` 按空格分割的第一段。
- 其他平台取 `getSystemInfo().osName`。

### 注意事项

- 三个函数均为同步调用，获取的是调用时刻的信息。
- `getOsName` 内部依赖 `getSystemInfo`，重复调用会有一定的性能开销，建议按需缓存结果。
