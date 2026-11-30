---
title: uuid 全局唯一标识符
createTime: 2025/11/04 13:00:00
permalink: /tools/uuid.html
---

### 介绍

生成符合 RFC 4122 v4 规范的 UUID 字符串：版本位固定为 `4`，变体位取值为 `8` / `9` / `a` / `b`，其余字符为随机十六进制字符。

### 基本用法

```ts
import { uuid } from '@/uni_modules/uview-unix'

const id = uuid()
console.log(id) // 例如 'f47ac10b-58cc-4372-a567-0e02b2c3d479'
console.log(id.length) // 36
```

### API

#### uuid(): string

##### 参数

无参数。

##### 返回值

`string` 格式为 `xxxxxxxx-xxxx-4xxx-yxxx-xxxxxxxxxxxx` 的 UUID 字符串，共 36 个字符。

### 注意事项

- 基于 `Math.random()` 生成，不适用于需要高安全性的场景。
- 每次调用都会返回新的标识，相同实例之间不会重复。
