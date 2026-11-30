---
title: Radio 单选框
createTime: 2025/10/31 14:37:50
permalink: /components/radio.html
---

<Simulator url="/pages/components/radio"></Simulator>

单选框用于在一组选项中选中其中一项，通常与 `un-radio-group` 搭配使用，通过 `name` 标识每个选项。

### 基本用法

`un-radio-group` 用 `v-model` 绑定选中项的 `name`，子项 `un-radio` 通过 `name` 与 `label` 呈现：

```html
<un-radio-group v-model="value">
    <un-radio v-for="item in list" :key="item.name" :name="item.name" :label="item.name"></un-radio>
</un-radio-group>
```

```ts
import { ref } from 'vue'

const value = ref('微信支付')

const list = [
    { name: '微信支付' },
    { name: '支付宝' },
    { name: '银行卡' }
]
```

### 按钮样式

在 `un-radio-group` 上设置 `shape="button"`，选项以按钮形式展示：

```html
<un-radio-group v-model="value" shape="button">
    <un-radio v-for="item in list" :key="item.name" :name="item.name" :label="item.name"></un-radio>
</un-radio-group>
```

### 自定义颜色

`active-color` 设置选中时的颜色，作用于组内全部子项：

```html
<un-radio-group v-model="value" active-color="#19be6b">
    <un-radio v-for="item in list" :key="item.name" :name="item.name" :label="item.name"></un-radio>
</un-radio-group>
```

### 禁用状态

在 `un-radio-group` 上设置 `disabled` 会禁用全部选项：

```html
<un-radio-group v-model="value" :disabled="true">
    <un-radio v-for="item in list" :key="item.name" :name="item.name" :label="item.name"></un-radio>
</un-radio-group>
```

### 纵向排列与下划线

`placement="column"` 纵向排列，`border-bottom` 显示分隔下划线，`icon-placement="right"` 让指示器靠右：

```html
<un-radio-group v-model="value" placement="column" :border-bottom="true" icon-placement="right">
    <un-radio v-for="item in list" :key="item.name" :name="item.name" :label="item.name"></un-radio>
</un-radio-group>
```

### 自定义图标

`icon` 插槽可替换指示器，作用域参数 `checked` 表示当前是否选中：

```html
<un-radio-group v-model="value">
    <un-radio name="man" label="男">
        <template #icon="{ checked }">
            <un-icon name="man" :color="checked == true ? '' : '#ccc'" size="20"></un-icon>
        </template>
    </un-radio>
    <un-radio name="woman" label="女">
        <template #icon="{ checked }">
            <un-icon name="woman" :color="checked == true ? '' : '#ccc'" size="20"></un-icon>
        </template>
    </un-radio>
</un-radio-group>
```

### API

### Radio Props

| 参数 | 说明 | 类型 | 默认值 |
| :--- | :--- | :--- | :--- |
| name | 标识，与组内 `modelValue` 比对 | String \| Number \| Boolean | '' |
| label | 文字内容 | String \| Number | '' |
| disabled | 是否禁用 | Boolean | false |
| customStyle | 自定义样式 | String \| Object | '' |

### RadioGroup Props

| 参数 | 说明 | 类型 | 默认值 |
| :--- | :--- | :--- | :--- |
| modelValue | 选中项的 `name`，支持 `v-model` | String \| Number \| Boolean | '' |
| shape | 外观：circle / button | String | circle |
| disabled | 是否禁用全部子项 | Boolean | false |
| activeColor | 选中时的颜色 | String | '' |
| inactiveColor | 未选中时的颜色 | String | '' |
| size | 指示器尺寸，数值单位 px | String \| Number | 18 |
| placement | 布局方式：row / column | String | row |
| labelSize | 文字大小，数值单位 px | String \| Number | 0 |
| labelColor | 文字颜色 | String | '' |
| activeLabelColor | 选中时的文字颜色 | String | '' |
| labelDisabled | 是否禁止点击文字切换选中 | Boolean | false |
| borderBottom | 纵向排列时是否显示下划线 | Boolean | false |
| iconPlacement | 指示器位置：left / right | String | left |

### Radio Slots

| 插槽名 | 说明 | 参数 |
| :--- | :--- | :--- |
| default | 自定义文字内容 | checked：是否选中 |
| icon | 自定义指示器 | checked：是否选中 |

### RadioGroup Events

| 事件名 | 说明 | 回调参数 |
| :--- | :--- | :--- |
| change | 选中项变化时触发 | value：选中项的 `name` |
| update:modelValue | `v-model` 同步 | value：选中项的 `name` |
