---
title: Cell 单元格
createTime: 2025/10/31 14:37:50
permalink: /components/cell.html
---

<Simulator url="/pages/components/cell"></Simulator>

cell 单元格一般用于一组列表的场景，比如个人中心页、设置页等，通常搭配 `un-cell-group` 使用。

### 基础用法

`title` 为左侧标题，`value` 为右侧内容，`label` 为标题下方的描述，`clickable` 开启点击反馈。

```html
<un-cell-group>
    <un-cell title="账户余额" value="¥ 128.50" clickable @click="onClick"></un-cell>
    <un-cell title="优惠券" value="3 张可用" label="满 100 减 20，满 200 减 50"></un-cell>
</un-cell-group>
```

```ts
const onClick = (): void => {
    uni.showToast({ title: '点击了单元格', icon: 'none' })
}
```

### 自定义图标 / 图片

`icon` 传入图标名称或图片地址（含 `/` 时按图片处理）：

```html
<un-cell-group>
    <un-cell title="收货地址" icon="map-fill"></un-cell>
    <un-cell title="积分商城" icon="https://cdn.uviewui.com/uview/example/tag.png"></un-cell>
</un-cell-group>
```

### 大号单元格

`size="large"` 会加大标题、描述、内容与图标的字号：

```html
<un-cell-group>
    <un-cell size="large" title="会员中心" value="黄金会员" isLink></un-cell>
    <un-cell size="large" title="实名认证" value="已认证" label="认证后可享受更多会员权益"></un-cell>
</un-cell-group>
```

### 右箭头方向

`isLink` 显示右侧箭头并开启点击反馈；`arrow-direction` 控制箭头方向：`left` / `up` / `down`（默认向右）。`required` 显示红色必填星号。

```html
<un-cell-group>
    <un-cell required title="收货人姓名" value="张三" isLink></un-cell>
    <un-cell title="订单详情" value="已收起" arrow-direction="up" isLink></un-cell>
    <un-cell title="订单详情" value="已展开" arrow-direction="down" isLink></un-cell>
</un-cell-group>
```

### 页面跳转

设置 `url` 后点击单元格会跳转，`link-type` 支持 `navigateTo` / `redirectTo` / `reLaunch` / `switchTab`：

```html
<un-cell-group>
    <un-cell title="打开徽标示例" value="un-badge" isLink url="/pages/components/badge"></un-cell>
    <un-cell title="打开提示示例" value="un-alert" isLink url="/pages/components/alert"></un-cell>
</un-cell-group>
```

### 内容垂直居中

`center` 让右侧内容（如多行 `value`）相对左侧标题垂直居中：

```html
<un-cell-group>
    <un-cell title="配送方式" value="顺丰包邮" label="预计 3 天内送达，偏远地区可能延迟" center></un-cell>
</un-cell-group>
```

### 自定义插槽

- `title`：自定义标题区域；
- `value`：自定义右侧内容；
- `icon`：自定义左侧图标；
- `label`：自定义描述内容；
- `right-icon`：自定义右侧图标（`isLink` 或传入该插槽时渲染）。

```html
<un-cell-group>
    <un-cell value="2 件待付款">
        <template #title>
            <view class="slot-title">
                <text class="slot-title-text">待付款订单</text>
                <text class="slot-tag">新</text>
            </view>
        </template>
    </un-cell>
    <un-cell title="未读消息" isLink>
        <template #value>
            <text class="slot-value">99+</text>
        </template>
    </un-cell>
</un-cell-group>
```

### 禁用与点击反馈

`disabled` 会降低透明度并阻止点击；`clickable` 开启按下时的灰色背景（`un-cell--clickable`）。

```html
<un-cell-group>
    <un-cell title="已注销的账号" value="不可用" disabled isLink></un-cell>
    <un-cell title="有按下反馈的单元格" value="点我试试" clickable @click="onClick"></un-cell>
</un-cell-group>
```

### API

### CellGroup Props

| 参数 | 说明 | 类型 | 默认值 |
| :--- | :--- | :--- | :--- |
| title | 分组标题，也可用 `title` 插槽自定义 | String | - |
| border | 是否显示外边框 | Boolean | true |
| backgroundColor | 背景颜色 | String | - |
| round | 圆角值，数值单位 px | String \| Number | - |
| borderColor | 子单元格分割线颜色（子项未单独设置时继承） | String | - |
| borderOffset | 子单元格分割线左右缩进，`[left]` 或 `[left, right]` | Array | - |

### Cell Props

| 参数 | 说明 | 类型 | 默认值 |
| :--- | :--- | :--- | :--- |
| title | 左侧标题 | String \| Number | - |
| label | 标题下方的描述信息 | String \| Number | - |
| value | 右侧内容 | String \| Number | - |
| icon | 左侧图标名称或图片地址（建议绝对路径） | String | - |
| height | 单元格高度，数值单位 px | String \| Number | - |
| disabled | 是否禁用（不触发点击、整体半透明） | Boolean | false |
| border | 是否显示下边框 | Boolean | true |
| borderColor | 下边框颜色 | String | - |
| borderOffset | 下边框左右缩进，`[left]` 或 `[left, right]` | Array | - |
| center | 内容是否垂直居中 | Boolean | false |
| url | 点击后跳转的地址 | String | - |
| linkType | 跳转方式：navigateTo / redirectTo / reLaunch / switchTab | String | navigateTo |
| clickable | 是否开启点击反馈（按下灰色背景） | Boolean | false |
| isLink | 是否显示右侧箭头并开启点击反馈 | Boolean | false |
| required | 是否显示必填星号 | Boolean | false |
| rightIcon | 右侧箭头图标名称 | String | arrow-right |
| arrowDirection | 箭头方向：left / up / down | String | 向右 |
| iconStyle | 左侧图标样式，默认 `margin-right: 4px;` | String \| Object | margin-right: 4px; |
| rightIconStyle | 右侧图标样式 | String \| Object | - |
| titleStyle | 标题样式 | String \| Object | - |
| size | 单元格大小：normal / large | String | normal |
| stop | 点击时是否阻止事件冒泡 | Boolean | true |
| name | 标识符，会随 `click` 事件返回 | String \| Number | - |
| customStyle | 自定义样式，作用于内容区 | String \| Object | - |

### Cell Slots

| 名称 | 说明 |
| :--- | :--- |
| default | 追加在标题区域的内容（位于 `title` 文本之前） |
| title | 自定义标题区域 |
| label | 自定义描述内容 |
| value | 自定义右侧内容 |
| icon | 自定义左侧图标 |
| right-icon | 自定义右侧图标（`isLink` 或传入该插槽时渲染） |

### Cell Events

| 事件名 | 说明 | 回调参数 |
| :--- | :--- | :--- |
| click | 点击单元格时触发（`disabled` 时不触发） | name：`name` 属性的值 |
