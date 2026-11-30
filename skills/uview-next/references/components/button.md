---
title: Button 按钮
createTime: 2025/10/31 14:37:50
permalink: /components/button.html
---

<Simulator url="/pages/components/button"></Simulator>

### 按钮类型

`type` 支持 `default` / `primary` / `success` / `error` / `warning` / `info`。

```html
<un-button type="default" text="默认按钮"></un-button>
<un-button type="primary" text="主要按钮"></un-button>
<un-button type="success" text="成功按钮"></un-button>
<un-button type="error" text="危险按钮"></un-button>
<un-button type="warning" text="警告按钮"></un-button>
<un-button type="info" text="信息按钮"></un-button>
```

### 镂空按钮

设置 `plain` 后背景透明、只保留边框，文字与边框使用主题色。

```html
<un-button type="default" text="默认按钮" plain></un-button>
<un-button type="primary" text="镂空按钮" plain></un-button>
<un-button type="success" text="镂空按钮" plain></un-button>
<un-button type="error" text="镂空按钮" plain></un-button>
```

### 细边按钮

在 `plain` 基础上加 `hairline`，边框变为 0.5px。

```html
<un-button type="primary" text="细边按钮" plain hairline></un-button>
<un-button type="info" text="细边按钮" plain hairline></un-button>
```

### 尺寸

`size` 支持 `large` / `normal` / `small` / `mini`，对应高度 50 / 40 / 30 / 22px。

```html
<un-button size="large" type="primary" text="large"></un-button>
<un-button size="normal" type="primary" text="normal"></un-button>
<un-button size="small" type="primary" text="small"></un-button>
<un-button size="mini" type="primary" text="mini"></un-button>
```

### 形状与圆角

`shape` 为 `square`（默认）或 `circle`；方形时可用 `round` 自定义圆角值。

```html
<un-button type="primary" shape="square" text="square"></un-button>
<un-button type="primary" shape="circle" text="circle"></un-button>
<un-button type="success" :round="16" text="round 16"></un-button>
```

### 加载中

`loading` 为 `true` 时显示加载动画，同时按钮不可点击。`loadingMode` 支持 `spinner`（默认）/ `circle` / `semicircle` / `custom`，`custom` 使用 `loadingIcon` 指定的图标。

```html
<un-button type="primary" loading text="加载中"></un-button>
<un-button type="success" loading loading-mode="circle" text="circle"></un-button>
<un-button type="error" loading loading-mode="semicircle" text="semicircle"></un-button>
<un-button type="warning" loading loading-mode="custom" loading-icon="refresh" text="custom"></un-button>
```

### 禁用按钮

`disabled` 为 `true` 时按钮半透明且不触发点击。

```html
<un-button type="default" disabled text="默认按钮"></un-button>
<un-button type="primary" disabled text="主要按钮"></un-button>
<un-button type="success" disabled text="成功按钮"></un-button>
```

### 块状按钮

`block` 使按钮占满一行；`flex` 使按钮在 flex 容器中平分剩余空间。

```html
<un-button type="primary" block text="主要按钮"></un-button>
<un-button type="success" block text="成功按钮"></un-button>
```

### 按钮图标

`icon` 添加图标，`iconPosition` 控制位置（`left` / `right`），`iconColor` 自定义图标颜色，`gap` 控制图标与文字间距；`iconSize` 默认随 `size` 变化。

```html
<un-button type="primary" icon="map" text="左侧图标"></un-button>
<un-button type="warning" icon="map" icon-position="right" text="右侧图标"></un-button>
<un-button type="error" plain icon="reload" icon-color="#ff4d4f" text="自定义图标色"></un-button>
```

### 自定义颜色

`color` 支持纯色与 `linear-gradient` 渐变；需要分别控制背景与边框时，使用 `backgroundColor` / `borderColor`（优先于 `color`）。

```html
<un-button color="rgb(10, 185, 156)" text="纯色按钮"></un-button>
<un-button plain color="#8a2be2" text="镂空自定义色"></un-button>
<un-button color="linear-gradient(90deg, #1677ff, #00b96b)" block text="渐变按钮"></un-button>
```

### 点击事件

`click` 会回传原生事件对象；`throttle-time` 可设置点击节流时间（毫秒），防止重复提交。

