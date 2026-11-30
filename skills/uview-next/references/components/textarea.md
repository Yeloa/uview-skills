---
title: Textarea 文本域
createTime: 2025/10/31 14:37:50
permalink: /components/textarea.html
---

<Simulator url="/pages/components/textarea"></Simulator>

多行文本输入控件，支持字数统计、自动增高和多种边框样式，适用于内容编辑、意见反馈等场景。

### 基本用法

`v-model` 绑定输入内容，`placeholder` 设置内容为空时的占位文字：

```html
<un-textarea v-model="value" placeholder="请输入内容"></un-textarea>
```

```ts
import { ref } from 'vue'

const value = ref('')
```

### 字数统计

`count` 为 `true` 时在右下角显示字数，`maxlength` 控制最大输入长度（默认 140）：

```html
<un-textarea v-model="value" placeholder="请输入内容" count></un-textarea>
```

### 自动增高

`auto-height` 为 `true` 时高度随内容自动增加，此时 `height` 不再生效：

```html
<un-textarea v-model="value" placeholder="请输入内容" auto-height></un-textarea>
```

### 禁用状态

`disabled` 禁用输入，`disabled-color` 可指定禁用状态下的背景色：

```html
<un-textarea v-model="value" placeholder="文本域已被禁用" disabled count></un-textarea>
```

### 边框样式

`border` 支持 `surround`（默认）/ `none` / `bottom`，`hairline` 控制是否使用细边框：

```html
<un-textarea v-model="value" placeholder="请输入内容" border="none"></un-textarea>

<un-textarea v-model="value" placeholder="请输入内容" border="bottom"></un-textarea>
```

### 自定义样式

`background-color`、`border-color`、`round` 可自定义外观：

```html
<un-textarea
    v-model="value"
    placeholder="请输入内容"
    background-color="#f5f5f5"
    border-color="#e4e7ed"
    :round="8"
    border="none"
></un-textarea>
```

### 格式化输入

`formatter` 接收输入值并返回处理后的字符串，可用于过滤非法字符：

```html
<un-textarea v-model="value" :formatter="formatter"></un-textarea>
```

```ts
const formatter = (value: string): string => {
    return value.replace(/[^0-9]/ig, '')
}
```

### API

### Props

| 参数 | 说明 | 类型 | 默认值 |
| :--- | :--- | :--- | :--- |
| modelValue | 输入框内容，支持 `v-model` | String \| Number | '' |
| placeholder | 输入框为空时的占位文字 | String \| Number | '' |
| placeholderClass | placeholder 的样式类名 | String | un-textarea-placeholder |
| placeholderStyle | placeholder 的样式 | String \| Object | '' |
| height | 输入框高度，数值单位 px，`auto-height` 为 `true` 时不生效 | String \| Number | 70 |
| confirmType | 键盘右下角按钮文字 | String | done |
| disabled | 是否禁用 | Boolean | false |
| disabledColor | 禁用状态下的背景色 | String | '' |
| count | 是否显示字数统计 | Boolean | false |
| focus | 是否自动获取焦点 | Boolean | false |
| autoHeight | 是否自动增加高度 | Boolean | false |
| fixed | 是否在 `position: fixed` 区域中使用 | Boolean | false |
| cursorSpacing | 光标与键盘的距离 | Number | 0 |
| cursor | 指定聚焦时的光标位置 | String \| Number | '' |
| showConfirmBar | 是否显示键盘上方的完成栏 | Boolean | true |
| selectionStart | 光标起始位置，自动聚焦时有效 | Number | -1 |
| selectionEnd | 光标结束位置，自动聚焦时有效 | Number | -1 |
| adjustPosition | 键盘弹起时是否自动上推页面 | Boolean | true |
| disableDefaultPadding | 是否去掉 iOS 下的默认内边距 | Boolean | false |
| holdKeyboard | 聚焦时点击页面是否保持键盘 | Boolean | false |
| maxlength | 最大输入长度，-1 表示不限制 | String \| Number | 140 |
| border | 边框类型：surround / none / bottom | String | surround |
| hairline | 是否使用细边框 | Boolean | true |
| formatter | 输入内容的格式化函数 | Function | (value) => value |
| ignoreCompositionEvent | 是否忽略文本合成系统事件 | Boolean | true |
| backgroundColor | 背景颜色 | String | '' |
| borderColor | 边框颜色 | String | '' |
| round | 边框圆角，数值单位 px | String \| Number | '' |
| customStyle | 自定义样式 | String \| Object | '' |

### Events

| 事件名 | 说明 | 回调参数 |
| :--- | :--- | :--- |
| change | 输入内容变化时触发，返回 `formatter` 处理后的值 | value：输入内容 |
| update:modelValue | `v-model` 同步 | value：输入内容 |
| focus | 输入框聚焦时触发 | event：聚焦事件对象 |
| blur | 输入框失去焦点时触发 | event：失焦事件对象 |
| confirm | 点击键盘完成按钮时触发 | value：输入内容 |
| linechange | 输入框行数变化时触发 | event：行数变化事件对象 |
| keyboardheightchange | 键盘高度变化时触发 | event：键盘高度事件对象 |
