---
title: NoNetwork 无网络提示
createTime: 2025/10/31 14:37:50
permalink: /components/noNetwork.html
---

<Simulator url="/pages/components/no-network"></Simulator>

引入即可自动监听网络状态，断网时全屏覆盖提示，网络恢复后自动隐藏。

### 基本使用

组件内部自动处理网络监听，无需额外配置，通过事件获取网络变化与重试操作：

```html
<un-no-network
    @disconnected="disconnected"
    @connected="connected"
    @retry="retry"
></un-no-network>
```

```ts
const disconnected = () => {
    console.log('网络断开')
}

const connected = () => {
    console.log('网络已连接')
}

const retry = () => {
    console.log('点击重试')
}
```

`tips` 可自定义无网络提示语，`image` 可替换默认图标，`z-index` 调整覆盖层级，具体见下方 Props。

### API

### Props

| 参数 | 说明 | 类型 | 默认值 |
| :--- | :--- | :--- | :--- |
| tips | 没有网络时的提示语 | String | 哎呀，网络信号丢失 |
| zIndex | 组件的 z-index 值 | String \| Number | - |
| image | 无网络提示图片，支持图片地址或 base64，为空时使用内置图标 | String | - |

### Events

| 事件名 | 说明 | 回调参数 |
| :--- | :--- | :--- |
| disconnected | 网络断开时触发 | - |
| connected | 网络连接时触发 | - |
| retry | 点击「重试」按钮时触发 | - |
