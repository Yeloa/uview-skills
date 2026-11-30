---
title: Pagination 分页
createTime: 2025/10/31 14:37:50
permalink: /components/pagination.html
---

<Simulator url="/pages/components/pagination"></Simulator>

该组件用于分隔长列表，通过页码切换分批查看数据，支持简写模式、省略号折叠、自定义样式与插槽。

### 基础用法

`v-model` 绑定当前页码，`total` 为总记录数，`page-size` 为每页条数；页码变化时触发 `change`：

```html
<un-pagination v-model="page" :total="100" :page-size="10" @change="onPageChange"></un-pagination>
```

```ts
import { ref } from 'vue'

const page = ref(1)

const onPageChange = (page: number) => {
    console.log('当前页码：', page)
}
```

### 简写模式

`simple` 为 `true` 时只显示「当前页 / 总页数」，不展示页码按钮：

```html
<un-pagination v-model="page" simple :total="60" :page-size="10"></un-pagination>
```

### 省略号折叠

页数较多时用 `pager-count` 控制中间展示的页码数量，`force-ellipses` 为 `true` 时首尾用省略号折叠：

```html
<un-pagination
    v-model="page"
    :total="200"
    :page-size="10"
    :pager-count="5"
    :force-ellipses="true"
></un-pagination>
```

### 自定义样式

`bg-color`、`color` 设置普通页码样式，`active-bg-color`、`active-color` 设置当前页样式，`border-color`、`round`、`font-size`、`item-width`、`item-height` 控制边框与尺寸：

```html
<un-pagination
    v-model="page"
    :total="50"
    :page-size="10"
    bg-color="#f0f5ff"
    color="#1677ff"
    active-bg-color="#1677ff"
    active-color="#ffffff"
    border-color="#d4e7ff"
    :round="8"
    :font-size="13"
    :item-width="34"
    :item-height="34"
></un-pagination>
```

### 禁用状态

`disabled` 为 `true` 时不可点击，整体半透明：

```html
<un-pagination v-model="page" disabled :total="30" :page-size="10"></un-pagination>
```

### 隐藏上下页与受控切换

`show-prev-button`、`show-next-button` 为 `false` 时可隐藏上下页按钮，配合 `v-model` 自行控制页码：

```html
<un-pagination
    v-model="page"
    :total="50"
    :page-size="10"
    :show-prev-button="false"
    :show-next-button="false"
></un-pagination>
```

```ts
import { computed, ref } from 'vue'

const page = ref(1)
const totalPage = 5

const canPrev = computed((): boolean => page.value > 1)
const canNext = computed((): boolean => page.value < totalPage)

const stepPage = (step: number) => {
    page.value = Math.max(1, Math.min(page.value + step, totalPage))
}
```

### 自定义内容

`prev`、`page`、`next` 插槽可替换按钮内容，`prev` 与 `next` 提供 `disabled`，`page` 提供 `label` 与 `active`：

```html
<un-pagination v-model="page" :total="40" :page-size="10">
    <template #prev="{ disabled }">
        <text>‹ 上页</text>
    </template>
    <template #page="{ label, active }">
        <text>{{ label }}</text>
    </template>
    <template #next="{ disabled }">
        <text>下页 ›</text>
    </template>
</un-pagination>
```

### API

### Props

| 参数 | 说明 | 类型 | 默认值 |
| :--- | :--- | :--- | :--- |
| modelValue | 当前页码，支持 `v-model` | Number | 1 |
| total | 总记录数 | Number | 0 |
| pageSize | 每页显示的记录数 | Number | 3 |
| pagerCount | 显示的页码按钮数量 | Number | 3 |
| disabled | 是否禁用分页 | Boolean | false |
| forceEllipses | 是否显示省略号 | Boolean | false |
| simple | 是否为简写模式 | Boolean | false |
| showPrevButton | 是否展示上一页按钮 | Boolean | true |
| showNextButton | 是否展示下一页按钮 | Boolean | true |
| prevText | 上一页按钮文字 | String | 上一页 |
| nextText | 下一页按钮文字 | String | 下一页 |
| bgColor | 页码背景色 | String | - |
| color | 页码文字颜色 | String | - |
| activeBgColor | 当前页背景色 | String | - |
| activeColor | 当前页文字颜色 | String | - |
| fontSize | 页码字号 | String \| Number | - |
| round | 页码圆角 | String \| Number | - |
| borderColor | 页码边框颜色 | String | - |
| itemWidth | 每项宽度，数值单位 px | String \| Number | 36 |
| itemHeight | 每项高度，数值单位 px | String \| Number | 36 |

### Slots

| 插槽名 | 说明 | 参数 |
| :--- | :--- | :--- |
| prev | 自定义上一页按钮内容 | disabled：是否禁用 |
| page | 自定义页码按钮内容 | label：页码标签；active：是否当前页 |
| next | 自定义下一页按钮内容 | disabled：是否禁用 |

### Events

| 事件名 | 说明 | 回调参数 |
| :--- | :--- | :--- |
| change | 页码变化时触发 | page：新页码 |
| update:modelValue | `v-model` 同步 | 新页码 |
