---
title: buildQuery 构建查询字符串
createTime: 2024/01/01 12:00:00
permalink: /tools/buildQuery.html
---

### 介绍

将键值对象转换为 URL 查询字符串，键和值都会经过 `encodeURIComponent` 编码，并使用 `&` 连接。

### 基本用法

```ts
import { buildQuery } from '@/uni_modules/uview-unix'

// 按 key 的插入顺序拼接
buildQuery({ name: 'John Doe', age: '18' } as UTSJSONObject) // 'name=John%20Doe&age=18'

// 值为空字符串的字段会被忽略
buildQuery({ name: '', age: '18' } as UTSJSONObject)         // 'age=18'

// 没有任何有效字段时返回空字符串
buildQuery({} as UTSJSONObject)                              // ''
```

### buildQuery(params: UTSJSONObject): string

#### 参数

| 参数 | 说明 | 类型 | 默认值 |
| --- | --- | --- | --- |
| params | 查询参数对象，遍历其所有可枚举键 | UTSJSONObject | - |

#### 返回值

`string`：形如 `key1=value1&key2=value2` 的查询字符串；所有字段都为空时返回 `''`。

### 注意事项

- 只处理字符串类型的值（源码中按 `string` 取值），数字、布尔等非字符串值请先自行转成字符串。
- 仅当值不等于空字符串 `''` 时才输出该字段，因此值为 `''` 的键会被跳过；请只传入字符串值。
- 函数返回的字符串不含开头的 `?`，与路径拼接时需自行补上。
