---
title: Checkbox 复选框
createTime: 2025/10/31 14:37:50
permalink: /components/checkbox.html
---

<Simulator url="/pages/components/checkbox"></Simulator>

复选框用于多选场景，通常与 `un-checkbox-group` 搭配使用，也可以独立绑定单个选中状态。

### 基本用法

`un-checkbox-group` 通过 `v-model` 绑定选中项 `name` 组成的数组，组内的 `un-checkbox` 用 `name` 标识：

```html
<un-checkbox-group v-model="checked">
    <un-checkbox v-for="(item, index) in list" :key="index" :label="item.name" :name="item.name"></un-checkbox>
</un-checkbox-group>
```

```ts
import { ref } from 'vue'

const checked = ref<string[]>(['苹果'])

const list = [
    { name: '苹果' },
    { name: '香蕉' },
    { name: '橙子' }
]
```

### 外观样式

`shape` 支持 `square`（默认）/ `circle` / `dot` / `check` / `button`，在 `un-checkbox-group` 上设置后作用于全部子项：

```html
<un-checkbox-group v-model="checked" shape="dot">
    <un-checkbox v-for="(item, index) in list" :key="index" :label="item.name" :name="item.name"></un-checkbox>
</un-checkbox-group>

<un-checkbox-group v-model="checked" shape="check">
    <un-checkbox v-for="(item, index) in list" :key="index" :label="item.name" :name="item.name"></un-checkbox>
</un-checkbox-group>

<un-checkbox-group v-model="checked" shape="button">
    <un-checkbox v-for="(item, index) in list" :key="index" :label="item.name" :name="item.name"></un-checkbox>
</un-checkbox-group>
```

### 自定义颜色

`active-color` 设置选中时的颜色，子项单独设置 `activeColor` 时会覆盖该值：

```html
<un-checkbox-group v-model="checked" active-color="#19be6b">
    <un-checkbox v-for="(item, index) in list" :key="index" :label="item.name" :name="item.name"></un-checkbox>
</un-checkbox-group>
```

### 自定义图标

`icon` 插槽可替换勾选图标，`default` 插槽可替换文字内容，两者的作用域参数均为 `checked`：

```html
<un-checkbox-group v-model="checked">
    <un-checkbox label="男" name="man">
        <template #icon="{ checked }">
            <un-icon name="man" :color="checked == true ? '' : '#ccc'" size="20"></un-icon>
        </template>
    </un-checkbox>
    <un-checkbox label="女" name="woman">
        <template #icon="{ checked }">
            <un-icon name="woman" :color="checked == true ? '' : '#ccc'" size="20"></un-icon>
        </template>
    </un-checkbox>
</un-checkbox-group>
```

### 独立使用

不放在组内时，通过 `v-model:checked` 绑定布尔值：

```html
<un-checkbox v-model:checked="single">
    <view>
        <text>我已经阅读并同意</text>
        <text>《用户协议》</text>
        <text>和</text>
        <text>《隐私政策》</text>
    </view>
</un-checkbox>
```

```ts
const single = ref(true)
```

### 中间状态

`indeterminate` 为 `true` 时显示中间状态，仅控制样式，不改变选中值：

```html
<un-checkbox :indeterminate="isIndeterminate" v-model:checked="single" label="全选"></un-checkbox>
```

```ts
const isIndeterminate = ref(true)
```

### 禁用状态

在 `un-checkbox-group` 上设置 `disabled` 会禁用全部子项：

```html
<un-checkbox-group v-model="checked" :disabled="disabled">
    <un-checkbox v-for="(item, index) in list" :key="index" :label="item.name" :name="item.name"></un-checkbox>
</un-checkbox-group>
```

```ts
const disabled = ref(true)
```

### 排列方式

`placement` 为 `row`（默认）或 `column`；纵向排列时可开启 `border-bottom` 显示下划线，`icon-placement="right"` 让图标靠右：

```html
<un-checkbox-group v-model="checked" placement="column" :border-bottom="true" icon-placement="right">
    <un-checkbox v-for="(item, index) in list" :key="index" :name="item.name">
        <view>
            <text>{{ item.name }}</text>
            <text>{{ item.desc }}</text>
        </view>
    </un-checkbox>
</un-checkbox-group>
```

### API

### Checkbox Props

| 参数 | 说明 | 类型 | 默认值 |
| :--- | :--- | :--- | :--- |
| name | 标识，与组内 `modelValue` 数组中的值比对 | String \| Number \| Boolean | '' |
| shape | 形状：square / circle / dot / check / button | String | square |
| checked | 是否选中，独立使用时配合 `v-model:checked` | Boolean | false |
| indeterminate | 是否显示中间状态（仅控制样式） | Boolean | false |
| disabled | 是否禁用 | Boolean | false |
| labelDisabled | 是否禁止点击文字切换选中 | Boolean | false |
| activeColor | 选中时的颜色，会覆盖组件的值 | String | '' |
| inactiveColor | 未选中时的颜色 | String | '' |
| icon | 自定义图标名称 | String | '' |
| iconSize | 图标大小，数值单位 px | String \| Number | 0 |
| iconColor | 图标颜色 | String | '' |
| iconPlacement | 图标位置：left / right | String | left |
| label | 文字内容 | String \| Number | '' |
| labelSize | 文字大小，数值单位 px | String \| Number | 0 |
| labelColor | 文字颜色 | String | '' |
| activeLabelColor | 选中时的文字颜色 | String | '' |
| size | 整体尺寸，数值单位 px | String \| Number | 20 |
| customStyle | 自定义样式 | String \| Object | '' |

### CheckboxGroup Props

| 参数 | 说明 | 类型 | 默认值 |
| :--- | :--- | :--- | :--- |
| modelValue | 选中项的 `name` 数组，支持 `v-model` | Array | [] |
| shape | 形状：square / circle / dot / check / button | String | square |
| disabled | 是否禁用全部子项 | Boolean | false |
| activeColor | 选中时的颜色 | String | '' |
| inactiveColor | 未选中时的颜色 | String | '' |
| name | 标识符 | String | '' |
| size | 整体尺寸，数值单位 px | String \| Number | 20 |
| placement | 布局方式：row / column | String | row |
| label | 文本 | String | '' |
| labelColor | 文本颜色 | String | '' |
| labelSize | 文本大小，数值单位 px | String \| Number | '' |
| labelDisabled | 是否禁止点击文字切换选中 | Boolean | false |
| iconColor | 图标颜色 | String | '' |
| iconSize | 图标大小，数值单位 px | String \| Number | '' |
| iconPlacement | 图标位置：left / right | String | left |
| borderBottom | 纵向排列时是否显示下划线 | Boolean | false |
| activeLabelColor | 选中时的文字颜色 | String | '' |
| plain | 是否镂空 | Boolean | true |

### Checkbox Slots

| 插槽名 | 说明 | 参数 |
| :--- | :--- | :--- |
| default | 自定义文字内容 | checked：是否选中 |
| icon | 自定义勾选图标 | checked：是否选中 |

### Checkbox Events

| 事件名 | 说明 | 回调参数 |
| :--- | :--- | :--- |
| change | 状态变化时触发 | 独立使用时为 checked：是否选中；组内使用时为 values：选中项数组 |
| update:checked | 独立使用时 `v-model:checked` 同步 | checked：是否选中 |

### CheckboxGroup Events

| 事件名 | 说明 | 回调参数 |
| :--- | :--- | :--- |
| change | 任一子项状态变化时触发 | values：选中项 `name` 数组 |
| update:modelValue | `v-model` 同步 | values：选中项 `name` 数组 |