```html
<un-button type="primary" text="点击我" @click="onClick"></un-button>
<un-button type="primary" :throttle-time="1000" text="1 秒节流" @click="onThrottledClick"></un-button>
```

```ts
const onClick = () => {
    uni.showToast({ title: '按钮点击', icon: 'none' })
}

const onThrottledClick = () => {
    uni.showToast({ title: '节流点击 1s', icon: 'none' })
}
```

### Button Props

| 参数 | 说明 | 类型 | 默认值 |
| :--- | :--- | :--- | :--- |
| type | 主题类型：default / primary / success / error / warning / info | String | default |
| size | 尺寸：large / normal / small / mini | String | normal |
| shape | 形状：square / circle | String | square |
| plain | 是否镂空 | Boolean | false |
| disabled | 是否禁用 | Boolean | false |
| loading | 是否显示加载动画（加载中不可点击） | Boolean | false |
| block | 是否块级显示（占满一行） | Boolean | false |
| flex | 是否在 flex 容器中平分宽度 | Boolean | false |
| hairline | 是否细边框（0.5px） | Boolean | false |
| color | 自定义颜色，支持纯色与 `linear-gradient` | String | - |
| backgroundColor | 单独设置背景色，优先于 `color` | String | - |
| borderColor | 单独设置边框色，优先于 `color` | String | - |
| round | 圆角值，单位 px；`shape="circle"` 时为圆形 | String \| Number | - |
| text | 按钮文字 | String \| Number | - |
| textColor | 文字颜色 | String | #ffffff |
| textSize | 文字大小，单位 px | String \| Number | - |
| icon | 图标名称，见 un-icon | String | - |
| iconPosition | 图标位置：left / right | String | left |
| iconColor | 图标颜色 | String | - |
| iconSize | 图标大小，未传时随 `size` 变化 | String \| Number | - |
| gap | 图标与文字的间距，单位 px | String \| Number | - |
| loadingMode | 加载动画类型：spinner / circle / semicircle / custom | String | spinner |
| loadingSize | 加载动画大小，单位 px | String \| Number | 15 |
| loadingIcon | `loadingMode="custom"` 时使用的图标名称 | String | loading |
| hoverClass | 点击态类名，会追加到内置主题点击态之后 | String | un-button--hover |
| throttleTime | 点击节流时间，单位 ms | String \| Number | 0 |
| hoverStartTime | 按住后多久出现点击态，单位 ms | String \| Number | 0 |
| hoverStayTime | 松开后点击态保留时间，单位 ms | String \| Number | 150 |
| hoverStopPropagation | 是否阻止点击态冒泡 | Boolean | false |
| openType | 开放能力，取值同 uni-app button 的 `open-type` | String | - |
| formType | submit / reset，用于 form 组件 | String | - |
| appParameter | 打开 APP 时传递的参数，`openType="launchApp"` 时有效 | String | - |
| sessionFrom | 会话来源，`openType="contact"` 时有效 | String | - |
| sendMessageTitle | 会话内消息卡片标题 | String | - |
| sendMessagePath | 会话内消息卡片跳转路径 | String | - |
| sendMessageImg | 会话内消息卡片图片 | String | - |
| showMessageCard | 是否显示会话内消息卡片 | Boolean | false |

### Button Events

| 事件名 | 说明 | 回调参数 |
| :--- | :--- | :--- |
| click | 按钮点击（受 `disabled` / `loading` / `throttleTime` 控制） | event：原生事件对象 |
| getphonenumber | `openType="getPhoneNumber"` 时有效 | event |
| getuserinfo | 获取用户信息回调 | event |
| getuserprofile | 获取用户信息（头像昵称）回调 | event |
| error | 使用开放能力出错时触发 | event |
| opensetting | 打开授权设置页并关闭后触发 | event |
| launchapp | 打开 APP 成功时触发 | event |
| agreeprivacyauthorization | 用户同意隐私协议时触发 | event |
| chooseavatar | 选择头像时触发 | event |
| contact | 打开客服会话回调 | event |
| share | 分享回调 | event |
| getauthorize | 授权回调 | event |
| lifestyle | 关注生活号回调 | event |
