---
title: Tabs 标签
createTime: 2025/10/31 14:37:50
permalink: /components/tabs.html
---

<Simulator url="/pages/components/tabs"></Simulator>

标签切换组件，标签较多时可左右滚动，激活的标签会自动移动到可视区域中间。

### 基础用法

通过 `list` 传入标签数组，每项至少包含 `name`；点击标签触发 `click` 事件，回调参数为 `{ index, item }`：

```html
<un-tabs :list="list" @click="onClick"></un-tabs>
```

```ts
import { ref } from 'vue'

const list = ref([
    { name: '关注' },
    { name: '推荐' },
    { name: '电影' },
    { name: '科技' },
    { name: '音乐' }
])

const onClick = (event: { index: number; item: any }) => {
    console.log('tab click', event)
}
```

### 徽标与禁用

标签项支持 `dot` 圆点、`badge` 数字徽标，`disabled` 为 `true` 时不可点击：

```html
<un-tabs :list="list"></un-tabs>
```

```ts
const list = ref([
    { name: '关注' },
    { name: '推荐', dot: true },
    { name: '电影', badge: 6 },
    { name: '科技', disabled: true },
    { name: '音乐' }
])
```

### 禁止滚动

`scrollable` 默认为 `true`，设为 `false` 后标签平分宽度且不再滚动：

```html
<un-tabs :list="list" :scrollable="false"></un-tabs>
```

### 自定义样式

`line-width`、`line-color` 控制滑块，`active-style` / `inactive-style` 控制选中与未选中的文字样式，`item-style` 作用于每个标签项：

```html
<un-tabs
    :list="list"
    line-width="30"
    line-color="#f56c6c"
    :active-style="{ color: '#303133', fontWeight: 'bold', transform: 'scale(1.05)' }"
    :inactive-style="{ color: '#606266', transform: 'scale(1)' }"
    item-style="padding-left: 15px; padding-right: 15px; height: 34px;"
></un-tabs>
```

### 自定义插槽

`left`、`right` 插槽分别位于标签两侧，`default` 插槽用于放置内容区：

```html
<un-tabs :list="list">
    <template #right>
        <view class="slot-right">
            <un-icon name="list" size="21" bold></un-icon>
        </view>
    </template>
</un-tabs>
```

### 受控切换

传入 `value` 后由外部控制当前索引，`change` 事件返回新索引：

```html
<un-tabs :list="list" :value="current" @change="onChange"></un-tabs>
```

```ts
const current = ref(0)

const onChange = (index: number) => {
    current.value = index
}
```

### TabPane 子组件

也可用 `un-tab-pane` 子组件声明标签，插槽内容仅在对应标签激活时显示；`list` 与子组件同时存在时以 `list` 为准：

```html
<un-tabs @click="onClick">
    <un-tab-pane name="关注">关注的内容</un-tab-pane>
    <un-tab-pane name="推荐" dot>推荐的内容</un-tab-pane>
    <un-tab-pane name="电影" :badge="6">电影的内容</un-tab-pane>
    <un-tab-pane name="科技" disabled>科技的内容</un-tab-pane>
</un-tabs>
```

### API

### Props

| 参数 | 说明 | 类型 | 默认值 |
| :--- | :--- | :--- | :--- |
| value | 当前选中标签的索引，支持 `v-model:value` | Number | 0 |
| list | 标签数组，项支持 name / disabled / dot / badge / showZero / badgeType / badgeBgColor / offset | Array | [] |
| scrollable | 标签是否可滚动 | Boolean | true |
| showLine | 是否显示滑块 | Boolean | true |
| lineWidth | 滑块长度，不传时为标签宽度的一半 | String \| Number | - |
| lineHeight | 滑块高度 | String \| Number | 3 |
| lineColor | 滑块颜色，也可传入背景图 | String | - |
| lineBgSize | 滑块背景显示大小 | String | cover |
| itemStyle | 标签项样式 | String \| Object | - |
| activeStyle | 选中标签的文字样式 | String \| Object | - |
| inactiveStyle | 未选中标签的文字样式 | String \| Object | - |
| height | 标签项高度 | String \| Number | - |
| duration | 滑块移动过渡时间，单位 ms | Number | 300 |
| immediate | 滑块是否带过渡动画，`false` 时立即到位 | Boolean | true |

### Slots

| 插槽名 | 说明 |
| :--- | :--- |
| default | 标签对应的内容区 |
| left | 标签左侧区域 |
| right | 标签右侧区域 |

### Events

| 事件名 | 说明 | 回调参数 |
| :--- | :--- | :--- |
| click | 点击标签时触发 | index：索引；item：标签数据 |
| change | 切换标签时触发 | index：索引 |
| update:value | 索引变化时触发，用于 `v-model:value` | index：索引 |

### TabPane Props

| 参数 | 说明 | 类型 | 默认值 |
| :--- | :--- | :--- | :--- |
| name | 标签显示文字 | String | - |
| value | 标签值 | String \| Number | - |
| disabled | 是否禁用 | Boolean | false |
| dot | 是否显示圆点徽标 | Boolean | false |
| badge | 徽标数字 | String \| Number | - |
| showZero | 数值为 0 时是否显示徽标 | Boolean | false |
| badgeType | 徽标主题类型 | String | - |
| badgeBgColor | 徽标自定义背景色 | String | - |
| offset | 徽标偏移 | Array | [] |

### TabPane Slots

| 插槽名 | 说明 |
| :--- | :--- |
| default | 标签激活时显示的内容 |
