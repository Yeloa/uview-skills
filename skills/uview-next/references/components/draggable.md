---
title: Draggable 拖拽排序
createTime: 2026/11/30
permalink: /components/draggable.html
---

<Simulator url="/pages/components/draggable"></Simulator>

用于标签、宫格、列表等场景的拖拽排序组件，支持长按拖拽、手柄拖拽、拖入底部删除与尾部追加插槽。

### 基本用法

通过 `v-model` 绑定数据源，默认长按后即可拖拽排序，排序完成后触发 `change`：

```html
<un-draggable v-model="tagList" @change="onChange">
	<template #default="{ item, index }">
		<view class="tag-item" @click="clickItem(item, index)">
			<text>{{ item }}</text>
		</view>
	</template>
</un-draggable>
```

```ts
import { ref } from 'vue'

const tagList = ref(['标签1', '标签2', '标签3', '标签4'])

const onChange = (list: string[]) => {
	console.log('排序后的列表：', list)
}

const clickItem = (item: string, index: number) => {
	console.log(index, item)
}
```

### 网格与列表

`column` 大于 0 时按网格排布，等于 0 时按一行流式排布；设置为 1 即为单列列表：

```html
<un-draggable v-model="gridList" :column="3"></un-draggable>
<un-draggable v-model="listList" :column="1"></un-draggable>
```

### 手柄拖拽

开启 `handleMode` 并提供 `handle` 插槽后，只有拖动右侧手柄才会触发排序，不需要长按：

```html
<un-draggable v-model="handleList" :column="1" :handle-mode="true">
	<template #default="{ item, index }">
		<view class="handle-item">
			<text>{{ index + 1 }}. {{ item }}</text>
		</view>
	</template>
	<template #handle>
		<text>≡</text>
	</template>
</un-draggable>
```

### 拖入底部删除

开启 `showClose` 后，拖拽过程中会在页面底部显示删除栏，将元素拖入即可删除；删除栏文案会根据 `uni.getAppBaseInfo().appLanguage` 自动匹配简中、繁中、英文、法文与拉丁文：

```html
<un-draggable v-model="deleteList" :show-close="true">
	<template #default="{ item }">
		<view class="tag-item">
			<text>{{ item }}</text>
		</view>
	</template>
</un-draggable>
```

### 追加插槽

开启 `showAppend` 并提供 `append` 插槽后，可在非拖拽状态显示新增按钮；拖拽过程中会自动隐藏：

```html
<un-draggable v-model="tagList" :show-close="true" :show-append="true">
	<template #default="{ item }">
		<view class="tag-item">
			<text>{{ item }}</text>
		</view>
	</template>
	<template #append>
		<view class="tag-item tag-item--add" @click="addTag">
			<text>+</text>
		</view>
	</template>
</un-draggable>
```

### 事件

排序或删除完成后，组件会同时触发 `change` 和 `update:modelValue`，参数均为最新数组：

```html
<un-draggable
	v-model="list"
	@change="onChange"
	@update:model-value="onUpdateModelValue"
></un-draggable>
```

### API

#### Props

| 参数 | 说明 | 类型 | 默认值 |
| :--- | :--- | :--- | :--- |
| modelValue | 可拖拽排序的数据源，支持 `v-model` | Array | [] |
| column | 网格列数，`0` 为一行流式排布 | Number | 0 |
| showClose | 是否显示底部删除栏 | Boolean | false |
| showAppend | 是否展示 `append` 插槽 | Boolean | true |
| handleMode | 是否仅通过 `handle` 插槽触发拖拽 | Boolean | false |

#### Events

| 事件名 | 说明 | 回调参数 |
| :--- | :--- | :--- |
| change | 排序或删除完成后触发 | 最新数组 |
| update:modelValue | `v-model` 绑定值变化时触发 | 最新数组 |

#### Slots

| 插槽名 | 说明 | 参数 |
| :--- | :--- | :--- |
| default | 自定义项目内容 | item、index |
| handle | 自定义拖拽手柄，需同时开启 `handleMode` | item、index |
| append | 非拖拽状态下显示的尾部内容 | - |
