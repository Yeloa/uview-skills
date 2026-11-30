---
title: Tag 标签
createTime: 2025/10/31 14:37:50
permalink: /components/tag.html
---

<Simulator url="/pages/components/tag"></Simulator>

tag 组件一般用于标记和选择，提供多种主题、形状、尺寸与可关闭形态。

### 基础类型

`type` 支持 `default`（默认）/ `info` / `primary` / `warning` / `success` / `error`：

```html
<un-tag class="tag-item" text="默认" type="default"></un-tag>
<un-tag class="tag-item" text="信息" type="info"></un-tag>
<un-tag class="tag-item" text="主要" type="primary"></un-tag>
<un-tag class="tag-item" text="警告" type="warning"></un-tag>
<un-tag class="tag-item" text="成功" type="success"></un-tag>
<un-tag class="tag-item" text="错误" type="error"></un-tag>
```

### 标签形状

`shape` 支持 `square`（默认，小圆角）/ `circle`（胶囊）/ `mark`（左上、右下大圆角）/ `semicircle`（右侧半圆）：

```html
<un-tag class="tag-item" text="圆角" type="default" shape="square"></un-tag>
<un-tag class="tag-item" text="圆形" type="info" shape="circle"></un-tag>
<un-tag class="tag-item" text="标记" type="primary" shape="mark"></un-tag>
<un-tag class="tag-item" text="半圆" type="warning" shape="semicircle"></un-tag>
```

### 尺寸

`size` 支持 `mini`（20px）/ `small`（22px）/ `normal`（26px，默认）/ `large`（32px），文字与图标大小同步变化：

```html
<un-tag class="tag-item" text="迷你" type="default" size="mini"></un-tag>
<un-tag class="tag-item" text="小号" type="info" size="small"></un-tag>
<un-tag class="tag-item" text="常规" type="primary" size="normal"></un-tag>
<un-tag class="tag-item" text="大号" type="warning" size="large"></un-tag>
```

### 镂空标签

`plain` 背景透明、只保留边框；`hairline`（默认 `true`）控制是否为 0.5px 细边框，设为 `false` 可得到实线边框：

```html
<un-tag class="tag-item" text="主要" type="primary" plain hairline></un-tag>
<un-tag class="tag-item" text="成功" type="success" plain hairline></un-tag>
<un-tag class="tag-item" text="错误" type="error" :hairline="false"></un-tag>
```

### 镂空带背景

`plain` 搭配 `plain-fill` 时保留浅色主题背景，适合弱强调场景：

```html
<un-tag class="tag-item" text="主要" type="primary" plain plain-fill></un-tag>
<un-tag class="tag-item" text="警告" type="warning" plain plain-fill></un-tag>
<un-tag class="tag-item" text="成功" type="success" plain plain-fill></un-tag>
```

### 图标

`icon` 传入图标名称或图片地址，`icon-color` 自定义图标颜色；也可以使用 `icon` 插槽完全自定义：

```html
<un-tag class="tag-item" text="位置" icon="map" plain></un-tag>
<un-tag class="tag-item" text="标签" type="warning" icon="tags-fill"></un-tag>
<un-tag class="tag-item" text="自定义颜色" type="primary" icon="star" icon-color="#ffe58f"></un-tag>
<un-tag class="tag-item" text="图标插槽" type="success" plain>
    <template #icon>
        <view class="tag-icon">
            <un-icon name="checkmark-circle" size="13px" color="#18b566"></un-icon>
        </view>
    </template>
</un-tag>
```

### 可关闭标签

- `closable` 显示关闭按钮，点击触发 `close` 事件并回传 `name`；
- `close-inside` 为 `true` 时关闭按钮与文字同行，默认悬浮在右上角；
- `gutter` 控制悬浮关闭按钮的外移距离（默认 8px），同时给标签右侧、顶部留出空间；
- `show` 控制标签是否渲染，常用于点击关闭后隐藏自身。

```html
<un-tag
    class="tag-item"
    text="外部关闭"
    type="primary"
    :gutter="4"
    closable
    :show="close1"
    @close="close1 = false"
></un-tag>

<un-tag
    class="tag-item"
    text="内部关闭"
    type="success"
    close-inside
    :gutter="4"
    closable
    :show="close2"
    @close="close2 = false"
></un-tag>
```

```ts
const close1 = ref(true)
const close2 = ref(true)
```

### 单选标签

通过 `plain` 切换选中态，`name` 随 `click` 返回：

```html
<un-tag class="tag-item" text="选项1" type="warning" :plain="radioValue !== 0" :name="0" @click="handleRadio"></un-tag>
<un-tag class="tag-item" text="选项2" type="warning" :plain="radioValue !== 1" :name="1" @click="handleRadio"></un-tag>
<un-tag class="tag-item" text="选项3" type="warning" :plain="radioValue !== 2" :name="2" @click="handleRadio"></un-tag>
```

```ts
const radioValue = ref(0)

const handleRadio = (name: string | number) => {
    radioValue.value = Number(name)
}
```

### 多选标签

```html
<un-tag class="tag-item" text="选项1" type="success" :plain="!check1" :name="0" @click="check1 = !check1"></un-tag>
<un-tag class="tag-item" text="选项2" type="success" :plain="!check2" :name="1" @click="check2 = !check2"></un-tag>
<un-tag class="tag-item" text="选项3" type="success" :plain="!check3" :name="2" @click="check3 = !check3"></un-tag>
```

### 禁用与文字省略

`disabled` 降低透明度并阻止点击；`width` 限制文字宽度，超出显示省略号：

```html
<un-tag class="tag-item" text="禁用" type="primary" disabled></un-tag>
<un-tag class="tag-item" text="内容过长会被省略号代替" type="info" :width="120"></un-tag>
```

### API

### Props

| 参数 | 说明 | 类型 | 默认值 |
| :--- | :--- | :--- | :--- |
| text | 标签文字 | String \| Number | - |
| type | 主题类型：default / info / primary / warning / success / error | String | default |
| size | 尺寸：mini / small / normal / large | String | normal |
| shape | 形状：square / circle / mark / semicircle | String | square |
| plain | 是否镂空（背景透明） | Boolean | false |
| plainFill | 镂空时是否填充浅色背景 | Boolean | false |
| hairline | 是否细边框（0.5px） | Boolean | true |
| disabled | 是否禁用（半透明且不可点击） | Boolean | false |
| closable | 是否显示关闭按钮 | Boolean | false |
| closeInside | 关闭按钮是否内嵌在标签内 | Boolean | false |
| show | 是否显示标签 | Boolean | true |
| icon | 左侧图标名称或图片地址 | String | - |
| iconColor | 图标颜色 | String | - |
| bgColor | 背景颜色，覆盖主题背景 | String | - |
| color | 文字颜色，覆盖主题文字色 | String | - |
| borderColor | 边框颜色 | String | - |
| closeColor | 关闭按钮颜色（`closeInside` 且 `type="default"` 时生效） | String | #C6C7CB |
| gutter | 悬浮关闭按钮的外移距离，单位 px | String \| Number | 8 |
| width | 文字最大宽度，超出省略，单位 px | String \| Number | - |
| name | 标识符，会随 `click` / `close` 返回 | String \| Number | - |

### Slots

| 插槽名 | 说明 |
| :--- | :--- |
| default | 标签文字内容，优先级高于 `text` |
| icon | 自定义左侧图标 |

### Events

| 事件名 | 说明 | 回调参数 |
| :--- | :--- | :--- |
| click | 点击标签时触发（`disabled` 时不触发） | name：`name` 属性的值 |
| close | 点击关闭按钮时触发 | name：`name` 属性的值 |
