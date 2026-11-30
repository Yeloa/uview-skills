---
title: Avatar 头像
createTime: 2025/10/31 14:37:50
permalink: /components/avatar.html
---

<Simulator url="/pages/components/avatar"></Simulator>

用于展示用户头像，支持图片、文字、图标三种形态，并可通过头像组排列多个头像。

### 基本用法

`src` 指定头像图片地址；传入 `text` 时优先展示文字，`icon` 存在时优先级最高。

```html
<un-avatar :src="src"></un-avatar>
<un-avatar text="无头像"></un-avatar>
```

```ts
import { ref } from 'vue'

const src = ref('https://cdn.uviewui.com/uview/album/1.jpg')
```

### 头像形状与尺寸

- `shape` 支持 `circle`（默认）与 `square`；
- `size` 控制头像的宽高，数值单位 px。

```html
<un-avatar :src="src" shape="square" :size="50"></un-avatar>
<un-avatar :src="src" :size="30"></un-avatar>
```

### 图标头像

`icon` 展示内置图标，`font-size` 控制文字与图标的大小。

```html
<un-avatar icon="red-packet-fill" :font-size="22"></un-avatar>
<un-avatar icon="star-fill" :font-size="22"></un-avatar>
```

### 文字头像与随机背景色

`random-bg-color` 为 `true` 时从内置色板中随机取背景色；再传入 `color-index` 可固定使用第几个颜色（0~19）。

```html
<un-avatar text="U" :font-size="20" :random-bg-color="true" :color-index="0"></un-avatar>
<un-avatar text="邓" :font-size="18" :random-bg-color="true"></un-avatar>
```

### 加载失败默认头像

未传 `src` 或图片加载失败时展示 `default-url`，未设置则使用组件内置的默认头像。

```html
<un-avatar :src="src" :default-url="defaultUrl"></un-avatar>
```

```ts
const defaultUrl = ref('https://cdn.uviewui.com/uview/album/2.jpg')
```

### 点击事件

点击头像触发 `click`，回调参数为 `name` 属性值。

```html
<un-avatar :src="src" name="user-1" @click="onClick"></un-avatar>
```

```ts
const onClick = (name: string) => {
    uni.showToast({
        title: `点击了头像 ${name}`,
        icon: 'none'
    })
}
```

### 头像组

`un-avatar-group` 统一组内头像尺寸并自动重叠：

- `size` 统一设置组内头像尺寸，`gap` 为相邻头像的遮挡比例；
- `max-count` 限制展示数量，超出时最后一个头像显示 `+N`；
- `extra-value` 自定义更多文案，`extra-style` 设置该文案样式。

```html
<un-avatar-group :size="35">
    <un-avatar src="https://cdn.uviewui.com/uview/album/1.jpg"></un-avatar>
    <un-avatar src="https://cdn.uviewui.com/uview/album/2.jpg"></un-avatar>
    <un-avatar src="https://cdn.uviewui.com/uview/album/3.jpg"></un-avatar>
</un-avatar-group>

<un-avatar-group :max-count="3" :gap="0.3" extra-value="更多" :extra-style="{ fontSize: '12px' }">
    <un-avatar src="https://cdn.uviewui.com/uview/album/1.jpg"></un-avatar>
    <un-avatar src="https://cdn.uviewui.com/uview/album/2.jpg"></un-avatar>
    <un-avatar src="https://cdn.uviewui.com/uview/album/3.jpg"></un-avatar>
    <un-avatar src="https://cdn.uviewui.com/uview/album/4.jpg"></un-avatar>
    <un-avatar src="https://cdn.uviewui.com/uview/album/7.jpg"></un-avatar>
</un-avatar-group>
```

### API

### Props

| 参数 | 说明 | 类型 | 默认值 |
| :--- | :--- | :--- | :--- |
| src | 头像图片地址 | String | - |
| text | 文字头像内容，优先级高于 `src` | String | - |
| icon | 内置图标名称，优先级高于 `text` 与 `src` | String | - |
| shape | 头像形状：circle / square | String | circle |
| size | 头像尺寸，数值单位 px | String \| Number | 40 |
| mode | 图片裁剪模式，与 `image` 组件的 `mode` 一致 | String | scaleToFill |
| bgColor | 背景颜色 | String | - |
| color | 文字与图标颜色 | String | - |
| fontSize | 文字与图标大小 | String \| Number | 18 |
| randomBgColor | 是否使用随机背景色 | Boolean | false |
| defaultUrl | 图片加载失败时的默认头像 | String | - |
| colorIndex | 随机背景色索引，取值 0~19 | String \| Number | - |
| name | 组件标识符，点击时回传 | String | - |

### Slots

| 插槽名 | 说明 | 参数 |
| :--- | :--- | :--- |
| default | 自定义头像内容，覆盖默认的图标、文字与图片 | - |

### Events

| 事件名 | 说明 | 回调参数 |
| :--- | :--- | :--- |
| click | 点击头像时触发 | name：组件标识符 |

### AvatarGroup Props

| 参数 | 说明 | 类型 | 默认值 |
| :--- | :--- | :--- | :--- |
| maxCount | 最多展示的头像数量 | String \| Number | 5 |
| showMore | 超出 `maxCount` 时是否显示更多提示 | Boolean | true |
| gap | 头像之间的遮挡比例，0.4 表示遮挡 40% | String \| Number | 0.5 |
| size | 统一设置组内头像尺寸 | String \| Number | - |
| extraValue | 更多提示的文案，设置后优先于内部计算的 `+N` | String \| Number | - |
| extraStyle | 更多提示的样式 | String \| Object | - |
