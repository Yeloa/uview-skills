---
title: Modal 模态框
createTime: 2025/10/31 14:37:50
permalink: /components/modal.html
---

<Simulator url="/pages/components/modal"></Simulator>

页面内的模态弹窗，常用于消息提示、二次确认，也可通过组件实例的命令式方法打开。

### 基础用法

`v-model` 控制显示，`title` 与 `content` 分别设置标题和内容：

```html
<un-modal :content="content" title="标题" v-model="show" @confirm="onConfirm"></un-modal>
```

```ts
import { ref } from 'vue'

const content = ref('模态框，常用于消息提示、消息确认、在当前页面内完成特定的交互操作')
const show = ref(false)

const onConfirm = () => {
    show.value = false
}
```

### 取消按钮与遮罩关闭

`show-cancel-button` 显示取消按钮，`close-on-click-overlay` 允许点击遮罩关闭：

```html
<un-modal
    :content="content"
    v-model="show"
    show-cancel-button
    close-on-click-overlay
    @confirm="onConfirm"
    @cancel="onCancel"
    @close="onClose"
></un-modal>
```

### 按钮样式与位置对调

`button-model="button"` 切换为实体按钮，`button-radius` 控制按钮圆角；`button-reverse` 对调取消与确认按钮位置：

```html
<un-modal
    :content="content"
    round="15"
    title="标题"
    show-cancel-button
    button-model="button"
    v-model="show"
></un-modal>

<un-modal :content="content" v-model="show" show-cancel-button button-reverse></un-modal>
```

### 异步关闭

`async-close` 为 `true` 时点击确认不立即关闭，由业务逻辑结束后手动置为 `false`：

```html
<un-modal :content="content" v-model="show" show-cancel-button async-close @confirm="onAsyncConfirm"></un-modal>
```

```ts
const onAsyncConfirm = () => {
    setTimeout(() => {
        show.value = false
    }, 2000)
}
```

### 自定义内容与按钮

默认插槽替换 `content`，`confirmButton` 插槽替换底部按钮区域：

```html
<un-modal title="利剑出鞘，一统江湖" v-model="show" close-on-click-overlay @confirm="onConfirm">
    <image style="width: 80px; height: 80px" src="https://cdn.uviewui.com/uview/common/logo.png"></image>
</un-modal>

<un-modal title="标题" v-model="show" :content="content" show-cancel-button>
    <template #confirmButton>
        <un-button text="确定" type="success" shape="circle" @click="show = false"></un-button>
    </template>
</un-modal>
```

### 命令式调用

通过 ref 调用 `showModal(options)` 打开、`hide()` 关闭；传入 `success` 可直接获取用户选择结果：

```html
<un-modal ref="modalRef" @confirm="onConfirm"></un-modal>
```

```ts
const openModal = () => {
    modalRef.value?.showModal({
        title: '标题',
        content: '内容',
        success: (res: { confirm: boolean; cancel: boolean }) => {
            console.log('success', res.confirm)
        }
    })
}

const onConfirm = () => {
    modalRef.value?.hide()
}
```

### 淡入淡出

`zoom` 默认为 `true`，设为 `false` 可取消缩放动画：

```html
<un-modal :content="content" title="标题" v-model="show" :zoom="false"></un-modal>
```

### API

### Props

| 参数 | 说明 | 类型 | 默认值 |
| :--- | :--- | :--- | :--- |
| modelValue | 是否显示，支持 `v-model` | Boolean | false |
| title | 标题 | String | '' |
| content | 内容，使用默认插槽时无效 | String | '' |
| confirmText | 确认按钮文字 | String | 确认 |
| cancelText | 取消按钮文字 | String | 取消 |
| showConfirmButton | 是否显示确认按钮 | Boolean | true |
| showCancelButton | 是否显示取消按钮 | Boolean | false |
| confirmColor | 确认按钮文字颜色 | String | '' |
| cancelColor | 取消按钮文字颜色 | String | '' |
| confirmBgColor | 确认按钮背景色，仅 `button` 模式 | String | '' |
| cancelBgColor | 取消按钮背景色，仅 `button` 模式 | String | '' |
| buttonModel | 按钮模式：text / button | String | text |
| buttonRadius | 按钮圆角 | String | '100px' |
| buttonReverse | 是否对调确认与取消按钮位置 | Boolean | false |
| zoom | 是否使用缩放动画 | Boolean | true |
| asyncClose | 是否异步关闭 | Boolean | false |
| closeable | 是否显示关闭图标 | Boolean | false |
| closeOnClickOverlay | 点击遮罩是否关闭 | Boolean | false |
| negativeTop | 向上偏移的距离 | String \| Number | 0 |
| width | 弹窗宽度 | String \| Number | '320px' |
| round | 弹窗圆角 | String | '6px' |
| duration | 动画时长，单位 ms | String \| Number | 200 |
| zIndex | 层级 | String \| Number | 101 |
| customStyle | 自定义样式 | String \| Object | '' |

### Slots

| 插槽名 | 说明 | 参数 |
| :--- | :--- | :--- |
| default | 自定义内容，替换 `content` | - |
| confirmButton | 自定义底部按钮区域 | - |

### Events

| 事件名 | 说明 | 回调参数 |
| :--- | :--- | :--- |
| update:modelValue | `v-model` 同步 | 是否显示 |
| confirm | 点击确认按钮时触发 | - |
| cancel | 点击取消按钮时触发 | - |
| close | 点击遮罩关闭时触发 | - |

### Methods

| 方法名 | 说明 | 参数 |
| :--- | :--- | :--- |
| showModal | 命令式打开，可传 `title`、`content`、`success` 等配置 | options：弹窗配置 |
| hide | 命令式关闭 | - |
