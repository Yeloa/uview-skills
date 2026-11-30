---
title: openPage 页面跳转
createTime: 2024/01/01 12:00:00
permalink: /tools/openPage.html
---

### 介绍

根据传入的跳转类型，统一调用对应的 uni-app 页面导航 API。

### 基本用法

```ts
import { openPage } from '@/uni_modules/uview-unix'

// 默认 navigateTo，保留当前页跳转
openPage('/pages/detail/index?id=1')

// 关闭当前页跳转
openPage('/pages/detail/index', 'redirectTo')

// 重启应用到指定页
openPage('/pages/login/index', 'reLaunch')

// 跳转 tabBar 页面
openPage('/pages/index/index', 'switchTab')

// 空路径不执行任何跳转
openPage('')
```

### openPage(url: string, linkType?: string): void

#### 参数

| 参数 | 说明 | 类型 | 默认值 |
| --- | --- | --- | --- |
| url | 目标页面路径，可携带查询参数 | string | - |
| linkType | 跳转类型：`navigateTo`、`redirectTo`、`reLaunch`、`switchTab` | string | 'navigateTo' |

#### 返回值

`void`：无返回值。

### 注意事项

- `url` 为空字符串时直接返回，不执行任何跳转。
- `linkType` 传入上述四个值以外的内容时不会执行跳转，也不会报错。
- 跳转 tabBar 页面必须使用 `switchTab`，此时 `url` 需为 tabBar 配置中的页面路径。
