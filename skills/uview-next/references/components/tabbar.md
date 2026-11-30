---
title: Tabbar 底部导航栏
createTime: 2025/10/31 14:37:50
permalink: /components/tabbar.html
---

<Simulator url="/pages/components/tabbar"></Simulator>

底部导航栏组件，需搭配 `un-tabbar-item` 使用，支持徽标、自定义颜色、标签模式和悬浮胶囊样式。

### 基础用法

`v-model` 绑定当前选中项的标识，`change` 事件返回该标识：

```html
<un-tabbar v-model="value" @change="onChange">
    <un-tabbar-item text="首页" icon="home"></un-tabbar-item>
    <un-tabbar-item text="放映厅" icon="photo"></un-tabbar-item>
    <un-tabbar-item text="直播" icon="play-right"></un-tabbar-item>
    <un-tabbar-item text="我的" icon="account"></un-tabbar-item>
</un-tabbar>
```

```ts
import { ref } from 'vue'

const value = ref(0)

const onChange = (name: number | string) => {
    value.value = name as number
}
```

### 显示徽标

`dot` 显示圆点，`badge` 显示数字或传入对象自定义徽标：

```html
<un-tabbar v-model="value">
    <un-tabbar-item text="首页" icon="home" dot></un-tabbar-item>
    <un-tabbar-item text="放映厅" icon="photo" badge="3"></un-tabbar-item>
    <un-tabbar-item text="直播" icon="play-right"></un-tabbar-item>
    <un-tabbar-item text="我的" icon="account"></un-tabbar-item>
</un-tabbar>
```

### 匹配标签的名称

不传 `name` 时按索引匹配；传入 `name` 后 `v-model` 绑定名称值：

```html
<un-tabbar v-model="active">
    <un-tabbar-item text="首页" icon="home" name="home"></un-tabbar-item>
    <un-tabbar-item text="放映厅" icon="photo" name="photo"></un-tabbar-item>
    <un-tabbar-item text="直播" icon="play-right" name="play-right"></un-tabbar-item>
    <un-tabbar-item text="我的" icon="account" name="account"></un-tabbar-item>
</un-tabbar>
```

```ts
const active = ref('play-right')
```

### 自定义颜色

`active-color` 与 `inactive-color` 分别控制选中和未选中项的颜色：

```html
<un-tabbar v-model="value" active-color="#d81e06" inactive-color="#555">
    <un-tabbar-item text="首页" icon="home"></un-tabbar-item>
    <un-tabbar-item text="放映厅" icon="photo"></un-tabbar-item>
    <un-tabbar-item text="直播" icon="play-right"></un-tabbar-item>
    <un-tabbar-item text="我的" icon="account"></un-tabbar-item>
</un-tabbar>
```

### 标签模式

`mode="tag"` 将每项显示为胶囊标签，可与 `custom-style` 搭配调整间距：

```html
<un-tabbar mode="tag" v-model="value">
    <un-tabbar-item text="首页" icon="home" custom-style="margin: 2px"></un-tabbar-item>
    <un-tabbar-item text="放映厅" icon="photo" custom-style="margin: 2px"></un-tabbar-item>
    <un-tabbar-item text="直播" icon="play-right" custom-style="margin: 2px"></un-tabbar-item>
    <un-tabbar-item text="我的" icon="account" custom-style="margin: 2px"></un-tabbar-item>
</un-tabbar>
```

### 自定义插槽

`un-tabbar-item` 的默认插槽会替换图标与文字整体，`icon`、`text` 插槽分别替换图标和文本，作用域参数 `active` 表示是否选中：

```html
<un-tabbar v-model="value">
    <un-tabbar-item text="首页" icon="home"></un-tabbar-item>
    <un-tabbar-item>
        <template #default="{ active }">
            <un-icon :name="active ? 'plus-circle-fill' : 'plus-circle'" size="40" color="#333"></un-icon>
        </template>
    </un-tabbar-item>
</un-tabbar>
```

```html
<un-tabbar-item text="首页">
    <template #icon="{ active }">
        <un-icon :name="active ? 'home-fill' : 'home'" :color="active ? '#3c9cff' : '#909399'" size="24"></un-icon>
    </template>
</un-tabbar-item>
```

### 悬浮胶囊

`shape="circle"` 让导航栏变为悬浮胶囊，配合 `fit`、`bottom` 控制宽度自适应与底部距离：

```html
<un-tabbar v-model="value" shape="circle">
    <un-tabbar-item text="首页" icon="home"></un-tabbar-item>
    <un-tabbar-item text="放映厅" icon="photo"></un-tabbar-item>
    <un-tabbar-item text="直播" icon="play-right"></un-tabbar-item>
    <un-tabbar-item text="我的" icon="account"></un-tabbar-item>
</un-tabbar>
```

### API

### Props

| 参数 | 说明 | 类型 | 默认值 |
| :--- | :--- | :--- | :--- |
| modelValue | 当前匹配项的 `name` 或索引，支持 `v-model` | String \| Number | - |
| mode | 模式：normal / tag | String | normal |
| shape | 形状：normal / circle | String | normal |
| fixed | 是否固定在底部 | Boolean | true |
| placeholder | 固定定位时是否生成等高元素防止塌陷 | Boolean | true |
| safeAreaInsetBottom | 是否为底部安全区留出距离 | Boolean | true |
| bgColor | 背景颜色 | String | - |
| activeColor | 选中项颜色 | String | - |
| inactiveColor | 未选中项颜色 | String | - |
| height | 标签栏高度 | String \| Number | 50 |
| zIndex | 元素层级 | String \| Number | 1 |
| fit | 是否自适应宽度（circle 模式） | Boolean | false |
| bottom | 胶囊标签栏底部边距（circle 模式） | String \| Number | - |
| customStyle | 自定义样式 | String \| Object | - |

### Slots

| 插槽名 | 说明 |
| :--- | :--- |
| default | 放置 `un-tabbar-item` |

### Events

| 事件名 | 说明 | 回调参数 |
| :--- | :--- | :--- |
| change | 切换标签时触发 | name：选中项的标识 |
| update:modelValue | `v-model` 同步 | name：选中项的标识 |

### TabbarItem Props

| 参数 | 说明 | 类型 | 默认值 |
| :--- | :--- | :--- | :--- |
| name | 项标识，与 `un-tabbar` 的 `modelValue` 匹配 | String \| Number | - |
| text | 描述文本 | String | - |
| icon | 图标名称 | String | - |
| iconSize | 图标大小 | String \| Number | 24 |
| iconColor | 图标颜色 | String | - |
| disabled | 是否禁用 | Boolean | false |
| dot | 是否显示圆点，会覆盖 `badge` | Boolean | false |
| badge | 右上角角标，可传数字或对象（value / isDot / showZero / bgColor / type / offset / customStyle） | String \| Number \| Object | - |
| middleBottom | 中间内容的底部距离 | Number | 24 |
| middlePlaceholder | 中间内容的占位高度 | Number | 24 |
| url | 页面跳转地址 | String | - |
| linkType | 页面跳转类型 | String | switchTab |
| customStyle | 自定义样式 | String \| Object | - |

### TabbarItem Slots

| 插槽名 | 说明 | 参数 |
| :--- | :--- | :--- |
| default | 替换图标与文字整体 | active：是否选中 |
| icon | 自定义图标 | active：是否选中 |
| text | 自定义文本 | active：是否选中 |
| middle | 中间内容 | active：是否选中 |

### TabbarItem Events

| 事件名 | 说明 | 回调参数 |
| :--- | :--- | :--- |
| click | 点击该项时触发 | name：该项标识 |
