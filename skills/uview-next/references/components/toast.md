---
title: Toast 消息提示
createTime: 2025/10/31 14:37:50
permalink: /components/toast.html
---

<Simulator url="/pages/components/toast"></Simulator>

轻量的消息提示，用于操作结果、加载状态等反馈；挂载一次后通过组件实例的方法调用。

### 基本用法

在页面中放置 `un-toast`，通过 ref 调用 `open(options)` 打开：

```html
<un-toast ref="toastRef"></un-toast>
```

```ts
import { ref } from 'vue'

const toastRef = ref<any>(null)

const showToast = () => {
    toastRef.value?.open({
        type: 'default',
        title: '这是一条默认消息提示'
    })
}
```

### 快捷方法

提供 `primary` / `success` / `error` / `warning` / `showLoading`，直接传入文字即可：

```ts
toastRef.value?.success('操作成功')
toastRef.value?.showLoading('正在加载')
```

### 主题类型

`type` 支持 `primary` / `success` / `error` / `warning` / `loading` / `default`（默认）：

```ts
toastRef.value?.open({ type: 'primary', title: '主要提示' })
toastRef.value?.open({ type: 'error', title: '失败提示' })
toastRef.value?.open({ type: 'loading', title: '正在加载', duration: 1500 })
```

### 显示位置

`position` 支持 `top` / `center`（默认）/ `bottom`：

```ts
toastRef.value?.open({ type: 'warning', title: '顶部提示', position: 'top' })
toastRef.value?.open({ type: 'success', title: '底部提示', position: 'bottom' })
```

### 自定义图标与遮罩

`icon` 指定图标，`mask` 为 `true` 时展示遮罩并拦截点击，点击遮罩即关闭：

```ts
toastRef.value?.open({ type: 'default', title: '自定义图标提示', icon: 'star' })
toastRef.value?.open({ type: 'default', title: '点击遮罩可关闭', mask: true })
```

### 关闭回调

`duration` 到期关闭后执行 `success` 回调，可用于提示结束后的跳转等操作：

```ts
toastRef.value?.open({
    type: 'default',
    title: '即将跳转',
    success: () => {
        uni.navigateTo({ url: '/pages/components/card' })
    }
})
```

### API

### Props

| 参数 | 说明 | 类型 | 默认值 |
| :--- | :--- | :--- | :--- |
| title | 提示文字 | String \| Number | '' |
| type | 主题类型：primary / success / error / warning / loading / default | String | default |
| icon | 图标名称，优先于 `type` 对应的图标 | String | '' |
| loading | 是否显示加载中 | Boolean | false |
| position | 位置：top / center / bottom | String | center |
| duration | 展示时长，单位 ms，为 0 时不自动关闭 | String \| Number | 2000111 |
| mask | 是否显示遮罩，点击遮罩关闭 | Boolean | false |
| fill | 是否使用实心图标 | Boolean | false |
| zIndex | 层级 | String \| Number | 101 |

### Methods

| 方法名 | 说明 | 参数 |
| :--- | :--- | :--- |
| open | 打开提示，支持全部配置项（含 `success` 关闭回调） | options：同 Props |
| close | 关闭提示 | - |
| primary | 以主要主题打开 | title：提示文字 |
| success | 以成功主题打开 | title：提示文字 |
| error | 以失败主题打开 | title：提示文字 |
| warning | 以警告主题打开 | title：提示文字 |
| showLoading | 以加载主题打开 | title：提示文字 |

### Events

| 事件名 | 说明 | 回调参数 |
| :--- | :--- | :--- |
| open | 打开提示时触发 | - |
