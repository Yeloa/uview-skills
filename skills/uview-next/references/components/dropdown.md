---
title: Dropdown 下拉菜单
createTime: 2025/10/31 14:37:50
permalink: /components/dropdown.html
---
      
<Simulator url="/pages/componentsB/dropdown/dropdown"></Simulator>

该组件一般用于向下展开菜单，同时可切换多个选项卡的场景。


### 基本使用

使用前说明：

- 该组件必须结合`un-dropdown`和`un-dropdown-item`一起使用，展开的内容由`un-dropdown-item`通过传递参数或者`slot`提供
- 组件的菜单栏标题由`un-dropdown-item`通过`title`参数提供
- `un-dropdown-item`带有默认的单选展示功能，通过`options`(见下方说明)配置，传入`slot`则会覆盖默认功能，通过`v-model`双向绑定`options`选中项的`value`值


```html
<template>
	<view class="">
		<un-dropdown>
			<un-dropdown-item v-model="value1" title="距离" :options="options1"></un-dropdown-item>
			<un-dropdown-item v-model="value2" title="温度" :options="options2"></un-dropdown-item>
		</un-dropdown>
	</view>
</template>

<script setup lang="ts">
  import { ref } from 'vue'
  import type { UnDropdownOption } from '@/uni_modules/uview-unix'
  
  const value1 = ref(1)
  const value2 = ref(2)
  
  const options1 = ref<UnDropdownOption[]>([
    {
      label: '默认排序',
      value: 1,
    },
    {
      label: '距离优先',
      value: 2,
    },
    {
      label: '价格优先',
      value: 3,
    }
  ])
  
  const options2 = ref<UnDropdownOption[]>([
    {
      label: '去冰',
      value: 1,
    },
    {
      label: '加冰',
      value: 2,
    },
  ])
</script>
```

### 自定义菜单（标题插槽）

当需要自定义每个菜单项在标题栏中的展示（而非下拉内容）时，可使用`un-dropdown-item`的`label`插槽。同时可配合`disabledClick`禁用默认的点击展开/收起行为，以实现自定义的交互逻辑。

```html
<template>
	<view class="">
		<un-dropdown activeColor="#f00" ref="dropdown">
			<un-dropdown-item v-model="value1" title="距离" :options="options1"></un-dropdown-item>
			<un-dropdown-item v-model="value2" :options="options2">
				<template #label="{ active }">
					<text>插槽 {{ active }}</text>
				</template>
			</un-dropdown-item>
			<un-dropdown-item disabledClick>
				<template #label>
					<text @click="handleClick">筛选</text>
				</template>
			</un-dropdown-item>
		</un-dropdown>
	</view>
</template>

<script setup lang="ts">
  import { ref } from 'vue'
  import type { UnDropdownOption } from '@/uni_modules/uview-unix'
  
  const dropdown = ref()
  const show = ref(false)
  const value1 = ref(1)
  const value2 = ref(2)
  
  const options1 = ref<UnDropdownOption[]>([
    { label: '默认排序', value: 1 },
    { label: '距离优先', value: 2 },
    { label: '价格优先', value: 3 }
  ])
  
  const options2 = ref<UnDropdownOption[]>([
    { label: '去冰', value: 1 },
    { label: '加冰', value: 2 }
  ])
  
  const handleClick = () => {
    show.value = true
    console.log('handleClick')
  }
  
  const handleClose = () => {
    show.value = false
  }
</script>
```
说明：
- `label`插槽用于自定义菜单标题区域的内容。
- `label`插槽参数包含`active`字段，表示该菜单是否处于激活状态 。
- 配合`disabledClick`可禁用默认展开逻辑，完全由业务控制点击交互 。

### 配置选项卡默认功能

如上所示，`un-dropdown-item`具有默认的单选功能，这里主要讲解其`options`和`v-model`参数：

`options`参数为一个数组，元素为对象，其中`label`为需要展示的提示文字，`value`为点击时双向绑定给`v-model`的值，`v-model`初始化时如果设置
某个`options`中的`value`，则该条目将会被默认选中：

```js
let options = [
	{
		label: '蜀道难',
		value: 1
	},
	{
		label: '难以上青天',
		value: 2
	}
]
```


### 配置选项卡自定义功能

在选项卡默认的单选功能无法满足的时候，我们可以给`un-dropdown-item`传递`slot`来自定义需要展示的内容。  

问：如果自定义内容，如何实现点击其中的按钮关闭下拉菜单？

答：在`un-dropdown`中，有一个`close()`方法，可以通过`ref`获取实例，并调用方法进行关闭即可。


```html
<template>
	<view class="">
		<un-dropdown ref="uDropdown">
			<un-dropdown-item title="属性">
				<view class="slot-content">
					<un-radio-group v-model="radiovalue1">
						<un-radio
							:customStyle="{marginRight: '8px'}"
							v-for="(item, index) in radiolist1"
							:key="index"
							:label="item.name"
							:name="item.name"
						>
						</un-radio>
					</un-radio-group>
					<un-button type="primary" shape="circle" text="确定" @click="closeDropdown"></un-button>
				</view>
			</un-dropdown-item>
		</un-dropdown>
	</view>
</template>

<script setup lang="ts">
  import { ref } from 'vue'
  
  const uDropdown = ref()
  
  type RadioItem = {
    name: string,
    disabled: boolean
  }
  
  const radiovalue1 = ref('苹果')
  const radiolist1 = ref<RadioItem[]>([
    {
      name: '苹果',
      disabled: false
    },
    {
      name: '香蕉',
      disabled: false
    },
    {
      name: '橙子',
      disabled: false
    }, 
    {
      name: '榴莲',
      disabled: false
    }
  ])
  
  const closeDropdown = () => {
    if(uDropdown.value != null) {
      uDropdown.value.close();
    }
  }
</script>
```

