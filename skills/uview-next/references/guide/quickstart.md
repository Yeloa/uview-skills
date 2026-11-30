---
title: 快速上手
createTime: 2025/10/31 14:37:50
permalink: /guide/quickstart.html
---

<Simulator url="/"></Simulator>

### 环境要求

- **HBuilderX**：使用支持 uni-app x 的版本（建议保持最新版）。
- **项目类型**：uni-app x 项目，页面使用 `.uvue` 文件。
- **编译模式**：项目已启用 Vapor（蒸汽）编译，组件在无虚拟 DOM 的模式下运行。

### 安装组件库

uView Next 以 `uni_modules` 规范发布，二选一即可：

1. **插件市场安装**：在 HBuilderX 中打开插件市场，搜索 `uview-unix`，选择「导入到项目」；
2. **手动复制**：将 `uview-unix` 目录放到项目的 `uni_modules` 下，目录结构如下：

```
项目根目录
└─ uni_modules
   └─ uview-unix
      ├─ components
      ├─ styles
      ├─ types
      └─ utils
```

安装完成后重新运行项目，组件库会自动注册，**不需要在页面里 `import` 组件**。

### 使用组件

在任意 `.uvue` 页面中直接使用 `un-` 前缀的标签，属性统一使用 kebab-case 写法：

```html
<template>
	<view class="page">
		<un-button type="primary" text="打开操作菜单" @click="show = true"></un-button>

		<un-action-sheet
			v-model="show"
			title="请选择操作"
			:actions="actions"
			cancel-text="取消"
			@select="onSelect"
			@close="show = false"
		></un-action-sheet>
	</view>
</template>

<script setup lang="ts">
import { ref } from 'vue'

type Action = {
	name?: string
	subname?: string
	disabled?: boolean
	loading?: boolean
}

const show = ref(false)
const actions = ref<Action[]>([
	{ name: '分享', subname: '发送给好友' },
	{ name: '收藏' },
	{ name: '不可用选项', disabled: true }
])

const onSelect = (event: { index: number, item: Action }) => {
	uni.showToast({ title: `选择了第 ${event.index + 1} 项`, icon: 'none' })
	show.value = false
}
</script>

<style lang="scss">
.page {
	padding: 16px;
}
</style>
```

### 主题定制

组件的颜色、圆角、行高都来自 `styles/variable.scss` 中的变量，形如 `var(--un-xxx, $un-xxx)`。运行时换肤只需覆盖 CSS 变量：

```css
/* App.vue 或页面根节点 */
.theme-custom {
	--un-color-primary: #19be6b;
	--un-radius-base: 8px;
}
```

编译期定制则在 `variable.scss` 之前重定义 `$un-*` 同名变量（Token 均带 `!default`）。
