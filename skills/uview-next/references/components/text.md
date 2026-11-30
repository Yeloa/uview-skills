---
title: Text 文本
createTime: 2025/10/31 14:37:50
permalink: /components/text.html
---

<Simulator url="/pages/components/text"></Simulator>

此组件集成了文本类在项目中的常用功能，覆盖主题色、图标、行数省略、对齐与行高等常见场景。

### 基础用法

通过 `text` 属性传入文本，或者使用默认插槽：

```html
<un-text text="这是一段默认文本"></un-text>
<un-text>这是一段通过插槽传入的文本</un-text>
```

### 主题颜色

`type` 支持 `primary` / `success` / `warning` / `error` / `info`，不传时使用正文色：

```html
<un-text text="主要文本" type="primary"></un-text>
<un-text text="成功文本" type="success"></un-text>
<un-text text="警告文本" type="warning"></un-text>
<un-text text="错误文本" type="error"></un-text>
<un-text text="信息文本" type="info"></un-text>
```

### 前后图标

`prefixIcon` / `suffixIcon` 分别指定前置、后置图标（名称见 un-icon），`iconStyle` 控制图标样式：

```html
<un-text text="搜索内容" prefix-icon="search" :icon-style="iconStyle"></un-text>
<un-text text="查看更多" suffix-icon="arrow-right" :icon-style="iconStyle"></un-text>
```

```ts
const iconStyle = {
    fontSize: '16px'
}
```

### 字号与字重

`size` 设置字号（数值单位 px），`bold` 控制是否加粗：

```html
<un-text text="辅助说明文字" size="12px"></un-text>
<un-text text="正文内容" size="14px"></un-text>
<un-text text="标题文字" size="18px"></un-text>
<un-text text="加粗强调" bold></un-text>
```

### 颜色与装饰

`color` 自定义文字颜色，优先级高于 `type`；`decoration` 支持 `underline` / `line-through`：

```html
<un-text text="自定义颜色" color="#8a2be2"></un-text>
<un-text text="下划线文本" decoration="underline"></un-text>
<un-text text="删除线文本" decoration="line-through"></un-text>
```

### 对齐与布局

- `align` 控制水平对齐：`left` / `center` / `right`；
- `block` 让组件占满一行；
- `flex` 让组件在 flex 容器中占据剩余空间。

```html
<un-text text="左对齐" align="left" block></un-text>
<un-text text="居中对齐" align="center" block></un-text>
<un-text text="右对齐" align="right" block></un-text>

<view class="box-row">
    <un-text flex text="占据剩余空间" align="center"></un-text>
    <un-text text="自适应"></un-text>
</view>
```

### 行数省略

`lines` 指定最大显示行数，超出部分显示省略号，**仅支持 1~5 行**：

```html
<un-text text="这是一段用于演示单行省略效果的较长文本内容，超出容器宽度时末尾会显示省略号。" lines="1" block></un-text>
<un-text text="两行省略效果……" lines="2" block></un-text>
<un-text text="三行省略效果……" lines="3" block></un-text>
```

实现方式：

- APP 端使用原生 `max-lines` 属性；
- 非 APP 端通过 CSS 多行截断（`-webkit-line-clamp`）实现，两端表现一致。

### 行高

`lineHeight` 设置行高，改善长段落阅读体验：

```html
<un-text
    text="将行高设置为 28px 后，多行文本之间会留出更充裕的空间，用于改善长段落的阅读体验。"
    size="14px"
    line-height="28px"
    block
></un-text>
```

### 点击与显隐

`click` 事件会回传原生事件对象；`show` 控制组件是否渲染：

```html
<un-text :show="visible" type="primary" bold @click="handleTextClick">点击这段文本</un-text>
```

```ts
const visible = ref(true)

const handleTextClick = () => {
    uni.showToast({ title: '点击了 un-text', icon: 'none' })
}
```

### API

### Props

| 参数 | 说明 | 类型 | 默认值 |
| :--- | :--- | :--- | :--- |
| type | 主题颜色：primary / success / warning / error / info | String | - |
| show | 是否显示 | Boolean | true |
| block | 是否为块级元素（占满一行） | Boolean | false |
| flex | 是否占据 flex 容器的剩余空间 | Boolean | false |
| text | 显示的值 | String \| Number | - |
| bold | 是否加粗 | Boolean | false |
| lines | 最大显示行数，超出省略，支持 1~5 | String \| Number | - |
| color | 文本颜色，优先级高于 `type` | String | 正文色 |
| size | 字号，数值单位 px | String \| Number | 14px |
| decoration | 装饰：none / underline / line-through | String | none |
| margin | 外边距，数值单位 px | String \| Number | - |
| lineHeight | 行高，数值单位 px | String \| Number | - |
| align | 对齐方式：left / center / right | String | left |
| wordWrap | 换行方式：normal / break-word / anywhere | String | - |
| prefixIcon | 前置图标名称 | String | - |
| suffixIcon | 后置图标名称 | String | - |
| iconStyle | 图标自定义样式 | String \| Object | `{}` |

### Events

| 事件名 | 说明 | 回调参数 |
| :--- | :--- | :--- |
| click | 点击文本时触发 | event：原生事件对象 |

### Slots

| 插槽名 | 说明 |
| :--- | :--- |
| default | 文本内容，优先级高于 `text` 属性 |
