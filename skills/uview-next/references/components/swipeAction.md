---
title: SwipeAction 滑动单元格
createTime: 2025/10/31 14:37:50
permalink: /components/swipeAction.html
---

<Simulator url="/pages/components/swipe-action"></Simulator>

左滑或右滑单元格唤出操作菜单，常用于删除、编辑等操作；`un-swipe-action-item` 需放在 `un-swipe-action` 内使用。

### 左侧滑动

`right` 插槽放置右滑后展示的操作按钮，最常见的左滑删除场景：

```html
<un-swipe-action ref="swipeActionRef">
    <un-swipe-action-item v-for="(item, index) in list" :key="index">
        <un-cell :title="item.text"></un-cell>
        <template #right>
            <view class="actions">
                <view class="action-button action-button--edit">
                    <text class="action-button__text" @click="handleEdit(item)">编辑</text>
                </view>
                <view class="action-button action-button--delete">
                    <text class="action-button__text" @click="handleDelete(item, index)">删除</text>
                </view>
            </view>
        </template>
    </un-swipe-action-item>
</un-swipe-action>
```

```ts
import { ref } from 'vue'

const swipeActionRef = ref<any>(null)
const list = ref([
    { text: '左侧滑动1' },
    { text: '左侧滑动2' },
    { text: '左侧滑动3' }
])

const handleEdit = (item: any) => {
    swipeActionRef.value?.close()
    uni.showToast({ title: `编辑 ${item.text}`, icon: 'none' })
}

const handleDelete = (item: any, index: number) => {
    swipeActionRef.value?.close(index)
    list.value.splice(index, 1)
    uni.showToast({ title: `删除 ${item.text}`, icon: 'none' })
}
```

### 右侧滑动

`left` 插槽放置左滑后展示的操作按钮：

```html
<un-swipe-action>
    <un-swipe-action-item v-for="(item, index) in list" :key="index">
        <un-cell :title="item.text"></un-cell>
        <template #left>
            <view class="action-button action-button--edit">
                <text class="action-button__text" @click="handleEdit(item)">编辑</text>
            </view>
            <view class="action-button action-button--delete">
                <text class="action-button__text" @click="handleDelete(item, index)">删除</text>
            </view>
        </template>
    </un-swipe-action-item>
</un-swipe-action>
```

### 左右两侧都可滑动

同时提供 `left` 和 `right` 插槽即可双向滑动：

```html
<un-swipe-action>
    <un-swipe-action-item v-for="(item, index) in list" :key="index">
        <un-cell :title="item.text"></un-cell>
        <template #left>
            <view class="action-button action-button--favorite">
                <text class="action-button__text" @click="handleFavorite(item)">收藏</text>
            </view>
        </template>
        <template #right>
            <view class="action-button action-button--edit">
                <text class="action-button__text" @click="handleEdit(item)">编辑</text>
            </view>
            <view class="action-button action-button--delete">
                <text class="action-button__text" @click="handleDelete(item, index)">删除</text>
            </view>
        </template>
    </un-swipe-action-item>
</un-swipe-action>
```

```ts
const handleFavorite = (item: any) => {
    swipeActionRef.value?.close()
    uni.showToast({ title: `收藏 ${item.text}`, icon: 'none' })
}
```

### 通过方法控制

通过 ref 调用父组件的 `open(direction, index)` 与 `close(index)` 控制指定单元格，省略 `index` 时作用于全部：

```html
<un-swipe-action ref="swipeActionRef">
    <un-swipe-action-item v-for="(item, index) in list" :key="index">
        <un-cell :title="item.text"></un-cell>
    </un-swipe-action-item>
</un-swipe-action>

<view class="controls">
    <un-button text="打开第2个" type="primary" size="small" @click="handleOpen(1)"></un-button>
    <un-button text="关闭第2个" type="primary" size="small" @click="handleClose(1)"></un-button>
    <un-button text="关闭全部" type="primary" size="small" @click="handleClose()"></un-button>
</view>
```

```ts
import { ref } from 'vue'

const swipeActionRef = ref<any>(null)

const handleOpen = (index: number) => {
    swipeActionRef.value?.open('right', index)
}

const handleClose = (index: number | null = null) => {
    swipeActionRef.value?.close(index)
}
```

### API

### SwipeAction Props

| 参数 | 说明 | 类型 | 默认值 |
| :--- | :--- | :--- | :--- |
| autoClose | 滑动时是否自动关闭其他单元格 | Boolean | true |
| disabled | 是否禁用整个滑动组件 | Boolean | false |
| threshold | 滑动距离阈值，超过按钮宽度的比例 | Number | 0.3 |

### SwipeAction Methods

| 方法名 | 说明 | 参数 |
| :--- | :--- | :--- |
| open | 打开指定索引的滑动菜单 | direction：left / right；index：索引，可省略 |
| close | 关闭指定索引的滑动菜单 | index：索引，省略时关闭全部 |

### SwipeAction Slots

| 插槽名 | 说明 |
| :--- | :--- |
| default | 滑动单元格列表 |

### SwipeActionItem Props

| 参数 | 说明 | 类型 | 默认值 |
| :--- | :--- | :--- | :--- |
| disabled | 是否禁用当前单元格 | Boolean | false |
| autoClose | 滑动时是否自动关闭其他单元格 | Boolean | true |
| closeOnClick | 点击操作按钮后是否关闭当前单元格 | Boolean | true |
| threshold | 滑动距离阈值，超过按钮宽度的比例 | Number | 0.3 |

### SwipeActionItem Slots

| 插槽名 | 说明 |
| :--- | :--- |
| default | 单元格内容 |
| left | 左滑后展示的操作按钮 |
| right | 右滑后展示的操作按钮 |

### SwipeActionItem Events

| 事件名 | 说明 | 回调参数 |
| :--- | :--- | :--- |
| change | 展开或关闭时触发 | isOpen：是否展开；direction：left / right / null |
