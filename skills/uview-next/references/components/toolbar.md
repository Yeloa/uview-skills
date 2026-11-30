---
title: Toolbar 工具条
createTime: 2025/10/31 14:37:50
permalink: /components/toolbar.html
---

<Simulator url="/pages/components/toolbar"></Simulator>

用于选择器、键盘等弹层顶部的「取消 / 标题 / 确认」操作条，`un-keyboard`、`un-picker` 等组件内部已使用。

### 基本用法

```html
<un-toolbar
    title="请选择日期"
    cancel-text="取消"
    confirm-text="确认"
    @cancel="onCancel"
    @confirm="onConfirm"
></un-toolbar>
```

```ts
const onCancel = () => {
    console.log('取消')
}

const onConfirm = () => {
    console.log('确认')
}
```

### 自定义按钮颜色

`cancel-color` 与 `confirm-color` 分别覆盖左右按钮文字颜色，不传时取消为正文色、确认为主题色：

```html
<un-toolbar
    title="编辑资料"
    cancel-text="重置"
    confirm-text="保存"
    cancel-color="#fa3534"
    confirm-color="#19be6b"
></un-toolbar>
```

### 隐藏与标题省略

- `show` 控制工具条是否渲染；
- `title` 过长时自动单行省略，左右按钮位置固定。

```html
<un-toolbar :show="visible" title="这是一个非常非常长的标题，超出后会被省略显示"></un-toolbar>
```

### API

### Props

| 参数 | 说明 | 类型 | 默认值 |
| :--- | :--- | :--- | :--- |
| show | 是否显示工具条 | Boolean | true |
| title | 中间标题 | String | - |
| cancelText | 左侧按钮文字 | String | 取消 |
| confirmText | 右侧按钮文字 | String | 确认 |
| cancelColor | 左侧按钮文字颜色 | String | - |
| confirmColor | 右侧按钮文字颜色 | String | - |

### Events

| 事件名 | 说明 | 回调参数 |
| :--- | :--- | :--- |
| cancel | 点击左侧按钮时触发 | - |
| confirm | 点击右侧按钮时触发 | - |
