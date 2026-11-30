---
title: Cascader 级联选择器
createTime: 2025/10/31 14:37:50
permalink: /components/cascader.html
---

<Simulator url="/pages/components/cascader"></Simulator>

用于多级数据的选择，常见的省市区、商品分类等场景，以标签页形式逐级切换。

### 基础用法

`options` 传入树形数据，`v-model` 绑定选中值数组，`show` 控制弹窗显示。

```html
<un-cascader
    v-model="value"
    :show="show"
    :options="options"
    @close="show = false"
    @confirm="onConfirm"
    @select="onSelect"
></un-cascader>
```

```ts
import { ref } from 'vue'

const options = ref([
    {
        text: '数码电器',
        value: 'digital',
        children: [
            {
                text: '手机',
                value: 'phone',
                children: [
                    { text: 'iPhone', value: 'iphone' },
                    { text: 'Android', value: 'android' }
                ]
            }
        ]
    }
])

const value = ref<string[]>([])
const show = ref(false)

const onConfirm = (event: any) => {
    console.log('选中路径：', event.text.join(' / '))
}

const onSelect = (event: any) => {
    console.log('当前项：', event.text, event.index)
}
```

### 使用触发器打开

传入默认插槽后，插槽内容即为触发器，点击即可打开选择器。

```html
<un-cascader v-model="value" :options="options" @confirm="onConfirm">
    <view style="display: flex; flex-direction: row; align-items: center; justify-content: space-between;">
        <text>请选择地区</text>
        <un-icon name="arrow-right" size="14" color="#c6c7cb"></un-icon>
    </view>
</un-cascader>
```

### 预置选中值

`v-model` 传入已选路径的值数组，组件会自动定位到对应层级。

```html
<un-cascader
    v-model="areaValue"
    :show="show"
    :options="areaOptions"
    title="请选择地区"
    @close="show = false"
    @confirm="onConfirm"
></un-cascader>
```

```ts
const areaValue = ref<string[]>(['110000', '110100', '110105'])
```

### 异步加载数据

`options` 可在弹窗打开后再赋值，数据变化时组件会自动重新初始化层级。

```html
<un-cascader
    v-model="value"
    :show="show"
    :options="options"
    title="异步地区"
    @close="show = false"
    @confirm="onConfirm"
></un-cascader>
```

```ts
const options = ref<any[]>([])

const openAsync = () => {
    show.value = true
    options.value = []
    setTimeout(() => {
        options.value = [
            {
                text: '北京市',
                value: '110000',
                children: [
                    {
                        text: '北京市',
                        value: '110100',
                        children: [
                            { text: '东城区', value: '110101' },
                            { text: '朝阳区', value: '110105' }
                        ]
                    }
                ]
            }
        ]
    }, 800)
}
```

### 自定义样式

`round`、`item-height`、`title` 调整弹窗外观，`active-color`、`active-bg-color`、`active-bold`、`icon-color` 调整选中项样式。

```html
<un-cascader
    v-model="value"
    :options="options"
    :round="4"
    :item-height="38"
    title="自定义主题"
    active-color="#ff6b6b"
    active-bg-color="#fff1f0"
    :active-bold="true"
    icon-color="#ff6b6b"
    @confirm="onConfirm"
>
    <view>
        <text>点击选择地区</text>
    </view>
</un-cascader>
```

### 选择事件

`select` 在选择每一项时触发，返回当前项的文本、值、层级与已选路径；选到最后一级时还会触发 `confirm`。

```html
<un-cascader
    v-model="value"
    :show="show"
    :options="options"
    @close="show = false"
    @confirm="onConfirm"
    @select="onSelect"
></un-cascader>
```

```ts
const onSelect = (event: any) => {
    console.log('文本：', event.text)
    console.log('值：', event.value)
    console.log('层级：', event.index)
    console.log('路径：', event.items)
}
```

### API

### Props

| 参数 | 说明 | 类型 | 默认值 |
| :--- | :--- | :--- | :--- |
| show | 是否显示级联选择器 | Boolean | false |
| title | 选择器标题 | String | 请选择 |
| height | 弹窗高度 | String \| Number | 500px |
| titleStyle | 标题样式 | String \| Object | - |
| options | 选项数据 | Array | [] |
| modelValue | 当前选中值 | Array | [] |
| value | 当前选中值，兼容旧写法 | Array | [] |
| placeholder | 未选择时的占位文字 | String | 请选择 |
| closeable | 是否显示关闭按钮 | Boolean | true |
| closeOnClickOverlay | 是否点击遮罩关闭 | Boolean | true |
| bgColor | 背景色 | String | - |
| activeColor | 选中项主题色 | String | - |
| activeBgColor | 选中项背景色 | String | - |
| activeBold | 选中项文字是否加粗 | Boolean | false |
| iconColor | 选中项图标颜色 | String | - |
| color | 文本颜色 | String | - |
| fontSize | 选项字体大小 | String | - |
| round | 弹窗圆角 | String \| Number | 10 |
| zIndex | 弹窗层级 | String \| Number | 100 |
| safeAreaInsetBottom | 是否开启底部安全区适配 | Boolean | true |
| itemHeight | 选项高度 | String \| Number | 40 |

### Slots

| 插槽名 | 说明 |
| :--- | :--- |
| default | 自定义触发器 |

### Events

| 事件名 | 说明 | 回调参数 |
| :--- | :--- | :--- |
| confirm | 选择到最后一级时触发 | event：`{ value, text, items }` |
| change | 选择某一项时触发 | event：`{ text, value, index, items }` |
| select | 选择某一项时触发，与 `change` 参数相同 | event：`{ text, value, index, items }` |
| close | 选择器关闭时触发 | - |
| update:modelValue | `v-model` 同步 | 选中值数组 |