### 配置选项卡内容可滚动

如果我们想给自定义内容的选项中局部内容可滚动，可以通过嵌入`scroll-view`元素实现，需要注意的是`scroll-view`必须声明高度才有效，大概如下：

```html
<template>
	<view class="">
		<un-dropdown ref="uDropdown">
			<un-dropdown-item title="属性">
				<view class="slot-content" style="background-color: #FFFFFF;">
					<scroll-view scroll-y="true" style="height: 200rpx;">
						<view class="un-text-center u-content-color u-m-t-20 u-m-b-20">无言独上西楼</view>
						<view class="un-text-center u-content-color u-m-t-20 u-m-b-20">月如钩</view>
						<view class="un-text-center u-content-color u-m-t-20 u-m-b-20">寂寞梧桐深院锁清秋</view>
						<view class="un-text-center u-content-color u-m-t-20 u-m-b-20">剪不断</view>
						<view class="un-text-center u-content-color u-m-t-20 u-m-b-20">理还乱</view>
						<view class="un-text-center u-content-color u-m-t-20 u-m-b-20">是离愁</view>
						<view class="un-text-center u-content-color u-m-t-20 u-m-b-20">别是一般滋味在心头</view>
					</scroll-view>
					<un-button type="primary" @click="closeDropdown">确定</un-button>
				</view>
			</un-dropdown-item>
		</un-dropdown>
	</view>
</template>

<script setup lang="ts">
  import { ref } from 'vue'
  
  const uDropdown = ref()
  
  const closeDropdown = () => {
    if(uDropdown.value != null) {
      uDropdown.value.close();
    }
  }
</script>
```

### API

### Dropdown Props

| 参数 | 说明 | 类型 | 默认值 |
| :--- | :--- | :--- | :--- |
| activeColor | 标题和选项卡选中的颜色 | string | 主题主色 |
| inactiveColor | 标题和选项卡未选中的颜色 | string | 主题文本色 |
| disabledColor | 标题和选项卡禁用时的颜色 | string | 主题禁用色 |
| bgColor | 标题选项卡背景颜色 | string | #ffffff |
| round | 标题选项卡圆角值 | string \| number | 0 |
| closeOnClickMask | 点击遮罩是否关闭菜单 | Boolean| true |
| closeOnClickSelf | 点击当前激活项标题是否关闭菜单 | Boolean| true |
| overlay | 是否显示遮罩 | Boolean| true |
| duration | 选项卡展开和收起的过渡时间，单位ms | string \| number | 220 |
| height | 标题菜单的高度，单位任意 | string \| number | 44 |
| titleSize | 标题的字体大小，单位任意 | string \| number | 14 |
| borderRadius | 菜单展开内容下方的圆角值，单位任意 | string \| number | 10 |
| menuIcon | 标题菜单右侧的图标 | string | caret-down |
| menuIconSize | 标题菜单右侧的图标的大小，单位任意 | string \| number | 16 |


### Dropdown Events

|事件名|说明|回调参数|
|:-|:-|:-|:-|
| open | 下拉菜单被打开时触发 | (index) - 当前被打开菜单的索引 |
| close | 下拉菜单被关闭时触发 | (index) - 当前被关闭菜单的索引 |


### Dropdown-item Props

| 参数 | 说明 | 类型 | 默认值 |
| :--- | :--- | :--- | :--- |
| v-model | 双向绑定选项卡选择值 | string \| number \| array | - |
| title | 菜单项标题 | string \| number | - |
| disabledClick | 禁用默认的点击展开/收起行为 | Boolean| false |
| options | 选项数据，如果传入了默认slot，此参数无效，数据结构见上方说明 | array | [] |
| disabled | 是否禁用此选项卡 | Boolean| false |
| height | 弹窗下拉内容的高度(内容超出将会滚动)，`slot`自定义内容时无效(自行使用`scroll-view`处理)，单位任意 | string \| number | auto |



### Dropdown-item Slot

| 名称          | 说明            |
|-------------  |---------------- |
| default | 自定义选项卡内容  |
| label  | 自定义标题区域内容；插槽参数：`{ active }` 表示当前是否激活 |



### Dropdown-item Events

|事件名|说明|回调参数|
|:-|:-|:-|:-|
| change | 每个`un-dropdown`均有此回调，点击某个`options`选项时触发 | (value) - 点击项绑定的`value`属性值 |
| open  | 打开当前菜单项时触发 | - |
| opened  | 打开菜单项且动画结束后触发 | - |
| close  | 关闭当前菜单项时触发 | - |
| closed  | 关闭菜单项且动画结束后触发 | - |


### Dropdown Methods

这些为组件内部的方法，需要通过`ref`调用

| 参数          | 说明            | 
|-------------  |---------------- |
| open(index)  | 打开指定的菜单项 |
| close(index)  | 关闭打开的下拉菜单 |

### 数据类型

#### UnDropdownOption

| 字段名      | 类型      | 说明          |
| :------- | :------ | :---------- |
| label    | string  | 选项显示文本   |
| value    | string \| number  | 选项对应的值    |
